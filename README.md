# MDE-Baseline

Microsoft Defender for Endpoint baseline for Windows clients and servers: the Intune templates in `IntuneTemplates`.

## M365 Tenant Report

A PDF report for the [Report Builder](https://docs.cipp.app/user-documentation/tools/general/report-builder) in CIPP, with licenses, Secure Score and MFA for all users. There are three versions:

| Version | Contents |
|---|---|
| Summary | About two pages: key figures, MFA and Secure Score charts, licenses and accounts not registered for MFA |
| Standard | Licenses with renewals and assigned users, Secure Score and the MFA status of every account |
| Detailed | Overview, licenses with renewals and per user, Secure Score, MFA methods and enforcement, and the MFA status of every account with administrators first |

MFA data needs Entra ID P1 or P2 in the tenant. Lists show up to 200 accounts.

### Use it in another CIPP

Import the report once per CIPP. It then works for every tenant in that CIPP. The menu names are from CIPP 11.6.1.

1. If this repository is private, go to **CIPP > Integrations > GitHub**, turn on the integration and enter a classic personal access token with the `repo` scope.
2. Go to **Tools > Catalog**, select **Add Source**, enter `Krekel81/M365-CIPP-Templates` and choose **Intune Policy** as template type. CIPP recognizes the reports by their folder.
3. Go to **Tools > Report Builder > Templates**, select **Browse Catalog** and import the versions you want.

To update a report later, import it again. A template library sync of this repository also updates the reports, and replaces changes saved in the builder.
