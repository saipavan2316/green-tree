# The Green Trees Initiative

## Live Demo

[View Green Tree Initiative Website](https://green-tree-initiative23.netlify.app/)

A responsive nonprofit website focused on slowing climate change and creating sustainable opportunities for women in developing nations.

## Pages

- `index.html` — Home page
- `about.html` — About Us page
- `donation.html` — Donation page

## Technology

- HTML5
- CSS3
- Flexbox and CSS Grid
- Responsive layouts using tablet and desktop media queries
- A small amount of vanilla JavaScript for the About Us timeline carousel
- FloodStd display font

## Project Structure

```text
green-tree-main/
├── index.html
├── about.html
├── donation.html
├── css/
│   ├── common.css
│   ├── home.css
│   ├── tab.css
│   └── desktop.css
├── assets/
│   ├── home/
│   ├── about-us/
│   ├── donation/
│   └── font/
├── README.md
└── .gitignore
```

## CSS Files

- `css/common.css` — Shared styles and the base styles used by the About Us and Donation pages.
- `css/home.css` — Base styles for the Home page.
- `css/tab.css` — Tablet styles, applied from `48rem` (768px).
- `css/desktop.css` — Desktop styles, applied from `64rem` (1024px).

The CSS is mobile-first: the base styles handle smaller screens, while `tab.css` and `desktop.css` add the responsive layout changes.

## Run the Website

1. Open the project folder in VS Code.
2. Open `index.html` in your browser, or use the Live Server extension.
3. Use the navigation links to visit the About Us and Donation pages.

## Design Reference

[Adobe XD Wireframes](https://xd.adobe.com/spec/a75faa97-2d9f-401c-6140-8fac4a6601aa-d16e/grid/)
