# SocialLabs Website

We originally designed the SocialLabs website in Webflow and created custom graphics for it. We exported the HTML, CSS, and JavaScript, then used those assets to build a responsive, bilingual Node.js landing page where prospective clients could explore services and submit inquiries through a contact form.

The screenshots below show our team’s original release, which SocialLabs hosted on Webflow. The [current SocialLabs website](https://sociallabs.biz/) has since been redesigned. This repository preserves the Node.js implementation we built from the original Webflow export.

[Read the case study: SocialLabs — From Webflow to a Bilingual Website](https://diegohd.com/projects/sociallabs.html).

## Website preview

![Original SocialLabs landing page with the company logo and language switcher](docs/screenshots/landing-page.png)

| Page | Preview |
| --- | --- |
| Digital transformation | ![English digital transformation section with custom device artwork](docs/screenshots/digital-transformation.png) |
| Social Advisors | ![Social Advisors overview explaining the platform and its community features](docs/screenshots/social-advisors.png) |
| Social Market | ![Social Market page showing a mobile questionnaire](docs/screenshots/social-market.png) |
| Product components | ![Grid of illustrated enterprise product components](docs/screenshots/product-components.png) |
| Contact | ![English contact form with a company information panel](docs/screenshots/contact-form.png) |
| Footer | ![Original site footer with company locations and navigation links](docs/screenshots/company-footer.png) |

### Mobile

| Home | Navigation | Platforms |
| --- | --- | --- |
| <img src="docs/screenshots/mobile-home.png" alt="SocialLabs mobile homepage" width="245"> | <img src="docs/screenshots/mobile-menu.png" alt="Expanded mobile navigation menu" width="245"> | <img src="docs/screenshots/mobile-platforms.png" alt="Social Business Platform carousel on mobile" width="245"> |

| Social Advisors | Contact | Components |
| --- | --- | --- |
| <img src="docs/screenshots/mobile-social-advisors.png" alt="Social Advisors product page on mobile" width="245"> | <img src="docs/screenshots/mobile-contact.png" alt="SocialLabs contact form on mobile" width="245"> | <img src="docs/screenshots/mobile-components.png" alt="Spanish Components page showing the employment and training network on mobile" width="245"> |

## Architecture

~~~mermaid
flowchart LR
    Browser["Visitor browser"] -->|"Page and asset requests"| Express["Node.js / Express"]
    Express -->|"Renders pages"| Views["Spanish and English Handlebars templates"]
    Express -->|"Serves static files"| Assets["Webflow CSS, JavaScript, and images"]
    Browser -->|"Contact form: POST /send"| Express
    Express -->|"When SMTP is configured"| Mail["Nodemailer → SMTP provider"]
    Mail --> Inbox["SocialLabs inbox"]
~~~

## Run locally

Use Node.js 24 and npm.

~~~sh
npm ci
npm start
~~~

Open `http://localhost:1337` for Spanish or `http://localhost:1337/english/home-en.html` for English. The server binds to localhost by default. Set `PORT` if you need a different port.

## Contact form configuration

Copy [`.env.example`](.env.example) to `.env`, fill in the values, and restart the server. Git ignores `.env`.

| Variable | Purpose |
| --- | --- |
| `SMTP_SERVICE` | Nodemailer service name for your email provider. |
| `SMTP_USER`, `SMTP_PASSWORD` | Credentials for the sending account. |
| `SMTP_FROM` | Sender address authorized by the provider. |
| `SMTP_TO` | Address that receives contact inquiries. |

You can browse the site without SMTP credentials. In that setup, contact submissions return HTTP 503 and send no email.

## Project structure

- [`app.js`](app.js) defines the Express routes and Nodemailer integration.
- [`views/`](views/) contains the Spanish Handlebars templates. [`views/english/`](views/english/) contains the English versions.
- [`public/`](public/) contains the Webflow CSS and JavaScript, images, and other browser assets.
