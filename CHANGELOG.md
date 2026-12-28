# Changelog

## Build 0.9.30

- Registration, deposit and transport are asked only with a new resident's first fee.
- New layout for the message to the family: bank account first, then the resident's details and one line per payment.
- The Save button shows the month and the amounts.
- Clearer Top-up, Pindah duit and Add expense buttons.

## Build 0.9.29

- New page "Bayaran waris". The office records payments (fee, pocket money, registration, deposit, transport); the Owner ticks the ones that are in the bank. Everything else is posted by the database in one step. Needs the 0.9.29 SQL.
- Fees can be paid in parts. A month counts as paid when the full fee is in.
- Receipts with an automatic number (2027-0001). A wrong receipt is marked BATAL, never deleted.
- "Inform waris": ready WhatsApp message for each confirmed payment.
- Zakat by PA number: the bank list and the family's PA numbers are matched automatically, with approval periods and "Return (zakat received)".

## Build 0.9.28

- Categories follow the RPD cash book, in alphabetical order. "Pelatih" is now "Penghuni" (Laporan Kuning keeps the MAIS wording). Needs the 0.9.28 SQL.
- The Admin with Riqab access can add expenses and pick a category. The plus button opens the expense form. The Owner still approves.
- Discharge refunds are recorded separately: deposit, balance of the fee, pocket money.
- Transactions can carry a receipt/invoice/slip number and the payee or payer.
- Reports are for one account at a time: bank, Bank 2, or each petty cash. Top-ups show as one line.
- Bank 2 and "Pindah duit" for transfers between RPD accounts.
- Residents: extra next of kin, relationship, referring hospital, and a "Belum lengkap" list.
- New document type: Pengesahan Pemastautin.

## Build 0.9.27

- Staff and Admin expenses: "Paid from" has a third choice, Direct payment to merchant, for bills RPD pays straight to the shop.

## Build 0.9.26

- Resident documents: Borang Pendaftaran RPD is required; Borang Pendaftaran Riqab, IC, referral letter and OKU card if any.
- New admission: the document list (scan or choose a file) opens right after saving.

## Build 0.9.25

- Resident documents follow the RPD registration form: Borang Pendaftaran RPD, IC, referral letter and passport photo for everyone; OKU card if any; the two MAIS forms for Riqab. Needs the 0.9.25 SQL.

## Build 0.9.23

- Resident profile: documents (scan or choose a file) for every resident, for Owner and Admin. When a resident is marked as Riqab the same files show in the Riqab page.

## Build 0.9.22

- Resident profile: Riqab documents button (scan or choose a file) for Riqab residents.

## Build 0.9.21

- Approve: the Owner can correct the date of an expense, for example to the day a claim was paid back.

## Build 0.9.20

- Zakat: the Payment Advice (PA) is a number for each month, not a file. Warns when the same number was used before.

## Build 0.9.19

- Zakat documents (terms form, approval letter, Payment Advice slips) for zakat applicants. Needs the 0.9.19 SQL.
- Zakat smaller than the fee: the balance owed by the family is shown and can be recorded; a refund is never more than the zakat received by default.

## Build 0.9.18

- Admissions: Zakat button (Owner and Admin) for residents marked as zakat applicants. Records the zakat Cash In and the refund to the family for a month the next of kin paid first; shows when a refund is still owed.

## Build 0.9.17

- Documents: scan with the camera (corner crop, colour or black and white) or choose from Photos or Files, in Admissions and in the Riqab checklist.
- Tambah cepat reads payment notes such as 9/12_dis (December 2026 paid on 9 December).

## Build 0.9.16

- Residents: "Tambah cepat" (Owner) adds residents who were here before the app, one form each. Paste the WhatsApp message and the form fills itself. Deposit and December 2026 are marked paid without a Cash In.
- Admission date can be corrected. Notes show in the resident profile.

## Build 0.9.15

- Monthly fee can change from a chosen month. Earlier months keep the old fee; reminders, unpaid list, payment form, refund and Laporan Kuning use the fee of their own month. Fee history shows in the admission.
- Residents admitted before the app: the payment form starts at December 2026 (or the first month recorded), not at the admission month.
- Resident code removed from the screens (it was optional and unused).

## Build 0.9.14

- Admin expense form: Cash Out only, receipt required, no Save Draft (Admin has no Drafts page). Fees, deposits and pocket money are recorded as before.

## Build 0.9.13

- Admin Home: "New resident" always opens the resident form. For an Admin with a petty cash wallet it opened Add expense instead.

## Build 0.9.12

- Receipt scanner: colour (default) or black and white; the choice is remembered on the phone.

## Build 0.9.11

- Settings has a Manage section for the Owner (Categories, Trash, Drafts, Learned categories), because these pages had no link on a phone.

## Build 0.9.10

- Staff and Admin no longer choose a category; the Owner sets it when approving, with a suggestion from the description.
- Subcategories are saved in the database, so every phone sees the same list. Needs the 0.9.10 SQL.

## Build 0.9.9

- Receipts scanned in the app are shown inside the app; the PDF link stays for other files.

## Build 0.9.8 (security)

- Libraries are now stored with the app at fixed versions instead of loaded from an outside site: supabase-js 2.121.0, jsPDF 4.2.1 (was 2.5.2), SheetJS 0.18.5, ExcelJS 4.4.0, JSZip 3.10.1. Tesseract removed (not used).
- Content Security Policy: the app may only talk to its own site, its Supabase project and Google Fonts.

## Build 0.9.7

- Riqab document checklist (5 documents per resident) with upload, view and a list of what is missing. Files in Admission Details can be given a type. Needs the 0.9.7 SQL.

## Build 0.9.6

- Fee payments can carry a receipt number (optional, unique, next number suggested, can be added later). Laporan Kuning takes No Resit from the fee record. Needs the 0.9.6 SQL.

## Build 0.9.5 (includes 0.9.4)

- Laporan Kuning: Riqab DIP shows total, discharged after the 15th, discharged by the 15th; every grade of a discharged resident needs a comment; the MAIS due date is shown.

## Build 0.9.4

- Laporan Kuning (Word): table lines are set on every cell, so they also show in phone previews; table headings stay with their first row; part B says TIADA when empty.

## Build 0.9.3

- Laporan Kuning: separate stamp for the preparer and the operator; signature lines stay level in Word; a section title no longer separates from its table.

## Build 0.9.2 (includes 0.9.1)

- Riqab (part 2): monthly grades with tap buttons, copy from last month, and Laporan Kuning (the MAIS Word form, parts A to E) in Word and PDF, with optional signature and stamp. Needs the 0.9.1 SQL.
- Riqab registration number is automatic and locked; tap Ubah to change it.
- Home greets everyone by name.

## Build 0.9.0

- Riqab (part 1), for the Owner and approved users only: mark residents, extra details, monthly Senarai Maklumat in Excel and PDF. Needs the 0.9.0 SQL.
- Fix: iPhone no longer zooms in when typing in a form.

## Build 0.8.7

- Staff and Admin can edit or delete their own expense until the Owner approves it (rejected ones can be edited and sent again). Needs the 0.8.7 SQL functions.
- Approvals shown as cards. Approve/Reject stops if the sender changed or deleted the submission meanwhile.

## Build 0.8.6

- Fix: the X button on a scanned receipt page now removes that page.

## Build 0.8.5

- Scan receipt: camera photo is cropped, straightened, cleaned and saved as a PDF (several pages allowed). Receipt is required for Staff.
- Approvals: Owner can open the receipt before approving. Bigger Review button on Home.
- Category is no longer chosen automatically; a suggestion can be tapped.
- Reports: on the same day, money in is listed before money out, then by time recorded.
- Fix: the form is no longer cleared when returning to the app from the camera.
- Removed "prototype" wording.

## Build 0.8.4

- Home: new Admissions button for Owner; Admin's "Record fee" renamed Admissions.
- Residents page: Admissions button and Pending Refund box (tap to open the Admissions list filtered to pending refunds).

## Build 0.8.3

- Admission documents (photos and PDFs) now saved in Supabase private storage (bucket rpd-documents). Owner and Admin add, Owner removes, Auditor views.
- Admissions summary boxes tidied (Pending Refund spans the full row on phones).
- Note: Backup file does not include documents kept in Supabase.

## Build 0.8.2

- New Pending Refund box on Admissions (count and total RM; tap to list only those residents).
- Box "Pending" renamed Pending Admission.
- Removed the Belanja button from Duit poket (Duit masuk and Lebihan dipulangkan remain).

## Build 0.8.1

- Fix: deposit payment now follows the database order (deposit record first, status set by the database), so Record Deposit works.
- Fix: discharge with refund paid follows the same order.

## Build 0.8.0

- Residents, next of kin, admissions, deposits, refunds and monthly fees now saved in Supabase (Owner/Admin write, Auditor read, Staff no access).
- Deposit, fee and refund entries create real Cashbook entries (Admin entries wait for Owner approval).
- New pocket money ledger per resident (Duit masuk, Belanja, Lebihan dipulangkan). Duit masuk also records Cash In in the Bank book.
- Admission documents are still stored on this device only (next update).

## Build 0.7.5

- Settings: "Clear resident test data" button (owner, test use only).

## Build 0.7.4

- Paid from option label simplified.

## Build 0.7.3

- Paid from now defaults to Own money (claim back); petty cash is the second choice.

## Build 0.7.2

- Staff and Admin with a wallet can choose Petty cash or Own money (claim back) per expense.
- Approvals and details show Paid from.

## Build 0.7.1

- Settings: Change password (asks for the current password first, no email needed).
- Wallet "Book" button renamed to History.

## Build 0.7.0

- Petty cash wallets: Top-up with slip, Paid from, wallet balance and book, Excel sheet per wallet.
- Bank balance now excludes wallet spending and subtracts top-ups.
- Admin with a wallet can submit expenses (Pending).

## Build 0.6.4

- Removed the extra Take photo button; iPhone already offers Photo Library / Take Photo / Choose Files.

## Build 0.6.3

- Settings shows the app version and the signed-in user.

## Build 0.6.2

- Transaction details: "Add receipt" sits under Receipts and "Add transfer slip" under Transfer slip.

## Build 0.6.1

- Receipt upload: choose from Photos or Files, plus a separate "Take photo" button (iPhone no longer forces the camera).

## Build 0.6.0 — Database

- Transactions, receipts, transfer slips and categories are stored in Supabase.
- Staff: Add expense + receipt, My submissions (Pending / Approved / Rejected with reason).
- Owner: Approve (with optional transfer slip) or Reject (reason required); trash and restore sync to the database.
- Opening balance is stored on the main bank account.
- Storage panel (backup/restore) is Owner-only. Excel Buku Tunai has a Slip column.
- Residents, fees and deposits are still stored on this device only.

## Build 0.5.4

- Per-account setting profiles.can_download: when false, Reports export (CSV/Excel/PDF/Print), backup button and JSON backup are hidden/blocked.

## Build 0.5.3

- Viewer role (auditor): no Residents, no add/approve/trash pages, no backup/restore or connection settings, no Edit/Trash in History. Can view Home, History, Reports, receipts and download Excel/PDF.
- Edit/Trash in History shown to Owner only.

## Build 0.5.2

- Excel export: new "Buku Tunai" sheet (Cash In, Cash Out, running balance, opening/closing, receipt Ya/Tidak) replaces the Transactions sheet. Balance columns are hidden for accounts that cannot see the balance.

## Build 0.5.1

- Per-account setting (profiles.can_see_balance): accounts set to false do not see closing/opening balance on Home or the opening balance form in Settings.

## Build 0.5.0 — Login

- Sign-in with Supabase Auth; role (Owner/Admin/Staff/Viewer) is read from the profiles table.
- Forgot password and set-new-password screens.
- Role selector is locked while signed in; Sign out in Settings.
- Records are still stored on this device (not yet in the database).

## Build 0.4.20

- Phone number is kept for next of kin only.
- Edit resident details and monthly fee (Owner and Admin).
- Clearer fee flow: fee button only for active admissions; paid months are marked.
- Fee reminder opens WhatsApp directly, without leaving a blank page.

## Build 0.4.19

- Settings button now shows a profile icon (the old gear looked like a light-mode sun).

## Build 0.4.18 — Berry design and fee reminder

- New Berry look: header, bottom bar with centre + button, welcome heading, balance card, round shortcuts.
- Spending by category is now a donut chart.
- Unpaid fees card (Owner and Admin) with a WhatsApp reminder to next of kin; the message can be edited before sending.
- Admin: + opens Add Resident; Record fee shortcut.
- Stored data is unchanged.

## Build 0.4.7 — Refund visibility and payment completion

- Admission Details displays discharge date, current-month fee-paid selection, refund amount, refund status, amount still due, and refund payment details when present.
- Added a read-only Owner diagnostic that compares in-memory refund fields with the admission record persisted under the existing `rpd_bookkeeping_v2` localStorage key.
- Added Owner workflow to record a previously pending refund as paid.
- Captures actual refund payment date, method, optional reference, and notes.
- Creates one linked, posted Cash Out transaction under `REFUND (DISCAJ)` when a pending refund is paid.
- Blocks a second linked system-generated refund transaction for the same admission.
- Adds audit event `DEPOSIT_REFUND_PAID` for a later refund payment.
- Retains existing localStorage key to preserve current browser test data.
- Bumps service-worker cache to `rpd-hub-047`.

## Build 0.4.6

- Discharge asks whether the calculated refund has actually been paid.
- Paid refunds create a linked posted Cash Out transaction.
- Pending refunds are saved on the admission and do not affect Cashbook totals.
- Adds discharge/refund audit events.

## Build 0.4.5

- Modern SaaS visual refresh.
- Admissions summary by selected month.
- Report letterhead and improved print/PDF layout.
- Existing discharge refund rules retained.

## Build 0.4.4

- Resident Profile discharge action.
- 30-day discharge refund calculation.
- Expanded CSV, Excel, PDF, and print reporting.

## Build 0.4.8 — Reports and official letterhead correction

- Separated the exact RPD Hub app icon from the official letterhead logo.
- Reports preview, PDF and Print use the user-supplied official letterhead logo and only the approved company details.
- Fixed mobile Reports overflow caused by the letterhead image rendering at its natural dimensions.
- Improved iPhone report controls, metrics and transaction layout.
- PDF now repeats the official letterhead and transaction table headings across pages.
- Preserved the existing localStorage key and bumped the service-worker cache to `rpd-hub-048`.

## Build 0.4.9
- Corrected print stylesheet specificity so mobile transaction cards cannot leak into print output.
- Restored high-contrast tabular transaction layout, repeating column headers, and page-break-safe rows.
- Repeated official RPD letterhead on printed pages; retained the supplied approved logo files unchanged.
- Added thousands separators to PDF transaction amounts.
- Updated service-worker cache and PWA version; preserved application data key and workflows.

## Build 0.4.10 — iOS print flow and date input correction

- Removed fixed-position print letterhead overlay that caused content overlap in iOS print preview.
- Added an isolated, normal-flow A4 print document with explicit page groups, repeated letterhead and table headings.
- Strengthened iOS Reports date picker and select sizing with border-box constraints.
- Preserved original app/letterhead assets and localStorage key `rpd_bookkeeping_v2`.

## Build 0.4.11
- Admission diagnosis and multiple supporting documents; backup/restore includes documents.

## Build 0.4.12
- Deposit payment now creates a Cash In (category DEPOSIT). Earlier paid deposits can be recorded once from Admission Details.
- Service worker loads the newest files when online.

## Build 0.4.13
- Monthly fee payments create a Cash In (category YURAN PELATIH), once per month per admission. Deposit form can record the first month fee at the same time.

## Build 0.4.14
- Paid deposits of current admissions are recorded as Cash In automatically when the app opens.

## Build 0.4.15
- Category filled from everyday words; refund wording and records name the next of kin; date box, History, chart legend and PDF layout fixes.

## Build 0.4.16
- Coloured Dashboard cards (Fresh theme).

## Build 0.4.17
- Home Screen icon without the inner border and shadow.
