<p align="center">
  <img src="banner.png" alt="Caitlin's Cookbook banner" width="100%">
</p>

<h3 align="center">A hand-illustrated, accessibility-first recipe site</h3>

<p align="center">
  <a href="https://caitcan8.github.io/cookbook/"><strong> View the live site »</strong></a>
</p>

---

This website showcases all of my favorite delicious recipes, organized into Appetizers, Entrees, and Desserts. It was my first personal project, and I wanted it to show off the front-end skills I'd been learning at the time while still having a lot of personality.

Accessibility was a major focus throughout the build. The site is screen-reader accessible, keyboard-navigation friendly, works across three different device views (mobile, tablet, and desktop), and has been tested to be free of accessibility errors (via WAVE, Axe, and other tools).

## Table of Contents

- [Features](#features)
- [Quickstart](#quickstart)
- [Usage](#usage)
- [Architecture](#architecture)
- [Demo](#demo)
- [FAQ](#faq)
- [Acknowledgements](#acknowledgements)

## Features

- Built from scratch with **HTML, CSS, and JavaScript**
- **Hand-drawn custom illustrations** for every recipe, adding personality and theming throughout
- Fully responsive **mobile, tablet, and desktop views**
- **Screen-reader accessible**
- **Keyboard-navigation friendly**

## Quickstart

No build tools or dependencies are required — the site is static HTML/CSS/JS. To run it locally:

```bash
# Clone the repository
git clone https://github.com/caitcan8/cookbook.git

# Move into the project folder
cd cookbook

# Open it in your browser
open index.html
```

Or skip all of that and just visit the [live site](https://caitcan8.github.io/cookbook/).

## Usage

Browse recipes by category from the navigation bar, then click into any recipe card to view full ingredients and instructions.

https://github.com/user-attachments/assets/48f2771c-21f4-4d12-8af4-0f901e2456c5



*Demo: browsing recipe categories and opening a recipe card.*

Every recipe card is fully keyboard-navigable, so you can tab through and open a recipe without ever touching a mouse.
The website is also fully responsive and works on desktop, tablet, and mobile devices. 

https://github.com/user-attachments/assets/a5bd7c0e-6c02-4ca8-9dae-5e54f787a8f9

*Demo: Changing the screen size to demonstrate responsiveness.*

## Architecture

This diagram shows how the site’s HTML connects to its styles, illustrations, and JavaScript. The scripts handle recipe card navigation, keyboard focus, the footer year, and the back-to-top button.

<p align="center">
  <img src="mermaid-diagram.png" alt="Architecture diagram of Caitlin's Cookbook" width="600">
</p>

## JavaScript

The site uses JavaScript for several interactive features:

- **Recipe card stacks:** `cardswitch.js` listens for cards receiving keyboard focus. If a visitor focuses on a card behind the front card, the script rearranges the recipe content to bring that card to the front. It also manages keyboard focus as visitors move through the cards.
- **Back-to-top button:** `top.js` shows the button after the visitor scrolls down and hides it near the top of the page. Clicking it scrolls back to the top, using smooth scrolling unless the visitor’s system prefers reduced motion.
- **Automatic copyright year:** `cardswitch.js` gets the current year from the browser and inserts it into the footer.
  
## Demo

Check out the site for yourself here: **[caitcan8.github.io/cookbook](https://caitcan8.github.io/cookbook/)**

## FAQ

**Where did these recipes come from?**
They're all recipes I've gathered, tested, and perfected myself over the years. Each one is meant to be easy, beginner-friendly, and delicious.

**How do I know this site is accessible?**
The site has been tested with WAVE and Axe, along with several other CSS checkers and color-contrast validators. I've also personally tested it across device sizes to confirm it's responsive, screen-reader friendly, and fully navigable without a mouse.
