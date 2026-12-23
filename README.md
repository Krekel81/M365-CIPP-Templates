# MDE-Baseline

Microsoft Defender for Endpoint baseline for Windows clients and servers: the Intune templates in `IntuneTemplates`.

## Reports

PDF reports for the [Report Builder](https://docs.cipp.app/user-documentation/tools/general/report-builder) in CIPP. The M365 Tenant Report has four versions, from short to long. The hardening report is for security projects, and its Summary shows a tenant before and after a Conditional Access rollout.

| Report | Contents |
|---|---|
| M365 Tenant Report - Summary | About two pages: key figures, MFA and Secure Score charts, licenses and accounts not registered for MFA |
| M365 Tenant Report - Standard | Licenses with renewals and assigned users, Secure Score and the MFA status of every account |
| M365 Tenant Report - Detailed | Overview, licenses with renewals and per user, Secure Score, MFA methods and enforcement, the MFA status of every account with administrators first, and Copilot adoption, usage trend and user activity |
| M365 Tenant Report - Detailed V2 | Everything in Detailed, plus unused licenses, products that users can buy themselves, adoption per service and app, Teams and groups, storage, devices, email domains, attack simulations, security benchmarks, cyber insurance questions, service health, connected apps and AI tools, and Copilot readiness |
| M365 Security Hardening Report | Conditional Access policies per account, what they cover and where the gaps are, attack simulations, administrators, sign-in methods, app permissions, email protection, devices, vulnerabilities, Secure Score, and checklists for CIS, email and identity |
| M365 Security Hardening Report - Summary | About seven pages to [compare before and after](#compare-before-and-after): key figures, Conditional Access policies and score, protection per group of accounts, MFA, attack simulations and Secure Score |

Some parts stay empty when the tenant does not have the license for them:

| Data | Needs |
|---|---|
| MFA and Conditional Access | Entra ID P1 or P2 |
| Users at risk | Entra ID P2 |
| Devices | Intune |
| Vulnerabilities | Defender for Endpoint Plan 2 or Defender for Business |
| Copilot use | Microsoft 365 Copilot |

The attack simulations, benchmarks and checklists come from the tests that CIPP runs every night, so a new tenant has none until the next morning. Until then, the key figures show a dash or a code such as `&TestResults&`. Lists show up to 200 rows.

Microsoft hides user names in usage reports by default, so the lists about storage and Copilot use can show codes instead of names. The CIPP standard "Enable Usernames instead of pseudo anonymised names in reports" turns the names on.

### Use it in another CIPP

Import the reports once per CIPP. They then work for every tenant in that CIPP. The menu names are from CIPP 11.6.1.

1. If this repository is private, go to **CIPP > Integrations > GitHub**, turn on the integration and enter a classic personal access token with the `repo` scope.
2. Go to **Tools > Catalog**, select **Add Source**, enter `Krekel81/M365-CIPP-Templates` and choose **Intune Policy** as template type. CIPP recognizes the reports by their folder.
3. Go to **Tools > Report Builder > Templates**, select **Browse Catalog** and import the reports you want.

To update a report later, import it again. A template library sync of this repository also updates the reports, and replaces changes saved in the builder.

### Compare before and after

The hardening summary shows a tenant as it is at that moment, so make it twice:

1. Before the change, go to **Tools > Report Builder > Templates** and choose **Open in Builder** in the actions of **M365 Security Hardening Report - Summary**. Select the tenant and then **Download PDF**. Do this before you add policies in report-only mode, because those already count for half in the Conditional Access score.
2. Turn on the policies.
3. Wait until the next morning, or refresh the data yourself as shown below. Then download the PDF again. Both PDFs have the same parts in the same order.

| Data | How to refresh it |
|---|---|
| Conditional Access | **Tenant Administration > Conditional Access > CA Policies**: click **Live** so that it changes to **Cached**, then **Sync** |
| MFA | **Identity Management > Reports > MFA Report**: **Sync** |
| Attack simulations | **Tenant Administration > Security Simulations**: **Run all checks** |
| Secure Score | **Tenant Administration > Administration > Secure Score**: click **Live** so that it changes to **Cached**, then **Sync**. Microsoft can take [24 to 48 hours](https://learn.microsoft.com/defender-xdr/microsoft-secure-score-improvement-actions#take-action-to-improve-your-score) to count a change |

### Link the custom tests

The Report Builder cannot make two of the tables by itself. They get their rows from the custom tests in `CustomTests`, and have no results until the test is linked and has run:

| Custom test | Report | Place of the table |
|---|---|---|
| Copilot Usage Trend | Detailed and Detailed V2 | Just below **Copilot Adoption** |
| Conditional Access per User | M365 Security Hardening Report | Just below the page **All policies per account** |

Do this once per CIPP, after steps 1 to 3 above:

1. Go to **Tools > Custom Tests**, select **Import from GitHub** and import the test. Then choose **Enable Test** in the actions of that row.
2. Open the report in the Report Builder and add a block with category **Data**, block **Test Result**, test suite **Custom** and the test.
3. Move the new block to its place, remove the old block there (**Copilot Usage Trend** or **Test Block**) and select **Save Template**.

The tests run every night with all other tests. After that, Copilot Usage Trend shows the 7 days that CIPP keeps, or "No data" for a tenant without Copilot data. Conditional Access per User shows every policy that is on or report-only, for up to 1,000 accounts. To run them sooner, select **Refresh** on the dashboard and choose **Tests only**, but CIPP then skips the next nightly run of all tests for all tenants.

Repeat steps 2 and 3 after a new import or sync of the report. A template library sync also logs that the files in `CustomTests` were not imported. That is expected, because CIPP only imports custom tests by hand.
