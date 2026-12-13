# BrightPath AI — Production Delay Prevention Checklist Lead Magnet

Responsive, static landing page for manufacturing owners. Built with plain HTML/CSS, so no build step is required.

## Deploy
- Netlify: import this repository; Netlify Forms is configured with `data-netlify="true"` and the form name `leadmagnet`. After deploy, submit a test lead and verify it appears in Forms.
- Vercel: static hosting works, but the HTML form will not store leads automatically. Connect a form backend (e.g. Formspree) or deploy through Netlify for native form capture.
- GitHub Pages: page renders, but form capture requires a separate backend.

## Checklist delivery
The current form redirects to `thank-you.html`. Upload your finalized checklist PDF and add a download link to that page (or configure an email automation to deliver it). The site deliberately does not pretend a PDF is already attached.

Brand: BrightPath AI · Automate. Optimize. Grow.
