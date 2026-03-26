# Thesis Template

An Overleaf-ready LaTeX template for writing a Bachelor, Master, or PhD thesis at the Faculty of Computer Science, under the supervision of **Prof. Dr. Ignacio Alvarez**.

The template produces a structured, professionally formatted PDF that covers all standard thesis sections: introduction, related work, objectives, methodology, implementation, results, discussion, conclusion, and all required front/back matter (abstracts, affidavit, glossary, appendices).

---

## Repository Structure

```
Thesis_Template_THI/
├── thesis.tex              # Main LaTeX source — compile this file
├── titlepage.tex           # Title page layout
├── affidavit.tex           # Declaration of academic integrity
├── acknowledgments.tex     # Acknowledgments (optional)
├── abstractEN.tex          # English abstract
├── abstractDE.tex          # German abstract (optional)
├── confidentialityClause.tex # Confidentiality clause (if required by company)
├── mainpart.tex            # Orchestrates chapter includes
├── Chapter1/chap1.tex      # Introduction
├── Chapter2/chap2.tex      # Related Work
├── Chapter3/chap3.tex      # Objectives and Research Questions
├── Chapter4/chap4.tex      # Methodology
├── Chapter5/chap5.tex      # Implementation
├── Chapter6/chap6.tex      # Results
├── Chapter7/chap7.tex      # Discussion
├── Chapter8/chap8.tex      # Conclusion and Future Work
├── Chapter9/chap9.tex      # Optional Additional Chapter
├── appendices.tex          # Appendices (questionnaires, raw data, etc.)
├── glossary.tex            # Abbreviations and glossary entries
├── literature.bib          # Bibliography database — add your references here
├── images/
│   └── thiRGB.jpg          # University logo (title page)
└── README.md
```

---

## How to Use the Template

### 1. Fill in the Placeholders

Open the `.tex` files and replace every item written in `[SQUARE BRACKETS]` with your own information. Key fields to update:

| Placeholder | Where | What to write |
|---|---|---|
| `[Bachelor Thesis / Master Thesis / Doctoral Dissertation]` | Title page | Choose one and delete the others |
| `[YOUR THESIS TITLE HERE]` | Title page | Your working thesis title |
| `[Your Full Name]` | Title page & affidavit | Your first and last name |
| `[Your Name]` | Header/footer in `thesis.tex` | Your name (appears in every page footer) |
| `[FULL DEGREE PROGRAMME NAME]` | Title page | e.g., *Master of Science in Computer Science* |
| `[FACULTY NAME]` | Title page | e.g., *Computer Science* |
| `[First Supervisor Name]` | Title page | e.g., *Ignacio Alvarez* |
| `[DD.MM.YYYY]` | Title page | Issue and submission dates |
| `[Bachelor/Master/PhD] thesis` | Footer in `thesis.tex` | Match your thesis level |

### 2. Follow the Guidance Notes

Throughout every `.tex` file, teal-coloured `\guidance{...}` blocks appear in the compiled PDF. They explain what to write in each section and offer tips on length, structure, and common pitfalls. Once you have written your content, **delete** the corresponding `\guidance{...}` command — it is only scaffolding.

### 3. Adjust the Structure to Your Level

The template includes nine chapter slots. Not all are required at every level:

| Level | Typical chapters | Notes |
|---|---|---|
| **Bachelor** | 5–6 chapters | Chapter 9 can usually be removed |
| **Master** | 6–8 chapters | All chapters typically used |
| **PhD** | 7–9 chapters | May need Chapter 9 or additional chapters |

Comment out or remove unused chapters in `mainpart.tex`. Similarly, uncomment optional front-matter sections in `thesis.tex` (e.g., German abstract, acknowledgments, confidentiality clause) as needed.

### 4. Add Your References

Edit `literature.bib` and add BibTeX entries for every source you cite. You can export entries directly from Google Scholar, Zotero, or Mendeley. The template uses the `abbrvdin` (DIN standard) bibliography style.

### 5. Add Your Own Glossary Terms

Open `glossary.tex` and add or remove `\newglossaryentry` definitions to match the abbreviations used in your thesis. Several common entries (HMI, HCI, API, UI, UX, ML, AI, IoT) are included as examples.

### 6. Compile the Document

The template requires a five-step compilation sequence:

```
pdflatex thesis.tex
bibtex thesis
makeglossaries thesis
pdflatex thesis.tex
pdflatex thesis.tex
```

Overleaf handles this automatically. If compiling locally, make sure you have a full TeX distribution (e.g., TeX Live or MiKTeX) installed.

---

## Importing into Overleaf

### Option A — Upload as a ZIP file (from your computer)

1. Download or clone this repository to your computer.
2. Select all files (`thesis.tex`, `literature.bib`, `images/`, `Chapter*/`, etc.) and compress them into a single `.zip` archive. **Do not include the `.git/` folder.**
3. Go to [overleaf.com](https://www.overleaf.com) and log in.
4. On your dashboard, click **New Project → Upload Project**.
5. Drag and drop your `.zip` file (or click to browse to it).
6. Overleaf will extract and open the project automatically. Set the **Main document** to `thesis.tex` if prompted.

### Option B — Import directly from GitHub

1. Go to [overleaf.com](https://www.overleaf.com) and log in.
2. On your dashboard, click **New Project → Import from GitHub**.
3. If this is your first time, Overleaf will ask you to link your GitHub account — follow the on-screen instructions.
4. Search for or select the repository containing this template.
5. Click **Import to Overleaf**. The project will be created and opened immediately.
6. To pull future updates from GitHub into Overleaf, open the project and go to **Menu → GitHub → Pull changes from GitHub**.

> **Tip:** The GitHub import option keeps your Overleaf project connected to the repository, so you can push and pull changes between both platforms as you work.

---

## Template Sections at a Glance

| # | Section | Suggested Length |
|---|---|---|
| — | Abstract (English, and optionally German) | 150–300 words each |
| 1 | Introduction | 3–5 pages |
| 2 | Related Work | 10–40 pages (varies by level) |
| 3 | Objectives and Research Questions | 1–3 pages |
| 4 | Methodology | 5–10 pages |
| 5 | Implementation | 5–15 pages |
| 6 | Results | 5–15 pages |
| 7 | Discussion | 3–8 pages |
| 8 | Conclusion and Future Work | 2–4 pages |
| 9 | Optional Additional Chapter | As needed |
| — | Appendices | As needed |

---

## Example: Preparing for Your First Topic Discussion with Prof. Dr. Alvarez

Before meeting with Prof. Alvarez to discuss your thesis topic, it is recommended to invest time in preparing a Thesis Expose. Here is a separate detailed [Thesis Expose Template](https://github.com/ignacioalvmar/thesis_expose_template) 
Work based on this template and prepare a first meeting.

#### What to Expect in the Meeting

Prof. Alvarez will typically react to your idea by asking probing questions to test its feasibility and originality. This is normal and constructive, not a sign that the topic is bad. Common feedback themes include:

- The scope is too broad → narrow it to a specific system, dataset, or context.
- The research question is too descriptive → reframe it as an evaluative or comparative question.
- A very similar thesis was already written → discuss how to differentiate or build on it.
- The methodology is unclear → think more concretely about what data you will collect and how.

Treat the meeting as a collaborative brainstorming session, not a presentation to be judged. The goal is to leave with a clearer direction and concrete next steps, not a finished topic.

---

*Template maintained by Prof. Dr. Ignacio Alvarez · Faculty of Computer Science*
