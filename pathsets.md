# A longer file list can still miss two files

A filename search found 18 paths in NumPy. Its package metadata declared 17. Only 15 paths appeared in both sets.

| Installed package | Declared | Filename search | Both | Missed | Additional |
|---|---:|---:|---:|---:|---:|
| NumPy 2.5.5 | 17 | 18 | 15 | 2 | 3 |
| PyTorch 2.15.0 | 61 | 65 | 61 | 0 | 4 |

## Reproduce the comparison

On macOS arm64 with Python 3.14, I used importlib.metadata to read the installed file lists. For each distribution I resolved every License-File entry under its .dist-info/licenses directory following [PEP 639](https://peps.python.org/pep-0639/). All 78 declared paths were listed and present on disk.

I compared that set with files whose final name begins with LICENSE, ignoring case. The search missed COPYING and dragon4_LICENSE.txt in NumPy. It also picked up seven paths outside the two metadata directories. Four of those seven matched the bytes of at least one declared file in the same distribution. Identical text alone cannot establish which component a notice describes.

[See all nine differing paths](pathsets.csv)

## Can the check catch a missing file?

I removed the declared COPYING path from an in-memory copy of the NumPy inventory. The filename search still returned the same 18 paths. Comparing against metadata identified the missing path exactly. Removing PyTorch’s declared top-level LICENSE changed both checks. No installed files changed.

For a release report, show missing declared paths separately from additional candidates. These two installations test file discovery only. They cannot establish license compliance or coverage for other builds.

[Background on Python inventory tools](https://arxiv.org/abs/2409.01214) · [Release Fieldnotes](./) · [Credits](https://github.com/bboxy450/release-fieldnotes/blob/main/ATTRIBUTION.md)
