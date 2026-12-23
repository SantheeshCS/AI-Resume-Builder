# AI Resume Builder

A Django application for writing and managing resumes. Users can save multiple drafts, switch between Modern, Classic and Creative templates, and request writing suggestions from Groq.

## Try the editor

1. Register a local account and create a resume from the dashboard.
2. Enter a job title, skills, experience, projects and certifications.
3. Generate a summary, refine an experience entry or request keywords. Review the suggestions for accuracy before using them.
4. Reopen the saved draft and check the preview. PDF rendering requires a working WeasyPrint installation.

## Local setup

Install Python and MySQL. Create an empty local MySQL database and a dedicated database user.

```sh
git clone https://github.com/SantheeshCS/AI-Resume-Builder.git
cd AI-Resume-Builder
python -m venv .venv
```

Activate the environment with `.venv\Scripts\Activate.ps1` in PowerShell or `source .venv/bin/activate` on macOS or Linux. Install the packages used by the Django project.

```sh
python -m pip install Django PyMySQL python-dotenv requests
```

- Configure the MySQL connection in [resumeAI/settings.py](resumeAI/settings.py) for your local database. Keep credentials out of version control. The current Django configuration uses MySQL even though the repository includes a SQLite file.
- For AI suggestions, set `GROQ_API_KEY` in your local environment. Use fictional resume details when testing because the AI features send prompts to Groq.
- For PDF previews, install WeasyPrint and its native dependencies. See [the PDF helper](resumes/pdf_utils.py) for the fallback when the renderer is unavailable.

```sh
python manage.py migrate
python manage.py runserver
```

Open [the local dashboard](http://127.0.0.1:8000/).

## Code guide

| File | Responsibility |
| --- | --- |
| [models.py](resumes/models.py) | Resume fields, user ownership and template choices |
| [urls.py](resumes/urls.py) | Account, editor, autosave and PDF routes |
| [ai.py](resumes/ai.py) | Summary, experience and keyword prompts |
| [views.py](resumes/views.py) | Dashboard and editing workflows |

Built by [Santheesh P M](https://github.com/SantheeshCS).
