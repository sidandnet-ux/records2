# Flexible CRUD V2

Offline-first custom-table CRUD app for GitHub Pages.

## V2 features
- Dashboard with table and record totals
- Create, rename and delete tables
- Add/edit/delete records
- Spreadsheet-style inline cell editing
- Drag-and-drop column ordering in Manage columns
- Rename and remove columns; change field types
- Field types: Text, Long text, Number, Date, Checkbox, Dropdown, Relation to another table
- Search across all columns
- Per-column contains filters and sorting
- CSV import and export (CSV opens in Excel and other spreadsheet apps)
- JSON full-workspace backup and restore
- Optional local password lock
- IndexedDB storage and offline PWA support

## GitHub Pages deployment
1. Extract this ZIP.
2. Upload all files to the root of a GitHub repository.
3. Go to Settings → Pages.
4. Select Deploy from a branch, branch `main`, folder `/(root)`, then Save.
5. Open the Pages URL provided by GitHub.

## Storage and privacy
GitHub Pages is static hosting and does not provide a shared database. Records are stored in IndexedDB in the current browser profile on the current device. They do not sync automatically between devices. Export a JSON backup regularly and import it on another device to transfer data.

The optional password lock is a local convenience barrier, not strong encryption. The database contents remain in browser storage and a technically capable person with access to the browser profile may be able to inspect them. Do not use it for highly sensitive data.

CSV import matches existing columns by header and creates missing columns as Text. CSV export exports the current table. For compatibility, CSV files can be opened in Microsoft Excel.
