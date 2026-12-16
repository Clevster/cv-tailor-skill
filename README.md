# CV Tailor

A skill for Codex that tailors your CV to a specific job, using only your real experience. It won't invent jobs, dates, numbers or skills.

## Install

Paste this into Codex:

```
$skill-installer install https://github.com/Clevster/cv-tailor-skill/tree/main/skills/cv-tailor
```

Then start a new chat. If it doesn't show up, restart Codex.

## Use

Give Codex your CV (a Word `.docx` works best) and the job advert, as a link or pasted text, then say:

```
Use $cv-tailor to tailor my CV to this job
```

You get back:

1. A tailored CV in the same format as your original
2. A short summary of what changed and why
3. A list of gaps: things the job asks for that your CV doesn't show yet

If you have more than one version of your CV, give it all of them and it will start from the closest match.

Read the result before you send it anywhere.
