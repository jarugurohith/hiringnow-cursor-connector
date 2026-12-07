<p align="center">
  <img src="assets/logo.png" alt="HiringNow" width="96" height="96">
</p>

# HiringNow for Cursor

HiringNow is your personal AI job search agent. This plugin connects Cursor to your HiringNow account, so you can find
jobs on company career pages, tailor your resume to each role, and apply with your approval, all from chat.

It connects to HiringNow's hosted MCP server at `https://api.hiringnow.ai/mcp`. There is nothing to install or run on
your machine, and no API key to copy.

## What you can do

**Search jobs.** Search the HiringNow job board. With no filters it uses the roles, locations and work style saved in
your profile, so you can simply ask what is out there for you. Filter by job title, keywords, location, work style,
seniority, employment type and how recently a job was posted. Open any listing in full: the description, requirements,
pay and location, and whether it fits the preferences you saved.

**Apply, with your approval.** Ask Cursor to apply to a job you found. It checks with you first, because every
application is real and goes out under your name. HiringNow then tailors a resume for that posting, fills in the
employer's application form and submits it. This runs in the background and takes a few minutes.

- If the form asks something only you can answer, the assistant asks you and passes on exactly what you said. It never
  makes up an answer.
- If a job site emails you a verification code, give it to the assistant and the application carries on.
- Cancel an application before it is submitted, or retry one that failed before anything reached the employer.
- Applications count toward your HiringNow plan, and HiringNow never applies to the same job twice.

**Track your applications.** See every application by status: submitted, in progress, waiting on you, failed or
skipped. Open any one to see the step it is on and what it needs from you.

**Work on your resumes.** Open any resume in your account, start a new one, tailor one to a job description, rewrite a
section with AI, rearrange sections or entries, switch templates, or export a PDF. Tailoring always creates a new draft
and never changes the resume you started from.

## Install

**From the Cursor Marketplace:** open HiringNow in the marketplace and add it to Cursor.

**By hand:** add this to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):

```json
{
  "mcpServers": {
    "hiringnow": {
      "url": "https://api.hiringnow.ai/mcp"
    }
  }
}
```

## Sign in

You need a HiringNow account. Create one at [hiringnow.ai](https://hiringnow.ai) if you don't have one.

The first time you connect, Cursor opens your browser so you can sign in to HiringNow and approve access. That is the
only setup. Cursor keeps the sign-in and renews it. You can remove HiringNow from Cursor at any time.

Your resumes and applications are only ever visible to you. The plugin can only reach the account you signed in with.

## Tools

### Job search

| Tool | What it does |
| --- | --- |
| `search_jobs` | Search the job board for jobs that fit you, best matches first |
| `list_job_filters` | The filter values `search_jobs` accepts, and a lookup of places the board has jobs in |
| `get_job` | One job in full: description, requirements, pay, location, and whether it fits your preferences |

### Auto-apply

| Tool | What it does |
| --- | --- |
| `apply_to_job` | Apply to a job for you, after you confirm that specific job |
| `list_applications` | Your applications, newest first |
| `get_application` | Where one application stands, and the questions it is waiting on you to answer |
| `answer_application_questions` | Pass on your answers to an application's questions, so it can carry on and submit |
| `send_verification_code` | Pass on a code a job site emailed you, so the application can continue |
| `retry_application` | Run a failed application again, only when nothing reached the employer the first time |
| `cancel_application` | Cancel an application that hasn't been submitted yet |

### Resumes

| Tool | What it does |
| --- | --- |
| `list_resumes` | List your resumes, most recently updated first |
| `get_resume` | Read a full resume: its sections, entries and styling |
| `get_section` | Read one section of a resume |
| `list_templates` | List the resume templates available to you |
| `create_resume` | Create a new resume, ready to build on |
| `update_section` | Create or update one entry in a resume section |
| `delete_entry` | Delete one entry from a resume section |
| `reorder_sections` | Set the order sections appear in |
| `reorder_entries` | Rearrange the entries within one section |
| `set_template` | Switch a resume to a different template |
| `rewrite_section` | Rewrite one entry's description with AI, and save it |
| `tailor_to_job` | Tailor a resume to a job description, as a new draft |
| `export_resume_pdf` | Export a resume as a PDF and get a download link |

## Example prompts

- "Find jobs that match my profile"
- "Show me the details of the second one and tell me if it fits my preferences"
- "Apply to that job for me"
- "Which of my applications need my input?"
- "Tailor my resume to this job description: ..."

## Privacy, terms and support

- Privacy policy: <https://hiringnow.ai/legal/privacy>
- Terms of service: <https://hiringnow.ai/legal/terms>
- Support: <https://hiringnow.ai/contact> or [help@hiringnow.ai](mailto:help@hiringnow.ai)

## License

[MIT](LICENSE)
