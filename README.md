# Why is MCI always late? Measuring the cost of rushed code

**Software quality case study** · Mahmoud Marzouk Elkadeem · Software Engineering (BMEVIMIAB04_EN), Budapest University of Technology and Economics · December 2026

> **Summary:** under deadline pressure, MCI took shortcuts and disabled or ignored its quality warnings. Code quality declined steadily, and the problems remained hidden. A SonarQube scan of the codebase and an analysis of 3,471 commits confirm it.

| 66% | +74% | 51% | 41 / 42 |
|:---:|:---:|:---:|:---:|
| of features delivered late | more technical debt in very late features | of changes pushed on a failing quality check | modules had the quality checker switched off |

---

## The case

MCI is a small company that builds map software on the open-source **OpenMetroMaps** codebase (Java, 42 Maven modules, about 23,000 lines). Its features are delivered late, clients are unhappy, and developers spend about half their time fixing bugs. Management's mindset is *"features first, quality later"*.

**Research question:** is this mindset really hurting MCI? Does working late against the deadline make the code worse?

**Answer: yes.**

## How the project went

| Step | What I did |
|---|---|
| **1 · Finding the causes** | Read MCI's story, separated symptoms from causes, and traced the problems to 12 root causes in people and process. The main one: *"features first, quality later"*. |
| **2 · Choosing a tool** | Studied software quality (ISO/IEC 25010), technical debt types and static analysis research, compared tools, and selected **SonarQube**, on condition that it is tuned. |
| **3 · Measuring** | Scanned the code with SonarQube and analysed 3,471 commits from 574 features in Python, to check the causes against real data. |

## Key decisions and discoveries

- **The quality checker was switched off** in 41 of 42 modules (`sonar.skip=true`). The first scan saw only 824 lines. I re-enabled it and rescanned the full project.
- **The problem is chronic:** 62–70% of features were late in every period, not a recent crisis.
- **Four delivery groups** (early, just before, late, very late), to see whether quality gets worse step by step.
- **Compared per 1,000 lines**, so bigger features are not judged unfairly.
- **Validated the tool manually:** about 30% of SonarQube's warnings were false alarms or pure style noise.
- **Tested my own hypothesis:** individual late commits were not worse; late features simply required much more rework.

## Results

Blue = delivered on time, orange = delivered late.

### 1. Two out of three features are late
66% of features missed the deadline, and half of all development commits happened after it.

<img src="charts/a0_lateness.png" width="520" alt="Features per delivery group">

### 2. Late features carry more technical debt
Very late features carry 74% more technical debt, and still 39% more per 1,000 lines, so it is not just size.

<img src="charts/a1_debt_by_delivery.png" width="760" alt="Technical debt by delivery group">

### 3. Testing is the first thing cut
Quality-gate failures at delivery rise from 12% (early) to 33% (very late). Low test coverage is by far the main reason. Coverage falls from 88% to 80%.

<img src="charts/a2_quality_gate.png" width="760" alt="Quality gate failures by delivery group">

### 4. Rushed code leaves fingerprints
Late features have 5× more quick debug prints, 4× more badly named variables and 3× more commented-out code.

<img src="charts/a4_issue_types.png" width="620" alt="Issue types more common in late features">

### 5. Not worse commits, just more of them
Late features need 5.6 commits instead of 3.5: more rework and patching.

<img src="charts/a5_commits.png" width="760" alt="Commits per feature and debt per commit">

### 6. Warnings were visible but ignored
51% of changes were pushed while the quality check was already failing, and 24% of features were delivered still failing.

<img src="charts/a8_ignored_gate.png" width="620" alt="Quality gate ignored">

### 7. Debt is rarely repaid
After their bug fixes, 2 out of 3 features are as messy or messier. Bugs are patched; the underlying debt remains.

<img src="charts/a9_debt_payback.png" width="520" alt="Debt after bug fixes">

### 8. Problems cluster in one module
The command-line module holds 29% of all issues and 34% of the debt with under 10% of the code.

<img src="charts/s1_modules_share.png" width="760" alt="Share of issues vs share of code per module">

## What SonarQube says

| Measure | Result |
|---|---|
| Size | 22,820 lines, 393 files, 42 modules |
| Issues | 947: 906 code smells, 40 bugs, 1 vulnerability, 6 security hotspots |
| Technical debt | 7,587 min ≈ 16 working days (debt ratio 1.1%, rated A) |
| Duplication | 12.6% |
| Test coverage | 0% (coverage report never connected) |
| Quality gate | Failed |

**My rating: 3 / 5.** Functional, but poorly maintained. The 16 days of estimated debt underestimate the real cost, because SonarQube cannot see missing tests, design problems or process debt.

## The vicious cycle

**Deadline pressure → shortcuts → technical debt → slower changes → missed deadlines → more pressure.**

The mindset is the root cause; accumulated debt amplifies it every sprint.

## What MCI should do

1. **Enforce the quality gate:** no merging on a failing check.
2. **Tune the rule set** to restore trust in warnings.
3. **Tests are part of "done"**, also near deadlines.
4. **Plan realistically**, with cleanup time each sprint.
5. **Sprint retrospectives:** review the quality metrics.
6. **Refactor incrementally**, no rewrite: tests first, then the worst hotspots.

## Lessons learned

- Look at the data before you blame, and let it correct you.
- Use tools, but don't trust them blindly. Check what they report.
- Quality has many sides: code, tests, CI, users, clients and the team.
- Soft skills matter as much as code.

## Repository contents

| Path | Content |
|---|---|
| [`analysis.ipynb`](analysis.ipynb) | The full data analysis (Python, pandas, matplotlib, SciPy) with all outputs |
| [`charts/`](charts) | All charts, including the SonarQube charts |
| [`report/MCI_Part3_Report.pdf`](report/MCI_Part3_Report.pdf) | The full Part 3 report |

The dataset and the case study are course material and are not included here. Tools used: SonarQube 9.9 LTS (Docker), Maven, SonarQube Web API, Python, Jupyter.

**References:** ISO/IEC 25010 · Alves et al., *Identification and management of technical debt* (2016) · Lenarduzzi et al., static analysis tools comparison (2023) · SonarQube documentation. Case study and dataset by the Software Engineering course team at BME.
