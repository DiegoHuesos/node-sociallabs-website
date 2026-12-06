# SocialLabs Website

We originally designed the SocialLabs website in Webflow and created custom graphics for it. We exported the HTML, CSS, and JavaScript, then used those assets to build a bilingual Node.js landing page where prospective clients could explore services and submit inquiries through a contact form.

SocialLabs ultimately chose to host the site in Webflow. The design at [sociallabs.biz](https://sociallabs.biz/) has since changed. This repository showcases the original design and the client-service site we built from the export.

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
