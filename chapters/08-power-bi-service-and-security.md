# Chapter 8 — Power BI Service, Security, and Administration

**PL-300 | Microsoft Power BI Data Analyst Associate**  
**Exam domain:** Manage and secure Power BI (15–20%). **Priority: High.**

A correct report is only useful if the right person can see the right data at the right time. TriWay dispatch, finance, and leadership need different access, but they should not need separate copies of every dataset.

## 8.1 Desktop vs. Service

Build and test a semantic model/report in Desktop, then publish to a selected workspace in Power BI Service. In the Service, configure collaboration, distribution, refresh, credentials, apps, dashboards, and security. Many editing capabilities also exist in the Service; availability depends on permissions and features.

| Item | Purpose |
| :--- | :--- |
| Workspace | Collaborative location for models, reports and dashboards |
| Semantic model | Tables, relationships, calculations, and data/security logic |
| Report | Interactive pages built on a semantic model |
| Dashboard | Single-page Service canvas with tiles, potentially from multiple reports |
| App | Curated content package for one or more audiences |

Do not publish confidential materials to the web. Publish to web creates public access, not secure team sharing.

## 8.2 Publish, configure and distribute

1. Save the fictional TriWay report locally. Confirm names, measures, data quality and that no real customer/learner data are present.
2. Sign in to an authorized Power BI tenant. In Desktop select Publish and choose the intended workspace. Avoid overwriting a production item without authorization.
3. In the Service, locate the report and semantic model. Confirm the contents, owner, credentials and workspace access.
4. Use the workspace to manage and update items. Import a supported file or publish from Desktop; inspect service/model settings after replacement.
5. Choose the distribution method.

| Need | Use |
| :--- | :--- |
| Team coauthors and maintains content | Workspace roles |
| Curated management reports for many viewers | Workspace app with appropriate audiences |
| Share a report with specific people | Direct share under organization policy |
| One report covering data from multiple published reports | Dashboard tiles if a single-screen KPI overview is required |
| Reuse consistent business calculations | Existing semantic model with appropriate permissions |
| Automatic snapshot/report notification | Subscription, if supported |
| Notify when a KPI tile crosses a threshold | Supported dashboard data alert, or approved equivalent feature |

Configure an app from the workspace: choose content, audiences and access, then publish/update. Editing a workspace report does not automatically imply that every app change is available to audiences; update the app when necessary. Never rely on audience navigation alone to secure sensitive rows.

Endorsement distinguishes trustworthy assets: promotion signals recommended content; certification is governed by authorized certifiers. Endorsement does not grant permission.

## 8.3 Workspace roles

| Role | Main responsibility |
| :--- | :--- |
| Admin | Manage workspace, access and settings |
| Member | Manage content and publish/update an app |
| Contributor | Create/edit/delete content; app update only when appropriately delegated |
| Viewer | Read/interact without workspace editing |

Least privilege matters. A reader generally should not be a Contributor. Workspace roles, item permissions, and model permissions are separate layers; a license alone is not access.

### Licensing reminder

Free users can use personal content and consume eligible shared content under the proper capacity/access conditions. Pro supports ordinary collaboration; Premium Per User content generally requires PPU for consumers. Supported Fabric F64+ or existing eligible Premium capacity can enable authorized free consumers. Verify current licensing and capacity rules before planning a deployment.

## 8.4 Semantic-model permissions

| Permission | Purpose |
| :--- | :--- |
| Read | Consume model-backed content |
| Build | Use the model to create new reports or supported analyses |
| Reshare | Give others access when allowed |
| Write | Modify the model where the feature permits |

Example: finance needs to write a new report from the existing revenue model, but should not modify the model: grant appropriate Read/Build, not Write or Admin. Report sharing, app permissions, and workspace roles can grant access in different ways; inspect Manage permissions. Build is powerful and does not exempt viewers from RLS.

## 8.5 Row-level security

RLS filters model rows for authorized consumers. It is not the same as glossary labels, hidden visuals, slicers, or workspace folders.

### Static example

Use the Chapter 4 model. In Desktop open **Manage roles** (Modeling), create a role named Tractor1Viewer, and set a filter on DimTractor:

~~~dax
DimTractor[TractorID] = "TR-01"
~~~

Test with **View as** in Desktop. Revenue should be $1,015, miles 370, listed expenses $200. After publishing, open the semantic model's Security settings in the Service and assign approved users/groups to the role. Test as the role/user using supported Service testing. Do not assign actual staff to a training role without permission.

### Dynamic example

Create a UserTractorAccess table with fictional user identifiers and TractorID:

| UPN | TractorID |
| :--- | :--- |
| dispatch1@example.invalid | TR-01 |
| dispatch2@example.invalid | TR-02 |

For a simple Import-model exercise, define an RLS rule on DimTractor that tests whether the signed-in identity has an allowed mapping:

~~~dax
VAR CurrentUPN = USERPRINCIPALNAME()
RETURN
    CONTAINS(
        FILTER(UserTractorAccess, UserTractorAccess[UPN] = CurrentUPN),
        UserTractorAccess[TractorID], DimTractor[TractorID]
    )
~~~

Keep the mapping table disconnected for this illustrative rule and restrict the mapping table itself to the user's own UPN if it is exposed in the model. Real deployments require careful design of mapping-table access, model mode and active relationships. Test with fictional other-user identity in supported View as, and assign real approved groups only in a proper tenant. Some DAX functions are not supported in DirectQuery RLS.

**Exam traps:** RLS restricts users with viewer-only access; workspace Admins, Members and Contributors with model editing privileges are not restricted by RLS in that workspace. Multiple roles can combine allowed rows, so test overlapping memberships. Hiding columns/pages is not security.

## 8.6 Governance and sensitivity labels

- Apply Microsoft Purview sensitivity labels according to organization policy where licensed/configured. Labels identify and may protect/export content depending on label policy and supported formats. They do not replace permissions or RLS.
- Minimize sensitive data, validate who can export, and use trusted, endorsed semantic models.
- Never publish real driver, learner, customer, billing, or credential data as part of this public training guide.
- If features are unavailable, verify admin settings, labels, licenses and permissions rather than bypassing restrictions.

## 8.7 Gateways and refresh

| Source / mode | Typical action |
| :--- | :--- |
| Internal network SQL Server or file share | Configure approved gateway/connection and credentials |
| SharePoint Online or directly reachable cloud source | Usually use cloud connection and credentials |
| Import | Refresh stored model to reflect changed source data |
| DirectQuery | Visual queries reach underlying source; cache/configuration affects freshness |
| Direct Lake | Supported Fabric storage, framing/refresh behavior depends on the model |
| Automatic page refresh | Page visual polling for supported DirectQuery scenarios (Chapter 7) |

The standard on-premises data gateway supports shared connections and supported DirectQuery; personal mode is for individual Power BI Import refresh. Use the appropriate network gateway when the Service cannot directly reach the source. Do not install gateway software on a production system without approval.

In semantic-model settings: map gateway/cloud connection, configure credentials, enable scheduled refresh, select time zone and schedule, verify refresh history and notifications. Microsoft documentation currently describes up to eight scheduled daily refreshes on shared capacity and up to 48 in settings on Premium, PPU or Fabric capacity. Capacity/tenant rules change, and other refresh mechanisms may have different limits.

If refresh fails, check error details, source availability, gateway online status, credentials, schema changes, privacy and permissions. Do not reset credentials or disable security at random. Incremental refresh (Chapter 3) is a partitioning policy to reduce repeated history processing; it still requires correct source, filter, policy and refresh configuration.

Data alerts are distinct from refresh failure notifications and subscriptions. Supported tile alerts use data thresholds; subscriptions distribute report/dashboard snapshots according to configured schedules. Use allowed sharing and recipient rules.

## 8.8 Service lab — publish and secure fictional fleet report

Only perform in an authorized test workspace with suitable licensing. If unavailable, do the Desktop portion and explain the Service setup verbally.

1. Publish the Chapter 6 report or a copy of the Chapter 4 model with report pages.
2. Verify the user's permissions and the correct semantic model.
3. Pin a revenue card to a new dashboard, add mileage or other appropriate KPI tile.
4. Create a test app with Operations content for an appropriate fictional audience (do not notify real users).
5. Set up the static RLS role in Desktop and test it locally. Re-publish the test artifact; configure role membership only for an approved test identity.
6. Review data-source credentials, refresh settings and history; configure schedule in the test workspace if available.
7. Check model permissions. Explain which user needs Build versus Viewer role.
8. Examine endorsement and sensitivity labels, if enabled. Do not change organization-wide settings.
9. Test report navigation and verify Desktop totals. Document screenshots only if using original demonstration data with no private info.

## 8.9 Knowledge check

1. A user needs to build reports from a published semantic model without modifying it. Which permission?
2. Operations and finance need curated reporting collections. Which distribution object?
3. Which workspace role is ordinarily appropriate for read-only access?
4. How do you restrict one dispatcher to TR-01 records?
5. Why is granting Contributor not a secure substitute for assigning a Viewer RLS role?
6. An imported model needs data from an internal SQL database. What service configuration is usually required?
7. Is a subscription the same as an alert?
8. Does a sensitivity label automatically grant access to a report?
9. You changed a report inside a workspace app. What may be needed for viewers to receive the changes?
10. Report data is confidential. Is Publish to web suitable?

<details><summary>Answers and explanations</summary>

1. Build with appropriate Read access.
2. App with audiences and suitable permissions.
3. Viewer; check licensing and RLS.
4. Implement an RLS rule on the correct dimension, publish and assign approved membership.
5. Editors are not restricted by RLS in that workspace.
6. Approved gateway connection, credentials, refresh and verification.
7. No; subscriptions distribute content, alerts notify about threshold events.
8. No; permissions control access; labels classify/protect according to policy.
9. Update the app as appropriate.
10. No; it makes content public.

</details>

## Completion checklist

- [ ] I can compare workspace, app, report, dashboard, and semantic model.
- [ ] I understand workspace roles, Read/Build/Reshare/Write, license versus permission.
- [ ] I can configure and test static RLS and explain dynamic RLS.
- [ ] I distinguish endorsement, sensitivity labels, and authorization.
- [ ] I can explain gateways, scheduled refresh, incremental refresh, alerts and subscriptions.
- [ ] I can explain publishing and app distribution without exposing sensitive information.

**45-second teaching challenge:** A manager needs only their tractor's data, while finance needs to build new reports on the same model. Explain appropriate permissions and RLS.

## Official references

- [Semantic model permissions](https://learn.microsoft.com/en-us/power-bi/connect-data/service-datasets-permissions)
- [Data refresh](https://learn.microsoft.com/en-us/power-bi/connect-data/refresh-data)
- [Row-level security](https://learn.microsoft.com/en-us/fabric/security/service-admin-row-level-security)
- [Workspace roles](https://learn.microsoft.com/en-us/power-bi/collaborate-share/service-roles-new-workspaces)
- [Power BI documentation](https://learn.microsoft.com/en-us/power-bi/)
- [PL-300 exam study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/pl-300)

[Final review and project](final-review-and-capstone.md)
