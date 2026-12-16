<p align="center">
  <img src="assets/readme-banner.svg" alt="Decorative Next.js Conf photo-gallery banner" width="100%">
</p>

<h1 align="center">Next.js Conf 2022 Photo Gallery</h1>

<p align="center">A Next.js and Cloudinary gallery example, styled with Tailwind CSS and built around the 2022 conference photo collection.</p>

<p align="center">
  <img alt="Next.js" src="https://img.shields.io/badge/Next.js-gallery-111111?logo=nextdotjs">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-UI-3178C6?logo=typescript&logoColor=white">
  <img alt="Cloudinary" src="https://img.shields.io/badge/Cloudinary-images-3448C5?logo=cloudinary&logoColor=white">
  <img alt="Tailwind CSS" src="https://img.shields.io/badge/Tailwind-CSS-06B6D4?logo=tailwindcss&logoColor=white">
</p>

> This is a conference-gallery example, not a general-purpose photo-hosting service. The gallery loads its image list from the Cloudinary folder you configure.

## What it does

- Builds a responsive photo grid from a Cloudinary folder (up to 400 results).
- Opens photos in a navigable modal with direct photo routes and keyboard navigation.
- Generates low-resolution blur placeholders for the gallery images.
- Includes a Cloudinary-backed Next.js setup and Tailwind styling.

## Existing visual asset

The repository already contains a genuine conference-photo collage at [`public/og-image.png`](public/og-image.png). It is the project's social preview artwork—not a screenshot of the running interface—and remains the only gallery imagery committed here.

<p align="center">
  <img src="public/og-image.png" alt="Existing Next.js Conf photo collage from public/og-image.png" width="720">
</p>

## Run it locally

Use a supported Node.js installation, then install dependencies:

```bash
npm install
cp .env.local.example .env.local
```

Set the following values in `.env.local` using your own Cloudinary account and folder:

```dotenv
NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
CLOUDINARY_FOLDER=
```

Keep `CLOUDINARY_API_SECRET` private and never commit `.env.local`. Start the development server with:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). The Cloudinary folder must contain images that the configured account can search; the image list is loaded when Next.js builds its static pages.

## Stack and scripts

- Next.js, React, TypeScript, Tailwind CSS
- Cloudinary search and image transformations
- `npm run dev` — local development
- `npm run build` / `npm start` — production build and server
- `npm run lint` — ESLint

## Photo credits and reuse

The demo page credits Josh Edelson, Jenny Morgan, and Gary Sexton for the conference photos. Please retain the original attribution and confirm image rights before reusing or redistributing the photographs. No repository license file is present, so this README does not grant reuse rights.

## Maintainer

Kastine Augak
