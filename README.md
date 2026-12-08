# Boat Exodus website

Static website prepared for Vercel. Deploy this folder as a static project; no build command or framework preset is required. The privacy policy is at `/privacy-policy/`.

## Before publishing

1. Confirm the privacy page matches every SDK and data practice in the released build; the current page assumes AdMob plus Google Play Games sign-in and cloud saves, and no separate analytics SDK.
2. Replace the "Coming soon" calls to action with the Google Play listing URL when available.

Google Play requires an active, publicly accessible, non-editable web page and a policy that accurately covers the app's data handling, developer contact, security, and retention/deletion practices. Review the final policy against the released build and the Play Console Data safety form before submitting it.

## Deployment

The production site is connected to Vercel and deploys from the `main` branch when changes are pushed.
