# Resume Automation

## One-run workflow

1. Paste the company name and full job description into
   `positions\job_description.md`.
2. In Copilot Chat, run `/tailor-resume`.
3. Copilot reads the master resume and LaTeX template, creates a truthful,
   ATS-focused copy, and saves it in `resume\final_resume\` with the company,
   role, and creation date/time in the filename.

The source resume and template are never overwritten. Copilot uses the
Overleaf project for formatting/compilation only on a separate project copy;
the original project remains unchanged.

## Inputs and output

- Master resume: `resume\source_resume\Vpooja_vadaman_Resume.docx`
- LaTeX source/template: `resume\template\main.tex`
- Job description input: `positions\job_description.md`
- Generated resumes: `resume\final_resume\`

Editing the Markdown file alone does not start Copilot. Run `/tailor-resume`
after updating it.