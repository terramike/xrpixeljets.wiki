# Troubleshooting

**I don’t see my Jets.**
- Confirm XRPL address is correct (classic `r...`).
- Ensure your NFTs are **Taxon 200**.
- Try Refresh. If still broken, test Mock Wallet to confirm UI works.

**Energy is 0 / not regening.**
- Wait ~1–2 minutes. Regen is server-side; the UI polls profile.
- Check your **Regen/min** stat; consider upgrading.

**Mission keeps resetting.**
- Clear cache and reload; ensure latest scripts (we use cache-busting `?v=`).
- If it persists, open an Issue with console logs.

**CORB / vendor script blocked.**
- Ensure `xrpl-latest-min.js` is served locally from `/jets/js/vendor/` before our modules.
