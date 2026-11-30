# Ajay Kokcha · Portfolio

[![Ajay Kokcha portfolio preview](og-image.png)](https://www.ajaykokcha.com/)

The source for **[ajaykokcha.com](https://www.ajaykokcha.com/)**, my personal site.

I'm a Lead Engineer working on iOS, with 9+ years of building and shipping apps in Swift and SwiftUI across travel, fintech, fitness, media, and more. I'm also a Claude Certified Architect – Foundations ([view credential](https://www.credly.com/badges/93ba9727-d86a-4d8f-b19f-2cf5654c4483/public_url)). This site collects my experience, the apps I've worked on, and the ways to reach me.

## What's on the site

- **Hero**: a short intro, my certification badge, and an iPhone home screen of the apps I've worked on, with contact links in the dock
- **About**: how I approach engineering and what I'm exploring right now
- **Skills**: leadership and delivery, iOS development, architecture and quality, and AI engineering
- **Certifications**: Claude Certified Architect plus Anthropic courses, each linked to its credential
- **Experience**: roles from Relfor Labs to Ayrin Digital, with highlights from each
- **Projects**: apps including Supra Human, Atoms (Atomic Habits), Expedia, Fi Money, and Hay House, with App Store links where they're live
- **Education** and **Contact**, plus a downloadable resume

## Built with

- HTML in a single page, no framework and no build step
- [Tailwind CSS](https://tailwindcss.com/) through the Play CDN, with a few custom styles for the gradients, phone mockup, and cards
- [Raleway](https://fonts.google.com/specimen/Raleway) from Google Fonts for display text
- A few lines of plain JavaScript for the mobile menu

It's responsive down to small phones and respects reduced-motion settings.

## Project structure

```
ajay-portfolio/
├── index.html            # the whole site: markup, styles, and the menu script
├── resume.pdf            # resume linked from the nav, hero dock, and contact section
├── og-image.png          # 1200×630 preview shown when the link is shared
├── favicon.ico           # browser tab and Google Search icon (16, 32, 48 px)
├── favicon-192.png       # high-resolution icon
└── apple-touch-icon.png  # icon for iOS home screens
```

## Run it locally

Open `index.html` in a browser, or serve the folder so relative links like `/favicon.ico` resolve:

```sh
python3 -m http.server 5500
```

Then visit <http://127.0.0.1:5500/>.

## Updating content

- **Resume**: export from FlowCV and replace `resume.pdf`, keeping the same file name.
- **Job title or summary**: update the hero, the Experience entry, and the `og:title` / `twitter:title` tags in `<head>` together, so the site and link previews stay in sync.
- **Preview image**: if the details on `og-image.png` change, replace it with a new 1200×630 PNG. LinkedIn caches previews, so refresh it with the [Post Inspector](https://www.linkedin.com/post-inspector/).
- **Favicon**: keep the file names the same; Google can take a few weeks to pick up a new icon.

## Get in touch

- Email: [ajaykokcha@gmail.com](mailto:ajaykokcha@gmail.com)
- LinkedIn: [Ajay Kokcha](https://www.linkedin.com/in/ajay-kokcha-7bb12386/)
- GitHub: [@AjayKokcha](https://github.com/AjayKokcha)
