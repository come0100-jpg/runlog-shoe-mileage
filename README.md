# RunLog: Running Shoe Mileage Tracker

A static, English-language site. No build step, sign-in, API key, or email is required.
Records stay in the browser's local storage. CSV export uses kilometers regardless of display unit.

## Deploy with GitHub Pages
1. Create a new dedicated repository, e.g. `runlog-shoe-mileage`. Do not replace the existing marathon calculator repository.
2. Copy `index.html` and `.nojekyll` to the root of `main`. In Settings > Pages, publish from the `main` branch and `/(root)`. Use the resultant Pages URL, once it is live.
3. Verify without signing in: add two shoes, save a run, reload, switch km/mi, and download a CSV. The sample case of 100 km + 5 miles should display approximately 108.05 km. Check that the existing marathon calculator link still works.
4. Use the new repository for future edits. Keep this tool free of personal account details. Confirm any policy implications before adding monetization to hosting. Do not add advertising, third-party tracking, or a payment setup without the owner's explicit instruction.

Records belong to each site's origin. They do not follow a move from ChatGPT Sites to GitHub Pages automatically. CSV can preserve a readable copy; this version does not import CSV.
