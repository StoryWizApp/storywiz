# StoryWiz domain deployment checklist

1. Publish this repository as a static site using GitHub Pages, Vercel or Netlify.
2. Add `storywiz.app` (and optionally `www.storywiz.app`) in the hosting provider's custom-domain settings.
3. Copy the exact DNS records shown by that provider.
4. In Namecheap, open Domain List → Manage → Advanced DNS and add/update those records.
5. Remove conflicting records only after confirming what they currently serve.
6. Wait for DNS verification and enable HTTPS in the hosting dashboard.

Do not guess DNS values from generic tutorials. Use the exact values shown in the host's current domain setup instructions.
