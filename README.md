# Ultra Infinite Consultancy | Frontend internship showcase

During my remote software engineering internship at Ultra Infinite Consultancy Pty Ltd from June 2025 to June 2026, I worked with one teammate on a website where visitors can explore consultancy services and open an enquiry form.

## My contribution

I prototyped interfaces in Figma and implemented them in React, JavaScript, HTML and CSS. My archived commits document homepage service sections and calls to action, responsive styling, navigation feedback, and the contact form’s validation and confirmation states. I also adjusted footer alignment and page spacing.

Both contributors worked on the frontend. We also contributed to a separate Java/Spring Boot backend. My backend commits include contact API validation and exception handling. My teammate’s history includes database and email-service work. The Figma work is described from my internship account.

## Website and architecture

Visitors can navigate between Home, Services and Contact. Four service cards offer additional detail. The enquiry form checks the visitor’s name, email and message, then displays a confirmation in the browser. In the reviewed frontend snapshot, submitting the form makes no API request.

![Frontend routes and separate backend persistence flow](architecture/overview.svg)

The frontend uses React Router, React Icons and Framer Motion. The backend defines a contact endpoint, a Spring Data JPA repository and MySQL persistence.

## Local verification

| Check | Result |
| --- | --- |
| Production build | Compiled successfully using the bundled dependencies. |
| Navigation and layout | Home, Services and Contact opened through the navigation links at 1440 × 900 and 390 × 844. Each page’s document width matched its viewport. An unknown URL displayed the 404 page. |
| Services | Card activation toggled the flipped state at both widths. With default WebKitGTK compositing, card titles and the first activated card’s description were readable. |
| Contact | Empty fields disabled submission. A malformed address triggered an error. Valid sample input displayed the confirmation at both widths. |

### Desktop

![Homepage introduction and core services](screenshots/home-1440.png)
![Services cards](screenshots/services-1440.png)
![Contact form](screenshots/contact-1440.png)

### Mobile viewport

![Services page at mobile width](screenshots/services-390.png)
![Contact form at mobile width](screenshots/contact-390.png)

## Status and ownership

Evidence comes from local WebKitGTK runs of the archived frontend. Physical-device behaviour, live deployment, database writes and email delivery remain unverified.

The company name, branding and website content belong to Ultra Infinite Consultancy Pty Ltd. This documentation-only showcase is shared with company permission. The original source code remains private.

Senethma Hewavitharana · Software Engineering Intern
