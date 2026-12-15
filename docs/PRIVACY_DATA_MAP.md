# Privacy Data Map

**Status: Disclosure worksheet.** This is not a statement of actual collection. Complete it from the shipped app, SDK inventory, network inspection, and backend configuration before release.

| Data category | Why a browser may process it | Required disclosure |
|---|---|---|
| URLs and page content | Navigation and rendering | Local vs remote processing, retention, sync |
| Cookies and site storage | Website sessions | Storage scope, clearing, private-mode behavior |
| Search queries | Search-provider requests | Provider identity and provider policy |
| Bookmarks and history | User convenience | Storage, backup/sync, deletion |
| Download metadata/files | Download management | Destination, retention, access |
| Site permissions | Camera, microphone, location, notifications | Scope and revocation |
| Account identifiers/tokens | Optional account features | Backend, purpose, retention, deletion |
| Payment state | Optional paid features | Processor, verification, support |
| Diagnostics | Only if enabled | SDK, fields, purpose, retention, controls |

## Pre-release inventory
1. List every third-party SDK that can transmit data.
2. Inspect manifest permissions and runtime permission requests.
3. Record network endpoints and data sent to each.
4. Identify locally stored data and deletion mechanisms.
5. Document account deletion and subscription cancellation, if applicable.
6. Match store privacy declarations to actual behavior.
7. Publish a final policy with publisher identity, contact, effective date, and retention details.

Do not collect browsing history, page contents, credentials, or download contents for analytics without a clearly justified and disclosed user-facing purpose.
