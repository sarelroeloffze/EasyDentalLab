# EasyDentalLab

Portable single-file dental laboratory invoicing application for South African dental labs.

## Standing Instructions (always follow)

- **After every code change**: update the relevant Help topic(s) in `HelpSection` to reflect the change.
- **After every code change**: update this CLAUDE.md file — add/update the feature in the appropriate section, fix any line numbers that shifted, and add a row to the Bug Fixes / Features table if applicable.
- **After every code change to desktop app**: publish a new GitHub Release with updated installers (Windows/macOS/Linux) so auto-updates work for existing users (see "Publishing a new release" in Common Tasks). Use `./publish-release.sh` for automated multi-platform builds.
- **After changes to update/maintenance procedures**: update MAINTENANCE-GUIDE.md with new steps, changed file paths, or modified workflows — this keeps the guide current for price updates, app releases, CSV handling, and troubleshooting.
- These four rules apply automatically — the user does not need to ask each time.

## 🎯 PROJECT STATUS (Updated 2026-12-03 - v3.0.98 Release)

### Current Version: Desktop App v3.0.98 (Production-Ready)
**Status:** ✅ **LIVE - AUTO-UPDATE FULLY WORKING** — v3.0.98 fixes descriptions defaulting to English on copy/convert and lang copying from original

### Completed Work
- ✅ **Phase 1: Critical Data Safety Fixes** (May 14-15, 2026)
  - Payments backup added (Payments.csv now written to backup folder)
  - Backup failure notifications (toast alerts on error)
  - Exit warning on pending backup (beforeunload handler)
  - Optional AES-256 backup encryption (Settings → Backup Security)
  - **Result:** Web version is now GDPR/POPIA compliant and production-ready

- ✅ **Phase 2: Desktop Compilation** (May 17, 2026 — completed in 1.5 hours)
  - Electron 28.3.3 project created in `EasyDentalLab-Desktop/`
  - File System Access API → Electron IPC + Node.js `fs` (complete rewrite)
  - CDN libraries → Local vendor files (React, Babel, jsPDF — 100% offline)
  - `main.js` (Node.js) + `preload.js` (IPC bridge) + `renderer/index.html` (React UI)
  - **Installers built:** Windows (76 MB), macOS ARM64 (90 MB), Linux ARM64 (100 MB)
  - **Result:** Standalone desktop app, no browser dependency, native file system access

- ✅ **v2.1.0 Update** (June 5, 2026)
  - Discount feature added (invoices + estimates, 0-100%, default 15%)
  - Fixed 16 tariff codes with malformed Afrikaans descriptions
  - Desktop installers rebuilt with latest features
  - **Result:** Feature parity between web v1.6 and desktop v2.1.0

- ✅ **v2.1.1 Update** (June 5, 2026)
  - Automatic version upgrade detection system
  - Yellow notification banner prompts users to update tariffs on app upgrade
  - Manual "Reload Default Tariffs" button in Settings
  - Eliminates localStorage cache issue when upgrading
  - **Result:** Users automatically get latest tariff data on upgrade

- ✅ **v2.1.2 Update** (June 5, 2026)
  - Fixed version display (sidebar now shows dynamic version, not hardcoded "v1.0")
  - Added Afrikaans description column to Tariffs table (makes Afrikaans descriptions visible/editable)
  - Fixed tariff code 9722 description split: English "Acrylic, per denture" / Afrikaans "Akriel, per gebit"
  - **Result:** UI polish fixes for better usability

- ✅ **v2.2.0 Update** (June 6, 2026)
  - Multi-PC sync with Dropbox (conflict detection, first-run restore wizard, sync setup guidance)
  - Auto-updater (electron-updater with GitHub Releases backend, silent background downloads)
  - Save-on-close (force flush before app quit, 2-second grace period)
  - In-app support (WhatsApp + email buttons in Settings)
  - Workflow improvements: auto-focus code input on form open, Down Arrow registers code+description before moving to next line
  - Desktop installers rebuilt with all v2.2.0 features
  - **Result:** Production-ready multi-PC desktop app with auto-update capability

- ✅ **v2.3.0 Update** (July 12, 2026)
  - **Multi-PC sync enhancements:** Folder-first data loading (backup folder = source of truth), safe folder selection prevents data loss
  - **Save as Macro:** Convert any invoice/estimate into reusable macro with one click (sparkles icon button)
  - **Download PDF button:** Direct PDF download (blue icon) separate from print button
  - **Bug fixes:** Modal click fix (only closes on overlay click), autocomplete dropdown positioning (below input), patient name made optional
  - **x64 build support:** Added `npm run dist:win-x64` script for Intel Windows PCs
  - **Result:** Enhanced multi-PC workflow + macro creation from existing work

- ✅ **v2.3.14-17 Auto-Update Fixes** (July 12, 2026)
  - **ROOT CAUSE FIXED:** `autoUpdater.logger.transports.file` crash preventing setupAutoUpdater() from running
  - **Timing fix:** Moved setupAutoUpdater() to `did-finish-load` event (was running before page loaded)
  - **Installer fix:** Changed NSIS to `oneClick: true` (prevents "cannot be closed" error during auto-install)
  - **Force quit:** Close all windows + `quitAndInstall(false, true)` for clean exit before update
  - **Diagnostic logging:** Main process logs relay to renderer console for debugging
  - **Result:** Auto-update now fully functional — blue download banner → green "Restart Now" → silent install → relaunch

- ✅ **v2.3.18 Update** (July 21, 2026)
  - **Windows focus bug fix:** Forms no longer close when clicking away and back (ALT+TAB to check prices)
  - **Root cause:** Windows treats click-to-activate as both focus AND click event; overlay click triggered close
  - **Solution:** 300ms grace period after window gains focus before overlay clicks close modals
  - **Result:** Estimate/invoice forms stay open when switching between apps

- ✅ **v2.3.19 Update** (July 21, 2026)
  - **Auto-update quit fix:** "Could not be closed" error during auto-update no longer occurs
  - **Root cause:** `window.close()` + `setImmediate()` didn't give enough time for windows to close before installer ran
  - **Solution:** Changed to `window.destroy()` (forceful) + 500ms delay before `quitAndInstall()`
  - **Result:** Clean quit and install without blocking errors

- ✅ **v2.3.20 Update** (July 21, 2026)
  - **Auto-update quit fix (final):** Bypassed `before-quit` handler that was blocking updates
  - **Root cause:** `before-quit` handler calls `event.preventDefault()` and waits 2s to flush data, blocking quit
  - **Solution:** Added `isUpdating` flag to skip `before-quit` handler during updates; immediate `quitAndInstall()` call
  - **Result:** Instant quit during updates, no more "could not be closed" errors

- ✅ **v2.3.21 Update** (July 21, 2026)
  - **Auto-update approach changed:** Use `app.exit(0)` instead of `quitAndInstall()`
  - **Root cause:** `quitAndInstall()` itself may be causing coordination issues with NSIS installer
  - **Solution:** Changed to `app.exit(0)` — forceful immediate exit; let `autoInstallOnAppQuit: true` handle installation
  - **Result:** Cleaner separation - app exits immediately, electron-updater handles install automatically

- ✅ **v2.3.22-23 Updates** (July 21, 2026)
  - **v2.3.22:** process.exit(0) + remove all event listeners (nuclear option)
  - **v2.3.23:** Back to basics - just quitAndInstall(true, true)
  - **Result:** Still showed "cannot be closed" error - quit code wasn't the issue

- ✅ **v2.3.24 Update** (July 21, 2026) — **FINAL FIX**
  - **Disabled oneClick installer:** Changed to regular NSIS with UI
  - **Root cause identified:** oneClick installer has race condition with app quit; background process still running when installer checks
  - **Solution:** `oneClick: false` - installer shows UI window, user clicks through, waits properly for app exit
  - **Recovery:** Users stuck on old versions need complete cleanup (registry + files) then fresh install
  - **Result:** Updates now show installer UI (not silent) but work reliably without "cannot be closed" errors

- ✅ **v2.3.25 Update** (July 21, 2026) — **TARIFFS.CSV SOURCE OF TRUTH**
  - **Tariffs.csv auto-sync:** App now reads Tariffs.csv on startup and overrides all other tariff sources
  - **Excel editing works:** Edit prices in Tariffs.csv (Excel), restart app → changes loaded automatically
  - **Multi-PC sync fixed:** Edit on PC1 → Tariffs.csv syncs via Dropbox → PC2 auto-loads on startup
  - **Embedded CSV updated:** Synced embedded tariff codes with current Tariffs.csv (341 codes)
  - **New functions:** `readTariffsFromFolder()` reads CSV; `loadDataFromFolder()` overrides tariffs
  - **Priority order:** Tariffs.csv (1st) → JSON backup (2nd) → localStorage (3rd) → embedded CSV (4th)
  - **Both versions:** Web app (EasyDentalLab.html) and Desktop app identical behavior
  - **Result:** Single source of truth for tariff prices; Excel edits work; multi-PC sync automatic

- ✅ **v2.3.26-30 Updates** (July 21-22, 2026) — **MULTIPLE AUTO-UPDATE FIX ATTEMPTS**
  - **v2.3.26:** Force window destruction + 1.5s delay + app.exit(0) — FAILED
  - **v2.3.27:** Increased to 5s delay, multiple kill retries, also kill electron.exe — FAILED
  - **v2.3.28:** Added NSIS-level process killing (customInit macro) — FAILED
  - **v2.3.29:** Used preInit macro (runs before NSIS checks anything) — FAILED
  - **v2.3.30:** Switched to oneClick=true installer (no uninstall, just overwrite) — FAILED
  - **Problem:** All attempts still showed "failed to uninstall old application files"

- ✅ **v2.3.31 Update** (July 22, 2026) — **NUCLEAR FIX - FINALLY WORKED**
  - **Solution:** Manual directory deletion before NSIS starts: `rmdir /S /Q %LOCALAPPDATA%\Programs\easydentallab`
  - **Strategy:** Kill processes → manually delete entire installation directory → install fresh into empty directory
  - **Result:** ✅ AUTO-UPDATE WORKS — no uninstall = no uninstall error
  - Desktop only

- ✅ **v2.3.32-33 Updates** (July 22, 2026) — **UPGRADE NOTIFICATION REMOVAL**
  - **v2.3.32:** Tried conditional notification (only show if no backup folder) — FAILED (timing issue)
  - **v2.3.33:** Removed upgrade notification entirely — since v2.3.25, Tariffs.csv loads automatically
  - **Result:** No more yellow "New tariff data available" banner on upgrades
  - Both versions

- ✅ **v2.3.34 Update** (July 22, 2026) — **AUTO-RESTART AFTER UPDATE**
  - **Problem:** v2.3.31-33 updated successfully but didn't restart app automatically
  - **Fix:** Added customInstall NSIS macro that launches app after installation
  - **Result:** Complete auto-update flow — click Restart Now → update → app relaunches automatically
  - Desktop only

- ✅ **v2.3.35 Update** (July 22, 2026) — **UI CLEANUP**
  - **Removed:** Debug "Check for Updates Now" button from Help section
  - **Reason:** Auto-update works reliably, checks automatically on startup, button was developer-only
  - **Result:** Cleaner Help section for end users
  - Desktop only

- ✅ **v2.3.36 Update** (July 23, 2026) — **UNSAVED CHANGES PROTECTION + ARROW KEY NAVIGATION**
  - **Unsaved changes protection:** All forms (Estimates, Invoices, Clients, Tariffs, Macros) now warn before closing with unsaved data
  - **Confirmation dialog:** Shows "You have unsaved changes. Discard changes and close?" when clicking overlay/X button
  - **Smart detection:** New forms check if any field has data; edit forms detect changes from original values
  - **Arrow key navigation:** Code dropdown supports ArrowDown/ArrowUp to navigate, Enter to confirm, Escape to close
  - **Auto-scroll:** Highlighted dropdown item stays visible during keyboard navigation
  - **Modal grace period:** Increased from 300ms to 1000ms for better click-to-focus behavior
  - **Result:** Prevents accidental data loss + faster Excel-like code selection workflow
  - Both versions

- ✅ **v2.3.37-40 Updates** (July 23-24, 2026) — **SORTABLE TABLES + SEQUENTIAL CODE DISPLAY**
  - **v2.3.37:** Added sortable columns (tri-state: ascending → descending → default) to all 5 pages (Invoices, Estimates, Clients, Tariffs, Macros); added bottom panels on Invoices/Estimates showing line items when row selected
  - **v2.3.38:** Fixed dropdown positioning (left:0, z-index:1000) and visibility
  - **v2.3.39:** Changed dropdown to show sequential codes using startsWith() with range display
  - **v2.3.40:** Improved sequential code display using >= comparison (5 before match, 45 after)
  - **Result:** Better data organization and code search, but dropdown still highlighted first item instead of matched code
  - Both versions

- ✅ **v2.3.41 Update** (July 24, 2026) — **DROPDOWN HIGHLIGHTS MATCHED CODE**
  - **Problem:** Code dropdown always highlighted first item in list, not the matched code user was typing
  - **Root cause:** Two places set hlIdx to 0 (onChange handler + useEffect on filtered.length change)
  - **Solution:** Modified filtered useMemo to return { items, matchIdx } with calculated match position; added useEffect to update hlIdx to matchIdx when query changes; removed conflicting hlIdx=0 resets
  - **Result:** As user types "9604", code "9604" (or closest >= "9604") is highlighted at position 5 in dropdown with context (5 codes before, 45 after); arrow keys fine-tune selection; Excel-like workflow minimizes input time
  - **REGRESSION:** Broke Down Arrow navigation - see v2.3.42 fix below
  - Both versions

- ✅ **v2.3.42 Update** (July 24, 2026) — **FIX DOWN ARROW NAVIGATION + REMOVE DUPLICATE BANNERS**
  - **Problem:** v2.3.41 broke Down Arrow navigation - would navigate in dropdown instead of confirming and adding new line; also had duplicate green restart banners
  - **Root cause:** Down Arrow handler checked `if (open)` to decide between navigating or confirming; dropdown stays open when typing, so it navigated instead of confirming
  - **Solution:** Changed Down Arrow to ALWAYS confirm highlighted code and add new line (removed conditional dropdown navigation); removed old updateBanner system (kept only updateStatus)
  - **Result:** Original fast workflow restored - type code, press Down Arrow, go to next line; single clean green banner when update ready; Up Arrow for fine-tuning selection before confirming
  - Both versions

- ✅ **v2.3.43 Update** (July 24, 2026) — **IMPROVE CODE DROPDOWN DISPLAY**
  - **Problem:** Code dropdown didn't show full code numbers (cut off); scrollbar required mouse interaction; display not clear enough
  - **Solution:** Increased width 360px→500px; made code numbers larger (14px) and bolder (700); hidden scrollbar via CSS (.code-dropdown::-webkit-scrollbar, scrollbarWidth:"none", msOverflowStyle:"none"); improved layout with flexbox (code + description left, price green/bold right); description truncates with ellipsis
  - **Result:** Full code numbers visible; keyboard-only navigation (Up/Down arrows, auto-scroll works without visible scrollbar); clearer, professional display
  - Both versions

- ✅ **v2.3.47 Update** (July 28, 2026) — **DISCOUNT SETTINGS NOW PRESERVED**
  - **Problem:** When copying an estimate/invoice or converting estimate to invoice, discount settings (discountEnabled + discountPercent) were reset to defaults instead of being preserved
  - **Solution:** Updated `toInvoice()`, `copyEstimate()`, and `copyInvoice()` to carry over `discountEnabled` and `discountPercent` fields in all 3 copy modes (all/patient/detail)
  - **Result:** Discount settings now preserved when duplicating or converting documents — less data re-entry for users
  - Both versions

- ✅ **v2.3.48 Update** (July 29, 2026) — **FIX CODE SELECTION + INPUT FREEZE BUGS**
  - **Problem 1:** When typing a code to navigate dropdown, then clicking a different code and pressing Down Arrow, it selected the typed code instead of the clicked code (stale hlIdx issue)
  - **Solution 1:** Modified Down Arrow handler to check if value is already set before using hlIdx; added `setHlIdx(idx)` to onMouseDown handler so clicks update hlIdx immediately
  - **Problem 2:** After using the app for a while, input fields (surname, name, etc.) became uneditable - clicking inside them did nothing
  - **Solution 2:** Reduced `windowJustFocused` grace period from 1000ms to 200ms - the long timeout was blocking legitimate clicks on form inputs
  - **Result:** Code selection now works correctly when clicking then pressing Down Arrow; form inputs remain editable throughout entire session
  - Both versions

- ✅ **v2.3.59 Update** (September 3, 2026) — **FIX CLICKED CODE NOT REGISTERING**
  - **Problem:** When typing a code (e.g., "9600") to navigate dropdown, then clicking a different code (e.g., "9602"), the typed code appeared on invoice instead of the clicked code
  - **Root cause:** Input's onChange handler called parent's onChange on every keystroke, setting item.code to typed value; when user clicked different code, onSelect was called but typed value had already been saved
  - **Solution:** Removed onChange call from input's onChange handler (line 1806/1821) — typing now only updates local query state; onSelect handles all code updates when user clicks or confirms; added blur handler to auto-select matching code if user types exact code and tabs away
  - **Result:** Clicking a code from dropdown now correctly registers that code on invoice/estimate, not the typed search query
  - Both versions

- ✅ **v2.3.60 Update** (September 25, 2026) — **FIX ARROW NAVIGATION DOUBLE-PICK BUG + IMPROVE KEYBOARD UX**
  - **Problem:** When navigating with arrow keys and pressing Enter (or Down Arrow), wrong code was selected due to double-pick race condition
  - **Root cause:** Enter and Down Arrow handlers called `pick()` twice — first using `filtered[hlIdx]` (arrow-navigated selection), then inside `confirmAndMoveToQty()` which recalculated `filtered` array after first pick updated parent state, causing `filtered[hlIdx]` in second pick to be a different code
  - **Solution:** Refactored to single-pick pattern: removed `confirmAndMoveToQty()` redundant picking; split into `moveToQtyField()` and `confirmAndAddLine()` helpers; Enter now picks once and moves to qty; Ctrl+Enter confirms and adds new line; ArrowDown navigates DOWN in dropdown when open (was missing — only ArrowUp worked); ArrowDown when closed confirms and adds line (legacy behavior preserved)
  - **Result:** Clean, predictable navigation — ArrowUp/ArrowDown navigate in dropdown, Enter confirms selection, Ctrl+Enter adds new line, each key picks exactly once (no race conditions)
  - **Help updated:** "Tips & Keyboard Shortcuts" section rewritten with complete keyboard navigation guide
  - Both versions

- ✅ **v3.0.32 Update** (September 29, 2026) — **RESTORE ALL MISSING FUNCTIONALITY TO NEW TYPESCRIPT VERSION**
  - **Problem:** New TypeScript version (`renderer-new/`) was incomplete — only had Edit buttons on Estimates and Invoices pages, missing 8+ action buttons per page
  - **Root cause:** App was upgraded to new React + TypeScript architecture but functionality was never ported from old single-file version
  - **Solution:** Complete port of all missing features:
    - Created `src/utils/document.ts` with print/PDF/WhatsApp functions (`buildDocumentHTML`, `printDocument`, `buildPDFBlob`, `savePDFDocument`, `whatsappDocument`)
    - Created `src/components/ui/CopyModal.tsx` with 3-mode copy (Copy All / Patient Only / Detail Only)
    - Updated `src/components/pages/Estimates.tsx` — added 8 action buttons per row: Print, Download PDF, WhatsApp, Convert to Invoice, Copy, Save as Macro, Edit, Delete
    - Updated `src/components/pages/Invoices.tsx` — added 9 action buttons per row: CLAIM/UNCLAIM, Print, Download PDF, WhatsApp, Toggle Paid, Copy, Save as Macro, Edit, Delete
    - Added `validUntil` field to Estimate type (was missing)
    - Added `.icon-btn` CSS styles for action button hover effects
  - **Result:** Complete feature parity restored — all functionality from old version now working in new TypeScript version
  - Desktop only

- ✅ **v3.0.33 Update** (September 29, 2026) — **FIX PDF GENERATION ERROR**
  - **Problem:** Clicking Download PDF button showed error "Could not create PDF: b.autoTable is not a function"
  - **Root cause:** jsPDF 4.2.1 was incompatible with jspdf-autotable 5.0.8 in renderer-new package.json
  - **Solution:** Updated to jsPDF 2.5.1 + jspdf-autotable 3.8.2 (matching versions from old working version)
  - **Result:** PDF generation now works correctly for Download PDF, WhatsApp sharing, and print functionality
  - Desktop only

- ✅ **v3.0.34 Update** (September 29, 2026) — **ALIGN PDF LAYOUT WITH OLD VERSION**
  - **Problem:** PDF layout used wrong field names — new TypeScript version had `fontSize`, `logoSize`, `footerMessage`, `confirmationMessage` but old version used more detailed fields
  - **Root cause:** Type definitions and initial data didn't match the old version's layout structure
  - **Solution:** 
    - Updated `LayoutSettings` interface in `types/index.ts` to match old version: `logoMaxHeight`, `businessFontSize`, `bodyFontSize`, `minItemRows`, `footerMsg1/2/3`, `confirmMsg1/2`
    - Updated `INITIAL_DATA` in `constants/initialData.ts` with correct default values from old version
    - Updated `utils/document.ts` to use correct field names throughout both HTML and PDF generation functions
    - Changed footer/confirmation messages from single fields to three footer lines + two confirmation lines
    - Changed minimum item rows from hardcoded 18 to configurable `L.minItemRows || 18`
  - **Result:** PDF layout now matches old version exactly — correct font sizes, logo size, footer messages, and row counts
  - Desktop only

- ✅ **v3.0.35 Update** (September 29, 2026) — **FIX PDF TABLE SPACING**
  - **Problem:** Patient/member details table was slightly overlapping with the document info table above it (that ends with "Page 1 of 1")
  - **Root cause:** Gap between ROW 1 and ROW 2 was only 3mm, but patient/member table started at `row2Y - 5`, resulting in overlap
  - **Solution:** Increased gap from 3mm to 8mm in `buildPDFBlob` function (line 287: `+ 3` → `+ 8`)
  - **Result:** Proper spacing between document info table and patient/member details table — no more overlap
  - Desktop only

- ✅ **v3.0.36 Update** (September 29, 2026) — **SORTABLE COLUMNS ON INVOICES & ESTIMATES**
  - **Problem:** Invoices and Estimates tables had no sorting functionality — couldn't sort by number, date, client, patient, or total
  - **Solution:**
    - Added sorting state (`sortBy`, `sortOrder`) to both Invoices and Estimates components
    - Implemented tri-state sorting: ascending → descending → default (click column header to cycle)
    - Created `handleSort()` function and `sortedInvoices`/`sortedEstimates` memoized arrays
    - Updated table headers to be clickable with visual indicators (↕ ↑ ↓)
    - Sorting works on: No., Date, Client, Patient, Total (Status also on Invoices)
  - **Result:** Users can now click column headings to sort tables — essential for finding invoices/estimates quickly
  - Desktop only

- ✅ **v3.0.37 Update** (September 29, 2026) — **SIMPLIFY SORTING TO 2-STATE TOGGLE**
  - **Problem:** Tri-state sorting (asc → desc → default) was unnecessary — users only need ascending/descending toggle
  - **Solution:** Changed `handleSort()` to toggle between ascending and descending only (removed null/default state)
  - **Result:** Simpler UX — first click = ascending (↑), second click = descending (↓), third click = ascending again
  - Desktop only

- ✅ **v3.0.38 Update** (September 30, 2026) — **CLICKABLE ESTIMATE REFERENCES ON INVOICES**
  - **Problem:** When viewing invoices, the estimate reference badge (e.g., "Est #123") was static text — users couldn't view the original estimate
  - **Solution:**
    - Created new `EstimateViewer` component (`src/components/ui/EstimateViewer.tsx`) — read-only display of estimate with Print/PDF/WhatsApp buttons
    - Made estimate reference badge clickable on Invoices page with hover effect (purple → brighter purple on hover)
    - Added `viewingEstimate` state and `handleViewEstimate()` function to Invoices page
    - Auto-cleanup: when deleting an estimate, all invoices with `estimateRef === estimateNumber` now set `estimateRef = null` (prevents orphaned links)
  - **Result:** Users can now click "Est #123" badge to view original estimate in read-only modal with all action buttons; deleted estimates automatically clean up references
  - Desktop only

- ✅ **v3.0.39 Update** (September 30, 2026) — **COMPLETE HELP SECTION RESTORATION**
  - **Problem:** New TypeScript version (`renderer-new/`) had no Help section — critical user documentation missing
  - **Solution:**
    - Created comprehensive `HelpSection` component (`src/components/ui/HelpSection.tsx`) with all 16 accordion-style topics from old version
    - Updated Help content for new architecture: keyboard shortcuts reflect v2.3.60 changes (ArrowDown navigates in dropdown when open, Ctrl+Enter adds new line); discount feature mentions preservation when copying/converting (v2.3.47+); invoice status badges include "partial" status
    - Topics cover: Getting Started, Dashboard, Invoices, Estimates, Direct Claiming, Dentist/Practice, Tariffs, Macros, Backup, Printing/PDF/WhatsApp, Month-End, VAT, Numbering, Accounting Export, Tips & Keyboard Shortcuts, Dark Mode
    - Integrated Help section at bottom of Settings page (matches old version layout)
    - Exported from `src/components/ui/index.ts` for reusability
  - **Result:** Complete user documentation now accessible in Settings; all features explained with step-by-step instructions; accordion UI allows quick topic navigation
  - Desktop only

- ✅ **v3.0.40 Update** (October 1, 2026) — **AUTO-BLANK-LINE FIX + COMPLETE PAYMENT SYSTEM**
  - **Code Entry Fix:**
    - **Problem:** After entering code + clicking qty field, no blank row available for next code entry; users had to manually click "Custom" or "From Tariff" button between codes
    - **Solution:** Added auto-blank-line feature to `LineItemEditor.tsx` — automatically creates new blank row whenever all current rows have codes filled
    - **Result:** Seamless code entry workflow — type code → select → enter qty → new blank row appears automatically → continue entering codes
  - **Payment System (Complete Implementation):**
    - Created `src/utils/payments.ts` with helper functions: `getInvoiceAmountPaid`, `getInvoiceBalance`, `getInvoiceDisplayStatus`, `getClientCredit`, `getClientAging`, `getClientOutstandingInvoices`, `formatCurrency`
    - Created `src/components/ui/PaymentModal.tsx` — full payment recording modal with manual/auto allocation to invoices (oldest-first), over-allocation validation, receipt method selection (Print/WhatsApp/Both), edit mode support
    - Updated `src/utils/documents.ts` with statement and receipt generation: `buildStatementHTML`, `printStatement`, `whatsappStatement`, `buildReceiptHTML`, `printReceipt`, `whatsappReceipt`
    - Completely rewrote `src/components/pages/Clients.tsx` — added age analysis columns (Current 0-30 days, 30 Days 31-60 days, 60+ Days), + Payment button, credit badge display, Print/WhatsApp statement buttons (conditional based on settings), expandable payment history panel per client, re-print/re-send receipts from history, edit payments from history
  - **Result:** Full payment tracking system operational — record payments with auto-allocation, generate statements/receipts (print + WhatsApp), view age analysis per client, track credit balances, manage payment history
  - Desktop only

- ✅ **v3.0.41 Update** (October 1, 2026) — **KEYBOARD NAVIGATION COMPLETION**
  - **Problem:** After entering quantity, pressing Enter or ArrowDown didn't move to next line — users stuck in qty field, couldn't continue data entry without clicking
  - **Solution:** Added `onKeyDown` handlers to qty, description, and price input fields in `LineItemEditor.tsx` — all fields now detect Enter/ArrowDown and move focus to next row's code field
  - **Complete Excel-like workflow:** Type code → Enter → qty field → type quantity → Enter/ArrowDown → next row's code field → auto-blank-line ensures row exists → seamless data entry without mouse
  - **Result:** Keyboard navigation fully functional — combined with v3.0.40's auto-blank-line, creates complete Excel-like data entry experience
  - Desktop only

- ✅ **v3.0.42 Update** (October 1, 2026) — **HELP SECTION RELOCATED TO TOP MENU**
  - **Change:** Moved Help section from bottom of Settings page to dedicated **❓ Help button** in top-right corner (next to dark mode toggle)
  - **Implementation:** Created new `Help.tsx` page component; added Help button to top bar in `App.tsx`; removed `HelpSection` from Settings page
  - **Result:** Better visibility for Help documentation; cleaner Settings page; full-page display with all 16 accordion topics; easier access via always-visible button
  - Desktop only

- ✅ **v3.0.43 Update** (October 1, 2026) — **NATIVE APPLICATION MENU WITH HELP**
  - **Change:** Added native application menu bar (File/Edit/View/Window/Help); Help section now accessible via Help → "Help & Documentation" menu item
  - **Implementation:** Created menu template in `main.js` with all standard menus; added `onOpenHelp` IPC event in `preload.js`; added `useEffect` listener in `App.tsx` to handle menu clicks; removed ❓ Help button from top bar
  - **Menus added:** File (Quit), Edit (Undo/Redo/Cut/Copy/Paste/Select All), View (Reload/Zoom/Fullscreen), Window (Minimize/Close), Help (Help & Documentation)
  - **Result:** Professional native menu bar; Help accessible via standard Help menu location; follows OS conventions for application menus
  - Desktop only

- ✅ **v3.0.44 Update** (October 1, 2026) — **SHOW ALL TARIFFS**
  - **Problem:** Tariffs page only displayed 50 of 364 tariffs — no way to see remaining codes without manually scrolling past limit
  - **Root cause:** `.slice(0, 50)` hardcoded limit in `Tariffs.tsx` line 152; "Showing 50 of {total} tariffs" message implied pagination that didn't exist
  - **Solution:** Removed `.slice(0, 50)` limit; removed "Showing 50 of..." message (lines 186-190); all 364 tariffs now render in single table
  - **Result:** Complete tariff list visible — users can scroll through all codes, search/filter works on full dataset, no artificial display limit
  - Desktop only

- ✅ **v3.0.45 Update** (October 12, 2026) — **FIX DOWN ARROW NAVIGATION BUGS + MACROS DISPLAY**
  - **Problem 1:** After selecting a code, pressing Down Arrow created an extra empty line instead of moving to the qty field
  - **Root cause 1:** CodeInput Down Arrow handler checked `else if (filtered.length > 0)` when dropdown closed and called `confirmAndAddLine()`, which added a new line even though code was already selected
  - **Solution 1:** Changed Down Arrow behavior when dropdown closed — if code already selected (`value && value.trim()`), move to qty field via `moveToQtyField()` instead of adding new line
  - **Problem 2:** After entering a code and moving to qty field, pressing Down Arrow did nothing (stuck) if no next row existed yet
  - **Root cause 2:** LineItemEditor's qty/description/price field Down Arrow handlers only moved to next row `if (nextRow)` — if auto-blank-line `useEffect` hadn't run yet, no next row existed
  - **Solution 2:** Updated all three field handlers to check if next row exists; if not, call `addBlank()` and wait 10ms for React render before moving focus
  - **Problem 3:** Macros page only displayed codes (e.g., "9600, 9602") without descriptions, unlike Invoices/Estimates which show full details
  - **Solution 3:** Updated Macros.tsx to display each code on its own line with code (monospace/bold/blue), description (looked up from tariffs), and quantity (×N)
  - **Problem 4:** MacroForm (edit/create form) only had Code and Qty columns, no Description column to verify codes being entered
  - **Solution 4:** Added Description column to MacroForm table that auto-fills from tariffs when valid code is entered; shows "Code not found" if invalid
  - **Result:** Complete Down Arrow navigation flow now works — select code → Down Arrow → qty field → Down Arrow → next line (auto-created if needed); fast Excel-like data entry workflow; Macros page and MacroForm now show Code, Description, and Qty for all tariff codes (matching Invoices/Estimates layout)
  - **Help updated:** Updated "Line Item Entry Shortcuts" to reflect corrected Down Arrow behavior
  - Desktop only

- ✅ **v3.0.46 Update** (October 13, 2026) — **FIX KEYBOARD NAVIGATION RACE CONDITIONS**
  - **Problem:** Keyboard navigation unpredictable — sometimes got stuck and couldn't move to next line, sometimes Down Arrow created extra blank lines, inconsistent behavior across different fields
  - **Root cause:** Multiple systems racing to create blank lines: (1) auto-blank-line useEffect triggered on every items change, (2) CodeInput Down Arrow called confirmAndAddLine() which manually added lines, (3) description/price fields also tried to create blanks, (4) all racing against each other with async timeouts creating unpredictable state
  - **Solution:** Complete simplification — removed auto-blank-line useEffect entirely; CodeInput Down Arrow now just confirms selection and moves to qty (no line creation); description/price/qty fields only move to next row if exists (no line creation); **Ctrl+Enter is now the ONLY keyboard shortcut to add new lines**; users can also click "Custom" or "From Tariff" buttons
  - **Result:** Predictable, race-condition-free navigation — type code → Down Arrow → qty field → Down Arrow → next row (if exists) OR Ctrl+Enter to create new line → type next code; no more stuck fields, no more duplicate blank lines, full user control over when lines are added
  - Desktop only

- ✅ **v3.0.47 Update** (October 13, 2026) — **FIX VERSION DISPLAY (CRITICAL)**
  - **Problem:** App showed v3.0.44 even after updates — version stuck, wouldn't change
  - **Root cause:** TypeScript renderer code wasn't being built before packaging — electron-builder packaged old `dist/` folder, APP_VERSION changes in source never made it to production
  - **Solution:** Added proper build process — now runs `npm run build` in renderer-new (TypeScript → JavaScript) BEFORE electron-builder; updated both package.json files; removed unused useEffect import
  - **Result:** Version displays correctly in app (shows v3.0.47); all future updates will show correct version
  - Desktop only

- ✅ **v3.0.48 Update** (October 13, 2026) — **FIX MACRO FORM CODE ENTRY**
  - **Problem:** Macro form used plain text input for codes — no autocomplete dropdown, had to manually type exact code numbers, no way to search
  - **Root cause:** MacroForm component used plain `<input type="text">` instead of CodeInput component
  - **Solution:** Replaced plain text input with CodeInput component (same as invoices/estimates); added Enter key handler on qty field to add new code line
  - **Result:** Macro form now has autocomplete dropdown (type to search, arrow keys navigate, Enter selects); consistent UX across all forms; easier macro creation
  - Desktop only

- ✅ **v3.0.49 Update** (October 13, 2026) — **FIX DOWN ARROW NAVIGATION ON LAST ROW**
  - **Problem:** When on last row, pressing Down Arrow did nothing — users felt "stuck", couldn't add new line to enter next code
  - **Root cause:** v3.0.46 removed too much — lost the last-row line creation behavior users expected
  - **Solution:** Restored smart line creation only when Down Arrow pressed on last row (qty/description/price fields); only triggers on explicit user action (no automatic race conditions)
  - **Result:** Natural workflow restored — enter data → Down Arrow → new line appears + code field focused; no more feeling stuck
  - Desktop only

- ✅ **v3.0.50 Update** (October 15, 2026) — **DEFAULT DATE SORTING (NEWEST FIRST)**
  - **Problem:** Invoices and Estimates opened unsorted, newest entries appeared at bottom requiring manual sorting or scrolling to find recent work
  - **Solution:** Changed default sort to date descending (newest on top) with secondary sort by creation order (invoice/estimate number descending) when dates are equal
  - **Implementation:** Updated `Invoices.tsx` and `Estimates.tsx` — changed initial `sortBy` state from `null` to `'date'` and `sortOrder` from `null` to `'desc'`; added secondary tiebreaker `return b.number - a.number` in sort comparator
  - **Result:** When opening Invoices or Estimates page, newest entries appear on top by default; same-date entries ordered by creation time (newest first); users can still manually sort by any column
  - Desktop only

- ✅ **v3.0.51 Update** (October 15, 2026) — **HOURLY AUTOMATIC UPDATE CHECKS (CRITICAL FIX)**
  - **Problem:** Auto-update only checked on app startup; if app stayed open when update was published, users wouldn't receive updates until manual restart; unacceptable for non-technical dental lab users who leave app running for days
  - **Root cause:** `setupAutoUpdater()` in main.js only called `checkForUpdates()` once on startup (5-second delay); no periodic checks during app session
  - **Solution:** Added automatic hourly update checks using `setInterval(checkForUpdatesNow, 3600000)` in main.js; refactored update check logic into reusable `checkForUpdatesNow()` helper function; checks run every hour (1 hour = 3600000ms) while app is running
  - **Result:** Updates are now detected automatically even if app runs continuously for days; no manual intervention ever required; blue download banner appears within 1 hour of new release; seamless for non-technical users
  - **CRITICAL:** This fix ensures dental labs receive updates automatically without requiring computer skills or manual downloads
  - Desktop only

- ✅ **v3.0.52 Update** (October 17, 2026) — **LAB SLIP NUMBER FIELD (SYNERGY FEATURE #1)**
  - **Feature:** Added Lab Slip Number field to track dentist's lab slip numbers on invoices and estimates
  - **Implementation:**
    - Added `labSlipNumber?: string` to Invoice and Estimate type definitions
    - Added input field to InvoiceForm and EstimateForm (after client selection, before patient details)
    - Added "Lab Slip" column to Invoices and Estimates tables (between No. and Date columns)
    - Added to print HTML and PDF output with bilingual label: "Lab Slip / Lab Strokie"
    - Updated toInvoice() conversion to carry over lab slip number from estimate
  - **UI:** Optional text field with placeholder "e.g. LS-12345"
  - **Backward compatible:** Optional field with empty string default; existing invoices/estimates show blank lab slip
  - **Files modified:** types/index.ts, InvoiceForm.tsx, EstimateForm.tsx, Invoices.tsx, Estimates.tsx, document.ts, initialData.ts
  - **Migration:** None needed (optional field)
  - **First feature from Synergy migration plan** (11 features total)
  - Desktop only

- ✅ **v3.0.53 Update** (October 17, 2026) — **UX FIXES (LAB SLIP, MACROS, TITLES)**
  - **Fix 1 - Lab Slip placeholder:** Changed from "e.g. LS-12345" to "e.g. 12345" (number-only format, no prefix)
  - **Fix 2 - Macro empty line:** Fixed macro pulling creating empty first line when adding codes from macros (LineItemEditor now filters out empty lines before consolidating)
  - **Fix 3 - Afrikaans titles:** Added Afrikaans titles to patient title dropdown: Mnr (Meneer), Mev (Mevrou), Me (Mejuffrou) — appear below English titles
  - **Files modified:** InvoiceForm.tsx, EstimateForm.tsx (placeholder + titles), LineItemEditor.tsx (macro filter), initialData.ts (version)
  - **Result:** Better UX for bilingual South African users; cleaner macro workflow; correct number-only lab slip format
  - Desktop only

- ✅ **v3.0.54 Update** (October 17, 2026) — **AFRIKAANS DROPDOWN SUPPORT + MEDICAL AIDS PAGE**
  - **Fix 1 - Mej title:** Added "Mej" (Miss in Afrikaans) to patient title dropdown (InvoiceForm + EstimateForm)
  - **Fix 2 - Afrikaans code dropdown:** Code autocomplete dropdown now shows Afrikaans descriptions when Afrikaans language is selected (CodeInput accepts `lang` prop, uses `descForLang()` helper)
  - **Fix 3 - Macro blank line:** Adding a macro now automatically creates blank line at end for easy code continuation (LineItemEditor)
  - **Feature - Medical Aids page:** New management page (💊 icon in nav) with add/edit/delete/search functionality; medical aids now editable via UI instead of CSV file only
  - **Files modified:** InvoiceForm.tsx, EstimateForm.tsx (Mej title), CodeInput.tsx (lang prop + descForLang), LineItemEditor.tsx (lang prop + blank line), MedicalAids.tsx (new), App.tsx (route), initialData.ts (NAV + version), pages/index.ts (export)
  - **Result:** Full Afrikaans support in code entry workflow; easy medical aid management; better UX for adding codes after macros
  - Desktop only

- ✅ **v3.0.55 Update** (October 17, 2026) — **MEDICAL AIDS FIX + PLANS + CSV SUPPORT**
  - **Fix 1 - Edit function:** Fixed stable IDs issue - edit now works correctly (IDs no longer regenerated on every render)
  - **Feature 1 - Plans hierarchy:** Medical aids can now have multiple plans under each main medical aid (e.g., Discovery Health → KeyCare Plus, Classic Smart, Executive)
  - **Feature 2 - CSV support:** MedicalAids.csv file with format "MedicalAid,Plan" for easy Excel editing (like Tariffs.csv)
  - **Feature 3 - Dropdown format:** Medical aid dropdown shows "Medical Aid - Plan" format when plans exist (e.g., "Discovery Health - KeyCare Plus")
  - **UI enhancement:** Expandable/collapsible plans in Medical Aids page (click arrow to expand/collapse); plan count badge
  - **Files modified:** MedicalAids.tsx (complete rewrite), csv.ts (parseMedicalAidsCSV + buildMedicalAidsCSV), InvoiceForm.tsx, EstimateForm.tsx (flatMap plans to options)
  - **Result:** Full medical aid management with plans; Excel-editable CSV file; backward compatible with legacy string format
  - Desktop only

- ✅ **v3.0.56 Update** (October 17, 2026) — **PHASE 1 COMPLETE: SEARCH/FILTER + 5-COLUMN AGE ANALYSIS**
  - **Feature 1 - Search & Filter System:** Critical for managing 10,000+ invoices, huge usability improvement
    - **Invoices page:** Search by patient, dentist, invoice#, lab slip, amount; filter by date range, dentist dropdown, status (paid/unpaid/partial)
    - **Estimates page:** Search by patient, dentist, estimate#, lab slip, amount; filter by date range, dentist dropdown
    - **Clients page:** Search by name, practice, email, phone
    - All pages show live result counts with clear buttons
  - **Feature 2 - 5-Column Age Analysis:** Better cash flow tracking with detailed aging buckets
    - Changed from 3 columns (Current/30/60+) to 5 detailed columns:
      - Current (0-30 days)
      - 30 Days (31-60 days)
      - 60 Days (61-90 days) - RED 🔴
      - 90 Days (91-120 days) - RED 🔴
      - 120+ Days - RED 🔴
    - Overdue amounts (60+ days) highlighted in red for urgent visibility
    - Updated Clients table and statement printing (HTML)
  - **Files modified:** payments.ts (getClientAging returns 5 buckets), Clients.tsx (5-column table + red styling), documents.ts (5 aging rows in statement), Invoices.tsx (search/filter logic), Estimates.tsx (search/filter logic)
  - **Result:** Complete Phase 1 of Synergy migration plan — Lab Slip Number + Search/Filter + 5-Column Age Analysis all delivered
  - Desktop only

- ✅ **v3.0.57 Update** (October 17, 2026) — **MEDICAL AIDS FIXES + CSV BACKUP SYSTEM**
  - **Fix 1 - Edit function:** Fixed critical bug where editing medical aids didn't save changes (was using local normalized variable instead of prev.medicalAids state)
  - **Fix 2 - Delete function:** Same fix - now properly saves deletions to state
  - **Fix 3 - Type definitions:** Updated MedicalAid interface to include id, name, and plans[] structure; added MedicalAidPlan interface
  - **Fix 4 - Plans visibility:** Plans now properly visible in invoice/estimate dropdowns in "Medical Aid - Plan" format (e.g., "Discovery Health - KeyCare Plus")
  - **Feature 1 - CSV Backup System:** Implemented complete auto-backup system
    - Created useBackup hook - auto-backs up all CSVs 2 seconds after data changes
    - Writes: Clients.csv, Tariffs.csv, Macros.csv, Payments.csv, **MedicalAids.csv**, EasyDentalLab-backup.json
    - Desktop-only (uses Electron IPC)
    - Integrated into useData hook - runs automatically
    - Warns user if backup pending on window close
  - **Feature 2 - Manual Backup:** Fixed AutoBackupCard "Save Now" button to actually write CSV files (was placeholder timeout)
  - **MedicalAids.csv Format:** One row per plan; medical aids without plans get one row with empty plan field
  - **Files modified:** MedicalAids.tsx (fixed edit/delete), types/index.ts (added MedicalAidPlan + updated MedicalAid), useBackup.ts (new hook), useData.ts (integrated useBackup), AutoBackupCard.tsx (implemented CSV writing)
  - **Result:** Medical Aids fully functional; CSV backup system operational for all data types; Excel-editable MedicalAids.csv like Tariffs.csv
  - Desktop only

- ✅ **v3.0.58 Update** (October 17, 2026) — **FIX MEDICAL AIDS EDIT (ROOT CAUSE)**
  - **CRITICAL BUG FIXED:** Medical Aids edit button didn't work - clicking Edit → making changes → Save did nothing
  - **Root cause:** `genId()` was regenerating random IDs on every component render
    - User clicked Edit button → component re-rendered → all medical aids got NEW random IDs
    - When user clicked Save, `editing.id` (from previous render) never matched `m.id` (from current render)
    - The `.map(m => m.id === editing.id ? {...} : m)` always returned false → no update happened
  - **Solution:** Three-part fix:
    1. **One-time migration via useEffect** - converts old data to new structure with STABLE IDs (based on name + timestamp + index, NOT random)
    2. **Removed redundant normalization** - no more `genId()` calls on every render
    3. **Simplified save/delete** - just use the migrated data directly from state
  - **Files modified:** MedicalAids.tsx (complete rewrite of ID handling)
  - **Migration safety:** useEffect runs once, checks if data needs migration, converts legacy strings to {id, name, plans: []} objects, sets `migrated` flag
  - **Result:** Edit, delete, and plans display now work correctly; stable IDs prevent render-cycle bugs
  - Desktop only

- ✅ **v3.0.60 Update** (October 24, 2026) — **FIX MEDICAL AIDS BLANK SCREEN + BILINGUAL HELP**
  - **CRITICAL BUG FIXED:** Medical Aids page showed blank screen, couldn't navigate back to dashboard
  - **Root cause:** TypeScript build was failing due to unused imports in MedicalAidRates.tsx (MedicalAid, Tariff, MedicalAidTariff); failed build meant old/broken JavaScript was served, causing blank screen
  - **Solution:** Removed unused type imports from MedicalAidRates.tsx line 2; build now succeeds
  - **Bilingual Help System:** Complete Afrikaans translation added to all 16 help topics
    - Created external content file: `src/constants/helpContent.tsx` with HelpTopic interface
    - Refactored HelpSection to lightweight UI component (~110 lines)
    - Added language toggle (English/Afrikaans) with localStorage persistence (key: 'edl_help_lang')
    - Helper components (H, P, UL, OL) for consistent formatting
    - All topics now have full bilingual content: Getting Started, Dashboard, Invoices, Medical Aid Rates, Tariffs, Backup, Tips, Estimates, Direct Claiming, Clients, Macros, Printing, Month-End, VAT, Numbering, Dark Mode
  - **Files modified:** MedicalAidRates.tsx (import fix), HelpSection.tsx (refactor), helpContent.tsx (created), initialData.ts (version bump)
  - **Result:** Medical Aids page now loads correctly; users can manage medical aids/plans; complete bilingual help system for South African users
  - Desktop only

- ✅ **v3.0.61 Update** (October 24, 2026) — **FIX MEDICAL AIDS RUNTIME CRASH (COMPLETE FIX)**
  - **CRITICAL BUG FIXED:** Medical Aids page crashed with "Cannot read properties of undefined (reading 'localeCompare')" - entire app went blank, sidebar disappeared
  - **Root cause:** Sort function on line 88 called `a.name.localeCompare(b.name)` without null guards; medical aids with undefined names (from migration or old data) crashed the sort, unmounting entire React app
  - **Solution:** Added null coalescing guards throughout MedicalAids.tsx:
    1. **Migration fix** (lines 60-76): Ensures `name` is always a string, never undefined or object; converts non-string values to `'Unnamed Medical Aid'`
    2. **Sort fix** (line 92): Changed to `(a.name ?? '').localeCompare(b.name ?? '')` - handles undefined names safely
    3. **Filter fix** (lines 87-88): Added null guards to both medical aid and plan name checks
    4. **Edit fix** (line 115): Changed `setFormName(aid.name)` to `setFormName(aid.name || '')` - prevents undefined in form state
  - **Files modified:** MedicalAids.tsx (4 fixes: migration, sort, filter, edit)
  - **Result:** Medical Aids page no longer crashes on bad data; app stays responsive even with legacy/corrupted medical aid records; complete fix confirmed by user testing
  - Desktop only

- ✅ **v3.0.62 Update** (October 24, 2026) — **COMPREHENSIVE NULL-SAFETY FOR MEDICAL AIDS**
  - **CRITICAL BUG FIXED:** Medical Aids page crashed with "Cannot read properties of undefined (reading 'length')" - second crash after v3.0.61 fix
  - **Root cause:** Multiple `.length` accesses on undefined arrays throughout component: `aid.plans.length`, `preview.added.length`, `preview.removed.length` all crashed when arrays were undefined
  - **Solution:** Comprehensive null guards added to ALL array accesses in MedicalAids.tsx:
    1. **Table rendering** (lines 348, 364, 372, 408): All `aid.plans` accesses changed to `(aid.plans ?? [])`
    2. **Preview modal** (lines 560, 564, 573-586, 593-606): All `preview.added` and `preview.removed` accesses guarded with `?? []`
    3. **Migration enhancement** (lines 60-76): Now ALWAYS creates clean objects with `{ id, name, plans }` - no conditional return, ensures all fields exist
    4. **Edit handler** (line 116): Added `(aid.plans || [])` guard when copying plans to form
  - **Files modified:** MedicalAids.tsx (14 null guards added across rendering, preview, migration, and edit functions)
  - **Result:** Medical Aids page bulletproof against undefined arrays; handles any corrupted/legacy data gracefully; no more cascading crashes from missing fields
  - Desktop only

- ✅ **v3.0.63 Update** (October 24, 2026) — **FIX MEDICAL AIDS EDIT MODAL**
  - **BUG FIXED:** Edit button on Medical Aids page did nothing - clicking Edit showed no modal, no form, no way to edit medical aid names or plans
  - **Root cause:** Modal component requires `open={true}` prop to display (line 18 of Modal.tsx: `const modalOpen = open ?? isOpen ?? false`); form modal was missing this prop, so even though `showForm` state was true, modal defaulted to `modalOpen = false` and didn't render
  - **Solution:** Added `open={true}` prop to Modal component on line 433 of MedicalAids.tsx
  - **Files modified:** MedicalAids.tsx (1 line: added `open={true}` prop)
  - **Result:** Edit button now opens modal with medical aid name and plans editor; Cancel/Escape close modal; Update saves changes; complete Medical Aids CRUD functionality restored
  - **User testing confirmed:** Page loads, Edit opens modal, Search filters list, all features functional in v3.0.63
  - Desktop only

- ✅ **v3.0.64 Update** (October 28, 2026) — **FIX SAVE AS MACRO FEATURE**
  - **BUG FIXED:** "Save as Macro" button (sparkles ✨) on Invoices and Estimates pages did nothing when clicked
  - **Root cause:** Browser's `prompt()` function doesn't work reliably in Electron environment; function was never invoked, no modal appeared, macro was never created
  - **Solution:** Replaced `prompt()` with proper modal dialog system
    - Created new modal state (`showMacroModal`, `macroInvoice`/`macroEstimate`, `macroName`) in both pages
    - Refactored `saveAsMacro()` into `openMacroModal()` (opens modal with default name) and `handleSaveMacro()` (creates macro)
    - Added dedicated modal with Input field, Enter key support, and Create/Cancel buttons
    - Added `onKeyDown` prop support to Input component for Enter key handling
    - Added `style` prop support to Button component for flex layout
  - **Files modified:** Estimates.tsx (modal state + handlers + JSX), Invoices.tsx (modal state + handlers + JSX), Input.tsx (added onKeyDown prop), Button.tsx (added style prop)
  - **Result:** Save as Macro now fully functional - click sparkles button → modal opens with suggested name (e.g., "Invoice #123 Macro") → user can edit name → press Enter or click Create Macro → macro created with success alert; works on both Invoices and Estimates pages
  - Desktop only

- ✅ **v3.0.66 Update** (October 28, 2026) — **BULK CSV IMPORT FOR MEDICAL AID RATES**
  - **NEW FEATURE:** Bulk import/export functionality for Medical Aid Rates page makes updating 5,000+ medical aid price entries practical
  - **Three new buttons added:**
    - **Import from CSV File** - bulk import all medical aid prices at once; replaces ALL existing custom rates
    - **Export Current Rates** - download current custom rates as CSV for backup or editing in Excel
    - **Download Template** - get example CSV showing correct format (first 3 medical aids × first 5 codes)
  - **CSV format:** Simple three-column format: `MedicalAid,Code,Price` (one row per medical-aid-code combination)
  - **Workflow:** Download template → edit all prices in Excel → import CSV → done; one-by-one editing remains available for quick corrections only
  - **Implementation:**
    - Added `importMedicalAidTariffsFromFile()` to priceUpdates.ts (file picker + CSV text reader)
    - Updated MedicalAidRates.tsx with import/export UI, handlers, and success/error messaging
    - Used existing `parseMedicalAidTariffsCSV()` and `buildMedicalAidTariffsCSV()` from csv.ts
    - Import shows confirmation dialog with stats (number of rates, medical aids, unique codes) before replacing data
    - Export includes all custom rates currently in system (not just selected medical aid)
  - **Files modified:** MedicalAidRates.tsx (added Bulk Import section with 3 buttons + handlers), priceUpdates.ts (added importMedicalAidTariffsFromFile function), initialData.ts (version bump)
  - **Result:** Users can now manage thousands of medical aid prices efficiently via CSV; practical for annual January price updates across all medical aids
  - Desktop only

- ✅ **v3.0.67 Update** (October 28, 2026) — **CLOUD AUTO-UPDATE FOR MEDICAL AID RATES**
  - **NEW FEATURE:** GitHub-based cloud update system for medical aid pricing (mirrors existing Tariffs and Medical Aids cloud update system); perfect for annual January 1st price updates
  - **Four new capabilities:**
    - **Auto-check on startup** - app automatically checks GitHub for medical aid tariff updates on launch
    - **"Check for Updates" button** - manual check anytime from Medical Aid Rates page
    - **Preview modal** - shows exactly what will change (added/updated/removed rates with details) before applying
    - **"Apply Update" button** - downloads CSV from GitHub, creates automatic backup, applies changes
  - **User workflow (starting January 2027):**
    1. Admin uploads `MedicalAidTariffs-2027.csv` to GitHub PriceLists repository
    2. Updates `version.json` with new medicalAidTariffs version
    3. Pushes to GitHub
    4. Users open app → see "✓ New medical aid rates available (2027.2)"
    5. Click "View Changes" → preview modal shows added/updated/removed rates
    6. Click "Apply Update" → done, all prices updated automatically
  - **Technical implementation:**
    - Added `MEDICAL_AID_TARIFFS_VERSION` constant to constants/index.ts
    - Extended `PriceListVersion` interface with optional `medicalAidTariffs` section
    - Extended `UpdateCheckResult` interface to include `medicalAidTariffsUpdateAvailable` boolean
    - Added `MedicalAidTariffsUpdatePreview` interface (added/updated/removed/unchanged)
    - Added `downloadMedicalAidTariffsCSV(filename)` - downloads from GitHub
    - Added `previewMedicalAidTariffsUpdate(current, newCSV)` - generates diff using Map with medicalAid+code keys
    - Added `applyMedicalAidTariffsUpdate(data, newCSV, createBackup)` - applies with automatic localStorage backup
    - Updated `checkForPriceUpdates()` to check medical aid tariffs version against `MEDICAL_AID_TARIFFS_VERSION`
    - Updated MedicalAidRates.tsx with cloud update state, handlers, UI section, and preview modal
    - Added `useEffect` for auto-check on component mount
  - **PriceLists repository setup:** Requires adding `medicalAidTariffs` section to `version.json` with filename, version, rateCount, lastUpdated, and changes fields
  - **CSV format:** Same as bulk import - `MedicalAid,Code,Price` (one row per medical-aid-code combination)
  - **Files modified:** constants/index.ts (added MEDICAL_AID_TARIFFS_VERSION), priceUpdates.ts (added download/preview/apply functions + updated types), MedicalAidRates.tsx (added cloud update UI + handlers + preview modal + auto-check), initialData.ts (version bump), package.json (version bump)
  - **Result:** Complete cloud-based auto-update system for medical aid pricing; no manual CSV distribution needed; seamless annual price updates for all customers
  - Desktop only

- ✅ **v3.0.68 Update** (October 29, 2026) — **CODE DROPDOWN FIXES + AUTHORIZATION CODE FIELD**
  - **Code Dropdown Improvements:** Enhanced tariff code autocomplete for better usability
    - **Removed 100-item display limit** — All matching codes now show (previously capped at 100 when field empty)
    - **Increased dropdown height** — Now shows ~15 visible rows (450px) instead of small scrollable area
    - **Smart positioning** — Opens upwards when insufficient space below, prevents clipping by modal boundaries
    - **Fixed z-index** — Set to 99999 to escape modal clipping issues
    - **Show all codes when empty** — Typing nothing shows all codes in sequential order, making browsing easier
  - **Authorization Code Field:** New optional field for medical aid pre-authorization tracking
    - **Added to invoices and estimates** — Appears next to Medical Aid Number in 50/50 grid layout
    - **Preserved on copy/convert** — Included when copying invoices/estimates or converting estimate→invoice
    - **Type-safe** — Added `authorizationCode?: string` to Invoice and Estimate TypeScript interfaces
    - **Optional field** — Not required for save, allows blank entries
  - **Files modified:** CodeInput.tsx (removed cap + smart positioning + z-index fix), types/index.ts (added authorizationCode to Invoice and Estimate), InvoiceForm.tsx (added field + 50/50 grid), EstimateForm.tsx (added field + 50/50 grid), initialData.ts (version bump to 3.0.68)
  - **Result:** Faster code entry with full visibility of all tariff codes; better medical aid authorization tracking for claims processing
  - Desktop only

- ✅ **v3.0.89 Update** (October 29, 2026) — **AUTHORIZATION CODE IN PDF + CODE DROPDOWN UX (FIXED)**
  - **Version Number Fix:** Corrected from v3.0.69 to v3.0.89 to be higher than user's current v3.0.88 (ensures auto-update works)
  - **Authorization Code in PDF Output:** Complete integration into all printed and PDF outputs
    - **Printed invoices/estimates** — Authorization code now appears in patient/member details table (conditional display)
    - **PDF generation** — Included in all PDF outputs (WhatsApp sharing + Direct Claiming submissions)
    - **Conditional display** — Only shows row when authorization code field is populated (not blank)
    - **XSS safety** — Properly escaped with `escHtml()` function in HTML output
  - **Code Dropdown UX Improvements:** Two usability enhancements based on Synergy comparison
    - **Auto-open on click** — Dropdown now opens immediately when clicking into empty Code field (matches Synergy behavior; no need to type and delete)
    - **Hide deleted codes** — Filters out codes with "deleted" in description (removed R0.00 price filter as too aggressive)
    - **Safer filtering** — Allows legitimate R0.00 codes (manual pricing, work-in-progress) while still hiding deleted codes
    - **Result** — Faster code entry workflow; only active codes visible
  - **Files modified:** document.ts (added authorization code to buildDocumentHTML + buildPDFBlob), CodeInput.tsx (filter deleted codes + auto-open onFocus, removed R0.00 filter), initialData.ts (version bump to 3.0.89), package.json (version bump to 3.0.89)
  - **Result:** Complete authorization code support in all outputs (form + PDF + print); cleaner code dropdown with faster navigation; correct version numbering for auto-update
  - Desktop only

- ✅ **v3.0.94 Update** (November 5, 2026) — **CRITICAL: FIX CSV PARSING BUG (LANGUAGE SELECTION)**
  - **Critical Bug Fixed:** Afrikaans descriptions showing when English language selected in invoice/estimate forms
  - **Root Cause:** CSV parser using naive `split(',')` which breaks when fields contain commas inside quotes
    - Example: `"Soft base material, per denture"` was split into TWO fields instead of one
    - This caused all subsequent columns to shift, making `description` and `descriptionAFR` swap positions
    - Result: `descForLang(tariff, 'en')` returned Afrikaans text because columns were misaligned
  - **Solution:** Implemented proper quote-aware CSV parsing for all parser functions
    - **parseTariffCSV()** — Now uses state machine to track when inside quotes (same logic as parseClientCSV)
    - **parseMacroCSV()** — Fixed (macro names can contain commas)
    - **parseMedicalAidsCSV()** — Fixed (medical aid/plan names can contain commas)
    - **buildTariffsCSV()** — Now properly quotes fields that contain commas when writing CSV
    - **Correct column mapping** — Fixed UserCode→code, TariffCode→tariffCode mapping (was backwards)
  - **Files Modified:** `csv.ts` (4 functions rewritten with proper CSV parsing + quoting)
  - **Result:** Language selection now works correctly — English descriptions show when English selected, Afrikaans when Afrikaans selected; all CSV files with quoted fields now parse correctly
  - Desktop only

- ✅ **v3.0.95 Update** (November 12, 2026) — **CRITICAL: FIX LICENSE GATE BLOCKING APP**
  - **Critical Bug Fixed:** App asked for license key on startup, blocking all users from accessing the app
  - **Root Cause:** Desktop TypeScript version didn't have developer bypass that web version had; when `LICENSE_PUBLIC_KEY_B64` is placeholder, app should run without license
  - **Solution:** Added developer bypass to desktop version
    - **license.ts** — Returns valid full license when public key is placeholder (line ~107-118)
    - **App.tsx** — Skips license check entirely in developer mode (line ~47-59)
    - **LicensePayload type** — Added optional `issued` field for license metadata
  - **Files Modified:** `renderer-new/src/utils/license.ts` (added bypass check), `renderer-new/src/App.tsx` (added bypass before license check), `renderer-new/src/types/license.ts` (added issued field)
  - **Build Fix:** First release had blank screen (missing compiled renderer); rebuilt with proper `npm run build` in renderer-new before packaging
  - **Result:** App now runs without license key when public key is placeholder; license system ready to activate when real public key configured; full desktop app functionality restored
  - Desktop only

- ✅ **v3.0.96 Update** (November 20, 2026) — **CRITICAL: FIX CSV PARSING BUG CAUSING LANGUAGE SELECTION TO FAIL**
  - **Critical Bug Fixed:** Language selection showing wrong descriptions; all tariff codes starting with 8000 disappeared (341 codes shown instead of 364)
  - **Root Cause:** CSV parser using naive `split(',')` which breaks when fields contain commas inside quotes; also couldn't handle both CSV formats (with/without ID column)
  - **Column Shift Issue:** Legacy CSV had 9 columns (ID,UserCode,...), new CSV had 8 columns (UserCode,...). Parser expected old format, causing all values to shift left by one column. 8000 codes ended up in ID column position and were ignored.
  - **Quote Handling Issue:** 18 tariff rows had unquoted commas in Afrikaans descriptions (e.g., "Vuurvaste model, per eenheid"), causing field splits and column misalignment
  - **Solution:** Implemented proper quote-aware CSV parsing for all parser functions
    - **parseTariffCSV()** — Now uses state machine to track when inside quotes (tracks `inQuote` flag, toggles on `"`, only splits on `,` when not in quotes)
    - **Auto-detect CSV format** — Checks header row with `header.startsWith('id,')` to detect ID column presence; uses column offset logic to read correct columns regardless of format
    - **Column validation** — Logs warnings when row length doesn't match expected column count to catch corruption early
    - **parseMacroCSV()** — Fixed (macro names can contain commas)
    - **parseMedicalAidsCSV()** — Fixed (medical aid/plan names can contain commas)
    - **buildTariffsCSV()** — Now properly quotes fields that contain commas when writing CSV
  - **Data Fixes:** Python script fixed 18 corrupted rows with unquoted commas; corrected categories for rows 9312, 9313, 9320
  - **Files Modified:** `renderer-new/src/utils/csv.ts` (4 parser functions rewritten with proper CSV parsing + quoting + column offset detection)
  - **Result:** Language selection now works correctly — English descriptions show when English selected, Afrikaans when Afrikaans selected; all 364 tariff codes restored (including all 8000 codes); CSV files with quoted fields now parse correctly; backward compatible with both old (9-column) and new (8-column) CSV formats
  - Desktop only

- ✅ **v3.0.97 Update** (November 30, 2026) — **FIX DISCOUNT CHECKBOX COPYING**
  - **Bug Fixed:** When copying invoices/estimates or converting estimates to invoices, discount settings (enabled checkbox + percentage) were copied from the original document instead of defaulting to disabled
  - **Root Cause:** `copyInvoice()`, `copyEstimate()`, and `toInvoice()` functions were copying `discountEnabled` and `discountPercent` fields from source documents (implemented in v2.3.47 for feature parity)
  - **User Impact:** Unintended discounts being applied to new copies when users didn't expect them; discount checkbox stayed checked when it should start fresh
  - **Solution:** Changed all three copy/convert functions to always default discount to **disabled** (unchecked) with 15% as the default percentage
    - **copyInvoice()** — All 3 modes (all/patient/detail) now initialize discount as disabled
    - **copyEstimate()** — All 3 modes (all/patient/detail) now initialize discount as disabled
    - **toInvoice()** — Estimate-to-invoice conversion now creates invoice with discount disabled
  - **Files Modified:** `renderer-new/src/components/pages/Invoices.tsx` (removed discount copying from lines 187-188, 197-198, 206-207), `renderer-new/src/components/pages/Estimates.tsx` (removed discount copying from lines 200-201, 213-214, 222-223, changed toInvoice lines 156-157 to hardcoded defaults)
  - **Result:** All copied/converted documents now start with discount checkbox **unchecked** regardless of original document's discount state; users must manually enable discount on each new copy if needed; prevents accidental discount application
  - Desktop only

- ✅ **v3.0.98 Update** (December 3, 2026) — **FIX LANGUAGE DEFAULTING + DESCRIPTION REFRESH ON COPY**
  - **Bug 1 Fixed — Language not defaulting to English:** When copying invoices/estimates, the `lang` field was copied from the original document; if the original was in Afrikaans, the copy also had `lang: 'af'` and opened in Afrikaans
  - **Bug 2 Fixed — Descriptions not refreshed on copy:** Even when language was correct, item descriptions stored in original Afrikaans language were carried over verbatim to copied documents; `descForLang()` was not called during copy operations
  - **Root Cause:** `copyInvoice()`, `copyEstimate()` initialized `lang = inv.lang / est.lang` (copied from source); item map only refreshed `tariffCode` and `price` but not `description`
  - **Solution:**
    - **copyInvoice() / copyEstimate():** Changed `let lang = inv.lang` → `let lang: 'en' | 'af' = 'en'`; removed explicit `lang = inv.lang` in 'patient' mode; added `description: descForLang(tr, 'en')` to all item refresh maps (all 3 modes); imported `descForLang` in both files
    - **toInvoice():** Kept `lang: est.lang` (preserve language when converting — expected behavior); added `description: descForLang(tariff, estLang)` to refresh descriptions to match the estimate's language
  - **Files Modified:** `renderer-new/src/components/pages/Invoices.tsx` (import + lang default + description refresh), `renderer-new/src/components/pages/Estimates.tsx` (import + lang default + description refresh + toInvoice description refresh)
  - **Result:** All copied/converted invoices and estimates now default to English (lang: 'en') with English descriptions; convert estimate→invoice preserves the estimate's language but refreshes descriptions to match; no more Afrikaans descriptions appearing on English copies
  - Desktop only

### Available Installers (v3.0.90+)
**Location:** `EasyDentalLab-Desktop/build/`

| Platform | File | Size | Architecture | Auto-Update |
|----------|------|------|--------------|-------------|
| **Windows** | `EasyDentalLab.Setup.3.0.XX.exe` | ~73 MB | x64 (Intel/AMD) | ✅ Fully automatic |
| **macOS** | `EasyDentalLab-3.0.XX-arm64.dmg` | ~90 MB | ARM64 (Apple Silicon) | ⚠️ Manual download |
| **Linux** | `EasyDentalLab-3.0.XX.AppImage` | ~100 MB | x64 (Intel/AMD) | ⚠️ Semi-automatic |

**Auto-Update Behavior:**
- **Windows:** Fully automatic — blue download banner → green "Restart Now" → silent install → auto-relaunch
- **macOS:** Manual download required — yellow banner with GitHub link (unsigned app can't auto-install)
- **Linux:** Semi-automatic — downloads new AppImage, user must manually replace old file

**Platform Notes:**
- **Windows:** oneClick installer (silent, no prompts), unsigned (SmartScreen warning on first install)
- **macOS:** Ad-hoc signed (no Apple Developer cert) — "unidentified developer" warning expected; Right-click → Open to bypass
- **Linux:** AppImage is self-contained, runs on all modern distros (Ubuntu 20.04+, Fedora, Debian); `chmod +x` first run
- **Icons:** Electron defaults (placeholder — not dental-themed)

**See:** `EasyDentalLab-Desktop/INSTALLERS-README.md` for installation instructions & troubleshooting

### Next Phase: Production Deployment
**Status:** ✅ **DEPLOYED** — App is live with fully working auto-updates

**Auto-updates status:**
- ✅ **v3.0.92 published** (October 30, 2026) — **DEBUG BUILD:** DevTools enabled (View → Toggle Developer Tools, F12 in local sessions) + file logging (debug.log in userData folder, Help → View Debug Log) - for diagnosing Medical Aid Rates update detection
- ✅ **v3.0.91 published** (October 30, 2026) — Debug logging added to update detection (console logs for fetch, version comparison, result) - identified Medical Aid Rates page visibility issue (only shows in Per-Medical-Aid Pricing mode)
- ✅ **v3.0.90 published** (October 29, 2026) — UI polish: Changed "Authorization code" → "Authorization" in PDF/print for better spacing
- ✅ **v3.0.89 published** (October 29, 2026) — **FIXED VERSION:** Authorization code in PDF output (HTML print + PDF generation) + code dropdown UX (auto-open on click + hide deleted codes by description only, removed R0.00 filter) — version corrected from 3.0.69 to 3.0.89 for auto-update compatibility
- ✅ **v3.0.68 published** (October 29, 2026) — Code dropdown fixes (removed 100-item cap, 15-row height, smart upward positioning, z-index 99999) + authorization code field on invoices/estimates (50/50 grid with medical aid number)
- ✅ **v3.0.67 published** (October 28, 2026) — Cloud auto-update for Medical Aid Rates (GitHub-based update system with preview modal, auto-check on startup, bulk CSV import/export) - complete third price list system
- ✅ **v3.0.64 published** (October 28, 2026) — Fix Save as Macro feature - replaced prompt() with modal dialog; now works reliably in Electron
- ✅ **v3.0.63 published** (October 24, 2026) — Fix Medical Aids Edit modal (added open={true} prop) - Edit button now functional; user testing confirmed all features working
- ✅ **v3.0.62 published** (October 24, 2026) — **CRITICAL:** Comprehensive null-safety for Medical Aids (all .length accesses guarded) - fixes second crash after v3.0.61; 14 guards added
- ✅ **v3.0.61 published** (October 24, 2026) — **CRITICAL:** Medical Aids runtime crash fix (null name in sort) - COMPLETE FIX verified by user; added null guards to migration, sort, filter, and edit
- ✅ **v3.0.60 published** (October 24, 2026) — **CRITICAL:** Medical Aids blank screen fix (TypeScript build error from unused imports) + complete bilingual help system (16 topics in English/Afrikaans with language toggle)
- ✅ **v3.0.58 published** (October 17, 2026) — Medical Aids edit fix (CRITICAL: stable IDs prevent render-cycle bugs) + plans hierarchy + CSV support (MedicalAids.csv)
- ✅ **v3.0.57 published** (October 17, 2026) — Medical Aids fixes (edit/delete/plans visibility) + CSV backup system (auto-writes MedicalAids.csv + all CSVs with 2s debounce)
- ✅ **v3.0.56 published** (October 17, 2026) — **PHASE 1 COMPLETE:** Search/Filter system (Invoices/Estimates/Clients) + 5-column age analysis (0-30/31-60/61-90/91-120/120+) with red styling for overdue
- ✅ **v3.0.55 published** (October 17, 2026) — Medical Aids fix (edit works) + plans hierarchy + CSV support (MedicalAids.csv like Tariffs.csv)
- ✅ **v3.0.54 published** (October 17, 2026) — Afrikaans dropdown support + Medical Aids page (💊 icon) - add/edit/delete medical aids via UI
- ✅ **v3.0.53 published** (October 17, 2026) — UX fixes: Lab Slip placeholder (number-only), macro empty line, Afrikaans titles (Mnr/Mev/Me)
- ✅ **v3.0.52 published** (October 17, 2026) — Lab Slip Number field (Synergy Feature #1) - track dentist's lab slip numbers
- ✅ **v3.0.51 published** (October 15, 2026) — **CRITICAL:** Hourly automatic update checks (no restart needed) - seamless for non-technical users
- ✅ **v3.0.50 published** (October 15, 2026) — Default date sorting (newest first) + creation order tiebreaker for same-date entries
- ✅ **v3.0.49 published** (October 13, 2026) — Fix Down Arrow on last row creating new line (no more feeling stuck)
- ✅ **v3.0.48 published** (October 13, 2026) — Fix Macro form code entry (CodeInput with autocomplete dropdown)
- ✅ **v3.0.47 published** (October 13, 2026) — CRITICAL: Fix version display stuck at v3.0.44 (proper TypeScript build process)
- ✅ **v3.0.46 published** (October 13, 2026) — Fix keyboard navigation race conditions (removed auto-blank-line, simplified Down Arrow behavior, Ctrl+Enter to add lines)
- ✅ **v3.0.45 published** (October 12, 2026) — Fix Down Arrow creating extra blank lines after code selection
- ✅ **v3.0.44 published** (October 1, 2026) — Show all 364 tariffs on Tariffs page (removed 50 tariff display limit)
- ✅ **v3.0.43 published** (October 1, 2026) — Native application menu with Help section in Help menu (File/Edit/View/Window/Help)
- ✅ **v3.0.42 published** (October 1, 2026) — Help section moved to top menu (❓ button in top-right corner for better visibility)
- ✅ **v3.0.41 published** (October 1, 2026) — Keyboard navigation fix (Enter/ArrowDown from any field moves to next line — complete Excel-like workflow)
- ✅ **v3.0.40 published** (October 1, 2026) — Auto-blank-line fix (seamless code entry) + Complete Payment System (PaymentModal, statements, receipts, age analysis, payment history)
- ✅ **v3.0.39 published** (October 1, 2026) — Complete Help section restoration (16 accordion topics with full user documentation in Settings)
- ✅ **v3.0.38 published** (September 30, 2026) — Clickable estimate references on invoices (click "Est #123" badge to view original estimate)
- ✅ **v3.0.37 published** (September 29, 2026) — Simplified sorting to 2-state toggle (ascending ↔ descending, no default state)
- ✅ **v3.0.36 published** (September 29, 2026) — Sortable columns on Invoices & Estimates (click headers to sort by number, date, client, patient, total, status)
- ✅ **v3.0.35 published** (September 29, 2026) — Fixed PDF table spacing (patient/member details no longer overlaps document info table)
- ✅ **v3.0.34 published** (September 29, 2026) — PDF layout aligned with old version (correct font sizes, footer messages, row counts)
- ✅ **v3.0.33 published** (September 29, 2026) — Fixed PDF generation error (jsPDF version incompatibility)
- ✅ **v3.0.32 published** (September 29, 2026) — Restored all missing functionality to new TypeScript version (Print, PDF, WhatsApp, Copy, Macro, CLAIM buttons)
- ✅ **v2.3.60 published** (September 25, 2026) — Fixed arrow navigation double-pick bug + improved keyboard UX (ArrowDown now navigates in dropdown, Ctrl+Enter adds new line)
- ✅ **v2.3.59 published** (September 3, 2026) — Fixed code selection bug (clicked code not registering when typing then clicking different code)
- ✅ **v2.3.48 published** (July 29, 2026) — Fixed code selection bug (Down Arrow after click) + input freeze bug (windowJustFocused timeout)
- ✅ **v2.3.47 published** (July 28, 2026) — Discount settings preserved when copying/converting estimates & invoices
- ✅ **v2.3.43 published** (July 24, 2026) — Code dropdown display improved (wider, clearer, keyboard-only)
- ✅ **v2.3.31 breakthrough:** Manual directory deletion before install = no uninstall errors
- ✅ **v2.3.34 enhancement:** Auto-restart after update = seamless experience
- ✅ **Complete flow:** Blue download banner → "Restart Now" → update installs → app relaunches automatically
- ✅ **No more yellow banners:** Upgrade notification removed (v2.3.33) — Tariffs.csv loads automatically
- ⚠️ **Users on v2.3.16-30 may need manual cleanup** — multiple failed update attempts may have left broken state

**Optional improvements:**
- [ ] Replace placeholder icons with branded dental icons
- [ ] Get Apple Developer certificate ($99/year) for macOS code signing
- [ ] Get Windows code signing certificate (~$200/year) for SmartScreen bypass
- [ ] Build x64 versions for Intel Macs and older Windows PCs
- [ ] Arm license gate (replace placeholder public key in `renderer/index.html`)

---

## Price Update System

### Overview
Cloud-based auto-update system for tariff codes and medical aid lists, implemented in v3.0.59+ (October 2026).

### GitHub Price Lists Repository
**Repository:** https://github.com/sarelroeloffze/EasyDentalLab-PriceLists

**Files:**
- `Tariffs-2027.csv` — Official tariff codes with prices (364 codes)
- `MedicalAids-2027.csv` — Medical aid names and plans (14 aids)
- `version.json` — Metadata for auto-update system

### How It Works

**Automatic Check (on startup):**
1. App checks GitHub for `version.json` (2-second timeout, silent)
2. If newer version exists → yellow notification banner appears
3. User clicks "View Changes" → sees diff preview (added/updated/removed)
4. User clicks "Update Now" → downloads CSV, creates backup, applies update
5. User clicks "Remind Me Tomorrow" → dismisses banner for 24 hours

**Manual Check:**
- Tariffs page: "Check for Updates" button
- Medical Aids page: "Check for Updates" button
- Both pages: "Import from File" button (for offline users)

**Fallback:**
- Offline users: embedded defaults work immediately
- No internet: app works normally with local data
- Update fails: app continues with current data

### Architecture

**Constants:**
```typescript
// src/constants/index.ts
export const PRICE_LISTS_REPO_URL = 'https://raw.githubusercontent.com/sarelroeloffze/EasyDentalLab-PriceLists/main';
export const TARIFFS_VERSION = '2027.1';
export const MEDICAL_AIDS_VERSION = '2027.1';
export const UPDATE_CHECK_INTERVAL = 24 * 60 * 60 * 1000; // 24 hours
```

**Utility Functions:**
```typescript
// src/utils/priceUpdates.ts
checkForPriceUpdates()        // Fetch version.json from GitHub
downloadTariffsCSV()          // Download Tariffs CSV
downloadMedicalAidsCSV()      // Download MedicalAids CSV
previewTariffUpdate()         // Generate diff preview
previewMedicalAidsUpdate()    // Generate diff preview
applyTariffUpdate()           // Apply with backup
applyMedicalAidsUpdate()      // Apply with backup
importTariffsFromFile()       // Manual import fallback
importMedicalAidsFromFile()   // Manual import fallback
```

**UI Components:**
```typescript
// src/components/ui/PriceUpdateBanner.tsx
<PriceUpdateBanner />         // Yellow notification banner

// Tariffs page: Price Updates section + preview modal
// Medical Aids page: Price Updates section + preview modal
```

### Publishing Price Updates

**Annual workflow (January 1st when medical aids publish new rates):**

1. **Update CSV files locally:**
   ```bash
   cd /path/to/EasyDentalLab-PriceLists
   # Edit Tariffs-2027.csv with new prices
   # Edit MedicalAids-2027.csv with new medical aids/plans
   ```

2. **Update version.json:**
   ```json
   {
     "version": "2027.2",
     "releaseDate": "2027-01-01",
     "tariffs": {
       "version": "2027.2",
       "codeCount": 364,
       "changes": "2027 annual price increase - Discovery/Bonitas/Momentum rates"
     }
   }
   ```

3. **Commit and push to GitHub:**
   ```bash
   git add -A
   git commit -m "v2027.2: 2027 annual price update"
   git push origin main
   ```

4. **That's it!** All users will see update notification on next app launch.

### Update Preview

When user clicks "View Changes", preview modal shows:
- **Added:** New tariff codes (green)
- **Updated:** Changed prices/descriptions (blue)
- **Removed:** Deleted codes (red)
- **Unchanged:** No changes (gray)

User can review before clicking "Apply Update".

### Backup & Safety

**Automatic backup before every update:**
- Creates localStorage backup: `edl_backup_TIMESTAMP`
- Backup includes full app data (invoices, estimates, settings)
- Retained indefinitely (user can manually delete old backups)

**No destructive operations:**
- Update replaces tariffs/medical aids entirely (clean slate)
- Invoices/estimates unchanged (use stored prices)
- User can always import old CSV to rollback

### Future Enhancements (Phase 2)

**Medical-aid-specific pricing:**
- Per-medical-aid tariff tables (Discovery rates ≠ Bonitas rates)
- Invoice auto-switches prices based on selected medical aid
- Optional: global "single price" mode (current behavior)

**Format:**
```csv
MedicalAid,Code,Price
Discovery Health - Executive,9600,1650
Bonitas - BonCap,9600,1450
```

**See:** "My Recommendation" section for full Phase 2 plan.

---

## Architecture

### Web Version (EasyDentalLab.html)
- **Single HTML file** (`EasyDentalLab.html`, ~3600 lines) — the entire app
- **React 18** via CDN with **Babel standalone** for JSX transpilation (no build tools)
- **Tailwind CSS** via CDN for utility classes
- **jsPDF + jspdf-autotable** via CDN for PDF generation (WhatsApp share + Direct Claiming)
- **localStorage** for all data persistence (auto-saved via `useEffect` on every state change); also stores `edl_dark` key for theme preference
- **CSS custom properties** (`--c-bg`, `--c-surface`, `--c-text1` … etc.) drive the colour theme; toggling `html.dark` class switches all tokens to dark values
- **File System Access API** for auto-backup of CSV/JSON files and Direct Claiming PDFs to a user-selected folder (Chrome/Edge only)
- **Ed25519 license system** (lines 13–75) — cryptographic key validation via WebCrypto API; currently bypassed (placeholder public key); arms when real key pair is generated

### Desktop Version (EasyDentalLab-Desktop/)
- **Electron 28.3.3** — three-process architecture (main + preload + renderer)
- **Main process** (`main.js`) — Node.js with native file system access (IPC handlers for folder selection, file read/write)
- **Preload script** (`preload.js`) — secure context bridge exposing `window.electronAPI` to renderer
- **Renderer process** (`renderer/index.html`) — React 18 UI (same code as web version, File System API calls replaced with IPC)
- **Vendor libraries** (local) — React, Babel, jsPDF bundled in `renderer/vendor/` for offline operation
- **Persistent folder selection** — Config file in `app.getPath('userData')` stores backup folder path across restarts
- **localStorage** for data (same as web version) — localStorage works natively in Electron
- **All features identical** to web version except file system access (native vs. browser API)

## Version Control

- **Git**: v2.50.1, global config: Sarel Roeloffze / sarel@roeloffze.com, default branch `main`
- **GitHub repo**: https://github.com/sarelroeloffze/EasyDentalLab (private)
- **GitHub CLI**: `gh` v2.90.0 installed via Homebrew (`/opt/homebrew`), authenticated as `sarelroeloffze`
- **First commit**: `3cbb0d4` — "Initial commit — EasyDentalLab v1.0"
- **Tracked files**: `EasyDentalLab.html`, `CLAUDE.md`, `PHASE2-DESKTOP-PLAN.md`, `PROJECT-STATUS.md`, `Tariffs.csv`, `claude_server.py`, `license/`, `EasyDentalLab-Desktop/` (desktop source code)
- **Excluded** (`.gitignore`): `Clients.csv`, `Macros.csv`, `Payments.csv`, `MedicalAids.csv`, `EasyDentalLab-backup.json`, `EasyDentalLab-backup.encrypted`, `Send to Direct Claiming/`, `EasyDentalLab-Desktop/node_modules/`, `EasyDentalLab-Desktop/build/`, `.claude/`, `Team/`, `Team Inbox/`, `Owner's Inbox/`
- **Purpose**: Track every app change; versioned releases; desktop installers built from source

## File Structure

### Web Version (Working Directory)
```
EasyDentalLab/
├── EasyDentalLab.html               # Web app (single file, self-contained)
├── Clients.csv                       # Auto-backed-up client/dentist data
├── Tariffs.csv                       # Auto-backed-up tariff codes with Afrikaans translations
├── Macros.csv                        # Auto-backed-up macro definitions
├── Payments.csv                      # Auto-backed-up payment allocations & receipts (CRITICAL: prevents data loss)
├── MedicalAids.csv                   # Medical aid names for dropdown — edit in Excel to customise list
├── EasyDentalLab-backup.json         # Full auto-backup (invoices, estimates, settings, everything) — plain text if no password set
├── EasyDentalLab-backup.encrypted    # Encrypted backup (replaces .json file when password is set in Settings)
├── Send to Direct Claiming/          # Auto-created subfolder — PDF copies of claimed invoices
│   └── Invoice_XXX.pdf
├── license/                          # Developer-only license tools (DO NOT ship to end users)
│   ├── keyGenerator.html             # Generate key pairs + sign license keys
│   ├── licenseValidator.js           # Validator logic (also inlined in EasyDentalLab.html)
│   └── validate.php                  # Optional backend revocation endpoint (reference only)
├── CLAUDE.md                         # This file
├── PHASE2-DESKTOP-PLAN.md            # Phase 2 technical specification
├── PROJECT-STATUS.md                 # Project status tracking
└── EasyDentalLab-Desktop/            # Desktop app (Electron) — see below
```

### Desktop Version (EasyDentalLab-Desktop/)
```
EasyDentalLab-Desktop/
├── package.json                      # npm project config + electron-builder settings
├── electron-builder.yml              # Build configuration (Windows/Mac/Linux targets)
├── main.js                           # Electron main process (Node.js + IPC handlers)
├── preload.js                        # Context bridge (secure IPC exposure to renderer)
├── renderer/
│   ├── index.html                    # React UI (modified from EasyDentalLab.html)
│   └── vendor/                       # Bundled libraries (offline operation)
│       ├── react.production.min.js
│       ├── react-dom.production.min.js
│       ├── babel-standalone.min.js
│       ├── jspdf.umd.min.js
│       └── jspdf-autotable.min.js
├── resources/                        # App icons (placeholder)
│   └── ICON-PLACEHOLDER.txt
├── build/                            # electron-builder output
│   ├── EasyDentalLab Setup 2.0.0.exe         # Windows installer (76 MB)
│   ├── EasyDentalLab-2.0.0-arm64.dmg         # macOS installer (90 MB)
│   ├── EasyDentalLab-2.0.0-arm64.AppImage    # Linux installer (100 MB)
│   └── easydentallab_2.0.0_arm64.deb         # Linux .deb (broken, use AppImage)
├── INSTALLERS-README.md              # Installation instructions & troubleshooting
└── node_modules/                     # npm dependencies (Electron 28, electron-builder 24)
```

## Key Data Structures

All data stored under localStorage key `"easydentallab_data"`:

- **profile** — Business name, address, phone, email, VAT number/%, laboratory number, PCNS, bank details, logo (base64), layout settings
- **clients[]** — Dentists/practices with name, practice, contact info, PCNS, address
- **tariffs[]** — Tariff codes with English + Afrikaans descriptions, prices, categories; each tariff has `code` (User Code — internal/invoice) and `tariffCode` (medical aid billing code — defaults to `code` if blank; 8xxx codes default to `"9736"`)
- **macros[]** — Named groups of tariff codes for quick invoice creation
- **invoices[]** — Invoices with client ref, patient/member details, line items, status (paid/unpaid), claimed flag
- **estimates[]** — Same structure as invoices, can be converted to invoice
- **categories[]** — Tariff categories
- **nextInvoiceNo** / **nextEstimateNo** — auto-incrementing counters

### Invoice Object Shape

```javascript
{
  id: string,
  number: number,
  clientId: string,
  clientName: string,
  date: "YYYY-MM-DD",
  patientTitle: string,
  patientSurname: string,
  patientName: string,
  memberName: string,
  medicalAidName: string,
  medicalAidNumber: string,
  lang: "en" | "af",
  items: [{ id, code, tariffCode, description, qty, price }],
                               // code = User Code (internal); tariffCode = billing code printed on invoice/PDF
                               // tariffCode || code is always used for print output; code used internally
  notes: string,
  total: number,               // VAT-inclusive sum of all line items — always stored
  status: "unpaid" | "paid",
  paidDate: "YYYY-MM-DD" | null,
  claimed: boolean,            // true = Direct Claim to medical aid
  claimedDate: "YYYY-MM-DD" | null,
  estimateRef: number | null   // set when converted from an estimate
}
```

### Total / Aging Fallback

`inv.total` is always saved when an invoice is created or edited. For safety, `getClientAging()` and the Dashboard outstanding stat both fall back to computing the total from line items if `inv.total` is somehow undefined:
```javascript
const amount = inv.total != null
  ? inv.total
  : (inv.items||[]).reduce((s,i) => s + (parseFloat(i.qty)||0) * (parseFloat(i.price)||0), 0);
```

## Navigation (NAV array)

Order in sidebar:
1. Dashboard
2. Invoices
3. Estimates
4. **Direct Claimed** ← new
5. Dentist/Practice
6. Tariffs
7. Macros
8. Settings

## Key Code Sections (approximate line numbers)

- **CDN imports**: lines 7–12
- **CSS / styles + colour tokens**: lines 13–70 — CSS classes, then `:root` / `html.dark` CSS variable tokens, then per-class dark overrides
- **INITIAL_DATA / defaults**: ~line 55
- **Embedded tariff CSV**: ~line 89 (~800 tariff codes, English + Afrikaans)
- **Embedded medical aids CSV**: ~line 462 — `EMBEDDED_MEDICAL_AIDS_CSV` + `parseMedicalAidsCSV()` + `MEDICAL_AID_OPTIONS` (fallback defaults); `data.medicalAids[]` is the live list loaded from `MedicalAids.csv` in the working folder
- **CSV parsers**: ~line 530 (`parseClientCSV`, `parseTariffCSV`, `parseMacroCSV`)
- **loadData / saveData**: ~line 587 — `saveData` alerts user if localStorage quota exceeded
- **Auto-backup system**: ~line 640 (File System Access API, IndexedDB handle persistence, 2s debounce) — writes Clients, Tariffs, Macros, **MedicalAids**, JSON backup
- **`escHtml()` helper**: ~line 784 — escapes `&`, `<`, `>`, `"` for safe HTML injection
- **`genId`, `fmt`, `fmtDate`, `today`**: ~line 782
- **SVG icons (ICO)**: ~line 793
- **Modal, Input, Select, SearchSelect**: ~line 820
- **CopyModal**: ~line 1148 — modal with 3 copy options (Copy All / Patient Only / Detail Only); used by Invoices and Estimates pages
- **MedicalAidSelect**: ~line 975 — combobox with visible chevron arrow, dropdown + free-text entry; `downloadMedicalAids()` in AutoBackupCard lets user download the CSV at any time
- **CodeInput (tariff autocomplete)**: ~line 1000
- **`buildDocumentHTML`**: ~line 1025 — print-ready invoice/estimate HTML (uses `escHtml` on all user data)
- **`printDocument`**: ~line 1199 — multi-copy aware; reads `layout.printCopies`
- **`getClientAging`**: ~line 1207 — excludes `claimed` invoices
- **`buildStatementHTML` / `printStatement`**: ~line 1228 (uses `escHtml` on all user data)
- **`buildStatementPDFBlob`**: ~line 1730 — jsPDF statement generator, returns `Promise<Blob>`; used by `whatsappStatement` and per-dentist PDF download
- **`whatsappStatement`**: ~line 1810 — generates statement PDF blob, downloads it, opens WhatsApp
- **`buildPDFBlob`**: ~line 1348 — jsPDF direct-draw PDF generator, returns `Promise<Blob>` (shared by WhatsApp and Direct Claiming)
- **`saveClaimPDF`**: ~line 1607 — saves invoice PDF to `Send to Direct Claiming` subfolder
- **`whatsappDocument`**: ~line 1622 — calls `buildPDFBlob`, downloads PDF, opens WhatsApp
- **Dark mode toggle**: top-right bar of the main content area, in the `App` component — `darkMode` state (localStorage key `edl_dark`); `useEffect` toggles `html.dark` class; sun (☀) / moon (🌙) SVG icon button
- **Dashboard**: ~line 1650 — outstanding stat excludes `claimed` invoices
- **ClientForm / Clients page**: ~line 1705 (age analysis per client, Print Statement + WhatsApp Statement buttons, Month-End batch modal)
- **TariffForm / Tariffs page**: ~line 2958 — includes Price Increase panel with scope dropdown + percentage chevron dropdown; `applyIncrease()` filters by code prefix and updates prices in-place; TariffForm has 3-column grid: User Code | Tariff Code | Category; table shows both columns (Tariff Code in purple when ≠ User Code)
- **MacroForm / Macros page**: ~line 3238 — macros sorted alphabetically
- **LineItemEditor**: ~line 3437 (tariff autocomplete, macro picker — also sorted alphabetically; `consolidateItems()` helper for duplicate code consolidation; toast notification system)
- **EstimateForm / Estimates page**: ~line 3616 — `toInvoice()` copies all patient/member/lang fields; `copyEstimate(est, mode)` handles 3-mode copying; right-click context menu opens CopyModal; copy button (⧉) per row
- **InvoiceForm**: ~line 3832
- **Invoices page**: ~line 3880 — CLAIM/UNCLAIM buttons, CLAIMED badge, `claimInvoice` / `unclaimInvoice` / `copyInvoice(inv, mode)` handlers with 3-mode support; right-click context menu opens CopyModal; copy icon (⧉) button per row
- **AutoBackupCard**: ~line 3960 — renamed "Auto-Backup & Working Folder"
- **HelpSection**: ~line 4198 — 14 collapsible accordion topics, full user guide
- **Settings**: ~line 4710 — includes `<HelpSection />` at bottom
- **DirectClaimed page**: ~line 4770 — all claimed invoices sorted by claim date, UNCLAIM action
- **NAV array**: ~line 4865
- **App / routing**: ~line 4870 — `useEffect` saves data on every state change

## Important Patterns

### Auto-Save (fixed race condition)
`useEffect` triggers `saveData(data)` whenever the `data` state changes. The old `setTimeout` approach inside `setData` was removed.
```javascript
useEffect(() => { saveData(data); }, [data]);
const setDataAndSave = useCallback((updater) => {
  setData(prev => typeof updater === "function" ? updater(prev) : updater);
}, []);
```

### XSS Prevention in Print HTML
All user-supplied values in `buildDocumentHTML` and `buildStatementHTML` are passed through `escHtml()`:
```javascript
const escHtml = (s) => String(s||"").replace(/&/g,"&amp;").replace(/</g,"&lt;").replace(/>/g,"&gt;").replace(/"/g,"&quot;");
```

### Duplicate Code Consolidation
When adding tariff codes to invoices/estimates (via "From Tariff" or "From Macro"), the `consolidateItems()` helper automatically merges duplicate codes:
```javascript
const consolidateItems = (currentItems, newItems) => {
  const consolidated = [...currentItems];
  let addedCount = 0, mergedCount = 0;
  newItems.forEach(newItem => {
    const existingIndex = consolidated.findIndex(existing => existing.code === newItem.code);
    if (existingIndex >= 0) {
      // Duplicate found - add quantities, update price/description to latest
      consolidated[existingIndex] = {
        ...consolidated[existingIndex],
        qty: (parseFloat(consolidated[existingIndex].qty)||0) + (parseFloat(newItem.qty)||0),
        price: newItem.price,
        description: newItem.description,
        tariffCode: newItem.tariffCode
      };
      mergedCount++;
    } else {
      consolidated.push(newItem);
      addedCount++;
    }
  });
  return { consolidated, addedCount, mergedCount };
};
```
- **Matching key**: `item.code` (the tariff code)
- **Behaviour**: Quantities add together, price/description/tariffCode update to current tariff data
- **Toast notifications**: 3-second auto-dismiss overlay shows consolidation stats; slide-in animation via `@keyframes slideIn`
- Applies to `addTariff()` and `addMacro()` in `LineItemEditor`

### Automatic Line Item Sorting
All line items display in **ascending code order** (natural sort: 0001, 0002, 8205, 9705, 9736…) across invoices, estimates, macros, and print outputs:
```javascript
const sortedItems = useMemo(() => {
  return [...items].sort((a, b) => {
    const codeA = String(a.code || "").toLowerCase();
    const codeB = String(b.code || "").toLowerCase();
    return codeA.localeCompare(codeB, undefined, { numeric: true });
  });
}, [items]);
```
- **LineItemEditor** (line 3517): `useMemo` creates `sortedItems` for display; `items` state remains in insertion order
- **MacroForm** (line 3249): `sortedCodesWithIndex` preserves `originalIndex` for editing while displaying sorted
- **Print/PDF** (lines 1453, 2103): `buildDocumentHTML` and `buildPDFBlob` sort items inline before rendering
- **Sorting is visual only** — the stored array order is unchanged; sorting happens on-the-fly during render

### PDF Generation Architecture
`buildPDFBlob(doc, data, type)` contains all jsPDF drawing logic and returns a `Promise<Blob>`.
- `whatsappDocument()` calls it → downloads the blob + opens WhatsApp
- `saveClaimPDF()` calls it → writes the blob to the `Send to Direct Claiming` subfolder

### Direct Claiming
- `inv.claimed = true` + `inv.claimedDate` marks an invoice as a direct medical aid submission
- Claimed invoices are excluded from `getClientAging()` and the Dashboard outstanding total
- `saveClaimPDF` uses `_backupDirHandle.getDirectoryHandle("Send to Direct Claiming", { create: true })` to auto-create the subfolder
- UNCLAIM sets `claimed = false` and `claimedDate = null`, restoring the invoice to the dentist's account

### Macros Sort Order
Both the Macros page list and the LineItemEditor macro picker sort alphabetically using `.sort((a,b) => (a.name||"").localeCompare(b.name||""))`.

### Language Support
- English and Afrikaans (toggle per invoice/estimate)
- `descForLang(tariff, lang)` returns description in selected language
- `switchLang()` in forms re-maps all line item descriptions when language changes
- `toInvoice()` preserves the `lang` field when converting estimate → invoice

### Print Layout
- `@page { margin: 0 }` removes browser headers/footers
- Layout configurable in Settings: logo position/size, font sizes, invoice print copies, footer/confirmation messages
- `buildDocumentHTML()` for browser print, `buildPDFBlob()` for jsPDF PDF (WhatsApp + Direct Claiming)
- These are independent — changes to one do not affect the other

### Dark / Light Mode
- `darkMode` state in `App`; initialiser sets `html.dark` synchronously (no flash on load)
- `useEffect` keeps the class + `localStorage` in sync whenever `darkMode` changes
- All colours defined as CSS custom properties on `:root` (light) and `html.dark` (dark):
  - `--c-bg` page background, `--c-surface` card/modal bg, `--c-surface2` input/hover bg
  - `--c-border` / `--c-border2` divider lines
  - `--c-text1` primary, `--c-text2` labels, `--c-text3` muted, `--c-text4` very muted
  - `--c-sidebar` sidebar background, `--c-sel` selected-item highlight
- CSS classes (`.card`, `.input-field`, `.btn-secondary`, `.modal-content`, etc.) override their colours with these vars in `html.dark` blocks
- All JSX inline styles in shared components (Input, Select, SearchSelect, MedicalAidSelect, Modal, App shell) use `var(--c-*)` instead of hardcoded hex values
- Print HTML (`buildDocumentHTML`, `buildPDFBlob`) keeps hardcoded hex values — always prints light

### Multi-Copy Printing
- `INITIAL_DATA.profile.layout.printCopies = 2` — default is 2 copies per print
- Configurable in Settings → Print Layout → **Invoice Print Copies** (min 1)
- `printDocument()` reads `data.profile.layout.printCopies`: if > 1, it extracts the single-page HTML, repeats it N times in one document with `page-break-after: always` CSS between copies, and labels the print button "Print N Copies"
- Applies to all invoice and estimate print buttons throughout the app

### VAT Calculation
- All prices are VAT-inclusive (entered and stored that way)
- `exclusive = subtotal / (1 + vatRate/100)` — computed only for extracting the VAT component
- `vatAmount = subtotal - exclusive`
- Invoice/estimate totals block shows 2 rows:
  1. "Invoice/Estimate total (incl. VAT at X%)" → `subtotal` (bold) — this is the amount due
  2. "VAT at X% included" → `vatAmount` — VAT component shown separately for reference
- Set VAT % to 0 in Settings for non-VAT-registered labs — totals show "(no VAT)", no VAT line printed

### localStorage Quota Guard
`saveData()` catches `QuotaExceededError` and alerts the user to export a backup immediately:
```javascript
} catch (e) {
  if (e && (e.name === "QuotaExceededError" || ...)) {
    alert("WARNING: Storage is full! Export a backup immediately.");
  }
}
```

### Phone Number Formatting (WhatsApp)
- SA numbers starting with `0` (but not `00`): `0xx` → `27xx`
- Strips `+` prefix from international numbers

### Auto-Backup
- Uses File System Access API (`showDirectoryPicker`) — Chrome/Edge only
- Directory handle persisted in IndexedDB for session persistence
- Writes `Clients.csv`, `Tariffs.csv`, `Macros.csv`, `Payments.csv`, `MedicalAids.csv`, and JSON backup
- JSON backup: plain text (`EasyDentalLab-backup.json`) if no password, or encrypted (`EasyDentalLab-backup.encrypted`) if `profile.backupPassword` is set
- Debounced (2-second delay) on every data change; `_backupPending` flag tracks in-progress backups
- `beforeunload` event warns user if backup pending when closing browser
- Backup failures show red toast notification (not silent)
- `Send to Direct Claiming/` subfolder created automatically on first CLAIM action

### Backup Encryption (AES-256-GCM)
**Optional feature** — disabled by default for backward compatibility. Protects patient data, medical aid numbers, and bank details.

**How to enable:**
1. Go to Settings → "🔒 Backup Security (Optional)"
2. Enter a master password in "Backup Encryption Password" field
3. Click Save Settings
4. Next backup will create `EasyDentalLab-backup.encrypted` instead of `.json`

**Encryption details:**
- **Algorithm**: AES-256-GCM (authenticated encryption)
- **Key derivation**: PBKDF2 with SHA-256, 100,000 iterations
- **Salt & IV**: 16-byte salt + 12-byte IV, randomly generated per encryption
- **Format**: Base64-encoded `salt + iv + ciphertext`
- **Scope**: Only the JSON backup is encrypted; CSVs remain plain text for Excel compatibility

**Implementation:**
```javascript
const deriveKey = async (password, salt) => { /* PBKDF2 → AES-256 key */ }
const encryptBackup = async (jsonString, password) => { /* Returns base64 */ }
const decryptBackup = async (base64String, password) => { /* Returns JSON */ }
```

**Functions:**
- `getBackupPassword(data)` — retrieves `data.profile.backupPassword`
- `autoBackupCSVs()` and `handleManualBackup()` conditionally call `encryptBackup()` if password set

**Security notes:**
- Password stored in plain text in `profile.backupPassword` (localStorage + JSON backup)
- For production: consider deriving key from user-entered password at app start (not stored)
- Encrypted backup cannot be restored in browser without password
- Desktop version (Phase 2) should use OS keyring to store encryption key

## Bug Fixes Applied (session log)

| Fix | Details |
|-----|---------|
| `toInvoice()` missing patient fields | Now copies `patientTitle`, `patientSurname`, `patientName`, `memberName`, `medicalAidName`, `medicalAidNumber`, `lang` from estimate to new invoice |
| `inv.total` fallback | Aging and dashboard compute total from line items if `inv.total` is undefined |
| localStorage quota silent failure | `saveData` now catches `QuotaExceededError` and shows alert |
| XSS in print HTML | `escHtml()` applied to all user data in `buildDocumentHTML` and `buildStatementHTML` |
| Auto-save race condition | Replaced `setTimeout(() => saveData(next), 0)` with `useEffect(() => saveData(data), [data])` |
| Macros not sorted | Both Macros page and LineItemEditor picker now sort alphabetically |
| Invoice print copies | `printCopies` setting (default 2) in layout; `printDocument` generates multi-copy HTML with page breaks |
| Medical Aid Name dropdown | `MedicalAids.csv` in working folder is the live source; `EMBEDDED_MEDICAL_AIDS_CSV` is the fallback; `AutoBackupCard` reads/creates the file on folder connect; `data.medicalAids[]` feeds `MedicalAidSelect` |
| MedicalAidSelect re-select bug | Fixed: dropdown now opens with empty query (full list visible) so user can always change to a different selection |
| Dark / Light mode | Toggle button (🌙/☀) in top-right bar on every page; CSS custom properties (`--c-bg`, `--c-surface`, `--c-text1` …) drive all colours; preference persisted in `localStorage` (`edl_dark`) |
| Tariff bulk price increase | Price Increase panel on Tariffs page (below search bar); scope dropdown: All Tariffs or '97' Codes Only (filters by `tariffCode` starting with "97"); percentage input with chevron presets (1–20 %); `applyIncrease()` updates `data.tariffs` → auto-backup writes `Tariffs.csv` within 2 s |
| User Code / Tariff Code split | Each tariff now has `code` (User Code — internal) and `tariffCode` (medical aid billing code). All 8xxx codes auto-migrated to `tariffCode = "9736"` on load. CSV header renamed from `Code` to `UserCode`. Tariff table shows Tariff Code column in purple when different from User Code. |
| Tariff Code on printed output | `buildDocumentHTML` and `buildPDFBlob` now print `item.tariffCode \|\| item.code` — the Tariff Code always appears on invoices/estimates/PDFs. User Code stays internal. Line items store `tariffCode` when a tariff is selected (via CodeInput, From Tariff, or From Macro). |
| Month-End Statements | `buildStatementPDFBlob(clientId, data)` generates jsPDF statement blobs. `whatsappStatement(client, data)` downloads PDF + opens WhatsApp. Per-dentist buttons (Print Statement / WhatsApp Statement) controlled by `layout.statementSendMethod`. Month-End batch modal on Clients page. 3 new Settings: `statementSendMethod` ("print"/"whatsapp"/"both"), `statementFormat` ("pdf"/"browser"), `monthEndMode` ("individual"/"batch"/"both"). Defaults in `INITIAL_DATA.profile.layout`. |
| Current prices on convert/copy | `toInvoice()` now refreshes item prices from `prev.tariffs` (current rates) instead of copying stored prices. New `copyInvoice()` function on Invoices page does the same — duplicates all patient/item/medical-aid fields as a new unpaid invoice but with today's tariff prices. Copy icon button (⧉) added to each invoice row. |
| Payment allocation system | New `payments[]` array in data. Helpers: `getInvoiceAmountPaid`, `getInvoiceBalance`, `getInvoiceDisplayStatus`, `getClientCredit`. `getClientAging` now takes `payments` param and uses balance not full total. Invoice status derived: paid/partial/unpaid. `partial` badge (orange) added. `PaymentModal` component: per-payment receipt (print/WhatsApp/both), auto-allocate oldest-first, partial support, credit carry-forward, edit mode. Receipt functions: `buildReceiptHTML`, `printReceipt`, `buildReceiptPDFBlob`, `whatsappReceipt`. Clients page: `+ Payment` button, credit badge, payment history panel with re-print/re-WhatsApp. |
| Copy invoice/estimate with 3 modes | New `CopyModal` component (after line 1148) with 3 options: "Copy All" (patient + line items with current prices), "Patient Only" (patient & dentist info, blank line items), "Detail Only" (line items only, blank patient info). `copyInvoice(inv, mode)` and `copyEstimate(est, mode)` updated to handle all three modes. Copy button on both Invoices and Estimates pages opens modal. Right-click any invoice or estimate row also opens copy modal. Help section updated for both Invoices and Estimates topics. |
| Duplicate code consolidation | `LineItemEditor` now consolidates duplicate tariff codes instead of creating multiple rows. New `consolidateItems()` helper function compares `item.code` fields; when a duplicate is found, quantities are added together on the existing row (price and description updated to latest from tariffs). Applies to both `addTariff()` (manual "From Tariff" additions) and `addMacro()` (macro additions). Toast notification system added (3-second auto-dismiss) — shows "Code XXXX already exists — quantity increased" for single codes or "N codes added, M consolidated" for macros. CSS `@keyframes slideIn` animation added at line 244. Help section updated in Invoices and Macros topics. |
| Automatic code sorting (ascending) | All line items now display in **ascending code order** (0001, 0002, 8205, 9705...) across the entire app. `LineItemEditor` uses `useMemo` to create `sortedItems` with `.localeCompare(..., { numeric: true })` for natural number sorting. `MacroForm` sorts codes with `sortedCodesWithIndex` (preserves original index for editing). Print outputs (`buildDocumentHTML`, `buildPDFBlob`) sort items array before rendering. Sorting is visual only — stored order unchanged. |
| **Phase 1 Critical Fixes (Data Safety)** | **4 production-critical fixes applied** |
| Payments backup added | `buildPaymentsCSV()` function created (line ~1063). Payments.csv now written to backup folder in both auto-backup (`autoBackupCSVs`, line ~1185) and manual backup (`handleManualBackup`, line ~4272). CSV format: PaymentID, PaymentDate, ClientID, ClientName, Amount, Reference, Method, Unallocated, InvoiceID, InvoiceNumber, InvoiceDate, Patient, Allocated. One row per allocation; unallocated payments have blank invoice fields. Fixes CRITICAL bug: payments were only in localStorage, lost on browser cache clear. |
| Backup failure notifications | Global toast system added to App component (`backupToast` state, `_showBackupToast` callback, line ~5401). `writeBackupFile()` and `autoBackupCSVs()` now call `_showBackupToast()` on error instead of silent `console.warn()`. Toast displays for 5 seconds at bottom-right with red background. Users now see "⚠️ Auto-backup failed — [error]" or "⚠️ Backup failed: Payments.csv — [error]" when folder disconnected or permissions revoked. |
| Exit warning on pending backup | `_backupPending` flag tracks when backup scheduled but not completed (line ~942). `autoBackupCSVs` sets flag on entry, clears on completion/error (line ~1171-1194). `beforeunload` event listener in App (line ~5426) shows browser warning if `_backupPending === true`. Prevents data loss if user closes browser within 2-second debounce window before auto-backup completes. |
| Optional backup encryption (AES-256) | WebCrypto-based encryption added: `deriveKey()` (PBKDF2, 100k iterations), `encryptBackup()`, `decryptBackup()`, `getBackupPassword()` (line ~1095-1160). `autoBackupCSVs` and `handleManualBackup` conditionally encrypt JSON backup if `data.profile.backupPassword` is set (line ~1180-1187, ~4266-4278). Encrypted file saved as `EasyDentalLab-backup.encrypted` (base64-encoded salt+iv+ciphertext). Unencrypted file remains `EasyDentalLab-backup.json`. CSVs always plain text for Excel compatibility. New Settings card "🔒 Backup Security (Optional)" with password input field (line ~4852-4867). `backupPassword` added to `INITIAL_DATA.profile` (line ~299). **Disabled by default** — leave password blank for backward compatibility. |
| **Phase 2: Desktop Compilation** | **Electron 28.3.3 desktop app built (May 17, 2026 — 1.5 hours)** |
| Desktop project created | `EasyDentalLab-Desktop/` folder with `package.json`, `main.js`, `preload.js`, `electron-builder.yml`. Electron + electron-builder installed via npm. Vendor libraries downloaded to `renderer/vendor/` (React 18.2.0, Babel 7.23.9, jsPDF 2.5.1, jspdf-autotable 3.8.2) — 100% offline operation. |
| File System Access API → Electron IPC | Complete rewrite of backup system. `window.showDirectoryPicker()` → `dialog.showOpenDialog()` via IPC. `FileSystemHandle` API → Node.js `fs.promises.writeFile()` via IPC. IndexedDB persistence → config file (`backup-config.json` in `app.getPath('userData')`). Modified functions: `initAutoBackup()`, `pickBackupFolder()`, `clearBackupFolder()`, `writeBackupFile()`, `readMedicalAidsFromFolder()`, `saveClaimPDF()`, `autoBackupCSVs()`, `AutoBackupCard`. All IPC calls exposed via `window.electronAPI` (contextBridge in `preload.js`). Folder path persists across app restarts. |
| Windows installer built | `EasyDentalLab Setup 2.0.0.exe` (76 MB, ARM64, NSIS installer). Unsigned (SmartScreen warning expected on first launch). Installs to `C:\Program Files\EasyDentalLab` with Desktop + Start Menu shortcuts. |
| macOS installer built | `EasyDentalLab-2.0.0-arm64.dmg` (90 MB, Apple Silicon M1/M2/M3). Ad-hoc signed (no Apple Developer certificate — "unidentified developer" warning expected). Drag-to-Applications installer. Requires macOS 10.15+ (Catalina). |
| Linux installer built | `EasyDentalLab-2.0.0-arm64.AppImage` (100 MB, ARM64). Self-contained, runs on all modern distros (Ubuntu 20.04+, Fedora, Debian) without installation. Executable via `chmod +x` + `./EasyDentalLab-2.0.0-arm64.AppImage`. .deb package broken (96 bytes packaging error) — use AppImage instead. |
| Installation guide created | `EasyDentalLab-Desktop/INSTALLERS-README.md` — complete installation instructions for Windows/macOS/Linux, system requirements, troubleshooting, SHA256 checksums, known issues, migration guide from web version. |
| Afrikaans description bug (16 codes) | Fixed embedded CSV format for codes 9314, 9383, 9419, 9431, 9433, 9461, 9463, 9525, 9537, 9541, 9553, 9557, 9561, 9720, 9722, 9788. These had combined English+Afrikaans in Description field causing parser to misalign columns — Afrikaans selection showed price number instead of description. Split descriptions properly: English in Description column, Afrikaans in DescriptionAFR column. Added proper categories (Models, Prosthetics, Chrome Cobalt, Crown & Bridge, Material, Implants) and "each" measure. Lines 370, 423, 446, 452, 454, 469, 470, 512, 520, 523, 533, 534, 537, 600, 601, 657. |
| Discount feature (invoices + estimates) | Added optional percentage discount (checkbox + input) to invoice and estimate forms. Default 15%, max 100%. Discount applies to subtotal BEFORE VAT calculation. Display shows: Subtotal → Discount (if enabled) → Total (incl. VAT) → VAT breakdown. Discount persisted in `discountEnabled` (boolean) and `discountPercent` (number) fields. Print/PDF output includes discount line when enabled. **Discount settings now preserved**: Convert estimate→invoice and all copy functions (copyEstimate, copyInvoice) now carry over discount settings (v2.3.47+). `EstimateForm` + `InvoiceForm` updated with discount UI (lines ~3765, ~3800, ~4019, ~4060). `buildDocumentHTML` (line ~1577) and `buildPDFBlob` (line ~2239) updated with discount calculation + totals table. Help sections updated for Invoices and Estimates (lines ~4510, ~4527). |
| Automatic version upgrade detection | Added `APP_VERSION` constant and version tracking in localStorage. On app load, `loadData()` detects version mismatch and sets `_tariffUpdateAvailable` flag. Yellow notification banner appears at top of app (dismissible) with "Update Now" button. New `reloadDefaultTariffs()` function replaces tariffs with embedded CSV. Settings page has manual "Reload Default Tariffs" button with version display. Solves localStorage cache issue when upgrading — users no longer see old tariff data after update. Lines ~288 (APP_VERSION), ~877 (loadData version check), ~945 (reloadDefaultTariffs), ~5745 (upgrade banner), ~5102 (Settings button). |
| UI fixes: version display + Afrikaans column | Fixed sidebar version display to show `APP_VERSION` instead of hardcoded "v1.0" (line ~5751). Added Afrikaans description column to Tariffs table (line ~3364) — was missing, making Afrikaans descriptions invisible/uneditable. Fixed 9722 tariff: English "Acrylic, per denture" / Afrikaans "Akriel, per gebit" (line ~601). |
| **v2.2.0 Features & Fixes** | **Multi-PC sync, auto-updater, save-on-close, workflow improvements** |
| Multi-PC sync (desktop only) | First-run restore wizard with file picker. Conflict detection scans for Dropbox conflicted copies on startup and shows yellow warning banner. Multi-PC setup guidance panel in AutoBackupCard with 3-PC workflow instructions. `initDataFromFile()` checks backup file timestamp vs localStorage on startup. `scanForConflicts()` IPC handler added. Desktop-only features (web version remains single-PC). |
| Auto-updater (desktop only) | `electron-updater` integrated with GitHub Releases backend. `setupAutoUpdater()` in main.js configures silent background downloads. Three UI states: downloading (blue banner), ready to install (green banner with "Restart Now" button), manual download required (macOS unsigned — opens GitHub Releases URL). `autoDownload: true` and `autoInstallOnAppQuit: true`. Updates check on startup after 5-second delay. **REQUIRES:** New versions MUST be published to GitHub Releases (see "Publishing a new release" in Common Tasks) — the app checks `github.com/sarelroeloffze/EasyDentalLab/releases` for updates. Desktop-only (web version has no auto-update). |
| Save-on-close (desktop only) | `before-quit` handler in main.js calls `window._flushDataNow()` to force immediate backup flush before app exit. 2-second grace period to complete write. `autoBackupCSVs()` accepts `force` parameter to bypass debounce. Prevents data loss when quitting within 2-second auto-backup window. Desktop-only (web version uses `beforeunload` warning only). |
| In-app support | `SUPPORT_WHATSAPP` and `SUPPORT_EMAIL` constants added. `openExternalUrl()` helper with URL scheme validation (https/mailto only). `SupportCard` component in Settings with WhatsApp and email buttons. Alert icon added to ICO object. `openExternal` IPC handler in desktop version. Both web and desktop versions. |
| Code input auto-focus | `useEffect` hook in `InvoiceForm` and `EstimateForm` auto-focuses first code input on form open. Uses `setTimeout(100ms)` to wait for DOM render, then `querySelector('input[data-field="code"]')` to find and focus the input. Eliminates manual click to start data entry. Both web and desktop versions. |
| Down Arrow confirmation timing | Fixed `CodeInput` ArrowDown handler to properly register code+description before adding new line. Now calls `pick(match)` first (which sets the item), then uses nested `setTimeout` (10ms + 50ms) to ensure state updates complete before `onAddLine()` is called and new row is focused. Previously the code was not being registered because `setOpen(false)` happened before `pick()`. Both web and desktop versions. |
| Line items sorting during edit | Fixed `LineItemEditor` to render `items` directly instead of `sortedItems`. Sorting by code caused rows to swap positions during data entry (blank code `''` sorts before filled codes like `'9704'`), making the focused row disappear. Changed line ~3805 (desktop) and ~3818 (web) from `{sortedItems.map(` to `{items.map(`. Rows now stay in insertion order during editing. Sorting still applies to print/PDF output where it belongs (lines ~1453, ~2103 in `buildDocumentHTML` and `buildPDFBlob`). Both web and desktop versions. |
| **v2.3.0 Features & Fixes** | **Multi-PC sync enhancements, macro creation, UX improvements** |
| Folder-first sync (multi-PC) | New `loadDataFromFolder()` function reads backup folder JSON on startup. Modified `initAutoBackup()` to merge folder data with localStorage (folder wins). Modified `pickBackupFolder()` to load existing data BEFORE allowing auto-save (prevents overwriting shared Dropbox data with empty localStorage). `folder-synced` custom event triggers React reload. Backup folder is now the authoritative source of truth for multi-PC setups. Lines ~978-1025 (desktop renderer), ~978-1003 (web app). Both web and desktop versions. |
| Save as Macro feature | New `saveAsMacro()` function on Invoices and Estimates pages. Prompts for macro name, extracts line items (code + qty), creates new macro. Sparkles icon button (✨) added to each invoice/estimate row. Uses current tariff prices when macro is later applied. Lines ~4133-4161 (Estimates), ~4431-4459 (Invoices). Both web and desktop versions. |
| Download PDF button | New `savePDFDocument()` function generates PDF blob and downloads directly (no print dialog). Blue download icon button added next to print button on Invoices and Estimates pages. Complements WhatsApp PDF sharing. Lines ~2659-2676 (savePDFDocument), ~4190 (Estimates), ~4501 (Invoices). Both web and desktop versions. |
| Modal click fix | Fixed Modal component `onClick` handler to only close when clicking overlay background (not modal content). Changed from `onClick={onClose}` to `onClick={e => { if (e.target.classList.contains('modal-overlay')) onClose(); }}`. Prevents accidental modal closure when clicking inside forms. Line ~1349 (desktop), ~1362 (web). Both versions. |
| Autocomplete dropdown position | Changed `CodeInput` dropdown from `bottom:"100%"` (above input) to `top:"100%"` (below input). Improves UX — dropdown less likely to go off-screen at top of viewport. Line ~1656 (desktop), ~1672 (web). Both versions. |
| Patient name made optional | Removed `required` attribute from `patientName` input field. Removed from validation logic (Save button). Some dental work only requires member name/medical aid, not patient first name. Lines ~3966, ~4016 (EstimateForm), ~4261, ~4311 (InvoiceForm). Both versions. |
| x64 Windows build script | Added `"dist:win-x64": "electron-builder --win --x64"` to package.json scripts. Allows building x64 Windows installers for Intel PCs. Line ~18 (package.json). Desktop only. |
| **v2.3.14-17 Auto-Update Fixes** | **Root cause identified and fixed — auto-update now fully functional** |
| Auto-updater crash (ROOT CAUSE) | **Critical bug:** `autoUpdater.logger.transports.file.level = 'info'` in `setupAutoUpdater()` (main.js line ~163) was trying to access `transports.file` on `console` object, which doesn't exist. This caused immediate crash before any event listeners could be registered. **Fix:** Removed the problematic line — only `autoUpdater.logger = console` is needed. This was why auto-update never worked — setupAutoUpdater() crashed on startup before it could set up update checks. Desktop only. |
| Auto-updater timing issue | `setupAutoUpdater()` was called in `app.on('ready')` before page finished loading, so the log relay function (`global.sendLogToRenderer`) wasn't defined yet when update check ran 5 seconds later. **Fix:** Moved `setupAutoUpdater()` call to `did-finish-load` event in `createWindow()`, ensuring page + IPC relay are ready before auto-updater starts. Main.js line ~291-301. Desktop only. |
| oneClick installer for auto-update | NSIS installer with `oneClick: false` caused "EasyDentalLab cannot be closed" errors during auto-update because the installer requires user interaction but runs in background after `quitAndInstall()`. **Fix:** Changed `package.json` NSIS config to `oneClick: true` (silent install, no prompts). Also added `runAfterFinish: true` to relaunch automatically. Line ~62-68. Desktop only. |
| Force quit before auto-update | `quitAndInstall()` wasn't closing windows cleanly, leaving background Electron processes running, which blocked the installer. **Fix:** Added force-close logic in `install-update` IPC handler: close all windows with `removeAllListeners('close')`, then `setImmediate(() => autoUpdater.quitAndInstall(false, true))` to ensure windows close before quit. Main.js line ~250-262. Desktop only. |
| Main process log relay | No way to see main process console.log output in renderer DevTools, making auto-updater debugging impossible. **Fix:** Added `global.sendLogToRenderer()` helper in `did-finish-load` that sends IPC events with log messages. Renderer listens via `onMainProcessLog` and displays with `[MAIN]` prefix. Main.js line ~297-301, preload.js line ~17, renderer line ~5781-5783. Desktop only (debug feature). |
| IPC connectivity test | Added `main-process-ready` event sent immediately on `did-finish-load` to verify IPC is working. Renderer logs "🚀 MAIN PROCESS IPC TEST" with PID when received. Used to diagnose that IPC was functional but auto-updater was crashing. Main.js line ~293-296, preload.js line ~17, renderer line ~5776-5778. Desktop only (debug feature). |
| **v2.3.18 Fix** | **Modal closes when clicking away — Windows focus bug** |
| Form disappears on ALT+TAB | **Bug:** When working on estimate/invoice form and clicking to another program (to check prices), the form closes when clicking back to app. **Root cause:** Windows treats click-to-activate as both activating window AND processing click event. If click lands on modal overlay, it triggers close. **Fix:** Added `windowJustFocused` ref + focus listener in Modal component. Overlay clicks ignored for 300ms after window gains focus. Lines ~1346-1378 (desktop renderer), ~1362-1392 (web app). Both versions. |
| **v2.3.19 Fix** | **Auto-update "could not be closed" error** |
| Auto-update fails with close error | **Bug:** When clicking "Restart Now" after update downloads, error "EasyDentalLab could not be closed" appears and install fails. **Root cause:** `window.close()` is too gentle and `setImmediate()` doesn't wait long enough for windows to close before installer runs. **Fix:** Changed to `window.destroy()` (forceful immediate close) + 500ms delay before `quitAndInstall()`. Main.js line ~249-263. Desktop only. |
| **v2.3.20 Fix** | **Auto-update still blocked by before-quit handler** |
| "Could not be closed" error persists | **Bug:** Even with v2.3.19, "could not be closed" error still appears during updates. **Root cause:** `before-quit` handler calls `event.preventDefault()` and waits 2 seconds to flush data, blocking the quit process during updates. **Fix:** Added `isUpdating` flag (line ~352) that's set before quit; `before-quit` handler checks flag and skips flush logic during updates. Removed 500ms delay, call `quitAndInstall()` immediately after destroying windows. Main.js lines ~249-263, ~351-372. Desktop only. |
| **v2.3.21 Fix** | **Changed quit approach - use app.exit() instead** |
| "Could not be closed" still appears | **Bug:** Even with v2.3.20, error persists. **Root cause:** `quitAndInstall()` itself may have coordination issues with NSIS installer. **Fix:** Completely changed approach: replaced `quitAndInstall()` with `app.exit(0)` (forceful immediate exit). With `autoInstallOnAppQuit: true` enabled (line ~159), electron-updater automatically handles installation when app exits. Cleaner separation of concerns. Main.js line ~249-263. Desktop only. |
| **v2.3.22-23 Fixes** | **Nuclear options - still failed** |
| Error persists | **v2.3.22:** Changed to `process.exit(0)` + removed ALL event listeners. **v2.3.23:** Back to basics, just `quitAndInstall(true, true)`. Both still showed "cannot be closed" error. **Learning:** Problem is NOT with quit code - quit works fine. Issue is installer detecting background process still running. Desktop only. |
| **v2.3.24 Fix** | **FINAL FIX - Disabled oneClick installer** |
| "Cannot be closed" - root cause found | **Bug:** Error appears when INSTALLER runs (not when app quits). Message: "EasyDentalLab cannot be closed. Please close it manually and click Retry." Appears even with manual installer download. **Root cause:** oneClick installer has race condition - tries to run while background electron process is still shutting down. Even though app appears closed, process takes 1-2 seconds to fully exit. Installer checks immediately, sees "running", blocks installation. **Fix:** Disabled oneClick installer (`oneClick: false` in package.json line ~63). Regular NSIS installer shows UI and waits properly for app exit. **Trade-off:** Updates show installer UI (user clicks through), not fully silent anymore. **Recovery:** Users stuck on v2.3.16-23 need complete cleanup: delete all registry entries + folders, reboot, fresh install v2.3.24. **Why it persisted:** Manual registry deletion after failed updates created broken installation state, making fresh installs also fail. Main.js changes reverted to simple `quitAndInstall(true, true)`. Desktop only. |
| **v2.3.25 Feature** | **Tariffs.csv is Source of Truth** |
| Tariff sync architecture redesign | **Problem:** Embedded CSV was only used on first load; editing Tariffs.csv in Excel had no effect; multi-PC sync didn't work for tariff prices. **Solution:** Added `readTariffsFromFolder()` helper function that reads Tariffs.csv from backup folder. Modified `loadDataFromFolder()` to load tariffs from CSV and override all other sources (localStorage, JSON backup, embedded CSV). **Priority order:** Tariffs.csv (1st) → JSON backup (2nd) → localStorage (3rd) → embedded CSV (4th). **Result:** Edit prices in Excel → restart app → changes loaded automatically. Multi-PC sync: edit on PC1 → Tariffs.csv syncs via Dropbox → PC2 auto-loads on startup. Single source of truth for tariff codes/prices. Web app lines ~957-991, desktop app lines ~957-995. Both versions. |
| **v2.3.26-30 Attempts** | **Auto-Update Installer Failure - Multiple Failed Attempts** |
| Installer error persisted through 5 versions | **Bug:** "failed to uninstall old application files" error persisted despite multiple approaches. **v2.3.26:** app.exit(0) with 1.5s delay. **v2.3.27:** 5s delay + multiple kill retries. **v2.3.28:** NSIS customInit macro with taskkill. **v2.3.29:** preInit macro (runs before NSIS checks). **v2.3.30:** oneClick=true (overwrite without uninstall). **All failed** with same error. **Root cause:** NSIS uninstaller itself was the problem, not the quit strategy. Desktop only. |
| **v2.3.31 Fix** | **Auto-Update Installer - NUCLEAR SOLUTION WORKED** |
| Manual directory deletion before install | **Solution:** Bypass NSIS uninstaller entirely. NSIS preInit macro now runs `rmdir /S /Q %LOCALAPPDATA%\Programs\easydentallab` to manually delete entire installation directory BEFORE NSIS starts installing. **Strategy:** Kill processes → delete directory → install fresh into empty location. **Result:** ✅ Auto-update finally works. No old files = no uninstall = no uninstall error. User confirmed: "it worked". Desktop only. |
| **v2.3.32-33 Fixes** | **Upgrade Notification Removal** |
| Yellow banner showed on every update | **v2.3.32 attempt:** Conditional notification (only show if no backup folder). **Failed:** `_backupFolderPath` not set yet when upgrade check runs. **v2.3.33 solution:** Removed upgrade notification system entirely. Since v2.3.25, Tariffs.csv is source of truth and loads automatically on startup, making notification redundant. **Result:** No more yellow "New tariff data available" banners. Both versions. |
| **v2.3.34 Fix** | **Auto-Restart After Update** |
| App didn't restart after update | **Bug:** v2.3.31-33 updated successfully but user had to manually restart app. **Root cause:** oneClick installer's runAfterFinish not working. **Fix:** Added customInstall NSIS macro that explicitly launches app after installation: `Exec "$INSTDIR\${APP_EXECUTABLE_FILENAME}"`. **Result:** Complete auto-update experience - click Restart Now → update → app relaunches automatically. Desktop only. |
| **v2.3.35 Cleanup** | **Remove Debug Button** |
| Debug auto-update button in Help section | **Removed:** "Debug: Auto-Update Test - Check for Updates Now" button. **Reason:** Auto-update works reliably and checks automatically on startup. Button was developer-only feature that could confuse dental lab users. **Result:** Cleaner Help section UI. Desktop only. |
| **v2.3.36 Features** | **Unsaved Changes Protection + Arrow Key Navigation** |
| Unsaved changes protection | All forms (EstimateForm, InvoiceForm, ClientForm, TariffForm, MacroForm) now warn before closing with unsaved data. Added `isDirty` state tracking to each form using `useMemo` — compares current form state with initial values (new forms check if any field has data, edit forms detect changes from original). Added `onDirtyChange` callback prop to notify parent components. Modal component now accepts `onCloseAttempt` callback that's invoked before closing. Shows confirmation dialog: "You have unsaved changes. Discard changes and close?" when user clicks overlay or X button with dirty form. Both desktop (renderer/index.html) and web (EasyDentalLab.html) versions. Lines ~3984-4020 (EstimateForm), ~4315-4351 (InvoiceForm), ~2958-2986 (ClientForm), ~3323-3349 (TariffForm), ~3637-3665 (MacroForm). |
| Arrow key dropdown navigation | CodeInput component now supports keyboard navigation. ArrowDown navigates to next item when dropdown open; confirms selection and adds new line when closed. ArrowUp navigates to previous item. Enter confirms selection. Escape closes dropdown. Added auto-scroll feature using `useEffect` + `dropdownRef` to keep highlighted item visible during navigation (calculates item position vs container bounds, scrolls if needed). Excel-like workflow for faster data entry. Both desktop and web versions. Lines ~1564-1687 (desktop renderer), ~1579-1733 (web app). |
| Modal grace period increased | Changed Modal component grace period from 300ms to 1000ms. Fixes Windows click-to-focus issue where clicking app window after ALT+TAB was treated as both window activation AND overlay click, causing forms to close. Longer grace period ensures overlay clicks within 1 second of window gaining focus are ignored. Lines ~1337-1367 (desktop renderer), ~1352-1382 (web app). Both versions. |
| **v2.3.37-40 Updates** | **Sortable Tables + Sequential Code Display** |
| Sortable columns | Added `SortableColumnHeader` component with tri-state sorting (ascending → descending → default order). Applied to all 5 pages: Invoices, Estimates, Clients, Tariffs, Macros. Click column header to toggle sort. Both desktop and web versions. |
| Bottom panels on Invoices/Estimates | Added row selection + bottom panel showing line items when invoice/estimate row is clicked. Allows quick preview of what's in each document without opening edit form. Both versions. |
| Code dropdown positioning | Fixed dropdown positioning from `right:0` to `left:0`, increased z-index from 100 to 1000. Dropdown now appears in correct position above table rows. Lines ~1789 (desktop), ~1788 (web). Both versions. |
| Sequential code display | Changed dropdown filtering from exact match (`includes()`) to sequential display using `>=` comparison. Dropdown shows 5 codes before the match and 45 after, sorted numerically. As user types "9604", codes around 9604 appear (9600, 9601, ... 9604, ... 9650). Lines ~1631-1657 (desktop), ~1631-1666 (web). Both versions. |
| **v2.3.41 Fix** | **Dropdown Highlights Matched Code** |
| Code dropdown highlight behavior | Fixed CodeInput to highlight the matched code instead of always highlighting first item. Modified filtered useMemo to return `{ items, matchIdx }` where matchIdx is the position of the matched code in the list (typically position 5 since we show 5 codes before the match). Added useEffect to update hlIdx to matchIdx when query changes. Removed conflicting useEffect that reset hlIdx to 0 on filtered.length change. Removed setHlIdx(0) from onChange handler. Result: As user types "9604", code "9604" (or closest >= "9604") is highlighted at position 5 with visual context. Arrow keys fine-tune selection. Excel-like workflow minimizes input time. Lines ~1615-1667, ~1772 (desktop renderer), ~1631-1666, ~1779 (web app). Both versions. **REGRESSION:** Broke Down Arrow navigation (fixed in v2.3.42). |
| **v2.3.42 Fixes** | **Down Arrow Navigation + Duplicate Banners** |
| Down Arrow navigation broken | v2.3.41 broke Down Arrow workflow - would navigate in dropdown instead of confirming and adding new line. Root cause: Down Arrow handler checked `if (open && filtered.length > 0)` - since dropdown stays open when typing, it would navigate instead of confirm. Fix: Changed Down Arrow to ALWAYS confirm highlighted code and add new line (removed conditional). Lines ~1687-1711 (desktop renderer), ~1694-1718 (web app). Result: Original fast workflow restored - type code, press Down Arrow, go to next line. Up Arrow for fine-tuning selection before confirming. Both versions. |
| Duplicate green restart banners | Two green "Restart Now" banners showing when update ready. Root cause: Two complete update banner systems running in parallel - old `updateBanner` state (lines 6832-6851, 6942-7050) and new `updateStatus` state (lines 6665-6714, 7140-7178). Both listening to same events, both rendering banners. Fix: Removed entire old updateBanner system (state, event listeners, JSX rendering). Kept only updateStatus system. Desktop only. |
| **v2.3.43 Update** | **Code Dropdown Display Improvements** |
| Code dropdown visibility | Code numbers were cut off, scrollbar required mouse interaction, display not clear. Root cause: dropdown too narrow (360px), scrollbar visible, code font too small (12px), no text truncation. Fix: Increased width to 500px; made code numbers 14px/bold(700)/blue/monospace with whiteSpace:"nowrap"; hidden scrollbar with CSS (.code-dropdown::-webkit-scrollbar { display: none; }, scrollbarWidth:"none", msOverflowStyle:"none"); improved flexbox layout with description truncation (textOverflow:"ellipsis"); made price green/bold. Lines ~270 (CSS), ~1775-1790 (desktop dropdown), ~1792-1807 (web dropdown). Result: Full code numbers visible, keyboard-only navigation (auto-scroll works without visible scrollbar), clearer professional display. Both versions. |
| **v2.3.47 Update** | **Discount Settings Preserved on Copy/Convert** |
| Discount not preserved | When copying an estimate/invoice or converting estimate to invoice, discount settings (discountEnabled + discountPercent) were reset to defaults. Root cause: `toInvoice()`, `copyEstimate()`, and `copyInvoice()` did not include discount fields in the new document creation. Fix: Added `discountEnabled` and `discountPercent` to all three functions, copying the values from source document in all modes (all/patient/detail). Lines ~4468-4480 (toInvoice), ~4485-4536 (copyEstimate), ~4933-4983 (copyInvoice) in both desktop renderer and web app. Result: Discount settings now preserved when duplicating or converting documents, reducing data re-entry. Both versions. |
| **v2.3.48 Update** | **Code Selection + Input Freeze Bugs Fixed** |
| Wrong code selected on Down Arrow | When typing a code to navigate dropdown (e.g., "9600"), then clicking a different code (e.g., "9610") and pressing Down Arrow, it selected the originally typed code ("9604") instead of the clicked code. Root cause: Down Arrow handler used stale `hlIdx` (highlighted index) instead of checking if value was already set by click. Also, onMouseDown didn't update hlIdx before calling pick(). Fix: Modified Down Arrow handler to check `if (!value \|\| value.trim() === "")` before using hlIdx - if value already set (from click), just close dropdown without re-selecting. Added `setHlIdx(idx)` to onMouseDown handler so clicks update hlIdx immediately. Lines ~1689-1720 (CodeInput ArrowDown handler), ~1782 (onMouseDown) in both desktop renderer and web app. Result: Clicking a code then pressing Down Arrow now correctly adds the clicked code, not the typed/highlighted code. Both versions. |
| Form inputs become uneditable | After using app for a while (copying estimates, entering invoices), input fields (surname, name, medical aid) became uneditable - clicking inside them did nothing, couldn't change text. Works fine on fresh app launch but breaks after repeated use. Root cause: Modal component's `windowJustFocused` grace period was set to 1000ms (v2.3.36 increased it from 300ms). This long timeout was blocking legitimate clicks on form inputs - the grace period is meant to prevent accidental overlay clicks when regaining window focus, but 1000ms is too long and was interfering with normal input interaction. Fix: Reduced `windowJustFocused` timeout from 1000ms back to 200ms - enough to prevent accidental overlay clicks but short enough to not block legitimate form input clicks. Line ~1346 (Modal component) in both desktop renderer and web app. Result: Form inputs remain fully editable throughout entire session, even after many operations. Both versions. |
| **v2.3.59 Update** | **Clicked Code Not Registering** |
| Clicked code not applied to invoice | When typing a code to navigate dropdown (e.g., "9600"), then clicking a different code from the filtered list (e.g., "9602"), the typed code "9600" appeared on the invoice instead of the clicked code "9602". Root cause: Input's onChange handler called parent's onChange on every keystroke, setting item.code to the typed value; when user clicked a different code, onSelect was called but the typed value had already been saved to parent state. Fix: Removed `onChange(e.target.value)` call from input's onChange handler (line 1806 desktop, 1821 web) - typing now only updates local query state; onSelect handles ALL code updates when user clicks or confirms a selection. Added enhanced blur handler that auto-selects exact code match when user types and tabs away without clicking. Lines ~1623 (handleBlur desktop), ~1639 (handleBlur web), ~1806 (input onChange desktop), ~1821 (input onChange web). Result: Clicking a code from dropdown now correctly registers that code on invoice/estimate, not the typed search query. Both versions. |
| **v2.3.60 Update** | **Arrow Navigation Double-Pick Bug + Improved Keyboard UX** |
| Arrow navigation selects wrong code | When navigating with arrow keys and pressing Enter (or Down Arrow), wrong code was selected. Root cause: **Double-pick race condition** - Enter and Down Arrow handlers called `pick()` twice (first using `filtered[hlIdx]` from arrow navigation, then inside `confirmAndMoveToQty()` which recalculated `filtered` array after first pick updated parent state, causing `filtered[hlIdx]` in second pick to be a different code). Also, ArrowDown couldn't navigate DOWN in dropdown (only ArrowUp worked), creating asymmetric UX. Fix: Refactored to single-pick pattern - removed `confirmAndMoveToQty()` redundant picking; split into `moveToQtyField()` (just moves focus) and `confirmAndAddLine()` (picks once + adds line) helpers; Enter now picks once using `filtered[hlIdx]` then calls `moveToQtyField()`; Ctrl+Enter calls `confirmAndAddLine()`; ArrowDown when dropdown open now navigates down (`setHlIdx(prev => Math.min(prev + 1, filtered.length - 1))`); ArrowDown when closed confirms and adds line (legacy behavior). Updated tooltip to show all shortcuts. Rewrote Help section "Tips & Keyboard Shortcuts" with complete navigation guide. Lines ~1677-1761 (CodeInput in web), ~1677-1746 (desktop), ~1854 (tooltip web), ~1839 (tooltip desktop), ~5713-5721 (Help web), ~5770-5778 (Help desktop). Result: Clean, predictable navigation - ArrowUp/ArrowDown navigate within dropdown, Enter confirms selection, Ctrl+Enter adds new line, each key picks exactly once (no race conditions). Both versions. |
| **v3.0.38 Update** | **Clickable Estimate References on Invoices** |
| Clickable estimate reference | When viewing invoices converted from estimates, the estimate reference badge showed "Est #123" as static text — users couldn't view the original estimate. Root cause: No interactivity on the badge. Solution: Created new `EstimateViewer` component (`src/components/ui/EstimateViewer.tsx`) displaying read-only estimate with Print/PDF/WhatsApp buttons; made estimate reference badge clickable with hover effect (purple background → brighter purple on hover); added `viewingEstimate` state and `handleViewEstimate()` function to Invoices page; updated Estimates page `handleConfirmDelete()` to clean up invoice references when estimate is deleted (`estimateRef = null`). Result: Users can click "Est #123" badge to view original estimate in modal; deleted estimates automatically remove orphaned references. Desktop only (TypeScript version). |
| **v3.0.64 Fix** | **Save as Macro Feature Not Working** |
| Sparkles button does nothing | **Bug:** Clicking "Save as Macro" (sparkles ✨) button on Invoices and Estimates pages did nothing - no dialog appeared, no macro was created. **Root cause:** Browser's `prompt()` function doesn't work reliably in Electron environment; the function call failed silently, preventing modal from appearing and macro from being created. **Solution:** Replaced `prompt()` with proper modal dialog system: (1) Created new modal state (`showMacroModal`, `macroInvoice`/`macroEstimate`, `macroName`) in both pages, (2) Refactored `saveAsMacro()` into `openMacroModal()` (opens modal with default name like "Invoice #123 Macro") and `handleSaveMacro()` (creates macro from modal), (3) Added dedicated modal component with Input field for macro name, Enter key support for quick creation, and Create/Cancel buttons, (4) Enhanced Input component with `onKeyDown` prop support for keyboard handling, (5) Enhanced Button component with `style` prop support for flex layout. **Files modified:** Estimates.tsx (added modal state, handlers, and JSX), Invoices.tsx (added modal state, handlers, and JSX), Input.tsx (added onKeyDown prop to interface and both input/textarea elements), Button.tsx (added style prop to interface and merged into component styles). **Result:** Save as Macro now fully functional - user clicks sparkles button → modal opens with suggested name → user can edit name or press Enter → macro created with success alert; works identically on both Invoices and Estimates pages. Desktop only. |
| **v3.0.63 Fix** | **Medical Aids Edit Modal Not Displaying** |
| Edit button does nothing | **Bug:** Clicking Edit button on Medical Aids page showed nothing - no modal, no form, no way to edit medical aid names or plans. **Root cause:** Modal component requires `open={true}` or `isOpen={true}` prop to display (Modal.tsx line 18: `const modalOpen = open ?? isOpen ?? false`); form modal at line 433 was missing this prop, so even though `showForm` state was true (component was created), the modal's internal `modalOpen` defaulted to `false` and didn't render. **Solution:** Added `open={true}` prop to Modal component. **Files modified:** MedicalAids.tsx (1 line). **Result:** Edit button now opens modal with medical aid name and plans editor; Cancel/Escape close modal; Update saves changes; complete Medical Aids CRUD functionality working. User testing confirmed: page loads, Edit opens modal, Search filters list, all features functional in v3.0.63. Desktop only. |
| **v3.0.62 Fix** | **Medical Aids Comprehensive Null-Safety** |
| Second crash (.length on undefined) | **Critical bug:** Medical Aids page crashed with "Cannot read properties of undefined (reading 'length')" - second crash after v3.0.61 fix. **Root cause:** Multiple `.length` accesses on undefined arrays: `aid.plans.length`, `preview.added.length`, `preview.removed.length` all crashed when arrays were undefined. **Solution:** Comprehensive null guards added to ALL array accesses: (1) Table rendering (lines 348, 364, 372, 408): all `aid.plans` → `(aid.plans ?? [])`, (2) Preview modal (lines 560, 564, 573-586, 593-606): all `preview.added` and `preview.removed` guarded with `?? []`, (3) Migration enhancement (lines 60-76): now ALWAYS creates clean `{ id, name, plans }` objects - no conditional return, ensures all fields exist, (4) Edit handler (line 116): added `(aid.plans \|\| [])` guard. **Files modified:** MedicalAids.tsx (14 null guards). **Result:** Medical Aids page bulletproof against undefined arrays; handles corrupted/legacy data gracefully; no cascading crashes. Desktop only. |
| **v3.0.61 Fix** | **Medical Aids Runtime Crash - COMPLETE FIX** |
| Medical Aids page crash | **Critical bug:** Clicking "Medical Aids" threw "Cannot read properties of undefined (reading 'localeCompare')" error; entire app went blank, sidebar disappeared, had to close app. **Root cause:** Sort function on line 88 called `a.name.localeCompare(b.name)` without null guards; medical aids with undefined names (from migration or old data) crashed the sort, unmounting entire React app. **Solution:** Added null coalescing guards throughout MedicalAids.tsx: (1) Migration fix (lines 60-76) ensures `name` is always a string, never undefined or object; converts non-string values to `'Unnamed Medical Aid'`, (2) Sort fix (line 92) changed to `(a.name ?? '').localeCompare(b.name ?? '')` - handles undefined names safely, (3) Filter fix (lines 87-88) added null guards to both medical aid and plan name checks, (4) Edit fix (line 115) changed `setFormName(aid.name)` to `setFormName(aid.name \|\| '')` - prevents undefined in form state. **Files modified:** MedicalAids.tsx (4 fixes: migration, sort, filter, edit). **Result:** Medical Aids page no longer crashes on bad data; app stays responsive even with legacy/corrupted medical aid records; complete fix confirmed by user testing with DevTools logging. Desktop only. |
| **v3.0.60 Fix** | **Medical Aids Blank Screen + Bilingual Help** |
| Medical Aids page blank screen | **Critical bug:** Clicking "Medical Aids" in sidebar showed blank screen, couldn't navigate back to dashboard, had to close app. **Root cause:** TypeScript build was failing silently due to unused type imports in MedicalAidRates.tsx (line 2: `MedicalAid`, `Tariff`, `MedicalAidTariff` declared but never used). When build fails, electron-builder packages old/broken dist/ JavaScript instead of updated code, causing blank screen when component tries to load. **Solution:** Removed unused type imports from MedicalAidRates.tsx line 2; build now succeeds and generates fresh JavaScript. **Bilingual Help System:** Created external content file `src/constants/helpContent.tsx` with HelpTopic interface; refactored HelpSection.tsx to lightweight UI component (~110 lines); added language toggle (English/Afrikaans) with localStorage persistence (key: 'edl_help_lang'); all 16 help topics now have full bilingual content using helper components (H, P, UL, OL). **Files modified:** MedicalAidRates.tsx (removed unused imports), HelpSection.tsx (refactored), helpContent.tsx (created), initialData.ts (version bump to 3.0.60). **Result:** Medical Aids page loads correctly; users can manage medical aids/plans; complete bilingual help for South African users. Desktop only. |
| **v3.0.58 Fix** | **Medical Aids Edit - Root Cause Fixed** |
| Medical Aids edit button broken | **Critical bug:** Clicking Edit on a medical aid, making changes, and clicking Save did nothing - changes weren't saved. **Root cause:** `genId()` was regenerating random IDs on every component render. When user clicked Edit, component re-rendered, all medical aids got NEW random IDs. When user clicked Save, `editing.id` (from previous render) never matched `m.id` (from current render), so the `.map(m => m.id === editing.id ? {...} : m)` always returned false and no update happened. **Solution:** Three-part fix: (1) One-time migration via useEffect converts old data to new structure with STABLE IDs (based on name + timestamp + index, NOT random genId), (2) Removed redundant normalization that was calling genId() on every render, (3) Simplified save/delete functions to just use the migrated data directly from state. **Migration safety:** useEffect runs once, checks if data needs migration (`typeof item === 'string' \|\| !item.id \|\| !Array.isArray(item.plans)`), converts legacy strings to `{id, name, plans: []}` objects, sets `migrated` flag to prevent re-running. **Files modified:** MedicalAids.tsx (complete rewrite of ID handling). **Result:** Edit, delete, and plans display now work correctly; stable IDs prevent render-cycle bugs. Desktop only. |
| **v3.0.95 Fix** | **License Gate Blocking App on Startup** |
| License gate blocking all users | **Critical bug:** After v3.0.94 update, desktop app asked for license key on startup, blocking all users from accessing the app. **Root cause:** Desktop TypeScript version didn't have developer bypass that web version had; when `LICENSE_PUBLIC_KEY_B64` is placeholder string `'REPLACE_WITH_PUBLIC_KEY_FROM_KEY_GENERATOR'`, app should run without license validation. **Solution:** Added developer bypass to desktop version: (1) **license.ts** — Added check at start of `validateLicenseKey()` that returns valid full license when public key is placeholder (line ~107-118), (2) **App.tsx** — Added check before license validation that skips entire license check in developer mode (line ~47-59), (3) **LicensePayload type** — Added optional `issued` field for license metadata. **Build Fix:** First v3.0.95 release had blank screen (missing compiled renderer); rebuilt with proper `npm run build` in renderer-new before packaging. **Files modified:** `renderer-new/src/utils/license.ts` (added bypass check), `renderer-new/src/App.tsx` (added bypass before license check), `renderer-new/src/types/license.ts` (added issued field). **Result:** App now runs without license key when public key is placeholder; license system remains in code, ready to activate when real public key configured; full desktop app functionality restored. Desktop only. |
| **v3.0.96 Fix** | **CSV Parsing Bug Causing Missing 8000 Codes** |
| Missing 8000 tariff codes + wrong language descriptions | **Critical bug:** All tariff codes starting with 8000 disappeared (341 codes shown instead of 364); language selection showing wrong descriptions (English/Afrikaans mixed up). **Root cause:** CSV parser using naive `split(',')` which breaks when fields contain commas inside quotes; also couldn't handle both CSV formats (with/without ID column). **Column shift issue:** Legacy CSV had 9 columns (ID,UserCode,TariffCode,...), new CSV had 8 columns (UserCode,TariffCode,...). Parser expected old format, causing all values to shift left by one column. 8000 codes ended up in ID column position (column 0) and were ignored. **Quote handling issue:** 18 tariff rows had unquoted commas in Afrikaans descriptions (e.g., "Vuurvaste model, per eenheid"), causing field splits and column misalignment. **Solution:** Implemented proper quote-aware CSV parsing: (1) **State machine parser** — Tracks `inQuote` flag, toggles on `"`, only splits on `,` when not inside quotes, (2) **Auto-detect CSV format** — Checks header row with `header.startsWith('id,')` to detect ID column presence; uses column offset logic (offset = hasIDColumn ? 1 : 0) to read correct columns regardless of format, (3) **Column validation** — Logs warnings when row length doesn't match expected column count to catch corruption early, (4) **Fixed all parser functions** — parseTariffCSV(), parseMacroCSV(), parseMedicalAidsCSV() all now quote-aware, (5) **Fixed CSV builder** — buildTariffsCSV() now properly quotes fields containing commas when writing CSV. **Data fixes:** Python script fixed 18 corrupted rows with unquoted commas; corrected categories for rows 9312, 9313, 9320. **Files modified:** `renderer-new/src/utils/csv.ts` (4 parser functions rewritten with proper CSV parsing + quoting + column offset detection). **Result:** Language selection now works correctly; all 364 tariff codes restored (including all 8000 codes); backward compatible with both old (9-column) and new (8-column) CSV formats. Desktop only. |
| **v3.0.97 Fix** | **Discount Checkbox Copying on Invoice/Estimate Copy** |
| Discount checkbox stays enabled when copying | **Bug:** When copying invoices/estimates or converting estimates to invoices, discount settings (enabled checkbox + percentage) were copied from the original document instead of defaulting to disabled; users experienced unintended discounts being applied to new copies. **Root cause:** `copyInvoice()`, `copyEstimate()`, and `toInvoice()` functions were copying `discountEnabled` and `discountPercent` fields from source documents (implemented in v2.3.47 for feature parity). **Solution:** Changed all three copy/convert functions to always default discount to **disabled** (unchecked) with 15% as the default percentage: (1) **copyInvoice()** — All 3 modes (all/patient/detail) now initialize discount as disabled, (2) **copyEstimate()** — All 3 modes (all/patient/detail) now initialize discount as disabled, (3) **toInvoice()** — Estimate-to-invoice conversion now creates invoice with discount disabled. **Files modified:** `renderer-new/src/components/pages/Invoices.tsx` (removed discount copying from lines 187-188, 197-198, 206-207), `renderer-new/src/components/pages/Estimates.tsx` (removed discount copying from lines 200-201, 213-214, 222-223, changed toInvoice lines 156-157 to hardcoded defaults). **Result:** All copied/converted documents now start with discount checkbox **unchecked** regardless of original document's discount state; users must manually enable discount on each new copy if needed; prevents accidental discount application. Desktop only. |
| **v3.0.98 Fix** | **Language Defaulting + Description Refresh on Copy/Convert** |
| Afrikaans descriptions on copies even when English selected | **Bug 1:** When copying invoices/estimates, `lang` field was copied from original — if original was Afrikaans, copy also opened as Afrikaans. **Bug 2:** Item descriptions were NOT refreshed using `descForLang()` during copy operations — Afrikaans text carried over verbatim to new copies even when lang was later changed. **Root cause:** `copyInvoice()` and `copyEstimate()` initialized `lang = inv/est.lang` (copying from source); item refresh map only updated `tariffCode` and `price`, never `description`. **Solution:** (1) Changed `lang` initialization to `'en'` default in both copy functions; removed `lang = inv/est.lang` from 'patient' mode; (2) Added `description: descForLang(tr, 'en')` to all item maps in copy functions; (3) `toInvoice()` preserves `est.lang` (expected for convert) but now refreshes descriptions with `descForLang(tariff, estLang)`; (4) Added `descForLang` import to both Invoices.tsx and Estimates.tsx. **Files modified:** `renderer-new/src/components/pages/Invoices.tsx` (import + lang + descriptions), `renderer-new/src/components/pages/Estimates.tsx` (import + lang + descriptions + toInvoice). **Result:** Copied documents default to English with English descriptions; convert estimate→invoice preserves language but refreshes descriptions; no more Afrikaans text bleeding into English copies. Desktop only. |

## License System

### Current State
A **complete Ed25519-based license system** is already coded into the app (lines 13–75 of `EasyDentalLab.html`). It is **built but not yet activated** — the gate is bypassed by a placeholder public key.

### How It Works
- **Key format**: `PAYLOAD_B64URL.SIGNATURE_B64URL` — base64url-encoded JSON payload + Ed25519 signature
- **Payload fields**: `email`, `type` ("trial" or "full"), `expires` (ISO date, optional), `app`
- **Validation**: `crypto.subtle.verify` (WebCrypto API) — fully offline, no internet required
- **Persistence**: Valid key stored in `localStorage` under `"edl_license_key"`
- **Online revocation** (optional): Can POST to `LICENSE_VALIDATION_URL`; disabled by default (`LICENSE_ONLINE_CHECK = false`)

### License States & UI
| State | UI behaviour |
|-------|-------------|
| No key stored | `LicenseEntryScreen` — blocks app, prompts for key |
| Valid full key | App runs normally, no banner |
| Valid trial key | App runs with countdown banner; red urgent banner when ≤ 7 days left |
| Expired key | `LockScreen` — blocks app, shows "Trial Expired"; user can clear and re-enter |
| Invalid signature | Error: "Invalid license signature." |
| Malformed key | Error: "Malformed license key." |

### Support Files
```
license/
├── keyGenerator.html   # Developer tool — generate key pairs + sign license keys
├── licenseValidator.js # Validator logic (also inlined in EasyDentalLab.html)
└── validate.php        # Optional backend for online revocation (incomplete reference)
```

### Activating the License Gate (when ready to ship)
1. Open `license/keyGenerator.html` in a browser
2. Click **Generate New Key Pair** — **keep the private key secret** (never ship it)
3. Copy the public key output
4. In `EasyDentalLab.html`, replace `LICENSE_PUBLIC_KEY_B64 = "REPLACE_WITH_PUBLIC_KEY_FROM_KEY_GENERATOR"` with the real public key
5. Gate is now live — anyone without a valid signed key hits the lock screen

### Generating a Tester Trial Key
1. Open `license/keyGenerator.html`
2. Paste your **private key**
3. Fill in: email = tester's email, type = `trial`, expires = test end date
4. Click **Sign Key** — copy the output and send to the tester
5. App shows countdown banner; locks when expired. Source code stays safe.

### Key Constants (top of EasyDentalLab.html)
```javascript
const LICENSE_PUBLIC_KEY_B64 = "REPLACE_WITH_PUBLIC_KEY_FROM_KEY_GENERATOR"; // ← replace to arm
const LICENSE_ONLINE_CHECK   = false;          // set true to enable revocation endpoint
const LICENSE_VALIDATION_URL = "https://your-endpoint.com/api/validate"; // ← set if using online check
const LICENSE_STORAGE_KEY    = "edl_license_key";
```

---

## Desktop Compilation (Electron)

### ✅ Phase 2 Status: COMPLETE (May 17, 2026)

**Implementation time:** 1.5 hours (automated via Claude Code)

**Packager chosen:** Electron 28.3.3

**Deliverables:**
- ✅ Windows installer: `EasyDentalLab Setup 2.0.0.exe` (76 MB, ARM64)
- ✅ macOS installer: `EasyDentalLab-2.0.0-arm64.dmg` (90 MB, ARM64/Apple Silicon)
- ✅ Linux installer: `EasyDentalLab-2.0.0-arm64.AppImage` (100 MB, ARM64)

**Location:** `EasyDentalLab-Desktop/build/`

**Installation guide:** See `EasyDentalLab-Desktop/INSTALLERS-README.md`

### Implementation Summary
**Completed changes:**
- ✅ Project structure created (`package.json`, `main.js`, `preload.js`, `electron-builder.yml`)
- ✅ File System Access API → Electron IPC (complete rewrite of `pickBackupFolder()`, `writeBackupFile()`, `readMedicalAidsFromFolder()`, `saveClaimPDF()`, `autoBackupCSVs()`)
- ✅ CDN libraries → Local vendor files (React 18.2.0, Babel 7.23.9, jsPDF 2.5.1 bundled in `renderer/vendor/`)
- ✅ IndexedDB persistence → Config file persistence (`app.getPath('userData')/backup-config.json`)
- ✅ Browser permissions → Native folder picker (`dialog.showOpenDialog`)
- ✅ Blob writes → Node.js `fs.promises.writeFile` via IPC
- ✅ Subfolder creation → `fs.mkdir` with `{ recursive: true }`

**Code signing:**
- macOS: Ad-hoc signed (no Apple Developer certificate) — "unidentified developer" warning on first launch
- Windows: Unsigned (no code signing certificate) — SmartScreen warning on first launch

### Implementation Details

**What was replaced:**
- Browser `window.showDirectoryPicker()` → Electron `dialog.showOpenDialog()` via IPC
- Browser `FileSystemHandle` API → Node.js `fs.promises` via IPC
- IndexedDB handle persistence → Config file (`backup-config.json` in `userData`)
- CDN script tags → Local vendor files (`renderer/vendor/`)
- Global `_backupDirHandle` → Global `_backupFolderPath` (stores path string instead of handle)

**IPC Architecture:**
```
Renderer Process (React UI)
    ↓ window.electronAPI.selectBackupFolder()
Preload Script (contextBridge)
    ↓ ipcRenderer.invoke('select-backup-folder')
Main Process (Node.js)
    ↓ dialog.showOpenDialog() → fs.writeFile()
    ↓ returns { success: true, path: "/folder/path" }
```

**Modified functions in `renderer/index.html`:**
- `initAutoBackup()` — calls `window.electronAPI.getBackupFolder()` on startup
- `pickBackupFolder()` — calls `window.electronAPI.selectBackupFolder()`
- `clearBackupFolder()` — calls `window.electronAPI.clearBackupFolder()`
- `writeBackupFile()` — calls `window.electronAPI.writeBackupFile(filename, content)`
- `readMedicalAidsFromFolder()` — calls `window.electronAPI.readBackupFile("MedicalAids.csv")`
- `saveClaimPDF()` — converts blob to data URL, calls `window.electronAPI.writeSubfolderFile("Send to Direct Claiming", filename, dataUrl)`
- `autoBackupCSVs()` — simplified (no permission checks, just writes)
- `AutoBackupCard` — `supported` check now `!!window.electronAPI` (true in Electron)

**All other code unchanged** — React components, data structures, localStorage, license system, print/PDF logic, dark mode, payment allocation, etc. work identically.

### Known Limitations

1. **Icons:** Electron defaults used (not dental-themed) — replace `resources/icon.ico`, `icon.icns`, `icon.png` and rebuild
2. **Architecture:** ARM64 only (built on Apple Silicon) — x64 requires rebuild on Intel machine
3. **Code signing:** None (warnings expected on first launch) — optional Apple/Windows certificates cost $99–$200/year
4. **Linux .deb:** Broken (96 bytes) — use AppImage instead (self-contained, works on all distros)

### Future Improvements (Optional)

- **Tauri v2.0** — Rebuild with Tauri for 5–10 MB installers (95% smaller than Electron)
- **x64 builds** — Build on Intel machines for wider compatibility
- **App icons** — Create dental-themed icons (tooth logo, "EDL" monogram, etc.)
- **Code signing** — Purchase Apple Developer + Windows code signing certificates
- **Auto-updater** — Integrate `electron-updater` for silent background updates
- **Backup encryption keyring** — Use OS keyring (Windows DPAPI, macOS Keychain) instead of storing password in localStorage

---

## Common Tasks

**📖 For maintenance procedures (updates, releases, CSV handling), see [MAINTENANCE-GUIDE.md](MAINTENANCE-GUIDE.md)**

### Adding a new field to invoices
1. Add to the invoice object in `InvoiceForm` `onSave` call
2. Add input in `InvoiceForm` component
3. If it should print: add to `buildDocumentHTML` (wrap value in `escHtml()`)
4. If it should appear in PDF: add to `buildPDFBlob`
5. If converting from estimate: add to `toInvoice()` in the Estimates component

### Adding a new page/section
1. Add entry to `NAV` array (~line 3155)
2. Write the component
3. Add `case "id": return <Component .../>` in `renderPage()` (~line 3165)

### Modifying print layout
- Edit `buildDocumentHTML()` for browser print
- Edit `buildPDFBlob()` for PDF output (WhatsApp + Direct Claiming)
- Both must be updated for consistent output

### CSV format changes
- Update the embedded CSV template literal AND the parse function
- Update the `build___CSV()` function used by auto-backup
- Update the manual `exportCSV()` in the relevant component

### Adding/removing medical aids from the dropdown
- Edit `MedicalAids.csv` in the working folder in Excel — one name per row under `Name` header
- Reconnect the folder in Settings → Auto-Backup & Working Folder → Select Backup Folder to reload the list
- `AutoBackupCard.syncMedicalAids()` reads the file and calls `setData` to update `data.medicalAids`
- If no working folder is set, the embedded `EMBEDDED_MEDICAL_AIDS_CSV` constant is used as fallback
- Custom entry (not in list) is always allowed — type the name and press Enter

### Adding a new Help topic
- Add an entry to the `topics` array inside `HelpSection` (~line 2746)
- Each topic: `{ id, icon, title, content: <JSX/> }`
- Use the `H`, `P`, `UL`, `OL` shorthand components defined at the top of `HelpSection`

### Publishing a new release (desktop app auto-updates)
**CRITICAL:** Desktop apps check GitHub Releases for updates. Every code change to the desktop app MUST be published as a GitHub Release or users won't receive the update.

#### Option A: Automated Multi-Platform Publishing (Recommended)

**Quick Steps:**
1. **Update version number** in `EasyDentalLab-Desktop/package.json`:
   ```bash
   cd EasyDentalLab-Desktop
   npm version patch --no-git-tag-version  # Auto-increments version (e.g., 3.0.58 → 3.0.59)
   ```

2. **Update APP_VERSION constants** in both:
   - `renderer-new/src/constants/index.ts` (line ~1: `export const APP_VERSION = "3.0.XX"`)
   - `../EasyDentalLab.html` (web version, line ~288)

3. **Run automated build and publish script:**
   ```bash
   ./publish-release.sh
   ```
   
   This script automatically:
   - Builds renderer (TypeScript → JavaScript)
   - Builds Windows x64 installer
   - Builds macOS ARM64 installer
   - Builds Linux x64 AppImage
   - Fixes latest.yml filename discrepancies
   - Verifies all artifacts exist
   - Commits and pushes to GitHub
   - Publishes GitHub Release with all 3 platforms

**That's it!** The script handles everything.

#### Option B: Manual Multi-Platform Publishing

If you prefer manual control or the script fails:

1. **Update version number** (same as Option A)

2. **Update APP_VERSION constants** (same as Option A)

3. **Build all platforms:**
   ```bash
   # Build renderer first
   cd renderer-new
   npm run build
   cd ..
   
   # Build all installers
   npm run dist:win-x64      # Windows x64
   npm run dist:mac-arm64    # macOS Apple Silicon
   npm run dist:linux-x64    # Linux x64
   ```

4. **Fix Windows latest.yml** — electron-builder uses dashes, GitHub normalizes to dots:
   ```bash
   cd build
   # Edit latest.yml: change EasyDentalLab-Setup-X.X.X.exe → EasyDentalLab.Setup.X.X.X.exe
   sed -i.bak "s/EasyDentalLab-Setup-/EasyDentalLab.Setup./g" latest.yml
   rm latest.yml.bak
   
   # Rename Windows files to match
   mv "EasyDentalLab Setup X.X.X.exe" "EasyDentalLab.Setup.X.X.X.exe"
   mv "EasyDentalLab Setup X.X.X.exe.blockmap" "EasyDentalLab.Setup.X.X.X.exe.blockmap"
   cd ..
   ```

5. **Commit and push:**
   ```bash
   git add -A
   git commit -m "vX.X.X: Multi-platform release

   Co-Authored-By: Claude Sonnet 4.5 <noreply@anthropic.com>"
   git push origin main
   ```

6. **Publish GitHub Release** with all platforms:
   ```bash
   cd build
   gh release create vX.X.X \
     "EasyDentalLab.Setup.X.X.X.exe#Windows Installer (x64)" \
     "EasyDentalLab.Setup.X.X.X.exe.blockmap#Windows Blockmap" \
     "latest.yml#Windows Auto-Update Metadata" \
     "EasyDentalLab-X.X.X-arm64.dmg#macOS Installer (Apple Silicon)" \
     "latest-mac.yml#macOS Auto-Update Metadata" \
     "EasyDentalLab-X.X.X"-*.AppImage"#Linux AppImage (x64)" \
     "latest-linux.yml#Linux Auto-Update Metadata" \
     --title "vX.X.X - Multi-Platform Release" \
     --notes "Auto-update enabled for Windows, macOS, and Linux.
     
**Windows (x64):** Auto-update fully functional
**macOS (ARM64):** Manual download required (unsigned)
**Linux (x64):** Auto-update functional (AppImage)

See CLAUDE.md for detailed changelog."
   ```

**CRITICAL FILES for auto-update:**

**Windows:**
- `EasyDentalLab.Setup.X.X.X.exe` — installer
- `EasyDentalLab.Setup.X.X.X.exe.blockmap` — delta update file
- `latest.yml` — metadata (version, sha512, size, filename)

**macOS:**
- `EasyDentalLab-X.X.X-arm64.dmg` — installer
- `latest-mac.yml` — metadata (version, sha512, size, filename)
- ⚠️ **Note:** macOS auto-update triggers manual download (unsigned app)

**Linux:**
- `EasyDentalLab-X.X.X.AppImage` — installer
- `latest-linux.yml` — metadata (version, sha512, size, filename)

**What happens next:**

**Windows users:**
- Auto-detect update on next app launch (5-second delay)
- **Blue banner:** "🔄 Downloading update to version X.X.X..."
- After download: **Green banner** with "Restart Now" button
- Click "Restart Now" → app closes, installs silently, relaunches automatically

**macOS users:**
- Auto-detect update on next app launch
- **Yellow banner:** "Update available — click to download" (opens GitHub Releases in browser)
- Manual download required due to unsigned app (no Apple Developer certificate)

**Linux users:**
- Auto-detect update on next app launch
- **Blue banner:** "🔄 Downloading update..."
- Downloads new AppImage automatically
- User must manually replace old AppImage with new one (AppImage limitation)

**Testing auto-update:**
1. Keep old version running
2. Publish new version to GitHub Releases
3. Wait ~30 seconds — update banner should appear
4. Test update flow for your platform
