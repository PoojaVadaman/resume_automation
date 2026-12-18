# Resume tailoring instructions

When asked to tailor a resume, read
`resume\source_resume\Vpooja_vadaman_Resume.docx`, the supplied LaTeX template
in `resume\template\main.tex`, and `positions\job_description.md`. The master
resume is the sole source of factual claims. The job brief is the source for
role requirements, location, and salary. If the job description is incomplete
or a required input is missing, do not fabricate it; explain the blocker and
ask for the missing material.

## Factual accuracy

- Preserve employer names, official titles, dates, locations, and education
  details exactly as written in the master resume.
- Do not invent employers, projects, technologies, responsibilities, metrics,
  achievements, seniority, eligibility, or domain experience.
- Use job-description terminology only when the master resume supports it.
- Distinguish developing, integrating, validating, debugging, and supporting.
  Do not overstate ownership or turn transferable experience into direct
  domain experience.
- Do not infer metrics. Keep every claim defensible in a technical interview.

## Tailoring and experience

- Identify the primary career path, target domain, seniority, key requirements,
  mandatory qualifications, and strongest direct and transferable evidence.
  Use this analysis to tailor the resume, but do not output it.
- Prioritize mandatory requirements, core responsibilities, and required
  technologies, while retaining distinct and significant engineering work.
- Do not remove important documented contributions just because the job
  description does not mention them. In particular, preserve relevant
  documentation, data governance, SQL, Power BI, Tableau, ETL, Azure,
  SQL-based analytics, T-SQL objects, UAT, SIT, QA, and Agile/Scrum experience
  where the master resume documents them.
- Keep Northern Trust, Cisco, and AIG's distinct technical identities intact.
  Do not reduce Northern Trust's Power BI/Tableau dashboard work or Cisco's
  real-time data analysis/Tableau work merely to emphasize AIG.
- For Northern Trust, Cisco, and AIG, use approximately 6-8, 5-7, and 4-7
  bullets respectively when supported. These are guidelines, not hard limits.
- Put the most relevant supported work first under each employer. Prefer
  concrete bullets that explain the action, technical contribution, purpose,
  and supported result. Remove repetition before removing distinct work.

## Resume content and LaTeX

- Write exactly four natural, professional sentences in the professional
  summary: identity/experience/domains; strongest matching technologies; a
  significant documented contribution or real metric; and practical value for
  the role. Do not invent a metric or mention the target company.
- Reorder supported technical skills to reflect the job priorities. Preserve
  relevant complementary skills from the master resume without keyword
  stuffing or implying unsupported depth.
- Use exact job terminology where truthful, but do not copy complete job
  description sentences. Avoid em dashes.
- Aim for approximately two pages when feasible without deleting significant,
  nonredundant engineering experience.
- Preserve the supplied template's document class, packages, font, margins,
  section formatting, custom commands, bullet environments, spacing, and
  ATS-readable text. Make only minimal changes needed for valid LaTeX.
- Preserve the Education section. Do not add unsupported academic projects.
- Before finalizing, check factual support, employer details, technical
  identities, required skills, distinct bullets, and LaTeX structure.

## Files and response

- Leave the master resume, template, and job brief unchanged.
- Save the complete tailored resume as a new `.tex` file in
  `resume\final_resume\`, using a sanitized company-and-role filename and a
  `YYYYMMDD-HHMMSS` local date-time suffix. Do not overwrite existing output.
- If the shared Overleaf project is available, make a separate project copy
  before using it to edit or compile. Never change the original project. If
  Overleaf is unavailable, create the local `.tex` output and do not claim it
  was compiled.
- Return exactly two deliverables: (1) the complete ready-to-compile LaTeX
  resume in one fenced code block, with no analysis or comments inside it; and
  (2) `Verdict: Pass` or `Verdict: Fail`, followed by exactly one explanatory
  sentence.
- A Pass means the supported qualifications appear sufficient for likely
  initial recruiter consideration. A Fail means material gaps in mandatory
  qualifications, technical evidence, domain alignment, seniority, or verified
  eligibility would likely prevent initial selection. Do not fail solely for
  missing preferred skills or a different prior-employer industry. Mark
  unverifiable eligibility as unverified, not as ineligible.
- Include the role's location and offered salary in the one-sentence verdict
  explanation when the job brief provides them. If either is absent, say it is
  not stated. Do not infer either value.
