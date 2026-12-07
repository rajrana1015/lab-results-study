# Understanding Medical Lab Results: Study Prototype

CS545 Human-Computer Interaction, Group 3.

A web prototype that shows the same synthetic lab results in two interfaces, so the team can run a within-subjects usability study:

- **Portal table (baseline):** the tabular view most patient portals use today.
- **Dashboard (our design):** result cards with plain-language explanations, accessible range bars, a needs-attention-first layout, past results, and source/review labels.

All data is synthetic. No real patient data is used or stored.

## Publish on GitHub Pages

1. Create a new public repository on GitHub, for example `lab-results-study`.
2. Upload `index.html` and this `README.md` to the root of the repository (**Add file → Upload files**, then **Commit changes**).
3. Open **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose the `main` branch and the `/ (root)` folder, then **Save**.
5. After a minute or two the site is live at `https://<your-username>.github.io/lab-results-study/`. Share that link with the team.

Opening `index.html` directly from your computer also works.

## Pages

| Page | Use |
|---|---|
| Demo | Both interfaces for Patient 1, Patient 2 and Edge cases. Use for screenshots and the presentation. |
| New session | Runs one participant through both interfaces in a counterbalanced order, with tasks, ratings and the SUS. |
| Results | Lists sessions, scoring for two coders, table vs. dashboard summary, CSV export, backup export and import. |

## Where data is saved

There is no server. Sessions are saved in the browser that ran them (localStorage).

- Use the same browser and laptop for the whole session. Don't use a private or incognito window, because its data is cleared when it closes.
- After each session, click **Export backup** to download a `.json` file.
- To combine the team's data, one person opens **Results → Import backup** and selects every teammate's backup file. Sessions with the same ID are merged, including Coder 1 and Coder 2 scores done on different laptops.
- Give every participant a unique ID across the whole team so imports don't collide. For example, assign each moderator a block: Emily P01–P02, Sargun P03–P04, and so on. The order is set from the participant number (P01 gets combination 1, P02 combination 2, and so on), so the four combinations stay balanced across the team automatically. Give pilot runs IDs like PILOT1 so they don't use up real numbers.

## Study procedure (summary)

1. **New session:** enter the ID, set the order, record demographics and confirm consent. Check **Pilot** for practice runs.
2. **Part 1:** the participant thinks aloud through four tasks while the moderator fills in the response sheet. Click **Done with tasks**.
3. **Questionnaire:** the participant answers three 1–5 ratings and the 10-item SUS.
4. **Part 2:** the same steps with the other interface and patient.
5. **Final questions**, then **Finish session** and **Export backup**.

## Before running real participants

- Click every MedlinePlus source link to make sure it opens the right page.
- Have a teammate read every explanation for accuracy.
- Run one pilot session.
