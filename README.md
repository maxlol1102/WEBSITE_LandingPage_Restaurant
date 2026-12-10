# Gericht – Restaurant Landing Page

A responsive, single-page landing site for a fine-dining restaurant, built with **React** (Create React App) in January 2024. The design follows the *Gericht* restaurant template from the JavaScript Mastery React tutorial.

![Hero section](docs/images/hero.jpg)

## Sections

Header · About us & history · Today's special menu (wine, beer, cocktails) · Chef · Intro video · Laurels / awards · Instagram photo gallery (horizontal scroll) · Find us · Newsletter · Footer

<table>
  <tr>
    <td width="50%"><img src="docs/images/menu.jpg" alt="Today's special menu"></td>
    <td width="50%"><img src="docs/images/laurels.jpg" alt="Laurels section"></td>
  </tr>
</table>

## Stack

React 18 · Create React App · plain CSS per component · react-icons

## Run locally

```bash
npm install
npm start          # http://localhost:3000
npm run build      # production build in build/
```

## Layout

```
src/
├── components/    Navbar, Footer overlay, Newsletter, MenuItem, SubHeading
├── container/     Header, AboutUs, Menu, Chef, Intro, Laurels, Gallery, Findus, Footer
├── constants/     menu data and image imports
└── assets/        images and video
```
