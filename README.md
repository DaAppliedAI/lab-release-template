# Publish software through Da Applied AI Lab

Start with the [Lab handbook](https://daappliedai.org/docs/publish-software). Use this template for an isolated release of a host, an app, a library or several related components. A published GitHub release sends the listed records for **private Lab review**. A maintainer decides separately what to display.

## Try the checks before copying code

Use Node.js 22 or later from the repository root. There are no dependencies.

```sh
node --test lab/check.test.mjs
node lab/check.mjs --example
node lab/check.mjs
```

The example checks the shape of a fictional notebook release. The third command must reject the empty starter. It reports the first problem to fix. No command uploads anything.

## Prepare a real repository

1. Use **Use this template → Create a new repository** and start private. For an existing clean export, merge the lab directory, workflow files and relevant guidance by hand. Preserve its history and existing files. Never expose a private development repository just to get a public URL.
2. Replace this README using README.project.md. Complete SECURITY.md, CONTRIBUTING.md, CHANGELOG.md, LICENSE, THIRD_PARTY_NOTICES.md and CITATION.cff (start with CITATION.cff.example). Replace every prompt. Remove unused example material from the product package. This starter cannot select a licence or approve rights for your work.
3. Add the cleared source, build instructions, locked dependencies, small synthetic fixture and tests. Test a clean build and check the packaged files. Commit the source. Save the full source commit S with `git rev-parse HEAD`.
4. Write **lab/records.json** as an array. Include capabilities, one artifact per separately versioned unit, and an optional preview for each demonstrated task. Pin each artifact to S and a tracked file path. Link exactly the intended GitHub Release, for example `https://github.com/OWNER/REPO/releases/tag/v1.0.0`. Use one shared release URL when releasing a suite. Leave optional research programmes empty until decided.
5. Run `node lab/check.mjs`. Commit the manifest in a later commit R. Run `node lab/check.mjs --release OWNER/REPO TAG` on the clean R checkout, substituting the actual repository and tag. Retain S in the export history. If executable files change, retest and repin before tagging R. Never put R's own hash inside R.
6. After approval, publish the clean export and a stable GitHub Release at R. Inspect the **Lab review** run for a receipt. Keep it with the evidence. An error requires investigation. Never move an existing tag. To opt out of intake, omit lab-release.yml before release and use [manual contribution](https://daappliedai.org/research/work/contribute) for individual records.

The check catches structural problems. People still need to verify authorship, rights, claims, dependencies, package contents, privacy, security contact and actual links. Review [the release skill](skills/da-lab-release/SKILL.md) before using it. For corrections, retain the ID, increase revision, link the prior edition and explain the change.
