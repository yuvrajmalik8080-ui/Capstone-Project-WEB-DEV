# Foodie – Food Delivery Website

## Project theme
Food Delivery App (Web Dev I Lab Assignment 5).

## Description
Foodie is a responsive, static food-delivery website interface built using **HTML5 and CSS3 only**. It follows the Food Delivery App example shown on page 7 of the capstone assignment PDF.

## Sections included
- Header and navigation with internal links and a skip-to-content link
- Hero banner with food image, call-to-action, and location/category search form
- Browse by Category cards
- Featured Restaurants cards with images, cuisines, ratings, estimated delivery time, and sample prices
- Promo Offers
- Customer Testimonials
- Email subscription form
- Footer with navigation links

## Technologies and layout
- HTML5 semantic elements: `header`, `nav`, `main`, `section`, `article`, `form`, and `footer`
- CSS3 custom properties, Flexbox, and CSS Grid
- Hover transitions and a small keyframe entrance animation
- Responsive media queries for desktop, tablet, and mobile layouts

## Breakpoints
- Desktop: default layout (above 900px)
- Tablet: 900px and below; card grids adapt to fewer columns
- Small tablet/mobile: 768px and below; hero and header content stack
- Small mobile: 520px and below; single-column restaurant/review cards and compact navigation

## Project files
```text
foodie-food-delivery/
├── index.html
├── style.css
├── README.md
└── images/
    └── README.txt
```

## How to run
1. Download or clone this project.
2. Keep `index.html` and `style.css` in the same folder.
3. Open `index.html` in any modern web browser.

No installation or JavaScript is required. The food photographs are loaded from Unsplash, so an internet connection is needed to display them.

## GitHub Pages (optional)
1. Create a GitHub repository and upload all project files.
2. Open repository **Settings → Pages**.
3. Under Build and deployment, choose **Deploy from a branch**.
4. Select the `main` branch and `/ (root)` folder, then save.
5. After deployment, open the published Pages URL.

## Notes
- This is a front-end demonstration only. Search, login, ordering, and subscription forms are interface examples; they do not connect to a real backend or process orders.
- Restaurant names, ratings, delivery times, and prices are sample content for the academic project.
