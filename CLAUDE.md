# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

Three kinds of templates in JSON. CIPP reads them from the repo as a [community repository](https://docs.cipp.app/user-documentation/tools/template-tools/community-repos):

- `IntuneTemplates/`: a Microsoft Defender for Endpoint (MDE) baseline for Windows clients and servers, stored as Intune Settings Catalog policies. CIPP imports each file as an Intune template and deploys it to tenants.
- `ReportBuilderTemplate/`: PDF reports for CIPP's Report Builder. The "M365 Tenant Report" has four versions (Summary, Standard, Detailed and Detailed V2). The "M365 Security Hardening Report" is for security projects, and its Summary is made twice: before and after a Conditional Access rollout. They change nothing in tenants.
- `CustomTests/`: the custom tests "Copilot Usage Trend" and "Conditional Access per User". Each is a script that fills one table in a report.

The sync treats any `.json` file in the repo as a template, so do not add other JSON files (`package.json`, `.claude/settings.json`).

A push to `main` can reach live tenants: the [template library](https://docs.cipp.app/user-documentation/tools/template-tools/templatelib) sync picks up changed files, and an Intune Template standard with remediation on deploys them. There is no build, test suite or CI, so run the check below before every push.

## Check the templates

This checks file names and fields, runs CIPP's own validator with its settings catalog lookup on the Intune templates, and runs CIPP's security check on the custom tests. Use PowerShell 7 from the repo root. No output means everything passed.

```powershell
$path = 'IntuneTemplates'   # or the path of one file
$env:CIPPRootPath = "$env:TEMP\CIPP-API"
if (-not (Test-Path $env:CIPPRootPath)) { git clone --depth 1 https://github.com/KelvinTegelaar/CIPP-API.git $env:CIPPRootPath }
Get-ChildItem "$env:CIPPRootPath\Modules\CIPPCore\Public\*" -Include '*-CIPPIntune*.ps1', '*CustomScript*.ps1' | ForEach-Object { . $_.FullName }

$fields = 'name', 'description', 'platforms', 'technologies', 'templateReference', 'settings'
foreach ($file in Get-ChildItem $path -Recurse -Filter *.json) {
    $json = Get-Content -LiteralPath $file.FullName -Raw
    $t = $json | ConvertFrom-Json
    if ($t.name -cne $file.BaseName) { "$($file.Name): name and file name differ" }
    $t.PSObject.Properties.Name | Where-Object { $_ -cnotin $fields } | ForEach-Object { "$($file.Name): remove field $_" }
    (Test-CIPPIntuneTemplate -RawJSON $json -TemplateType Catalog -IncludeCatalogChecks).Findings | ForEach-Object { "$($file.Name): $($_.Message)" }
}

foreach ($file in Get-ChildItem ReportBuilderTemplate -Filter *.json) {
    $t = Get-Content -LiteralPath $file.FullName -Raw | ConvertFrom-Json
    $report = $t.JSON | ConvertFrom-Json
    if (($report.Name -replace '\s', '_' -replace '\W') -cne $file.BaseName) { "$($file.Name): name and file name differ" }
    if ($t.PartitionKey -cne 'ReportBuilderTemplate') { "$($file.Name): wrong PartitionKey" }
    if (-not $t.RowKey -or $t.GUID -ne $t.RowKey -or $report.GUID -ne $t.RowKey) { "$($file.Name): RowKey and both GUIDs must be the same" }
    if (-not $report.Blocks) { "$($file.Name): no blocks" }
    if ($report.Settings.brandingPresetId) { "$($file.Name): clear brandingPresetId" }
}

foreach ($file in Get-ChildItem CustomTests -Filter *.json) {
    $t = Get-Content -LiteralPath $file.FullName -Raw | ConvertFrom-Json
    if (($t.ScriptName -replace '\s', '_' -replace '\W') -cne $file.BaseName) { "$($file.Name): name and file name differ" }
    try { Test-CustomScriptSecurity -ScriptContent $t.ScriptContent } catch { "$($file.Name): $_" }
}
```

`Config\intuneCollection.json` in that clone holds the name and options of every setting. Look settings and values up there instead of guessing. Delete the clone to get a newer copy.

## How CIPP reads the Intune templates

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

## Report templates

The files have CIPP's own format, the same one that "Upload to Repository" in the Report Builder writes. `JSON` is a string with the report: `Name`, `Blocks`, `Settings`, `GUID` and `CreatedAt`. Change it with a script that parses it and writes it back (in PowerShell with `ConvertTo-Json -Depth 100 -Compress`), not by hand. The [builder docs](https://docs.cipp.app/user-documentation/tools/general/report-builder/builder) describe the blocks.

- Keep the folder name. CIPP takes the template type from it.
- Keep the ID (`RowKey` and both `GUID` fields) when you change a report, because CIPP updates the template with that ID. A new report needs a new ID.
- The file name is `Name` with `_` for spaces and without other special characters: `M365 Tenant Report - Summary` becomes `M365_Tenant_Report__Summary.json`.
- A sync of this repo always imports the reports, whatever template types are selected, and overwrites changes saved in the builder. Make changes here or upload them from the builder.
- Keep out anything that belongs to one CIPP or tenant, such as a branding preset, names or figures.
- A data token such as `&MFAState.MFARegistration=true&` stays in the text as it is when the tenant has no rows of that type. In cards, captions and texts, only use types that always have rows.
- Saving a report in the builder drops the `emptyText` of its tables. An empty table then says "Nothing to report." instead of why it is empty.

### Parts that need care

- Some tables have a data token in the column keys on purpose, such as "Copilot Adoption" (Detailed and Detailed V2) and "Key figures" (hardening summary). With data a key becomes for example `e0`, and the cells with that key hold the figures. Without data the cells show `-`. With two tokens in a key, a row has cells for all four combinations. Editing the columns of these tables in the builder removes the figures.
- Hardening summary: people compare two PDFs page by page, so every part must fit on its own page in most tenants. That is why its lists of accounts are short.
- "Copilot Usage Trend" (Detailed and Detailed V2) and the table on the page "All policies per account" (hardening report): the Report Builder cannot make these tables, so they are test blocks that show the result of a custom test. Every CIPP gives an imported test its own ID, so the `testId` here is a placeholder and the PDF shows the `content` of the block ("Not available") until somebody links the test in the builder and it has run. The steps are in `README.md`. The columns are in both the test and that `content`: change them together.
- Attack simulations (Detailed V2 and both hardening reports): a table takes one filter, so the charts and lists look at the first words of CIPP's result text, such as `Not prevented*`. Check them when CIPP changes those texts.
- `CustomTests/` has the format that "Save to GitHub" on CIPP's Custom Tests page writes. Keep the folder name here too. CIPP runs the scripts in a sandbox that only allows certain commands.
- A library sync does not import the custom tests. It logs "was not imported" for those files and stores nothing.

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
