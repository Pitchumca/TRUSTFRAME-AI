# TRUSTFRAME AI

**An intelligent trust and credibility engine for digital content.**

TrustFrame AI checks a piece of content *before* it is published. It detects factual claims, verifies them against evidence and the organisation's own reference documents, scores how ready the content is to publish, suggests evidence-based fixes that a person approves, and turns the reviewed text into ready-to-post formats.

> Built for the **"Content, Reimagined!"** hackathon · Focus area: **Trust**

---

## Table of contents

1. [The problem](#the-problem)
2. [The solution: five stages](#the-solution-five-stages)
3. [Features](#features)
4. [System architecture](#system-architecture)
5. [Data flow](#data-flow)
6. [Trust-readiness scoring](#trust-readiness-scoring)
7. [Tech stack](#tech-stack)
8. [Repository structure](#repository-structure)
9. [Running the prototype](#running-the-prototype)
10. [Demo walkthrough](#demo-walkthrough)
11. [How TrustFrame differs from existing tools](#how-trustframe-differs-from-existing-tools)
12. [Responsible AI principles](#responsible-ai-principles)
13. [Limitations](#limitations)
14. [Roadmap](#roadmap)
15. [Team](#team)

---

## The problem

Content creators, startups, businesses, educators and marketing teams increasingly use AI to write brochures, posts and articles. That content can contain:

- inaccurate facts and outdated figures
- unsupported or absolute claims ("100% placement guarantee", "zero errors")
- misleading statistics and vague attributions ("studies show…")
- statements that contradict the organisation's own official documents
- fabricated references

Manual fact-checking is slow, needs research skills and does not scale. Incorrect content then reaches customers, students and the public, damaging trust and brand reputation.

## The solution: five stages

```mermaid
flowchart LR
    A[1 · Detect<br/>find claims] --> B[2 · Verify<br/>evidence & sources]
    B --> C[3 · Assess<br/>status & trust score]
    C --> D[4 · Improve<br/>human-approved fixes]
    D --> E[5 · Transform<br/>publication formats]
```

| Stage | What happens |
|---|---|
| **1. Detect** | Identifies factual claims, numerical statements, misleading or absolute language, vague attributions and unsupported assertions. |
| **2. Verify** | Cross-checks each claim against evidence and against the organisation's **reference document** (policy, fact sheet, price list). |
| **3. Assess** | Labels every claim **Supported**, **Contradicted**, **Needs verification** or **Source conflict**, and computes a transparent trust-readiness score. |
| **4. Improve** | Suggests an accurate replacement for each weak claim. Nothing changes until a person ticks to approve it. |
| **5. Transform** | Converts the reviewed draft into LinkedIn, newsletter, X (Twitter) and blog-summary versions. |

**Key design rule:** when the content and the reference document disagree (for example, a brochure says "two-year warranty" but the official policy says "one year"), TrustFrame **does not choose silently**. It shows both passages, flags a *Source conflict* and waits for human review.

## Features

- **Multi-format upload:** brochure images (JPG, PNG, WebP), PDFs (typed and scanned), Word (.docx), text, Markdown and HTML; drag-and-drop supported
- **Brochure preview:** thumbnail of the uploaded image or the first pages of a PDF
- **OCR for images and scanned PDFs** using Claude's vision
- **Reference-document grounding:** upload your official fact sheet to catch contradictions
- **Claim-level highlighting:** colour-coded marks in the text linked to claim cards
- **Evidence and sources** for each claim
- **Before/after trust-readiness score** with a status breakdown
- **Human-in-the-loop fixes:** approve each correction individually
- **Change view:** removed text struck through, added text highlighted, or clean copy
- **Publication formats** with one-click copy
- **Three built-in sample brochures** (education, health product, rooftop solar) with planted errors for instant demos
- **Responsive design** with light and dark themes

## System architecture

```mermaid
flowchart TB
    subgraph Client["Browser (single-page app · HTML / CSS / JavaScript)"]
        UI["UI layer<br/>upload · document view · claim cards<br/>score · diff · format tabs"]
        ING["Ingestion module"]
        ENG["Trust engine<br/>(orchestrates the 5 stages)"]
        SCORE["Scoring module<br/>weighted trust-readiness"]
        IMP["Improve module<br/>applies approved fixes · diff"]
        DEMO[("Sample dataset<br/>3 brochures + 1 article<br/>pre-verified results")]
    end

    subgraph Parsers["Document parsers (loaded on demand)"]
        PDF["pdf.js 3.11.174<br/>PDF text + page rendering"]
        DOCX["mammoth.js 1.6.0<br/>Word (.docx) text"]
        HTML["DOMParser<br/>HTML / text"]
    end

    subgraph AI["Claude (via artifact runtime)"]
        OCR["Vision OCR<br/>images & scanned PDFs"]
        DET["Claim detection<br/>+ verification + fixes<br/>(structured JSON)"]
        TRF["Format generation<br/>LinkedIn · newsletter · X · blog"]
    end

    USER((User)) -->|paste / upload / pick sample| UI
    UI --> ING
    ING --> PDF & DOCX & HTML
    ING -->|image / scanned page| OCR
    PDF & DOCX & HTML & OCR -->|plain text| ENG
    ENG -->|sample text| DEMO
    ENG -->|own text + reference| DET
    DEMO & DET -->|claim list| SCORE
    SCORE --> UI
    UI -->|approved fixes| IMP
    IMP -->|reviewed draft| TRF
    TRF --> UI
```

### Components

| Component | Responsibility |
|---|---|
| **UI layer** | Upload area and preview, highlighted document, claim cards, score panel, change view, format tabs. |
| **Ingestion module** | Detects file type and routes it to the right parser; falls back to Claude vision when a PDF has no text layer. Caps input at 20,000 characters. |
| **Trust engine** | Runs the pipeline: uses the pre-verified sample dataset for built-in samples, or calls Claude for user content. |
| **Claude: claim detection** | One structured call returns, per claim: exact quote, type, status, evidence, source and suggested fix. The prompt forbids invented sources and requires "needs verification" when uncertain. |
| **Scoring module** | Computes the weighted trust-readiness score before and after review. |
| **Improve module** | Applies only the fixes the user approved; produces the change view and clean text. |
| **Claude: format generation** | Rewrites the reviewed draft into four formats without adding new facts. |
| **Sample dataset** | Three brochures and one article with reference sheets and pre-verified claims, so the demo works instantly and offline from AI. |

## Data flow

```mermaid
sequenceDiagram
    actor U as User
    participant P as Page (UI + engine)
    participant X as Parser (pdf.js / mammoth)
    participant C as Claude

    U->>P: Upload brochure (PDF / image / DOCX)
    P->>P: Show preview thumbnail
    alt PDF with text or DOCX
        P->>X: Extract text
        X-->>P: Plain text
    else Image or scanned PDF
        P->>C: Page images → transcribe text
        C-->>P: Plain text
    end
    U->>P: (Optional) upload reference fact sheet
    P->>C: Content + reference → detect, verify, suggest fixes
    C-->>P: claims[] as JSON
    P->>P: Highlight claims, compute trust score
    U->>P: Approve fixes one by one
    P->>P: Apply approved fixes, recompute score
    P->>C: Reviewed draft → publication formats
    C-->>P: LinkedIn / newsletter / X / blog
    U->>P: Copy and publish
```

### Claim record (JSON)

```json
{
  "quote": "100% placement guarantee for every student",
  "type": "Conflicts with reference",
  "status": "conflict",
  "evidence": "The fact sheet says placement assistance is offered and the 2025-26 placement rate was 78%.",
  "source": { "name": "Reference: EduSpark Fact Sheet 2026-27", "url": "" },
  "fix": "Placement assistance for every student, with 78% placed in 2025-26"
}
```

`status` is one of `supported`, `contradicted`, `needs`, `conflict`.

## Trust-readiness scoring

Each claim gets a weight; the score is the average × 100.

| Status | Weight | Meaning |
|---|---|---|
| Supported | 1.00 | Backed by evidence |
| Needs verification | 0.33 | Plausible but unproven, vague or absolute |
| Source conflict | 0.20 | Disagrees with the organisation's own reference |
| Contradicted | 0.00 | Evidence says it is wrong |
| Fix approved by a person | 1.00 | Treated as resolved |

**Verdict:** 85+ with no open claims → *Ready to publish after a final read* · 70–84 → *Nearly ready* · below 70 → *Not ready*.

Example: the EduSpark sample scores **35 before review** and rises as fixes are approved.

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | HTML5, CSS3 (custom properties, `light-dark()`, responsive grid), vanilla JavaScript (ES2020) |
| Typography | Space Grotesk, Inter (Google Fonts) |
| PDF parsing and preview | pdf.js 3.11.174 (cdnjs) |
| Word parsing | mammoth.js 1.6.0 (cdnjs) |
| AI: OCR, claim detection, verification, rewriting, formats | Claude, through the Claude artifact runtime (`claude.use("sample")`) |
| Hosting | Claude artifact (prototype); any static host for demo mode |
| Version control | GitHub |

The prototype is a **single self-contained `index.html`** with no build step.

## Repository structure

```
trustframe-ai/
├── index.html                  # The complete prototype (UI, engine, sample data)
├── README.md
├── LICENSE                     # MIT (add when creating the repo)
└── samples/
    ├── brochures-pdf/          # Brochures + reference fact sheets as PDFs
    └── brochures-image/        # Same brochures as PNG images
```

## Running the prototype

**Full version (recommended for the demo):** open the published artifact link in Claude. All features work there, including live analysis of your own files and image OCR.

**Local or GitHub Pages (demo mode):**

```bash
git clone https://github.com/<your-username>/trustframe-ai.git
cd trustframe-ai
python3 -m http.server 8000
# open http://localhost:8000
```

To publish on GitHub Pages: *Settings → Pages → Deploy from branch → `main` / root*.

Outside Claude, the page runs in **demo mode**: the built-in sample article and brochures, text extraction from typed PDFs and Word files, highlighting, scoring, approving fixes and formats all work. Live analysis of new text and image OCR need the Claude runtime (see [Roadmap](#roadmap) for the standalone backend).

## Demo walkthrough

1. Open the page and pick **EduSpark Academy** under *Sample brochures*, then click **Check this brochure**.
2. **Detect:** seven claims are highlighted in the text.
3. **Verify:** each card explains the evidence; four claims conflict with the official fact sheet (placement rate, salary, AICTE approval, GST).
4. **Assess:** trust readiness shows **35** before review.
5. **Improve:** tick the suggested fixes; the score rises and the change view shows exactly what changed.
6. **Transform:** open the LinkedIn and X tabs and copy the reviewed post.
7. **Live upload:** click **Brochure PDF** or **Brochure image**, upload a file from `samples/`, and add its fact sheet as the reference.

## How TrustFrame differs from existing tools

| Tool category | Examples | What it does | Gap TrustFrame fills |
|---|---|---|---|
| AI writing | Grammarly, ChatGPT, Jasper | Generate and polish text | No claim-level verification |
| Research | Perplexity | Source-linked answers | Doesn't review *your* draft |
| Document Q&A | NotebookLM, ChatPDF | Answers from uploaded files | No pre-publication workflow |
| Fact-checking | Full Fact AI, ClaimBuster | Detect claims | No fixes or formats |
| Fact-check databases | Google Fact Check Explorer | Look up past checks | Not for new content |
| Provenance | Adobe Content Credentials | Origin and edit history | Doesn't judge accuracy |
| Repurposing | Canva, AI marketing tools | Multi-channel formats | No trust check first |

**TrustFrame's differentiation:** one integrated pre-publication workflow covering detection, claim-level verification, reference-document conflict checks, transparent scoring, human-approved improvement and multi-format output.

## Responsible AI principles

- **Human in the loop:** no correction is applied without explicit approval; source conflicts always need a person.
- **No silent decisions:** contradictions between content and reference are shown side by side.
- **No fabricated sources:** the model is instructed to leave a source blank rather than invent one, and to say "needs verification" when unsure.
- **Transparent scoring:** weights are published on the page and in this README.
- **Meaning preserved:** fixes keep the original intent and grammar.
- **Privacy:** uploaded files are processed in the browser session; nothing is stored by the prototype.

## Limitations

- In the prototype, verification uses Claude's own knowledge, **not a live web search**. Sources are leads to confirm before publishing.
- Live analysis and image OCR need the Claude runtime; elsewhere the page runs in demo mode.
- Inputs are capped at 20,000 characters (up to 30 PDF pages; 5 pages for scanned PDFs).
- `.doc`, `.ppt` and `.xlsx` are not supported; convert them to PDF or `.docx`.
- The sample brochures are fictional and contain deliberate errors.

## Roadmap

- [ ] **Live web verification:** Python (FastAPI) backend with a search API and trusted-source allow-lists (government, WHO, regulators, peer-reviewed journals)
- [ ] Integration with Google Fact Check Tools API for previously checked claims
- [ ] Standalone deployment with server-side LLM calls, so all features work on any host
- [ ] Organisation knowledge base: store multiple reference documents per brand
- [ ] Indian-language support (Tamil, Hindi) for regional brochures
- [ ] Domain rule packs: education (AICTE/UGC/NAAC claims), health (FSSAI advertising rules), finance
- [ ] Exportable trust report (PDF) and audit trail of approved changes
- [ ] Browser extension and CMS plug-ins (WordPress, LinkedIn)

## Team

| Role | Name | Designation |
|---|---|---|
| Team Lead | **Dr. S. Pitchumani Angayarkanni** | Professor, Department of CSE |
| Teammate | **Dr. S. Balakrishnan** | Professor & Head, Department of CSE |
| Teammate | **Dr. France** | Assistant Professor, Department of CSE |
| Teammate | **Mr. Sairam R** | Department of CSE |

Department of Computer Science and Engineering
Aarupadai Veedu Institute of Technology (AVIT), Vinayaka Mission's Research Foundation (Deemed University), Chennai, Tamil Nadu, India

---

*TrustFrame AI aims not to generate more content, but to help people publish content that is more credible, responsible and trustworthy.*

---

*TrustFrame AI aims not to generate more content, but to help people publish content that is more credible, responsible and trustworthy.*
