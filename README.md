<!-- SPDX-FileCopyrightText: 2026-2027 Canonique <contact@canonique.co> -->
<!-- SPDX-License-Identifier: CC-BY-ND-4.0 -->

# Canonique Patent Grants

The Canonique Patent Grant gives everyone who receives Canonique's software a license to the patents Canonique holds
on it, royalty-free and for good. It is a permission of its own, beside the copyright license of each project, and
works with any of them: MIT, MIT-0, LGPL-3.0, AGPL-3.0, EPL-2.0 or another. This repository holds its canonical texts; the canonical
text is also at https://storage.canonique.co/licenses/canonique-patent-grant/1.1/AdditionRef-Canonique-Patent-Grant-1.1.txt.

Version 1.0 is the Progmasoft Patent Grant 1.1 with another publisher and another place of its text. Version 1.1 is
clearer and wider in four places, which the [changelog](CHANGELOG.md) lists.

| Version | Text | SHA-256 | State |
| --- | --- | --- | --- |
| 1.1 | [AdditionRef-Canonique-Patent-Grant-1.1.txt](AdditionRef-Canonique-Patent-Grant-1.1.txt) | `d2153de00b13484c2c1f935f3175c2aa871ce904bf267399f2e1e093155842f5` | current |
| 1.0 | [AdditionRef-Canonique-Patent-Grant-1.0.txt](AdditionRef-Canonique-Patent-Grant-1.0.txt) | `b66cf59691d33ed997957347b5d068721e8c8d8f76f6dd15bd5ae37ebb4e1d1a` | earlier; still valid where it is used |

## What the grant says

- **The license.** Canonique licenses the patent claims it controls that the software necessarily infringes, to make,
  use, sell, import and pass on the software, worldwide, without fee or registration (Section 3).
- **Every recipient** gets it directly from Canonique, through any number of copies (Section 4).
- **Only Canonique's own code** is covered: not third-party code, not a recipient's changes, and not a combination
  with other software unless Canonique names that combination. The license for the software itself stays when it is
  used with other software (Sections 1 and 5).
- **Defensive termination.** Whoever sues claiming that the software itself infringes a patent loses the patent
  license from the day the suit is filed. Notices, standards work, defenses and counterclaims do not count, and
  withdrawing the claim within sixty days restores it (Section 6).
- **The copyright license is untouched.** The grant adds a permission; it changes, narrows and conditions nothing in
  the copyright license, and a copyright termination does not end it (Sections 8 and 10).

## Using it in a repository

A repository is covered when it has a `PATENTS.md` that names the grant and carries its text (Section 9):

1. Copy the text of the current version into `LICENSES/AdditionRef-Canonique-Patent-Grant-1.1.txt`, unchanged; its
   SHA-256 is the one above.
2. Add `PATENTS.md` at the root:

   ```markdown
   # Canonique Patent Grant

   Project-owned software in this repository is covered by the Canonique Patent Grant, Version 1.1, identified as
   `AdditionRef-Canonique-Patent-Grant-1.1`. Its canonical text is
   [LICENSES/AdditionRef-Canonique-Patent-Grant-1.1.txt](LICENSES/AdditionRef-Canonique-Patent-Grant-1.1.txt), as
   published in [Canonique/patent-grants](https://github.com/Canonique/patent-grants).

   This notice is what makes the grant apply (Section 9 of the grant). The SPDX expressions of the files name their
   copyright license alone; the grant is a separate permission and does not appear in them.

   The grant is additional to the repository's copyright license, <license>. It does not change the license of
   third-party material, and it removes no notice or attribution duty of <license> or another applicable license.

   A file's presence in this repository does not by itself make it project-owned or covered. Third-party material and
   material carrying another copyright holder or license remain under their stated terms.
   ```

3. Say so in the license section of the README: "Canonique's own code is also covered by the Canonique Patent Grant
   1.1; see PATENTS.md."

**The grant stays out of SPDX expressions.** A file says `SPDX-License-Identifier: MIT`, not `MIT AND ...` or
`MIT WITH ...`: the grant needs no identifier in the files to apply, and a nonstandard expression would make license
scanners and package registries treat a plain MIT project as an unknown license.

## Changing the grant

A change is a new version in a file of its own; a published text never changes. A project moves to a new version by
replacing its copy and its `PATENTS.md`; what it published under an earlier version keeps that version.

## License

The texts may be copied and distributed, unchanged, under [CC BY-ND 4.0](LICENSE.txt). Participation follows the
[Code of Conduct](CODE_OF_CONDUCT.md).

The original `CC-BY-ND-4.0` patent grant files remain unchanged. Companion files (`AdditionRef-Canonique-Patent-Grant-<version>_License-PL.txt`) with identical operative terms are also published under [License-PL 1.0 or any later version](https://storage.canonique.co/licenses/license-pl/1.0/LICENSE-1.0.txt).
