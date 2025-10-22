
UrbanShield AU — Deploy-ready website package
============================================

What's included:
- index.html (front-end with Stripe Checkout client integration)
- styles.css
- script-stripe.js (client JS that calls Netlify function to create Stripe Checkout sessions)
- logo.svg, terms.html, privacy.html, shipping.html
- netlify/functions/create-checkout.js (serverless function using Stripe)
- netlify/functions/package.json (dependencies for function)
- README (this file)

Important: You must supply your own Stripe keys and Formspree endpoint BEFORE going live.

Quick deploy steps (Netlify, free plan)
1) Create a Netlify account (https://www.netlify.com).
2) Create a new site -> Deploy manually -> Drag & drop the zip (this folder contents).
3) In Netlify site dashboard -> Site settings -> Build & deploy -> Functions directory:
   - Netlify will detect 'netlify/functions' directory and install dependencies.
4) In Site settings -> Environment -> New variables add:
   - STRIPE_SECRET_KEY = sk_test_... (your Stripe secret key; use test keys first)
   - SUCCESS_URL = https://your-site.netlify.app/?success=1
   - CANCEL_URL = https://your-site.netlify.app/?canceled=1
5) Update index.html form action (contact form) with your Formspree endpoint or other form handler.
6) Update site scripts: If you want to use Stripe entirely in Live mode, swap test keys to live keys when ready.
7) Connect a custom domain (e.g., urbanshield.com.au) and configure DNS per Netlify instructions.
8) For .com.au domain registration you'll need an ABN and an Australian registrar (e.g., CrazyDomains, VentraIP).

Stripe Notes:
- This package uses Stripe Checkout server integration in the Netlify Function. The function requires the 'stripe' npm package.
- When deploying, Netlify will run npm install in the functions folder to install stripe. Ensure package.json present and version compatible.
- Test your checkout using Stripe test cards (e.g., 4242 4242 4242 4242).

Legal & compliance (short):
- Products are marketed as utility/safety items (not weapons). Check state laws for items with blades or offensive implements.
- Include a clear disclaimer on product pages & checkout that users should check local regulations before carrying items in public.

Support:
- If you want, I can automatically create the Netlify site (publish it) — I cannot do that without your Netlify account or credentials. I can guide you step-by-step or prepare a GitHub repo and provide an 'one-click' import link you can use.
- I can also swap in supplier images if you provide product URLs, or I can fetch AU supplier images for you and repackage the zip.

