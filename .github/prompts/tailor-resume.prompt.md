---
name: tailor-resume
description: Tailor the resume from the job description and save a timestamped LaTeX copy
argument-hint: Run after filling in positions\job_description.md
agent: agent
---

Follow `.github/copilot-instructions.md`.

Read `positions\job_description.md`. If it does not contain a company name and
complete job description, stop and ask for the missing information.

Use `resume\source_resume\Vpooja_vadaman_Resume.docx` as the sole factual
source and `resume\template\main.tex` for the supplied LaTeX structure and
formatting. Do not edit either input. Create a new tailored `.tex` file under
`resume\final_resume\` named with the company, role, and local
`YYYYMMDD-HHMMSS` timestamp. Keep the saved output and the response's resume
content consistent.

Use the shared project at
`https://www.overleaf.com/project/6b2596e675e6ed117c9a9ca9` to compile only a
separate project copy. Never modify the original Overleaf project. If the
shared page is unavailable, save the local `.tex` file and state that
compilation was not verified.

Return only the complete LaTeX resume in one fenced code block, followed by
`Verdict: Pass` or `Verdict: Fail` and exactly one explanatory sentence that
also includes the posted location and salary, or says either is not stated.
