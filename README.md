# Shahriare Emon — Portfolio

A personal portfolio built with **Next.js (App Router)**, **React** and **Tailwind CSS v4**.
All animations are CSS only, so no animation library is required.

## Run locally

You need Node.js 20.9 or newer.

```bash
npm install
npm run dev
```

Open http://localhost:3000.

## Production build

```bash
npm run build
npm start
```

## Deploy to Vercel

1. Push this folder to a GitHub repository.
2. In Vercel, choose **Add New → Project** and import the repository.
3. Keep the default settings and click **Deploy**.

## Update your content

All text and links live in one file: `src/data/portfolio.js`.

| What to change       | Where                                            |
| -------------------- | ------------------------------------------------ |
| Name, email, phone   | `profile`                                        |
| Skills               | `skillGroups`                                    |
| Projects             | `projects`                                       |
| Experience/education | `experiences`, `education`                       |
| Photo                | `public/images/profile.webp`                     |
| Resume PDF           | `public/Shahriare_Emon_Resume.pdf`               |
| Colours, animations  | `@theme` block in `src/app/globals.css`          |

### Add a project screenshot

Put the image in `public/images/projects/` and add it to the project:

```js
image: "/images/projects/qurbani-hat.png",
```

A 16:10 screenshot (for example 1280×800) fits best. Without an image,
the card shows a generated preview.

## Folder structure

```
src/
├── app/          # layout, page, global styles, favicon
├── components/   # one small component per file, styled with Tailwind
├── data/         # portfolio content
└── hooks/        # reusable React hooks
```
