# STYLEHUB – Fashion Promotional EDM Email

A production-ready, responsive HTML5/CSS3 promotional email (EDM) template built for the fictional luxury-casual fashion brand **STYLEHUB**, featuring **The Biggest Fashion Sale (Up to 50% Off)**.

## Project Structure

```text
stylehub-promotional-email/
├── index.html                    # Standalone, inline-styled HTML5 promotional email
├── assets/
│   └── images-manifest.json      # Publicly accessible image URLs, dimensions, and alt text
├── screenshots/                  # Desktop (600px) and mobile (375px) email renders
└── README.md                     # Documentation, compatibility notes, and testing guide
```

## Technologies & Email Engineering

- **HTML5 & Table-Based Layout**: Nested `role="presentation"` tables with `cellpadding="0"`, `cellspacing="0"`, and `border="0"` for consistent rendering across desktop, webmail, and mobile clients.
- **Inline CSS3**: Critical typography, spacing, colors, borders, and button styles are applied inline to survive email client `<style>` stripping (e.g., Gmail).
- **Responsive Media Queries**: `@media only screen and (max-width: 600px)` adapts the 2-column product grid (`.stack-column`) into a single-column stack at `375px`, scales images fluidly (`.fluid-img`), and adjusts mobile padding and type sizes.
- **Outlook (MSO) Compatibility**: Includes `xmlns:v` / `xmlns:o` namespaces, `o:OfficeDocumentSettings` DPI scaling fix, `mso-table-lspace` / `mso-table-rspace` resets, and conditional `<!--[if mso]>` fixed-width 600px wrapper tables.
- **Email-Safe Typography**: Uses `Georgia, 'Times New Roman', serif` for editorial display headings and `'Helvetica Neue', Helvetica, Arial, sans-serif` for body copy, prices, and CTAs.
- **No Frameworks or Scripts**: Zero JavaScript, CSS Grid, Flexbox, Bootstrap, Tailwind, or external stylesheets.

## Key Email Sections

1. **Preheader**: Hidden preview text displayed in inbox list views.
2. **Email Header**: Centered `STYLEHUB` wordmark and navigation links (`Men`, `Women`, `Accessories`, `New Arrivals`) on a crisp white `#FFFFFF` background.
3. **Hero Section**: Full-width editorial banner image paired with a high-contrast `#141414` block featuring `UP TO 50% OFF`, `THE BIGGEST FASHION SALE`, `Upgrade Your Style. Refresh Your Wardrobe.`, and a `SHOP NOW` CTA button.
4. **Product Section (2-Column Table Grid)**:
   - **Classic White Sneakers** — ~~₹2,999~~ **₹1,499**
   - **Premium Casual Shirt** — ~~₹1,999~~ **₹999**
   - **Women's Fashion Handbag** — ~~₹3,499~~ **₹1,799**
   - **Minimalist Wrist Watch** — ~~₹2,499~~ **₹1,299**
5. **Promotional Banner**: Contrasting `#1C1917` banner highlighting `LIMITED TIME OFFER` and `FREE SHIPPING ON ORDERS ABOVE ₹999`.
6. **Call to Action**: Prominent `EXPLORE THE COLLECTION` button.
7. **Email Footer**: `STYLEHUB` brand name, social links, Bengaluru contact details, `Customer Support`, `Unsubscribe`, and copyright notice.

## How to Preview Locally

1. Open `stylehub-promotional-email/index.html` directly in any modern browser (Chrome, Edge, Firefox, Safari).
2. To test **Desktop (600px)** and **Mobile (375px)** layouts:
   - Open Browser DevTools (`F12` or `Ctrl+Shift+I`).
   - Toggle Device Toolbar (`Ctrl+Shift+M`).
   - Test at `600px`+ (or `1280x800`) to verify the centered 600px container and 2-column product grid.
   - Test at `375px` width (e.g., iPhone SE / 12 mini) to verify single-column product stacking and readable mobile typography.

## Testing in Gmail and Outlook

### Testing in Gmail (Web & Mobile App)
1. **Quick Browser Paste Test**:
   - Open `index.html` in Chrome, select all (`Ctrl+A`) and copy (`Ctrl+C`), then paste into a Gmail Compose window (note: Gmail Compose may re-wrap some outer tables).
2. **Accurate ESP / SMTP Test (Recommended)**:
   - Send the raw `index.html` source via an email testing tool such as **Litmus**, **Email on Acid**, **Mailtrap**, or **PutsMail** (`https://putsmail.com`) to your Gmail address.
   - Verify that:
     - Inline styles render properly (Gmail strips some `<head>` rules for non-IMAP accounts, which is why all core styles are inline).
     - Images load via `https://` proxy without broken icons.
     - On Gmail Mobile App, `@media` queries stack the 2-column product grid cleanly.

### Testing in Outlook (Windows Desktop & Outlook.com)
1. **Send via ESP / PutsMail**:
   - Send the raw HTML to an `@outlook.com` or Microsoft 365 account.
2. **Outlook Windows Desktop (Word Rendering Engine) Checks**:
   - Verify the `<!--[if mso]>` 600px wrapper table keeps the email centered and prevents full-screen stretching.
   - Confirm `width` and `height` HTML attributes on `<img>` tags prevent oversized images in Outlook 2016/2019/365.
   - Check that table cell padding (`padding` on `<td>`) and `bgcolor` attributes render buttons and banners cleanly.
3. **Dark Mode Check**:
   - Inspect both Gmail and Outlook dark mode to confirm contrast remains legible on text, buttons, and footer links.
