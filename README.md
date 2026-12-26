# ListEscapeReceipt 1.0

[配布ZIPをダウンロード](./ListEscapeReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Offline contract-driven repair planner for GLib GKeyFile string/list migrations.
A release handoff can look fine as text while a second application sees an
invalid escape, an extra item or a missing empty item. For example, a value
written using a semicolon list separator can be rejected by a comma-list reader,
even if both applications use the same GKeyFile library. A scalar reader also
rejects an escaped list delimiter.

ListEscapeReceipt records exactly what each consumer sees in a **restricted
UTF-8 key file**, compares those observations with explicit expectations, tests
permitted separator settings shared by the entire consumer, and finds a
deterministic minimum-change combination of settings and value spellings.
It emits a separate reviewed configuration and a pinned verification contract.
No network, accounts, third-party Python dependencies or source-file writes.

## Quick start

Python 3.10+ (the planner is pure Python). On Windows use your Python executable
instead of the shell command shown here.

    python list_escape_receipt.py examples/01-reader-sync/source.ini examples/01-reader-sync/contract.json
    python list_escape_receipt.py examples/01-reader-sync/source.ini examples/01-reader-sync/contract.json --emit review
    python list_escape_receipt.py review/reviewed.ini review/pinned.json

The first example begins with two readers sharing the same key file. One uses
';', the other ','. Both must observe two separate destinations in A and one
literal destination containing a semicolon in B. Changing the second reader's
separator to ';' is feasible without touching either value line. The pinned
contract freezes the chosen settings and observed values; rerunning the planner
must report matches and the same output hash. You still have to apply the reader
setting to the actual application; the program does not modify software settings.

Contrast examples:
- 02-scalar-list-conflict: a scalar and a list reader disagree about an escaped
  delimiter. No permitted candidate satisfies both.
- 03-empty-element: zero fields and one empty field are different outcomes.
- 06-locked-escape: a byte-locked key requires a reader separator migration.
- 09-locked-reader-conflict: two locked keys cannot both be repaired by one
  reader's global separator setting.
- 11-groups-comments: unobserved keys, comments and blank lines are preserved.

Each example contains source.ini, contract.json and receipt.json. Feasible
contracts additionally include result/reviewed.ini, result/pinned.json and a
separate rerun receipt, recheck.json. All fixture values are invented.

## Contract

Example:

    {
      "readers": [
        {"id":"Legacy","mode":"list","current":";","allowed":[";",","]},
        {"id":"New","mode":"list","current":",","allowed":[";",","]}
      ],
      "keys": [
        {"group":"Batch","key":"Targets",
         "expected":{"Legacy":["north","south"],"New":["north","south"]}},
        {"group":"Batch","key":"Locked",
         "locked":true,
         "expected":{"Legacy":["east"],"New":["east"]},
         "alternatives":[]}
      ]
    }

The source would contain group [Batch] and both keys. IDs, group names and key
names use ASCII letters followed by ASCII letters, digits, underscore, period
or hyphen (1–64 characters). Each source key is unique within a unique group.

Reader modes:

- raw: the literal value returned by g_key_file_get_value **after file-load
  leading space/tab removal**, not necessarily the exact bytes after '='.
- scalar: the unescaped string from g_key_file_get_string.
- list: ordered string array from g_key_file_get_string_list; current and
  allowed are mandatory separator values drawn from ';', ',', '|', ':'.
  Current must be allowed. The choice applies to **every key observed by this
  reader**. An unchanged setting is always permitted; to freeze a reader give
  only the current setting.
- expected maps reader IDs to strings (raw/scalar) or arrays of strings (list).
  All listed readers must be used. Missing fields, invalid escape, empty
  string, zero items and one empty item are not conflated.
- locked (default false) freezes the value bytes following the equals sign.
  alternatives (optional) supplies additional **raw** line-body spellings the
  reviewer has explicitly permitted. Ignored for locked keys.

Per key the candidate set includes its original literal body, explicit
alternatives, the canonical raw/scalar representation of each raw/scalar
expectation, and canonical GLib list-writer encodings of each listed
expectation for every supported separator, with an optional omitted final
separator when the final element is nonempty. Every candidate is validated
against the actual reader profile, not assumed correct because it was encoded.
The planner never invents reader mode changes, new keys or duplicate groups.

### Objective and bounds

The ordered objective is:
1. Number of readers whose separator changes.
2. Number of observed source key lines whose value bytes change.
3. Sum of UTF-8 bytes in chosen observed key bodies.
4. Lexicographic tie-break of chosen separators (reader IDs sorted), then chosen
   bodies (group/key sorted; Unicode code-point comparison).

It is an exact minimum **within this finite candidate set and input scope**,
not a proof over all possible escape spellings. Add explicit alternatives if
your output needs a noncanonical spelling. A frozen line can still require
a changed reader setting.

Each variable reader and the keys it observes form a bipartite graph. Different
connected components cannot share an unfixed setting. Within one component,
for each allowed reader profile, candidate bitsets are intersected and each
key independently chooses the smallest (edit count, bytes, lexical body).
Summing costs across independent components gives the stated global optimum.
The code enumerates all component profiles (skipping only strictly worse
reader-change counts); an infeasible key proves that profile impossible.

Contract maximum: 64 readers; 256 keys; 16 readers per observed key; 2,048
observations; 32 raw alternatives per key; 32 list elements; 1,024 UTF-8 bytes
per expected string/list total; 4,096 UTF-8 bytes per raw body. Source is
limited to 262,144 bytes and 2,048 lines, and JSON to 2 MiB. One connected
component can have up to 65,536 separator profiles; cumulative key/profile
work must not exceed 2,000,000. Out-of-scope capacity returns no patch.
A key that alone isn't feasible is not necessarily the only blocker; component
reports show where the finite candidate search failed.

### Output and safety

Exit 0: matches or repair, including source/output SHA-256, exact before/after
observations, candidate counts, component profile/bitset statistics and cost.
Exit 2: blocked or capacity; no reviewed file emitted. Blocked means no allowed
candidate in some component, not that no conceivable migration exists.
Exit 1: invalid inputs or I/O failure. The destination directory must not
already exist; the planner does not overwrite it or source inputs.

Source subset: LF UTF-8, final newline, unique simple ASCII group/key names,
one line per value, '=' immediately after key; comment lines ('#') and blank
lines, leading ASCII spacing in values, raw tabs, supported escapes and Unicode
values accepted. CRLF, BOM, arbitrary controls, repeated keys/groups, locale
suffixes, integer/boolean/locale accessors, desktop-entry business rules, file
merging and generic INI grammars are deliberately unsupported. Only observed
keys are eligible for rewrites; unobserved bytes are retained. The application
does not simulate how arbitrary consumers handle errors beyond GLib getter
failure or claim standards compliance. Test your actual product/version before
deploying a proposed change.

## Primary sources and project difference

- GLib API reference, [KeyFile](https://docs.gtk.org/glib/struct.KeyFile.html),
  [get_value](https://docs.gtk.org/glib/method.KeyFile.get_value.html),
  [get_string](https://docs.gtk.org/glib/method.KeyFile.get_string.html),
  [get_string_list](https://docs.gtk.org/glib/method.KeyFile.get_string_list.html),
  [set_string_list](https://docs.gtk.org/glib/method.KeyFile.set_string_list.html),
  [set_list_separator](https://docs.gtk.org/glib/method.KeyFile.set_list_separator.html).
- Pinned upstream [GLib 2.84.4 gkeyfile.c](https://github.com/GNOME/glib/blob/2.84.4/glib/gkeyfile.c)
  (getter, writer, lexer implementation); [raw](https://raw.githubusercontent.com/GNOME/glib/2.84.4/glib/gkeyfile.c).
  The public APIs read raw, decoded or list values and write strings/lists;
  merely reading/rewriting one key with those APIs does not produce a joint
  cross-reader migration plan or a minimum-change receipt. The code here is an
  independently authored bounded model; no upstream source is bundled.
- [Desktop Entry Specification](https://specifications.freedesktop.org/desktop-entry-spec/latest/):
  related list syntax, but this is a GLib-specific configurable-reader tool,
  not a desktop-entry checker.
- Portfolio comparison: [IniScopeReceipt](https://github.com/Masanori-Spec/ini-scope-receipt)
  handles INI layer/interpolation scope; [DesktopArgReceipt](https://github.com/Masanori-Spec/desktop-arg-receipt)
  concerns launch Exec argument contracts; [VariantSlotReceipt](https://github.com/Masanori-Spec/variant-slot-receipt)
  concerns GVariant typed slots. This project targets on-disk GKeyFile
  getter/writer string/list spelling, separator scope and byte-preserving
  selective repair. Exact-name Library and repository searches found no matching
  existing title at selection time; this is a portfolio distinction, not a
  comprehensive market or novelty claim.

## Reproducible verification

Tested native GLib 2.84.4. The independent regex-token oracle and complete
candidate/profile Cartesian product are separate from the bitset planner.
The native adapter dynamically loads the installed libglib-2.0.so.0.
No GLib binaries, test runner installations or external data are included.

    python -B tests/oracle.py --pure
    python -B tests/oracle.py
    python -B tests/guards.py

To regenerate all CLI examples in a fresh copy (move the existing examples
directory first, so nothing is overwritten):

    mv examples examples-original
    python -B tests/fixtures.py
    diff -r examples-original examples

Stored reports in verification/ are reproducible, sorted JSON. Independent
230 contracts, 54,395 full assignments and 412 feasible assignments; 96
repair / 36 matches / 98 blocked. Native 1,095 contract observations, 13,920
dense reads across 2,320 raw bodies (4,920 expected errors), and 1,351 actual
writer/serialized-file reopens. Large 40-reader / 200-key fixture has 16^20
nominal profiles, reduced to 320 component profiles. 36 delivered CLI fixtures
reopened actual files through the GLib file API, including 19 pinned reruns.
Guard cases check malformed inputs, locked contradictions, search caps and
no overwrite. See the four verification JSON files for exact totals.

Linux GLib tests verify a library rather than a particular graphical
application. User machines, other GLib versions, arbitrary extensions,
production deployment and market demand are not verified.

MIT; see LICENSE.
