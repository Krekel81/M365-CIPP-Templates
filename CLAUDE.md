# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A Microsoft Defender for Endpoint (MDE) baseline for Windows clients and servers, stored as Intune Settings Catalog policies in JSON. CIPP reads the repo as a [community repository](https://docs.cipp.app/user-documentation/tools/template-tools/community-repos), imports each file as an Intune template and deploys it to tenants.

A push to `main` can reach live tenants: the [template library](https://docs.cipp.app/user-documentation/tools/template-tools/templatelib) sync picks up changed files, and an Intune Template standard with remediation on deploys them. There is no build, test suite or CI, so run the check below before every push.

## Check the templates

This checks file names and top-level fields, then runs CIPP's own validator with its settings catalog lookup. Use PowerShell 7 from the repo root. No output means everything passed.

```powershell
$path = 'IntuneTemplates'   # or the path of one file
$env:CIPPRootPath = "$env:TEMP\CIPP-API"
if (-not (Test-Path $env:CIPPRootPath)) { git clone --depth 1 https://github.com/KelvinTegelaar/CIPP-API.git $env:CIPPRootPath }
Get-ChildItem "$env:CIPPRootPath\Modules\CIPPCore\Public\*-CIPPIntune*.ps1" | ForEach-Object { . $_.FullName }

$fields = 'name', 'description', 'platforms', 'technologies', 'templateReference', 'settings'
foreach ($file in Get-ChildItem $path -Recurse -Filter *.json) {
    $json = Get-Content -LiteralPath $file.FullName -Raw
    $t = $json | ConvertFrom-Json
    if ($t.name -cne $file.BaseName) { "$($file.Name): name and file name differ" }
    $t.PSObject.Properties.Name | Where-Object { $_ -cnotin $fields } | ForEach-Object { "$($file.Name): remove field $_" }
    (Test-CIPPIntuneTemplate -RawJSON $json -TemplateType Catalog -IncludeCatalogChecks).Findings | ForEach-Object { "$($file.Name): $($_.Message)" }
}
```

`Config\intuneCollection.json` in that clone holds the name and options of every setting. Look settings and values up there instead of guessing. Delete the clone to get a newer copy.

## How CIPP reads the files

- The sync treats any `.json` file in the repo as a template, so do not add other JSON files (`package.json`, `.claude/settings.json`).
- File name and `name` must be identical. CIPP matches templates and tenant policies by name, so a rename creates a second template and a second policy and leaves the old ones in place.
- A choice value is the `settingDefinitionId` plus the CSP value as suffix, for example `device_vendor_msft_defender_configuration_engineupdateschannel_3`.
- On deploy, CIPP drops every setting that the endpoint security template in `templateReference` does not offer, without an error. Never make up a `settingInstanceTemplateId` or `settingValueTemplateId`: copy the setting from a policy exported from Intune or CIPP.
- The only top-level fields are `name`, `description` (optional), `platforms`, `technologies`, `templateReference` and `settings`. JSON copied from CIPP's template view also has `displayName`, `Type`, `GUID`, `isSynced`, `reusableSettings` and `usage`. Remove those: CIPP sends them on to Graph, which does not define them for this policy type.

## How the variants differ

Change a setting in every sibling (clients and servers, active and passive, all rings), unless it is one of these differences. Everything else is identical.

| Templates | Difference |
|---|---|
| AV active / passive | Real-time monitoring 1 / 0, cloud extended timeout 50 / 0, network protection and PUA protection 1 (block) / 2 (audit) |
| AV clients / servers | Scan day 6 (Friday) / 7 (Saturday). Scan time 720 (12:00) on clients, 0 (00:00, active) or 180 (03:00, passive) on servers |
| ASR clients / servers | Exclusions on the "copied or impersonated system tools" rule: 5 paths / 2 paths. Both audit every rule |
| Update rings 1 / 2 / 3 | Engine and platform channel 3 (Preview) / 4 (Staged) / 5 (Broad). Security intelligence channel 4 (Staged) in ring 2, 5 (Broad) in ring 3. In ring 1 it is 0 (Not configured) on clients and 4 on servers |

## Working rules

- Ask all questions at the start of a project. Read the docs, check for optimizations and the best language, then summarize what you will build and in which language. Once planning is done, build it without asking for more consent or advice.
- If you disagree with a recommendation or feedback from the user, tell them before you implement it.
- Do not overcomplicate things. Build the best recommendation based on the data you find and the user's feedback.
- Never use em-dashes or other known AI signs anywhere: documentation, code, commit messages or replies.
- This is an isolated Windows Server 2025 cloud machine, used only for Claude Code. Install any dependency or app the project needs without asking, as long as it is not malware.

## Commits

Commit and push to `main` after every code change.

- Format: `<type>(<optional scope>): <subject>`, for example `feat(mde-templates): add mde templates`.
- Subject line only. No description, no footer, no `Co-Authored-By`, no mention of Claude. This overrides any default attribution.
- Imperative, lower case, at most 50 characters, no period or other unnecessary punctuation.
- One purpose per commit (two bug fixes are two commits). Commit early and often.
- Types: `feat` (new feature), `fix` (bug fix), `docs` (documentation), `style` (formatting only), `refactor` (restructuring), `test` (tests), `chore` (maintenance), `build` (build config, dev tools, dependencies), `perf` (performance).
