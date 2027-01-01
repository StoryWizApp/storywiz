# StoryWiz — Market Test Prototype

A responsive, browser-based StoryWiz concept with an interactive landing page and simulated story-creation flow.

## Run locally
Open `index.html` in a modern browser. No build step or dependencies are required.

## Included
- Responsive landing page and product explanation
- Local selection and thumbnail previews for up to 30 photos/videos
- Story title, prompt, creative style and duration controls
- Simulated generation progress
- Preview using the first selected image
- Browser-local demo credits and recent project history
- Concept pricing display

## Important limitations
This is a front-end market-test prototype, not the production StoryWiz backend:
- No real AI inference or video rendering
- No server, account authentication, cloud uploads or cross-device persistence
- No real subscription or payment processing
- Media files remain in the browser; project metadata and demo credits use localStorage
- The preview is a still-image composition, not an MP4 export

## Deploy
Static site: publish the repository root with GitHub Pages, Vercel or Netlify. See [DEPLOYMENT.md](DEPLOYMENT.md) for the custom-domain checklist.
