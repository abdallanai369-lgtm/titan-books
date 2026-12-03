# TITAN Books

## v100
- Version label in the app header now v100 (was "v0.2 trial").
- Service worker: caches only successful GET responses, falls back to the cached app shell offline, takes control immediately, cache renamed titan-books-v100.
- Headless load check: no script errors (only a file:// manifest CORS notice that does not happen on https).

### v100 new features (tested headless)
- Excel export (.xlsx, RTL sheets: invoices, cashier sales, clients, stock, expenses, monthly) from Settings and Reports.
- CSV import for stock items and clients (quoted fields, ; or , delimiters, Arabic digits, updates existing by barcode/name), with downloadable templates.
- Safe restore: rejects files that are not TITAN Books backups, keeps a snapshot, "undo last import" button.
- Receipt printing sets an 80mm thermal page size.
- Report CSV now quotes fields correctly and guards against spreadsheet formula injection.
