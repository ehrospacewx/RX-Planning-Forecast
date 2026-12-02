# WXR-WWA_Metrics

Eastern Range watch, warning and advisory verification:
https://ehrospacewx.github.io/WXR-WWA_Metrics/

## Publishing Bifrost data for everyone

1. Export the WWA metrics file from Bifrost (the JSON `.txt`).
2. In this repo, **Add file → Upload files**, drop the export in, and commit.
3. The **Publish Bifrost exports** action (Actions tab) merges it into
   `data/wwa/records.json` and removes the upload. A few minutes later the site
   shows it to everyone. Re-uploading an overlapping export only updates products,
   it never duplicates them.

Forecaster names, WMO message text and map geometry are stripped before publishing.

## Lightning observations

The **Archive MERLIN lightning** action pulls MERLIN CG and CC from the KSC Spaceport
Weather Archive into `data/merlin/` every day.
