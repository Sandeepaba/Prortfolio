# Sandeep Yadav — Portfolio

## Setup

```bash
npm create vite@latest portfolio -- --template react
cd portfolio
npm install
```

Then replace the `src/` folder with the provided files.

## Customize

Before running, open these two files and update your real details:

**src/components/Contact.jsx** — line 8-9
**src/components/HireModal.jsx** — line 7-8

```js
const YOUR_EMAIL = 'your@real-email.com'
const YOUR_WHATSAPP = '91XXXXXXXXXX'  // country code + number, no + or spaces
```

Also update in **Hero.jsx**:
- `PROFILE_PHOTO` — replace with your own photo URL or local path
- CV content in `downloadCV()` — fill in your real education, GitHub, LinkedIn

## Run

```bash
npm run dev
```

## Features

- Hamburger menu (slides from left on mobile)
- Hire Me → opens modal popup with enquiry form
- Contact form → opens email client pre-filled + WhatsApp redirect
- Download CV → downloads a .txt file with your resume
- Fully responsive (mobile / tablet / desktop)

## Optional: Real Email (no email client needed)

Sign up at https://emailjs.com for free.
Create a service + template, then install the SDK:

```bash
npm install @emailjs/browser
```

In Contact.jsx replace the `window.open(mailtoLink)` line with:

```js
import emailjs from '@emailjs/browser'

emailjs.send('service_ct3p0ol', 'YOUR_TEMPLATE_ID', {
  from_name: form.name,
  from_email: form.email,
  phone: form.phone,
  message: form.message,
}, 'service_ct3p0ol)
```
