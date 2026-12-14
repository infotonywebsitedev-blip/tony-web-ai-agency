# Tony Web & AI Agency — conversion-focused website update

## Included
- Existing multi-page website refreshed with clearer conversion messaging.
- New dedicated `faq.html` page, FAQ links in site navigation/footer, and expandable FAQ sections on the homepage.
- Improved receptionist interface and conversation handling.
- Cloudflare Pages Function at `functions/api/chat.js` for an AI receptionist endpoint.
- AI receptionist instructions tailored to the agency's actual listed services, indicative package prices and contact email.
- Lead qualification guidance, uncertainty handling and escalation to the agency email.
- Browser voice input where supported and spoken replies where the browser supports speech synthesis.

## Important: activate the AI receptionist securely
The website's chat UI calls `POST /api/chat`. The included Cloudflare Pages Function forwards conversation messages to the OpenAI Responses API. It does not work as an intelligent AI until the function is deployed and the secret is configured.

1. Put this project in a Git repository and connect it to Cloudflare Pages, or deploy using Wrangler with Pages Functions support. A simple static drag-and-drop upload will not deploy the `functions/` backend.
2. In the Cloudflare Pages project, add an environment variable/secret named `OPENAI_API_KEY` for Production (and Preview if needed).
3. Set its value to your own OpenAI API key. Keep it as a secret; never paste it into `assets/app.js` or any public HTML file.
4. Redeploy the project and test `/api/chat` through the website. Monitor API usage and configure spending limits in your API account.
5. Test the receptionist with real customer scenarios and update the system prompt with approved policies, service details, portfolio facts and escalation procedures.

The function currently uses `gpt-4.1-mini`. You can change the model in `functions/api/chat.js` if your API account supports a different model.

## Important business and trust notes
- The listed $1,000, $2,500, $5,000 and $10,000 package prices are indicative starting prices. Confirm scope and final pricing in a written proposal.
- Portfolio entries are illustrative concepts, not verified client projects. Replace them with real approved work before presenting them as client results.
- No testimonials, client counts, rankings, awards or performance guarantees have been invented.
- The contact form currently opens the visitor's email application. Connect a secure form provider or CRM to capture enquiries directly.
- The receptionist does not currently book appointments, send email, or write leads to a CRM. Add those integrations before promising those actions to visitors.
- Voice input depends on browser support. Spoken replies use the browser's speech synthesis and may sound different across devices.
- SEO, AEO and GEO services cannot guarantee search placement or AI citations.

## Preview
Open `index.html` in a browser. Keep the `assets/` and `functions/` directories in place when deploying.
