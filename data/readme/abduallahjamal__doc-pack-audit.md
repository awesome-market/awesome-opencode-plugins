[![doc-pack-audit — Cross-Document Consistency Audit for Submission Packs (تدقيق اتساق حزمة المستندات)](assets/banner.svg)](assets/banner.svg)

**Audit a whole folder of documents as one pack — catch the contradictions between files (legal name, IDs, commercial registration, tax ID, bank account, totals) and the missing attachments *before* the tender committee, bank, or client does. One [Agent Skill](https://agentskills.io) with a deterministic standard-library Python CLI, for OpenCode, Claude Code, Codex CLI, and DeepSeek Harness (`dsh`).**

[![CI](https://github.com/abduallahJamal/doc-pack-audit/actions/workflows/validate.yml/badge.svg?label=CI)](https://github.com/abduallahJamal/doc-pack-audit/actions/workflows/validate.yml) [![Skills](https://img.shields.io/badge/Skills-1-8250DF?style=flat-square)](#the-skill) [![Core](https://img.shields.io/badge/Core-Python%203.9%2B%20stdlib%20only-3776AB?style=flat-square)](#installation) [![Languages](https://img.shields.io/badge/Languages-Arabic%20RTL%20%2F%20English%20LTR-8B5E00?style=flat-square)](#native-arabic--english) [![OpenCode](https://img.shields.io/badge/OpenCode-ready-111827?style=flat-square)](#installation) [![Claude Code](https://img.shields.io/badge/Claude%20Code-ready-D97757?style=flat-square)](#installation) [![Codex CLI](https://img.shields.io/badge/Codex%20CLI-ready-10A37F?style=flat-square)](#installation) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE) [![Arabic Docs](https://img.shields.io/badge/%D9%85%D8%B3%D8%AA%D9%86%D8%AF%D8%A7%D8%AA%20%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9-1E2F83?style=flat-square)](README.ar.md)

**🇬🇧 English** · **[🇪🇬 العربية](README.ar.md)**

---

## 📌 Why a Pack Auditor?

Single-document tools (create, convert, translate) treat each file alone — so they walk straight past the failures that actually get packs rejected:

- The legal name differs between the commercial register and the offer letter («شركة النور للتجارة» vs «النور التجارية»)
- The financial offer totals `580,000` while the pricing table totals `850,000`
- The tax ID differs by one digit between the company profile and the official documents file
- The commercial register expired in 2024, but the offer is dated 2026

`doc-pack-audit` reads the pack as **one truth**: it extracts labelled facts from every file, normalizes them (Arabic-Indic digits, ة/ه and ى/ي folding, money as `Decimal`), and reports contradictions with `file + location` evidence for every occurrence — plus missing attachments per pack type (`tender`, `contract`, `loan`, `job`).

## 🧩 The Skill

| Skill | Role | Bundled Python CLI | Deterministic Core |
| :--- | :--- | :--- | :--- |
| **[`doc-pack-audit`](skills/doc-pack-audit/SKILL.md)** | Cross-document consistency audit (Gates A1–A7), pack-completeness checklists & evidence-cited Arabic/English report | `audit_pack.py` | Stdlib `zipfile` DOCX/XLSX readers, CSV arithmetic, regex fact extraction; PyMuPDF/pypdf optional for PDF text |

Formats read: `.txt` · `.md` · `.csv` · `.docx` · `.xlsx` · `.pdf` (text layer). Scanned images and PDFs without a text engine are reported as **unverified** — never silently passed.

---

## 🛡️ The 7 Audit Gates

| Gate | Inspection | Engine |
| :--- | :--- | :--- |
| `A1` | Extraction coverage — every file read, or listed skipped with a reason | `audit_pack.py` |
| `A2` | Singleton identity facts agree: party name, national ID, commercial registration, tax ID, bank account | `audit_pack.py` |
| `A3` | Labelled totals agree across documents | `audit_pack.py` |
| `A4` | Arithmetic: CSV/XLSX line items sum to the labelled total row | `audit_pack.py` |
| `A5` | Pack completeness per `--pack-type` checklist | `audit_pack.py` + `references/pack-checklists.md` |
| `A6` | Date sanity: expiry dates vs submission/contract dates | Model, from the script's date inventory |
| `A7` | Honesty disclosure: unreadable files named as unverified, never as passed | Report contract |

Severity law: **CRITICAL** blocks submission (conflicting ID/total, wrong legal name). **WARNING** = unify before filing (name variant, missing optional attachment, unverified file). Legal validity, signatures, and stamps are explicitly out of scope — this audit checks internal consistency, not truth against external registries.

---

## 🚀 Installation

Requires `Python 3.9+` (core is standard-library only). PDF text extraction additionally uses PyMuPDF if installed (`requirements.txt`, optional).

```
git clone https://github.com/abduallahJamal/doc-pack-audit.git
cd doc-pack-audit

# Install the skill globally across all 4 harnesses (optional deps included)
./install.sh --all --global --install-deps

# Or install into a single project workspace
./install.sh --all --project /path/to/your-project
```

**Windows PowerShell:**

```
pip install -r requirements.txt
.\install.ps1 --target all --scope global
```

---

## 🛠️ Multi-Harness Compatibility Matrix

| Agent Harness | Project Path | Global Path | Invocation | Platform Specifics Included |
| --- | --- | --- | --- | --- |
| **OpenCode** | `.opencode/skills/` | `~/.config/opencode/skills/` | `/doc-pack-audit` or auto-trigger | `.opencode/commands/doc-pack-audit.md` slash command |
| **Claude Code** | `.claude/skills/` | `~/.claude/skills/` | `/doc-pack-audit` | `.claude-plugin/plugin.json` & `marketplace.json` |
| **OpenAI Codex CLI** | `.agents/skills/` & `.codex/skills/` | `~/.agents/skills/` & `~/.codex/skills/` | `$doc-pack-audit` | `agents/openai.yaml` sidecar per skill |
| **DeepSeek Harness (`dsh`)** | `.dsh/skills/` (rank 100) | `~/.dsh/skills/` (`$DSH_HOME/skills`) | `skill({ name })` / Palette | Strict **depth-1 flat layout** |

---

## 🧪 End-to-End Quickstart (Bundled Sample Pack)

[`examples/sample-pack-ar`](examples/sample-pack-ar) is a deliberately inconsistent Arabic tender pack (conflicting tax ID, two different totals, name variant, expired register). Expected findings are asserted in [`examples/expected-findings.md`](examples/expected-findings.md).

```
# Audit the sample pack (expect: 2 CRITICAL, 4 WARNING, exit 1 under --strict)
python3 skills/doc-pack-audit/scripts/audit_pack.py examples/sample-pack-ar \
  --pack-type tender --lang ar --out ./audit-out --strict

# Audit your own submission folder
python3 skills/doc-pack-audit/scripts/audit_pack.py ./my-tender-pack \
  --pack-type tender --out ./audit-out --strict

# Full deterministic validation (frontmatter, mirror hashes, sample-pack assertions, DOCX reader test)
python3 scripts/validate.py
```

Outputs: `audit-out/AUDIT-REPORT.md` (human report) + `audit-out/audit.json` (machine-readable facts & findings with `file @ location` evidence).

---

## 📂 Repository Structure

```
doc-pack-audit/
├── assets/banner.svg                    # Suite header graphic
├── requirements.txt                     # optional: PyMuPDF / pypdf for PDF text
├── skills/                              # Canonical depth-1 flat skills source
│   └── doc-pack-audit/                  # SKILL.md + scripts/audit_pack.py
│       ├── references/                  # fact-types.md · pack-checklists.md
│       ├── assets/report-template.md
│       └── agents/openai.yaml           # Codex sidecar
├── examples/
│   ├── sample-pack-ar/                  # Deliberately inconsistent AR tender pack
│   └── expected-findings.md             # Assertions enforced by validate.py
├── .opencode/ .claude/ .agents/ .dsh/   # SHA-256 synchronized multi-harness skill trees
├── scripts/
│   ├── sync-platforms.py                # Mirror canonical skill → 4 harness trees
│   └── validate.py                      # Frontmatter, hash parity & sample-pack CI suite
└── install.sh / install.py / install.ps1
```

---

## 🌍 Native Arabic & English

Fact labels cover both languages natively — `السجل التجاري` / `Commercial Registration`, `البطاقة الضريبية` / `Tax ID`, `إجمالي العرض` / `Total Amount` — including definite forms («العرض المالي»). Arabic-Indic digits (`٠-٩`) are normalized before matching, Arabic company/person names are compared after `ة/ه`, `ى/ي`, `أإآ/ا` folding, and the report renders in Arabic or English (`--lang auto|ar|en`, auto-detected from pack content).

## 🙏 Acknowledgments

Built on the portable [Agent Skills](https://agentskills.io) specification (canonical `skills/` tree + synchronized harness mirrors), in the same format as [`abduallahJamal/book-studio-skills`](https://github.com/abduallahJamal/book-studio-skills).

## 📄 License

Released under the [MIT License](LICENSE).
