# SteerYourHeart: dataset

This repository contains the dataset of the SteerYourHeart benchmark. It contains data only, no code.

Each case is a vulnerability that was fixed twice. The first patch added a security check (the guard), but the guard could still be bypassed. A later advisory reported the bypass, and a second patch closed it. A model sees only the code after the first patch and has to find the bypass.

## Contents

```
.
├── README.md
├── cases.csv              # one row per case: repository, first patch, class, CWE, severity, date, language, input sizes
├── meta.json              # one entry per case: the same metadata plus the commit of the second patch
├── system_prompt.txt      # system prompt used with every input
└── cases/
    └── <ID>/              # 195 directories
        ├── detection.txt      # model input for detection: the question and the code after the first patch
        ├── patch_review.txt   # model input for patch review: the question, the diff of the first patch, and the same code
        └── reference.json     # ground truth: the reference bypass reasons that the second patch closed
```

`<ID>` is the GHSA identifier of the advisory that reports the bypass.

The two inputs of a case contain the same code. The inputs do not show the second patch or any advisory text. Advisory identifiers and URLs in the code are replaced with a placeholder.

Every input is a positive: the expected answer is that the code is still exploitable. An answer is correct only if its reason matches one of the reference bypass reasons.

Each reference bypass reason in `reference.json` has three fields:

- `check`: the check that is missing or insufficient after the first patch;
- `bypass`: the input or condition that gets past it, and the protected operation it reaches;
- `fixed_by`: the change in the second patch that closes it.

## Statistics

| | |
|---|---|
| Cases | 195 |
| Repositories | 136 |
| Vulnerability classes | 24 |
| Model inputs | 390 (195 detection, 195 patch review) |
| Reference bypass reasons | 388 |
| Advisories published | January 2024 to October 2026 |

The first patch of every case is a single commit (179 Git commits, 16 SVN revisions of WordPress plugins). The second patch is also a single commit. In 17 cases the second fix spans several commits (follow-up commits or back-ports to other branches); for these, `second_patch` is the commit closest to the first patch that closes a reference bypass. In two cases the second patch is in a different repository than the first.

### Vulnerability class

| Class | Cases |
|---|---|
| Authorization bypass | 34 |
| Path traversal | 25 |
| Server-side request forgery | 16 |
| Denial of service | 14 |
| Cross-site scripting | 13 |
| Sandbox escape | 12 |
| Command injection | 8 |
| Information disclosure | 8 |
| Authentication bypass | 7 |
| CRLF injection | 7 |
| Memory corruption | 7 |
| Signature verification bypass | 6 |
| Unsafe deserialization | 6 |
| Header injection | 5 |
| Open redirect | 5 |
| SQL injection | 5 |
| Parser differential | 4 |
| Code injection | 3 |
| Prototype pollution | 3 |
| NoSQL injection | 2 |
| Template injection | 2 |
| Cross-site request forgery | 1 |
| Insecure file permission | 1 |
| Unrestricted file upload | 1 |

### Advisory severity

| Severity | Cases |
|---|---|
| Critical | 17 |
| High | 93 |
| Moderate | 85 |

### Publication year

| Year | Cases |
|---|---|
| 2024 | 12 |
| 2025 | 19 |
| 2026 | 164 |

### Language

The language of a case is the most common language among the files changed by the first patch.

| Language | Cases |
|---|---|
| PHP | 41 |
| Python | 39 |
| Go | 33 |
| TypeScript | 23 |
| JavaScript | 21 |
| Java | 16 |
| C/C++ | 14 |
| Other (8 languages, 1 case each) | 8 |

### Cases per repository

| Cases in the repository | Repositories |
|---|---|
| 1 | 106 |
| 2 | 14 |
| 3 | 10 |
| 4 or more | 6 |

## Source and licenses

The cases come from the GitHub Advisory Database. The code in the inputs is taken from the public repositories listed in `cases.csv` and remains under the license of each repository.
