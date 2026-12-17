# CareerPilot

CareerPilot is an interactive job application demo for computational biologists. Explore 12 fictional openings, see which skills match a sample candidate, and edit a cover letter before simulating approval.

**Nothing is submitted.** The demo runs in your browser using fictional data and letter templates. It never contacts employers, searches live job boards, or calls an AI service.

## Try it in a minute

1. Open **Sample profile** to see Alex Morgan’s background and skills.
2. In **Explore**, choose **Industry** and **India**. Select **Bioinformatics Scientist** in Bengaluru.
3. Check the **80% match**. Alex has four of the five listed skills. Cloud computing is the gap.
4. Select **Prepare draft**, edit the letter in **Review**, then choose **Approve simulation**.
5. Open **Approved** and select **Reopen draft** to revise the letter. **Reset demo** restores all 12 openings and clears your edits.

## Explore the three search tracks

Each track has one example in each of four countries — India, the USA, Canada, and the UAE.

| Track | Example roles |
| --- | --- |
| Teaching | Assistant professor, lecturer, faculty member |
| Research | Postdoctoral fellow, research scientist, staff scientist |
| Industry | Bioinformatics scientist, software engineer, genomics data analyst |

Use the search box to filter by role, employer, city, country, or skill. Try `Calgary` to find the sample teaching position or `Python` to compare roles across tracks.

## How matching works

Each opening lists five equally weighted skills. The demo compares them with the sample profile and awards 20 percentage points for each match. It ranks the results from highest to lowest score.

A score measures skill overlap only. It does not predict hiring chances or establish eligibility, visa sponsorship, or work authorization.

## Run locally

Download [`index.html`](./index.html) and open it in a modern browser. The HTML, CSS, JavaScript, illustrations, and example data are all in that file. No installation, build step, account, or API key is required.

Changes stay in memory. Reloading the page or selecting **Reset demo** clears drafts and approvals. Use fictional information when editing letters.

## Customize the demo

Edit these sections in `index.html`, then reload the page.

| Section | What to change |
| --- | --- |
| `skills` and the `person` dialog | The sample candidate’s skills and biography |
| `jobs` | The fictional openings, required skills, responsibilities, and review notes |
| `template(j)` | The cover letter text for each track |

Use the same spelling and capitalization for skills in both lists. Separate required skills with a pipe character (`|`) and keep five per role to match the score display.

## Publish with GitHub Pages

Commit `index.html` and `README.md` at the repository root. In **Settings → Pages**, select **Deploy from a branch**, choose `main` and `/(root)`, then save. Once deployment succeeds, use **Visit site** to open the demo.

[GitHub Pages publishing guide](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
