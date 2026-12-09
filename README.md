# Sweetly Made — bakery website starter

A responsive, pastel-style static website built with plain HTML, CSS, and JavaScript.

## Files

- `index.html` — homepage, gallery, about section, contact links, and cake request form
- `styles.css` — all layout, colors, typography, and responsive styling
- `script.js` — mobile navigation and minimum requested-date validation
- `success.html` — thank-you page shown after a successful form submission

## Run locally

Open the folder in VS Code. The easiest way to preview it is with the VS Code **Live Server** extension, or open `index.html` directly in your browser.

## Before launch: customize these placeholders

Search the project for `Sweetly Made`, `[Her Name]`, and `example.com`.

1. Choose the business name and update the page title, logo text, and footer.
2. Replace `[Her Name]` with her preferred introduction.
3. Replace the example email and social media links with her real business contact links.
4. Replace the three gallery placeholders with her own cake photographs. Use images she owns or has permission to use. Add the image files to an `images/` folder and change each `.gallery-art` placeholder in `index.html` to an `<img>` element with a descriptive `alt` attribute.
5. Adjust the form choices to match the cakes, flavors, sizes, service area, and policies she actually offers.
6. Add a privacy notice that explains how customer request information is used.

## Deploy to Netlify

1. Create a GitHub repository and push this project.
2. In Netlify, choose **Add new site** → **Import an existing project** and connect the GitHub repository.
3. This is a plain static HTML site. Leave the build command blank and set the publish directory to `.` (the repository root).
4. Deploy the site.
5. In Netlify, open **Forms** and confirm that the `cake-request` form is detected. Netlify detects forms from the deployed HTML. If it is not listed, check that `data-netlify="true"` and the hidden `form-name` input are present, then trigger a new deploy.
6. Submit a real test request from the public website. Confirm it appears in Netlify Forms.
7. Configure form notification emails in the Netlify site's form notification settings. Send a second test and confirm the notification arrives.

The form uses Netlify Forms (`data-netlify="true"`), a honeypot field, and redirects to `success.html`. It will **not** collect submissions when you simply open the page locally. It needs to be deployed on Netlify.

## Important notes

- A Netlify subdomain can be used while testing. A custom domain can be connected later.
- Do not put passwords, API keys, or private credentials in frontend JavaScript.
- A request is not an accepted order. The baker should confirm availability, final design, price, pickup/delivery details, and any deposit directly with the customer.
- Consider adding a clear privacy policy and the business's service area, pickup/delivery details, cancellation policy, and any relevant allergen information before launch.
- Check Netlify's current plan limits and terms before using the site commercially. Hosting and form features/pricing can change.
