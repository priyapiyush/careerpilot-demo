# CareerPilot

A personal job search and application review tool. Search India, the USA, Canada and the UAE for teaching, academic research and industry jobs. Review source links, change the wording of a draft and explicitly approve each version.

## Start locally

Use Node.js 22 or newer. No npm packages or build step are required. Extract the entire ZIP first. On Windows, double-click **Start.cmd**. On other platforms or from a terminal in the extracted folder:

```sh
node test.mjs
node server.mjs
```

Open http://127.0.0.1:3894 and leave the process running. This local web application needs a Node server. GitHub Pages can serve the separate demo, but cannot run this server. No setup file creates an account, purchases credits or sends applications.

## Case study — From a job listing to a reviewed application

*Alex Morgan and Cedarline Analytics are fictional. You can reproduce this example locally without an API key, an email account or a real vacancy.*

Alex teaches statistics and builds software for crop researchers. A new role involves building reports for crop research teams. Alex wants to show relevant experience while keeping an unverified cloud requirement out of the application.

### 1. Set up the candidate and job

Use a fresh test profile so you keep any existing personal profile intact. In **Profile & agents**, add Alex Morgan, select **Industry** and **India**, and enter Python, genomics, SQL and research software as skills. Leave the daily schedule off. Use this sample résumé text.

> Alex Morgan, computational biologist. Taught statistics and developed research software to help colleagues interpret crop data. Skills include Python, genomics and SQL.

Save settings. Choose **Add job** and enter the following details.

| Field | Example value |
| --- | --- |
| Track and country | Industry · India |
| Position | Bioinformatics Scientist |
| Employer and city | Cedarline Analytics · Bengaluru |
| Requisition ID | CASE-101 |
| Official HTTPS URL | `https://example.org/jobs/case-101` (placeholder only) |
| Job description | Build crop research reports using Python, SQL and genomics data. Maintain research software. Cloud computing experience requested. |

### 2. Review the evidence

Alex can support four skills with the résumé. Cloud experience is unconfirmed. In a live search, Alex would check whether that requirement is mandatory before proceeding. The public demo illustrates this as 4/5, or 80%. The full agent reports evidence and gaps in words.

Paste the following into **Cover letter** and the sample résumé into **Tailored résumé** for a free test.

> Dear Cedarline Analytics hiring team,
>
> I’m applying for the Bioinformatics Scientist role in Bengaluru. I’ve built software to help colleagues interpret crop data and taught statistics. I’d bring those experiences together at Cedarline by designing Python and SQL reports that make it easy for researchers to compare results and understand their limits.
>
> Thank you for considering my application.
>
> Alex Morgan

### 3. Test the approval safeguard

| Action | Expected result |
| --- | --- |
| Save the job | It appears as **New**. |
| Enter both documents and select **Save for review** | The status becomes **Review**. |
| Select **Approve this version** and confirm | The status becomes **Approved**. The app sends nothing. |
| Change a sentence and select **Save for review** again | The status returns to **Review**. The new version needs fresh approval. |

Stop here for the fictional case. Leave the test entry in **Review** or select **Skip**. No employer contact or application submission is part of this test.

### Using the same process with live AI

With your own profile and API key, choose a track and country and select **Run search**. Verify the official listing and its deadline. **Prepare with AI** drafts the letter and résumé using your saved evidence. Read the checks, correct unsupported claims and review both documents before approval. Paid API usage applies to live searches and AI drafting.

## Configure the nine tasks

1. **Edit the profile and skills.** Open Profile & agents. Enter your name, search background and skills. Optional profile JSON imports are local. Save settings after changes.
2. **Maintain jobs.** Add an official HTTPS listing and paste its requirements, or use live search. Edit job to correct a listing. Editing a listing clears its draft and approval. Skip and restore jobs without removing the record.
3. **Customise letters.** Keep {{body}} in your template. {{role}}, {{name}} and {{employer}} are optional. Edit the letter and tailored résumé in the review workspace.
4. **Upload a résumé.** Import TXT or DOCX up to 5 MB or paste text. Check any lost layout, columns and special characters before saving. DOCX import reads the main document text only. For scanned or PDF résumés, paste reviewed text.
5. **Choose locations.** Select countries and optionally enter preferred cities. All four countries are enabled by default. The University of Calgary is one entry among Canadian universities, with no extra priority.
6. **Personalise agents.** Edit teaching, research and industry keywords independently. Research labels staff and postdoctoral posts separately. Add preferences or constraints. Record held URLs or IDs, one per line. IDs can collide across employers, so prefer URLs.
7. **Connect OpenAI and search live.** Use Set key with your own API key or set OPENAI_API_KEY in the server environment. The UI key lasts until shutdown. Set key alone does not validate billing or access. Start with one track and country. The app uses the OpenAI Responses API with gpt-5.4-mini and web search. A full search makes up to twelve paid requests plus web search calls. Only source-linked results are kept. Inspect Activity for incomplete searches. Results may be missing, out of date or inaccurate. Recheck each official advertisement.
8. **Schedule daily searches.** Enable the local schedule and choose a time in the computer’s local timezone. A missed run can start when the server is next running that day and has a key. Runs do not draft, approve or send. For unattended searches when the PC is off, use the optional private GitHub workflow below. Enable just one scheduler.
9. **Review and apply.** Select a job and Prepare with AI, or type both documents manually. Check facts, eligibility and required attachments. Save for review, then approve the displayed version. Editing requires another approval. Print / PDF exports the two documents with a page break. Open application goes to the employer portal. Finish logins, required declarations and submission yourself. Use Mark submitted after confirmation. The tracker is based on your confirmation, not employer status.

## Optional email delivery

For postings explicitly accepting a plain text résumé by email, set RESEND_API_KEY and CAREERPILOT_FROM (a sender verified with Resend) in the server environment before starting. Only after approval, enter the official recipient yourself. Check the address, subject, letter and CV, then retype the address in the final confirmation. This sends a real message through Resend with the approved letter as body and approved CV as Resume.txt. No PDF, academic dossier or extra attachments are sent. Leave delivery disabled for any other use.

Email accepted means the provider accepted the request. It is not proof of delivery or employer receipt. If a record shows Sending or Check delivery, inspect the provider log before considering any retry. Never use a test job to send to a real employer.

## Deploy a private GitHub repository

The included publisher targets **priyapiyush/careerpilot**. For another account, change the repo constant in publish.mjs and the matching account check before running it. Install Git, GitHub CLI and Node.js 22+. Authenticate to the intended GitHub account. Run **Publish.cmd** on Windows or `node publish.mjs` in a freshly extracted folder. Inspect the file list and type PUBLISH only to create that new private repository. The publisher refuses an existing Git checkout and does not overwrite an existing GitHub repository. After a successful push it verifies the remote commit. The public demo is left untouched.

If GitHub refuses workflow permissions, use `gh auth refresh -h github.com -s workflow` for your GitHub CLI account. If the private repository has already been created and the initial push failed, verify the destination and private visibility, then use `gh auth setup-git` and `git push -u origin main` from the same directory. Do not force-push.

## Hosted daily search (optional)

1. From Profile & agents choose Export search settings for GitHub. Inspect search-settings.json. It omits name, résumé, held jobs and credentials. Skills, cities, summary, criteria and search keywords go to the search provider. Remove any identifying text.
2. In the **private** repository open Settings → Secrets and variables → Actions. Create repository secrets OPENAI_API_KEY and CP_SEARCH_SETTINGS. Paste the exported JSON contents into the second secret. Never commit these values. Use only a trusted default branch and trusted collaborators.
3. Use Actions → CareerPilot private search → Run workflow on main to test one paid search run. To schedule daily searches, add an Actions **variable** CP_DAILY set to true. The cron target is 02:30 UTC (08:00 India time). GitHub can delay scheduled runs. Delete the variable to stop future daily runs.
4. Download the careerpilot-results artifact from a run within three days. Unzip it, then import results.json in Activity. Held listings and duplicates are filtered locally. GitHub does not receive your private review history. Partial results may be available even if one search failed.

## Privacy and limits

The dashboard listens only on IPv4 localhost. Do not expose it on a shared network. Private data is stored as plain text in the current user's .careerpilot/state.json under their home directory. Protect the user account and backups. Stop the server before backing up or removing that file. Never commit it. Searches send the search profile to OpenAI. Each AI drafting request sends the name, full résumé and selected job details to OpenAI. Review and redact third-party details first. Only explicitly confirmed email submissions go to Resend.

This application does not bypass employer controls, apply autonomously, or handle arbitrary portal forms. It prepares a résumé and cover letter. Research proposals and additional statements must be reviewed and supplied separately. Data does not sync automatically with ChatGPT, the sample website or other computers.

## Checks

`node test.mjs` runs deterministic tests with mocked responses and no paid calls. Test the UI with a fictional manual job, type sample text for both documents, approve, edit, save and check that approval is cleared. No credentials are needed for that path.
