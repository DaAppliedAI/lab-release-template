# Prepare this repository

Start in a new clean repository. Copy only reviewed sources and dependencies. Exclude .env files, keys, credentials, caches, home paths, private history, raw conversations, personal data, internal service addresses and assets with unclear rights. Inspect the packaged files and Git history separately. Keep a lockfile, reproducible build and third-party notices.

Complete lab/records.json as a JSON array. Include each capability once, its providing artifacts and any optional previews. Reference an already fixed source commit in the release metadata, then commit this manifest and tag that later commit. A file cannot contain the hash of its own commit. Pin a monorepo app by path and version. Test with da-lab check lab/records.json and da-lab preview lab/records.json before tagging.

This template includes an active GitHub workflow. Remove the workflow if you do not want automatic submission. On publishing a stable public GitHub Release it requests Lab review using GitHub’s short-lived workflow identity. The Lab fetches only the public lab/records.json at that commit. No source code is executed by the Lab. Save the receipt shown in the run. If it fails, check the workflow permissions, manifest path and tag. Retry transient failures on the same run. For changed content make a new release. A successful receipt leaves publication pending editorial review.

Replace the placeholder credit file with a verified CITATION.cff. Supply a real LICENSE separately after rights review. Test release links and the private reporting route before making the repository public. If using Zenodo, choose one archive unit and follow the guide at https://daappliedai.org/publish.
