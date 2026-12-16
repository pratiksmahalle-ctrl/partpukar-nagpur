# PartPukar
Find spare parts nearby: MIHAN, Hingna, Butibori, Kalmeshwar.

## Setup (once)
1. Create a new Google Sheet. Open Extensions > Apps Script.
2. Delete what is there, paste all of Code.gs, and Save.
3. Deploy > New deployment > type "Web app". Execute as: Me. Who has access: Anyone. Deploy and approve the permissions.
4. Copy the web app link (it ends in /exec).
5. In index.html, paste it into `const API_URL="";`
6. Upload index.html to GitHub, then Settings > Pages > Deploy from a branch > main, / (root).

## Daily use
- A supplier registers and saves the secret code.
- You check the supplier, then type `yes` in the `verified` column of the Suppliers tab.
- Buyer sends a request > supplier logs in and offers > buyer confirms > supplier marks sent > buyer marks received.

If you change Code.gs later: Deploy > Manage deployments > edit > New version.

## Limits
- WhatsApp alerts are not automatic. Suppliers get email alerts (Google sets a daily limit) or see new requests in the open page.
- Mobile numbers are not checked by OTP. Keep the Sheet private.
