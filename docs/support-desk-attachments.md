# Support Desk: attachments not saved when creating a ticket

Status: **investigated 2026-10-29, root cause not yet confirmed, no code changed.**

## Report
Client attaches a file in Create Ticket (technoerp.vnccy.com/CSD/active-tickets), the ticket is created, but the ticket shows no attachment. No error shown.

## Flow
1. `attachment-picker` only stages files in the browser.
2. `CreateTicketComponent.TicketUpdate` calls `Ticket/ManageTicket`, reads `res.tickets[0].ticketId`, then `uploadStagedAttachments` posts each file to `attachment/Upload` (`MasterType=SupportTickets`).
3. `view-ticket` reads `attachment/GetByMaster/SupportTickets/{ticketId}`.

## Verified on PROD (database TTE_SupportDesk on AdvinProd01, read-only)
- `spd.ManageTicket_CRUD` already returns the created ticket (final `SELECT ... WHERE A.TicketId = @TicketId`, LEFT JOINs only).
- `ana.AttachmentMaster` and all `ana.AttachmentMaster_*` / `AttachmentAllowedExtension_ReadAll` procs exist; `.txt` (2 MB), `.jpg`, `.pdf` are allowed.
- Test ticket 29315 ("TEST", 2026-10-28 12:22:03) was created and has 0 attachments.
- All 19 attachment rows ever saved were added 90 s to 14 days after ticket creation (view page). **No attachment has ever been saved by the create-ticket flow.**
- Deployed front-end bundle (`747.*.js` chunk) contains the same `uploadStagedAttachments` code as the repo, so it is not an old build.

## Conclusion so far
DB, procs, allowed extensions and the deployed build are fine. The failure is between the browser and `attachment/Upload` in the create flow (no row is ever written). Not yet known whether the upload request is never sent (e.g. `attachmentPicker` ViewChild empty at submit) or is sent and fails.

## To confirm
DevTools > Network (Preserve log) while creating a ticket with a file: is there an `attachment/Upload` request, and its status? Also check the `ManageTicket` response has `tickets[0].ticketId`.

## Fix (applied in code 2026-10-29, NOT yet deployed or verified on PROD)
`create-ticket.component.ts/.html`: staged files are tracked via the picker's `(selectionChange)` (no `@ViewChild` read at submit); uploads run in a `forkJoin` (one failure doesn't cancel the others) and finish before the modal closes and the route reloads; upload errors are persistent toasts; double-submit guarded by `isSubmitting`.
Note: picking a file does not upload anything, so the client does not need to "wait" after choosing; uploads start on Submit.

## Deployed 2026-10-29
`ng build --configuration production` (API URL tte.ticket.vncconsultancy.com/API) copied to `C:\Sites\TechnoTech\SupportDesk.UI` on AdvinProd01 (IIS site `tte.ticket.vnccy.com`, also serves technoerp.vnccy.com); server `web.config` left untouched. Previous UI backed up to `C:\Sites\TechnoTech\BackUp_UI\UI_20261029_1213`; rollback = copy that folder back. Live site confirmed serving the new `main.adb123874670df01.js` / `747.582dcd4ad499845e.js`. Not yet verified with a real ticket + file. Old hashed chunks remain in the folder (harmless).
Note: `ng build` catches template errors that `tsc --noEmit` does not (Angular 16 has no spread in templates).

## Deploy / verify (steps)
Rebuild and deploy the Angular client, create a ticket with a file, then check `SELECT * FROM ana.AttachmentMaster WHERE MasterId = <new TicketId>` and the ticket's Attachments section.

## 2026-12-17: vncconsultancy.com expired, moved to technoerp.vnccy.com (deployed to AdvinProd01)
- Cause: `environment.prod.ts` hardcoded `apiURL` to `tte.ticket.vncconsultancy.com/API`; that domain expired (DNS sinkholed to 127.0.0.1), so every API call failed even when the UI was served from a vnccy.com proxy host. `apiURL` is the single source for all services (common, ticket, saleslead, attachment, server, both RTE upload paths).
- Code: `apiURL` is now `https://technoerp.vnccy.com/API` (PR GoreSumit/BaseTemplate#1, branch `Features/Sumit/ApiUrlTechnoErp_20261217`). Not changed: `AdvinWebsite/assets/js/email.js` still uses `api.common.vncconsultancy.com` (deliberately left).
- IIS on AdvinProd01: the `/API` app (`C:\Sites\TechnoTech\SupportDesk.API`) only existed under site `TechnoTech.SupportDesk`, whose bindings were the expired domain. The site `tte.ticket.vnccy.com` (same UI folder, no `/API`) served technoerp.vnccy.com, so `/API` was 404 there. Fix: moved the vnccy bindings (http 80 + https 443 `tte.ticket.vnccy.com`, https 443 `technoerp.vnccy.com`, same cert, SNI) onto `TechnoTech.SupportDesk`, keeping its vncconsultancy bindings. The `tte.ticket.vnccy.com` site now has no bindings. A hostname cannot be bound on two sites.
- Rollback: IIS config backup `pre_move_vnccy_bindings_20261217_1157` (`Restore-WebConfiguration`); UI backup `C:\Sites\TechnoTech\BackUp_UI\UI_20261217_1158`.
- Verified: new `main.93c7ecc5ba78f2a4.js` live on technoerp.vnccy.com, contains the new API host and no vncconsultancy; `POST /API/users/auth` returns 400 on empty body on both vnccy hosts, same as the old binding. Not tested with a real login/ticket.
- Open: no http 80 binding for `technoerp.vnccy.com` (it never had one).
