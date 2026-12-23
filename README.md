# MDE-Baseline

Microsoft Defender for Endpoint baseline for Windows clients and servers: the Intune templates in `IntuneTemplates`.

## M365 Tenant Report

A PDF report for the [Report Builder](https://docs.cipp.app/user-documentation/tools/general/report-builder) in CIPP, with licenses, Secure Score and MFA for all users. There are three versions:

| Version | Contents |
|---|---|
| Summary | About two pages: key figures, MFA and Secure Score charts, licenses and accounts not registered for MFA |
| Standard | Licenses with renewals and assigned users, Secure Score and the MFA status of every account |
| Detailed | Overview, licenses with renewals and per user, Secure Score, MFA methods and enforcement, the MFA status of every account with administrators first, and Copilot adoption, usage trend and user activity |

MFA data needs Entra ID P1 or P2 in the tenant, and Copilot data needs Microsoft 365 Copilot licenses. Lists show up to 200 accounts.

Microsoft hides user names in usage reports by default, so the Copilot user list can show codes instead of names. The CIPP standard "Enable Usernames instead of pseudo anonymised names in reports" turns the names on.

### Use it in another CIPP

Import the report once per CIPP. It then works for every tenant in that CIPP. The menu names are from CIPP 11.6.1.

1. If this repository is private, go to **CIPP > Integrations > GitHub**, turn on the integration and enter a classic personal access token with the `repo` scope.
2. Go to **Tools > Catalog**, select **Add Source**, enter `Krekel81/M365-CIPP-Templates` and choose **Intune Policy** as template type. CIPP recognizes the reports by their folder.
3. Go to **Tools > Report Builder > Templates**, select **Browse Catalog** and import the versions you want.

To update a report later, import it again. A template library sync of this repository also updates the reports, and replaces changes saved in the builder.

### Fill the Copilot Usage Trend table

The Report Builder cannot show Copilot use per day by itself. This table in the Detailed report therefore gets its rows from the custom test in `CustomTests`, and shows "Not available" until that test is linked and has run. Do this once per CIPP, after steps 1 to 3 above:

1. Go to **Tools > Custom Tests**, select **Import from GitHub** and import **Copilot Usage Trend**. Then choose **Enable Test** in the actions of that row.
2. Open the Detailed report in the Report Builder and add a block with category **Data**, block **Test Result**, test suite **Custom** and test **Copilot Usage Trend**.
3. Move the new block to just below **Copilot Adoption**, remove the old **Copilot Usage Trend** block and select **Save Template**.

The test runs every night with all other tests. After that the table shows the 7 days that CIPP keeps, or "No data" for a tenant without Copilot data. To run it sooner, select **Refresh** on the dashboard and choose **Tests only**, but CIPP then skips the next nightly run of all tests for all tenants.

Repeat steps 2 and 3 after a new import or sync of the report. A template library sync also logs that the file in `CustomTests` was not imported. That is expected, because CIPP only imports custom tests by hand.
