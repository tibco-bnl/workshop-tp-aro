# CLAUDE.md

Guidance for working in this repository.

## What this repo is

A Jekyll GitHub Pages workshop (`jekyll-theme-cayman`, kramdown GFM) for deploying the TIBCO Platform Control Plane (CP) and Data Plane (DP) on Azure Red Hat OpenShift (ARO). It is documentation, helper scripts, and example values. There is no application code and no test suite.

It is one of four sibling repos updated each release: `workshop-tp-aks`, `workshop-tp-aro`, `workshop-tp-eks`, and `tp-quickstart`. tp-quickstart is a MkDocs site with a different layout; don't copy between them blindly.

## Layout

- `README.md`: landing page. It holds the current-release banner, the version selection list (current, previous, earlier), the upgrade path, and the doc links.
- `index.md`: Jekyll home page.
- `releases/vX.Y.0.md`: per-release notes. Each covers the official sources, what's new, the chart version table, ARO notes, upgrade steps from the previous minor release, and known issues.
- `howto/vX.Y/QUICK-REFERENCE.md`: per-release quick reference. Older folders (`v1.14`–`v1.20`) also have overlay guides and summaries.
- Shared, version-pinned guides (updated in place each release):
  - `howto/how-to-cp-and-dp-openshift-aro-aks-setup-guide.md`: the main CP + DP guide.
  - `howto/how-to-dp-openshift-aro-aks-setup-guide.md`.
  - `howto/how-to-sync-images.md`.
  - `howto/prerequisites-checklist-for-customer.md`.
  - `howto/topology-options.md`, which ends with versioned "Related Guides" links.
  - `howto/aks-aro-openshift-env-variables.sh`: environment variables sourced by the guides.

  The `aks` in some file names is historical; the content targets ARO.
- `howto/aro-kul/`: supporting values files, scripts, and the SCC and Windows certificate guides linked from the main guide.
- `docs/`: firewall requirements and troubleshooting. `scripts/`: connectivity test.
- `.claude/commands/`: project slash commands.

## Jekyll specifics

- Most published `.md` files start with front matter:

  ```yaml
  ---
  layout: default
  title: <title>
  ---
  ```

  Files that carry it include `index.md`, `releases/v1.18.0.md` onwards, and the shared `howto/*.md` guides. `README.md`, `howto/vX.Y/QUICK-REFERENCE.md`, `releases/v1.14`–`v1.17`, and `docs/*.md` do not. Match whatever the file you are copying uses: new release notes get front matter, new quick references don't.
- Internal links omit the `.md` extension (for example `./releases/v1.22.0`, `./howto/v1.22/QUICK-REFERENCE`). Release-note anchors look like `#upgrade-from-1210`.
- `_config.yml` `exclude:` keeps files off the published site (for example `*.yaml`, `support.md`, `CLAUDE.md`). Add any new repo-tooling file there.
- `git diff --check` flags intentional two-space Markdown hard breaks in `README.md`; leave them.

## Facts and sources

Use only sourced facts:

- **Chart versions:** `tp-helm-charts/artifacts/<capability>/<capability>-<ver>-charts.txt` (local clone `../tp-helm-charts`; pull it first). Chart versions are not always `X.Y.0`; Messaging and Hawk, for example, differ.
- **Upgrade behaviour:** `tp-helm-charts/scripts/<ver>/README.md` (required `app_version` and value transformations).
- **Values changes:** `git diff` of `charts/tibco-cp-base/values.yaml` between release commits in `tp-helm-charts`.
- **Features, known issues, and requirements:** versioned pages `https://docs.tibco.com/pub/platform-cp/<ver>/doc/html/...`. Use explicit versions in links, not `latest`. The site returns HTTP 200 with a **0-byte body** for missing pages, so check the downloaded size before linking. Release dates come from `https://docs.tibco.com/api/products/tibco-control-plane`.
- **Container registry:** follow the official TIBCO docs ("Pushing Images to Registry"), the official tp-helm-charts workshops, and `sync-images.sh`:
  - default hosts `csgprduswrepoedge.jfrog.io` (US) and `csgprdeuwrepoedge.jfrog.io` (EU);
  - repository `tibco-platform-docker-prod`;
  - readers use the registry URL and credentials issued for their TIBCO account.

  Do not reintroduce `csgprdusw2reposaas.jfrog.io` or `tibco-platform-docker-dev` in current guidance. Those appear only in historical v1.16/v1.17 material.

## Branches, tags, and commits

- The published site is served from the `gh-pages` branch, which mirrors `main` (it is set to the same commit as `main` when publishing). Pushing, publishing, and tagging are done only when the maintainer asks.
- Release tags are annotated, on `main`, with the message `TIBCO Platform vX.Y.0 Release for ARO`.
- Commit messages use `docs: <imperative summary>`, for example `docs: update ARO workshop for TIBCO Platform 1.22`.

## Release update checklist (model: `git log --grep "TIBCO Platform 1.2"`)

1. Add `releases/vX.Y.0.md` (with front matter, Status: Current release) and `howto/vX.Y/QUICK-REFERENCE.md`. Set the previous release notes' status to "Previous release".
2. `README.md`: update the current-release banner and upgrade path; add a new "Current" version section; mark the previous one "Previous Release"; update the doc links.
3. Bump chart pins (`--version`) and `docs.tibco.com/.../<ver>/` links in the shared guides and `howto/aks-aro-openshift-env-variables.sh`. CP base, BW, and Flogo use `X.Y.0`; check the artifact files for messaging, Hawk, `dp-configure-namespace`, and `dp-core-infrastructure`.
4. Update `RELEASE_VERSION` examples in `howto/how-to-sync-images.md`, and the registration and doc links in `howto/prerequisites-checklist-for-customer.md`.
5. Add the release links under "Related Guides" in `howto/topology-options.md`.
6. `git grep -n "<prev version>"`: update every current-version reference; leave historical ones (`releases/`, older `howto/vX.Y/`, "introduced in X" notes).
7. Check that internal links resolve, run `bash -n` on the env script, and commit.
