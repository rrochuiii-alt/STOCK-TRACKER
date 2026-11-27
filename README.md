# STOCK TRACKER

Mobile-friendly inventory tracker for a flex & printing-material godown.

## Included
- Flex widths: 3, 4, 5, 6, 8 and 10 ft
- Vinyl widths: 3, 4 and 5 ft
- UV Flatbed ink: CMYK + White
- Normal UV ink: CMYK
- Flex Printer ink: CMYK
- Stock-in / purchase and daily usage entries
- Current stock balance, low-stock thresholds
- Daily, weekly, monthly and yearly usage reports
- CSV export and JSON backup/restore
- Offline-friendly static web app; no login or PIN

## Important setup assumptions
- Flex and vinyl quantities start with unit `ft` (running feet).
- Ink quantities start with unit `ml`.
- CMYK ink inventory is separated by machine to avoid mixing machine-specific stock.
- All initial balances are zero. Enter your existing quantities as Stock In entries.
- Units can be selected in the entry form, but usage must use the same unit as that material's stock.

## Publish with GitHub Pages
1. Create a GitHub repository named `stock-tracker`.
2. Extract this ZIP and upload all files/folders (not the ZIP itself) to the repository root.
3. Open **Settings → Pages**.
4. Under Build and deployment, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
5. Open the published Pages URL on your phone. Use your browser's **Add to Home Screen** option.

## Data note
Data is stored in the browser's local storage on that device. Use **Backup → Download backup** regularly. This first version does not sync data between devices or provide cloud backup.
