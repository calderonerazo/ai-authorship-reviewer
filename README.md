# AI Authorship Reviewer

**A single-file web tool to review students' legal assignments for undisclosed AI use: criteria generated from the assignment itself, Claude-assisted analysis of photos or documents, verified citations, a suggested grade, and reports in DOCX, PDF and PPTX.**

It is the software side of my [AI-use audit method](https://github.com/calderonerazoroberto-stack/ai-use-audit-legal-coursework): the same evidence ranking, the same disclosure-versus-evidence logic and the same Wilson intervals, built into a tool after auditing a real class.

*Revisor de autoría con IA para trabajos de Derecho. Resumen en español al final.*

![Results](captura-resultados.png)

Open [`index.html`](index.html) in a browser. Outside claude.ai it runs in **demo mode**: one fictitious assignment and five fictitious reviews, stored only in your browser. Claude-assisted analysis works when the tool runs as a Claude artifact; in demo mode you can create and edit reviews by hand.

## Workflow

| Step | What happens |
| --- | --- |
| 1. Criteria | Upload the assignment instructions (PDF, Word, text or photos). Claude proposes key questions with their correct answer and governing rule, verified norms, and typical AI errors; the instructor reviews and saves them. |
| 2. Review | Upload each paper (photos, scanned PDF, Word). Claude extracts the text, checks every citation against the verified norms, looks for objective tool residue, compares with papers already reviewed, and proposes an evidence level and a grade from 1 to 10. |
| 3. Instructor decides | Every field is editable. Nothing is a sanction: the evidence level is a lead for an oral defense, with suggested questions per paper. |
| 4. Results | Evidence distribution with 95 % Wilson intervals, objective residue by type, common-source groups, key questions most often missed, disclosure versus evidence. |
| 5. Reports | Instructor report (DOCX and PDF) and an anonymous class summary (PPTX), generated in the browser. |

## Design choices

- **Objective evidence first.** Six residue types (assistant notes, unfilled templates, chat formatting, generated images, foreign or nonexistent law, file metadata) carry more weight than style.
- **Citations have states**: correct, repealed, nonexistent, unrelated, not verifiable. Only the first is safe.
- **Similarity across papers** finds common-source groups; a shared legal error is the strongest proof.
- **Grade and AI evidence are separate.** The evidence level never lowers the grade by itself; the rubric does.
- **Runs in the browser.** Files are parsed locally (pdf.js, mammoth, JSZip); reports are built locally (docx, jsPDF, PptxGenJS). In production, reviews live in the artifact's database.

## Demo data

The demo assignment asks three questions on distinctive signs under El Salvador's 2024 Intellectual Property Law (Legislative Decree 66/2024). The five students are invented, and so are their answers and errors.

## Privacy

The real reviews, with student names and IDs, live in the artifact's database and are not part of this file or this repository.

## Resumen en español

Herramienta de un solo archivo para revisar trabajos de Derecho por uso no declarado de IA: criterios generados desde el enunciado, análisis con Claude de fotos o documentos, verificación de citas, nota sugerida e informes en DOCX, PDF y PPTX. Fuera de claude.ai abre en modo demostración con una tarea y cinco revisiones ficticias.

---
Roberto Calderón · Abogado de la República de El Salvador
