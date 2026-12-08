# ProofPack

![ProofPack — audit-ready data delivery](docs/proofpack-hero.png)

[![Tests](https://github.com/TonyInsightOps/proofpack-agent-skills/actions/workflows/test.yml/badge.svg)](https://github.com/TonyInsightOps/proofpack-agent-skills/actions/workflows/test.yml)
![Python 3.9+](https://img.shields.io/badge/Python-3.9%2B-3776AB)
![Local only](https://img.shields.io/badge/processing-local--only-16A34A)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> **Local-only and stdlib-only:** the helper scripts make no network requests,
> emit no telemetry, require no credentials, and use only the Python standard
> library. Python 3.9 or newer is required.

**Evidence hygiene for freelancers.** ProofPack checks whether common data-work
deliverables contain the minimum traceability needed for review. It does not
replace human verification, dedicated extraction/cleaning/monitoring tools, or
professional judgment.

ProofPack is a small collection of audit-ready agent skills for three jobs that
often fail silently:

- auditing deterministic CSV cleaning results;
- validating page-linked records that have already been extracted from PDFs;
- validating a prepared register of public competitor evidence.

Each skill requires lineage, reconciliations, exception logs, and explicit
limits. The examples use synthetic data only and are safe to inspect or reuse.

## Why this exists

AI output is easy to generate but expensive to trust. A cleaned file without a
change log, a spreadsheet without page references, or a market-research summary
without URLs leaves the reviewer doing the work twice. ProofPack turns those
checks into part of the deliverable.

## Three validators and their hard boundaries

| Skill | Validator | Hard boundary |
|---|---|---|
| `excel-audit` | `audit_csv.py` profiles missing values, finds exact duplicate keys, optionally keeps the first, and writes reconciliation evidence | CSV only; no XLSX parsing, fuzzy merging, inferred values, or business-rule guessing |
| `pdf-table-proof` | `build_proof_manifest.py` checks an already-extracted CSV register for source/page lineage and QA exceptions | No PDF opening, table extraction, rendering, OCR, or visual accuracy verification |
| `competitor-evidence-pack` | `validate_evidence.py` checks a prepared public-source register for URLs, timestamps, observations, confidence, status, and coverage | No web fetching, scraping, truth verification, analysis generation, outreach, or posting |

## Differentiator: deterministic evidence change ledger

Recurring monitoring fails when a new collection timestamp is mistaken for a
real change. `compare_evidence.py` compares two prepared evidence registers by
company, category, and source URL, while deliberately excluding collection time
from change classification. It reports `added_check`, `changed`, `unchanged`,
and `missing_from_current`, identifies the exact fields that changed, and emits
a SHA-256 fingerprint for each before/after state.

The ledger creates a review queue; it does **not** decide whether a difference
is material. A missing current check is not proof that a page or fact
disappeared, and every commercial interpretation still requires source review.

## Differentiator: content-addressed delivery integrity

`delivery_integrity.py` creates a deterministic JSON manifest for an explicit
allowlist of deliverable files. It records each relative path, byte size, and
SHA-256 hash, then verifies missing, changed, or unexpected files after handoff.
Paths that escape the delivery root and symlinks are rejected.

This is an integrity check against a specific manifest, **not** a digital
signature. It does not prove who created a file, where it came from, whether its
contents are correct, or whether somebody replaced both the files and the
manifest. Filenames in a manifest can also be sensitive, so use sanitized
client-safe names and transfer it through the same approved private channel as
the deliverables.

## Quick start

There is no installation, account, API key, or service to configure. Open a
terminal in the directory containing this README and run the safe local demo:

```bash
python3 scripts/run_demo.py
```

On Windows PowerShell, run this from the repository root if your Python
command is `python` (verified on Windows with Python 3.11.9):

```powershell
python scripts/run_demo.py
```

It uses only bundled synthetic and placeholder data. The summary shows what a
buyer can verify without sharing any files:

```text
[PASS] excel-audit: 5 input -> 4 retained
[PASS] pdf-table-proof: 6 fields across 2 source pages
[PASS] competitor-evidence-pack: 4 checks across 2 placeholder companies
[PASS] evidence-change-ledger: 4 review signals; timestamps excluded from changes
[PASS] delivery-integrity: 3 files verified against SHA-256 manifest
[PASS] ProofPack demo: 5/5 validators passed
```

The demo deletes its temporary output when it exits. To keep the CSVs, exception
log, and proof manifests for review, run the individual commands below:

```bash
python3 skills/excel-audit/scripts/audit_csv.py \
  skills/excel-audit/assets/synthetic_customers.csv \
  --key email --dedupe keep-first --output-dir demo-output/excel

python3 skills/pdf-table-proof/scripts/build_proof_manifest.py \
  skills/pdf-table-proof/assets/synthetic_extraction.csv \
  --output demo-output/pdf-proof.json

python3 skills/competitor-evidence-pack/scripts/validate_evidence.py \
  skills/competitor-evidence-pack/assets/public_demo_evidence.csv \
  --output demo-output/evidence-check.json

python3 skills/competitor-evidence-pack/scripts/compare_evidence.py \
  skills/competitor-evidence-pack/assets/public_demo_evidence.csv \
  skills/competitor-evidence-pack/assets/public_demo_evidence_current.csv \
  --output demo-output/evidence-delta.json

python3 scripts/delivery_integrity.py build \
  --root demo-output/excel \
  --output demo-output/excel/delivery-manifest.json \
  cleaned.csv exceptions.csv audit_summary.json

python3 scripts/delivery_integrity.py verify \
  --root demo-output/excel \
  --manifest demo-output/excel/delivery-manifest.json \
  --strict-extras
```

### Read the integrity check

Check `verified` first, then use `files` and `extra_files` to locate any
problems. The `verify` command exits with `0` when verification succeeds and
`2` when it returns `verified: false`. A missing or changed listed file fails
verification; unlisted files fail it only with `--strict-extras`. Keep an
independent copy of the original manifest to compare against after handoff.

### Review a sample delivery

After running the CSV command above, open `demo-output/excel/` and check three files:

| File | What to verify on the bundled sample |
|---|---|
| `cleaned.csv` | Four data rows remain. `C001` is retained and `C004` is removed by the explicit `keep-first` rule. |
| `exceptions.csv` | Both source rows in the duplicate group are listed. The blank phone and signup date are flagged, not filled in. |
| `audit_summary.json` | The counts reconcile: five input rows, four retained, one removed. The four exception entries are review notes, not four removed rows. |

This checks the agreed duplicate rule and makes missing values visible. It does
not establish that two matching email addresses belong to the same real customer.

Run all tests:

```bash
python3 -m unittest discover -s tests -v
```

### PDF scope: validation, not extraction

`build_proof_manifest.py` does **not** open or parse PDF files, extract tables,
render pages, or run OCR on scanned documents. Its input is a CSV extraction
register produced by a person or a separate extraction tool. It validates the
register's page/source lineage and QA fields, then produces a proof manifest.
It cannot verify that OCR or transcription matches the visual source; material
exceptions still require visual review.

On the bundled sample, open `demo-output/pdf-proof.json`: expect six field
rows across one source file, two source pages, and two records. Five fields
are marked `pass`; page 2's `customer_reference` is marked `unreadable` and
left blank with an explanation in the input register. `proof_ready: true`
means the register passed structural checks, not that all fields were readable
or independently verified against the PDF.

For handoff, review the [synthetic extraction register](skills/pdf-table-proof/assets/synthetic_extraction.csv)
next to the manifest. Find `R002` → `customer_reference` on page 2 and carry
that exception into the delivery notes: **unreadable; blank on purpose**. The
manifest contains the status counts, not the row-level exception notes, so
keep the register with the manifest. If the missing value matters to the
client, request a clearer copy of that page through the agreed private channel
before marking the field as verified.

### Review the sample evidence changes

Open `demo-output/evidence-delta.json` after running the comparison above. The
bundled fixtures produce four entries to review: two changed checks, one added
check, and one check missing from the current register. One additional homepage
check is unchanged: its collection date moved, but its evidence fingerprint did
not.

For a concrete example, the placeholder pricing check changes from three plans
to four. Review its `changed_fields` and the before/after records, then confirm
against the source before reporting a real price or plan change. A check missing
from the register is a gap to investigate, not evidence the page was removed.

## Current testing scope

The current suite contains exactly twelve tests:

1. Excel sample rows reconcile after deterministic keep-first deduplication.
2. Excel output cannot overwrite the only source file.
3. CSV rows with more fields than the header are rejected.
4. The synthetic PDF extraction register produces a proof-ready manifest.
5. Reused record IDs in different source files are scoped independently.
6. PDF extraction rows with a blank source filename are rejected.
7. The public-placeholder competitor register passes its delivery checks.
8. Competitor evidence without a public URL, timezone-aware timestamp,
   observation, or usable success confidence is rejected.
9. The change ledger detects changed, added, missing, and unchanged checks while
   ignoring collection-time-only differences.
10. Duplicate company/category/source identities are rejected before comparison.
11. A delivery manifest verifies unchanged files and detects a content change.
12. Delivery paths that escape the declared root are rejected.

The fixtures are intentionally small and synthetic or use placeholder public
URLs. The suite tests the helpers' validation contracts; it does not test XLSX
parsing, fuzzy matching, OCR, PDF rendering, visual transcription accuracy,
live webpage collection, robots/terms compliance, large-file performance, or
the truth of research conclusions. Those capabilities must not be inferred
from a green test run.

## Privacy promise

Do not place credentials, identity documents, private customer material,
personal contact lists, or confidential business records in a public
repository. See [SECURITY.md](SECURITY.md).

## Commercial use

The MIT license permits commercial use. The open skills are deliberately small;
paid work can cover custom rules, larger document sets, private deployment,
review, and recurring monitoring. Use a funded marketplace contract or another
lawful payment channel before beginning paid work.

### Need an analyst-reviewed deliverable?

I offer fixed-scope CSV audits, page-linked PDF extraction QA, and public-source
competitive research. Every paid engagement starts only after the marketplace
contract is active and funded.

| Service | Typical starter scope | Starting price |
|---|---|---:|
| CSV data-quality mini audit | Up to 5,000 rows, one deterministic duplicate key, cleaned CSV, exception log, QA summary | US$99 |
| PDF-to-table proof pack | Page-linked extraction register, exception log, reconciliation, review notes | US$149 |
| Competitive intelligence research pack | Five companies, source-linked evidence register, executive brief | US$299 |

**[Hire me on Upwork](https://www.upwork.com/freelancers/~0126ecd9d346d44de2)**

For privacy, do not attach customer files or personal data to GitHub issues.
Scope and private file transfer begin only after the contract is active and funded.

---

# ProofPack 中文说明

**任何 AI 都能给结果，ProofPack 要求它证明自己改了什么。**

ProofPack 的定位是给自由职业数据交付做“证据卫生检查”，不是替代人工复核、
专业清洗/OCR/监控工具或专业判断。三个辅助脚本仅使用 Python 标准库，
不联网、无遥测、无需凭据。示例全部是合成或公开占位数据。

其中 PDF 辅助脚本只验证已经提取好的 CSV 记录、页码和来源字段；它不读取
PDF、不做扫描件 OCR，也不能替代对原始页面的人工核验。运行需要 Python
3.9 或更高版本，无需安装第三方依赖、登录账户或提供 API 密钥。

两期公开证据表还可以生成确定性的变化账本。账本会忽略单纯的采集时间变化，
列出新增、变化、未复现与未变化记录，并保留前后指纹；它只生成复核队列，
不会自动断言某项差异具有商业重要性。

交付前还可以为明确列出的文件生成 SHA-256 完整性清单，帮助客户发现交接后
的缺失、改动或额外文件。它不是数字签名，不能证明作者、来源、真实性或内容
正确性；若文件和清单一起被替换，也不能提供身份保证。

短期用途是作为自由职业投标的可验证作品；长期可扩展为批量清洗工具、
PDF 审计工具和持续竞品监控服务。
