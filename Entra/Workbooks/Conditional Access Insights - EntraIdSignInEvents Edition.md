# Conditional Access Insights — EntraIdSignInEvents Edition

A replacement for Microsoft's **Conditional Access Insights and Reporting** workbook. It runs on the **`EntraIdSignInEvents`** table through **Advanced Hunting** in the Microsoft Defender portal.

Microsoft's original workbook queries `SigninLogs` and `AADServicePrincipalSignInLogs` in a Log Analytics workspace, which means you need an Entra ID diagnostic setting and you pay to ingest the data. This version uses the sign-in data Microsoft already collects in Defender XDR, so you don't need any of that.

| | Original workbook | This workbook |
|---|---|---|
| Data source | Log Analytics (`SigninLogs`) | Advanced Hunting (`EntraIdSignInEvents`) |
| Entra ID diagnostic setting | Required | Not required |
| Ingestion cost | Yes | No |
| Microsoft Graph permission for the policy list | Required | Not required |
| Non-interactive sign-ins | No | Yes, with the **Sign-in type** filter |
| Service principal sign-ins | Yes | No (see [Limitations](#limitations)) |
| Time range | Up to 90 days | Up to 90 days for ISOC customers, plus a custom start and end time |

---

## Contents

- [Prerequisites](#prerequisites)
- [Step 1: Download the workbook](#step-1-download-the-workbook)
- [Step 2: Create a new workbook in the Defender portal](#step-2-create-a-new-workbook-in-the-defender-portal)
- [Step 3: Paste in the workbook JSON](#step-3-paste-in-the-workbook-json)
- [Step 4: Save the workbook](#step-4-save-the-workbook)
- [Step 5: Validate the results](#step-5-validate-the-results)
- [Using the workbook](#using-the-workbook)
- [Limitations](#limitations)
- [Troubleshooting](#troubleshooting)
- [Managing the workbook](#managing-the-workbook)
- [References](#references)

---

## Prerequisites

Before you start, confirm that:

- [ ] **Your tenant is eligible for ISOC.** Workbooks that use Advanced Hunting as a data source require it. See [ISOC overview](https://learn.microsoft.com/en-us/defender-xdr/isoc-overview).
- [ ] **You can create workbooks.** You need the **Workbooks** Unified RBAC permission with **Manage** access, or the **Security Administrator** role.
- [ ] **You can see the data.** Workbook permissions don't grant access to the data itself. Anyone using the workbook needs access to the scopes and workloads behind `EntraIdSignInEvents`.
- [ ] **You have Microsoft Entra ID P2.** Microsoft's table reference lists P2 as a requirement to collect and view `EntraIdSignInEvents` data.

> **Quick check:** in the Defender portal, go to **Hunting** > **Advanced hunting** and run:
>
> ```kql
> EntraIdSignInEvents
> | where Timestamp > ago(1d)
> | take 10
> ```
>
> If this returns rows, the workbook will have data to show.

> ⚠️ Workbooks that use Advanced Hunting data are in **preview** in the Defender portal. Menu names and options may change.

---

## Step 1: Download the workbook

1. In this repository, open **`Conditional Access Insights - EntraIdSignInEvents.json`**.
2. Select **Raw** (or the **Copy raw file** button).
3. Copy **all** of the JSON to your clipboard, from the opening `{` to the closing `}`.

---

## Step 2: Create a new workbook in the Defender portal

1. Sign in to the [Microsoft Defender portal](https://security.microsoft.com/).
2. Go to **Workbooks**. Depending on your portal version, it may be under **Dashboards & reports** > **Workbooks** or **Microsoft Sentinel** > **Workbooks**.
3. Select **+ Add workbook**.
4. Select **Edit**.

---

## Step 3: Paste in the workbook JSON

1. On the editing toolbar, select **Advanced Editor**. It's the **`</>`** icon.
2. Make sure **Gallery Template** is selected as the template type.
3. Select all of the existing JSON in the editor and **delete it**.
4. **Paste** the JSON you copied in Step 1.
5. Select **Apply**.

The workbook reloads with the Conditional Access layout: a time range picker, a policy picker, result tiles, and breakdown charts.

> 💡 Every query in this workbook already uses **Advanced Hunting** as its data source, so you don't need to change the data source on each tile.

---

## Step 4: Save the workbook

1. Select **Done editing**.
2. Select **Save** (the 💾 icon).
3. Enter a title, for example: **Conditional Access Insights (EntraIdSignInEvents)**.
4. If you're asked where to save it, choose the **tenant level** or a specific **workspace**. If you don't get a choice, the workbook is saved at the tenant level.
5. Select **Save**.

To open it later, go to **Workbooks** > **My workbooks**, select the workbook, then select **View saved workbook**.

> Users with the **Workbooks** permission at **Reader** access, or the **Security Reader** role, can view saved workbooks. What each person sees still depends on their own data access.

---

## Step 5: Validate the results

Before you rely on the workbook (or retire the old one), compare the two:

1. Set **Time range** to **Last 24 hours**, **Conditional Access policy** to **All policies**, and **Sign-in type** to **Interactive**.
2. Open Microsoft's original workbook (if you still ingest `SigninLogs`) with the same time range.
3. Compare the **Total**, **Success**, **Failure**, and **Not applied** tiles. With **Data view** set to **users**, the numbers should be very close.
4. Pick one **report-only** policy and check that the tiles and breakdowns make sense for that policy.

> **Why the "sign-ins" view can show higher counts:** `EntraIdSignInEvents` sometimes logs more than one event for a single interactive sign-in, for example separate events for MFA steps. The **users** view counts each user once, so it isn't affected.

---

## Using the workbook

### Parameters

| Parameter | What it does |
|---|---|
| **Time range** | Presets from 1 hour to 90 days. Select **Custom time range** to set an exact start and end date and time, for example the window right after you changed a policy. |
| **Conditional Access policy** | **All policies** shows the overall CA status of each sign-in. Select a single policy to see that policy's result. Policies are labeled **(enabled)** or **(report-only)**. |
| **Sign-in type** | **Interactive** (default), **Non-interactive**, or **All user sign-ins**. |
| **User** | Exact UPN match, for example `user@contoso.com`. Default: **All users**. |
| **App** | Exact application display name match. Default: **All apps**. |
| **Data view** | Count distinct **users** or count **sign-ins**. |
| **Guide** | Shows or hides the instructions inside the workbook. |

> The policy list is built from sign-in data, so a policy only appears if it was evaluated during the selected time range. Disabled policies are left out.

### Testing a new policy (report-only workflow)

1. Create the Conditional Access policy in **report-only** mode.
2. Wait for sign-ins to happen. Then open the workbook and select the policy.
3. Select a result tile (**Success**, **Failure**, **User action required**, or **Not applied**) to filter the rest of the report.
4. On the **Breakdown** tab, use **Breakdown by** to check the impact by **Device state**, **Device platform**, **Client app**, **Sign-in risk**, **Sign-in type**, **Location**, **Application**, or **Error code**.
5. On the **Sign-in details** tab, find the specific users and sign-ins affected.
6. When the policy behaves as intended, switch it to **On**.

### Result definitions

| Result | Meaning |
|---|---|
| **Total** | Users or sign-ins in the time range. For a single policy, only those where the policy was evaluated. |
| **Success** | The policy granted access and its controls were satisfied. |
| **Failure** | The policy blocked access, or its controls weren't satisfied. |
| **User action required** | A report-only policy would have required user action (such as MFA or Terms of Use) if enabled. |
| **Not applied** | The sign-in didn't match the policy's assignments or conditions. |

---

## Limitations

- **No service principal tab.** `EntraIdSpnSignInEvents` has no Conditional Access columns, so this workbook can't report on CA for workload identities. For that, keep `AADServicePrincipalSignInLogs` and Microsoft's original workbook.
- **Error codes only.** `EntraIdSignInEvents` stores numeric error codes, not failure descriptions. Look codes up at [aka.ms/AADsigninsErrorCodes](https://aka.ms/AADsigninsErrorCodes).
- **Retention.** ISOC customers keep `EntraIdSignInEvents` for 90 days. Without ISOC, Advanced Hunting typically covers 30 days.
- **Advanced Hunting quotas.** Every tile is an Advanced Hunting query, and each tenant can only run so many calls per minute and so much CPU time per cycle. To stay under those limits, the workbook only runs the queries on the open tab and shows one breakdown at a time. **All user sign-ins** over long time ranges in large tenants still uses the most quota, so start with **Interactive** or a shorter range.

---

## Troubleshooting

| Symptom | Likely cause and fix |
|---|---|
| **Request failed with status code 429** | Your tenant hit its Advanced Hunting quota (number of calls or CPU time). Wait up to 15 minutes, then select **Refresh**. To use less quota, pick a shorter time range or **Interactive** sign-ins. Editing the workbook re-runs queries, so heavy editing sessions use quota too. |
| Tiles show **"You don't have access"** or an error | Your account lacks access to the data scope or workload. Workbook permissions alone aren't enough. |
| No data at all | Run the quick-check query in [Prerequisites](#prerequisites). If it returns nothing, check ISOC eligibility and Entra ID P2 licensing. |
| The policy you want isn't in the list | It wasn't evaluated during the time range, or it's disabled. Widen the time range. |
| **Advanced Editor** paste fails | Make sure you copied the **raw** JSON and replaced the editor's contents completely. |
| A tile shows **"Query failed"** | Open the tile in edit mode, select **Run query**, and check the error. Column names in `EntraIdSignInEvents` can change; compare with the [table reference](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-entraidsigninevents-table). |
| Counts are higher than the old workbook | Switch **Data view** to **users**. See [Step 5](#step-5-validate-the-results). |

---

## Managing the workbook

**Edit:** **Workbooks** > **My workbooks** > select the workbook > **View saved workbook** > **Edit**. Make your changes, select **Apply changes** for each section, then **Done editing** > **Save**.

**Refresh:** use **Refresh** on the toolbar, or turn on **Auto refresh** (5 minutes to 1 day). Auto refresh pauses while you're editing and turns off when you close the workbook.

**Update to a new version from this repo:** open the workbook, select **Edit** > **Advanced Editor**, replace the JSON with the new version, select **Apply**, then **Save**.

**Delete:** **Workbooks** > **My workbooks** > select the workbook > **Delete** > **Yes**.

> ⚠️ Deleting a workbook is permanent and can't be undone.

---

## References

- [Update workbooks to use Advanced Hunting data – Microsoft Learn](https://learn.microsoft.com/en-us/defender-xdr/siem-defender-workbooks)
- [EntraIdSignInEvents table – Microsoft Learn](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-entraidsigninevents-table)
- [ISOC overview – Microsoft Learn](https://learn.microsoft.com/en-us/defender-xdr/isoc-overview)
- [Original Conditional Access Insights and Reporting workbook – GitHub](https://github.com/microsoft/Application-Insights-Workbooks/blob/master/Workbooks/Azure%20Active%20Directory%20Conditional%20Access/Conditional%20Access%20Insights%20and%20Reporting/ConditionalAccessInsightsAndReporting.workbook)
- [SigninLogs vs. EntraIdSignInEvents: What You Gain and Lose with ISOC's Free Data – Guardians of Kings Landing](https://guardians-of-kings-landing.ghost.io/)

---

## Feedback

Found a bug, or have an idea for a new tile? Open an issue or a pull request. If you compare this workbook with the original in your own tenant, I'd love to hear how the numbers line up.

*Guardians of Kings Landing — [Blog](https://guardians-of-kings-landing.ghost.io/) · [YouTube](https://www.youtube.com/@kevin_p_villarreal)*
