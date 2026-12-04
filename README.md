# March Troop Calculator

A small single-file web app that replicates the troop allocation logic from
`Calculator_Troops_BT_Marche_T11_T3_CLEAN_2.xlsx`: given available troops per
tier/type and a capacity + percentage split per march, it computes how many
troops to send in each march (Opening, March 2–7), following the same
tier-priority cascade as the original spreadsheet.

## Use it

Open `index.html` directly in a browser, or visit the live GitHub Pages URL
once it's enabled for this repo (see below). All edits (available troops,
capacity, percentages) are saved automatically in the browser's local
storage, so they're still there next time you open the page.

## Enabling GitHub Pages

1. Go to the repo's **Settings → Pages**.
2. Under "Build and deployment", set **Source** to "Deploy from a branch".
3. Pick branch **main**, folder **/ (root)**, then **Save**.
4. After a minute or two, the app is live at
   `https://<your-username>.github.io/<repo-name>/`.
