# SocialLabs Website

A bilingual website for SocialLabs. It presents the company, its services, and its clients in Spanish and English. The contact form sends inquiries by email when SMTP is configured.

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
