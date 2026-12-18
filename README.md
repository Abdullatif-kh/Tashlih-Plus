<div align="center">

# Tashlih Plus

**A marketplace for used car parts that connects buyers with salvage yards across Saudi Arabia.**

Search for parts, follow salvage vehicle auctions, and manage yard inventory. Arabic and English.

[**Open the prototype**](https://abdullatif-kh.github.io/Tashlih-Plus/)

<img src="docs/screenshots/01-home.png" alt="Tashlih Plus home page" width="100%">

</div>

## What it does

- **Parts search.** Look up a part by chassis number, by category, or by part name.
- **Car auctions.** Browse auctions and filter by manufacturer, year, damage type, location and price. Bidding is for registered yard owners.
- **Employee portal.** Yard staff can add and manage parts, add a car to an auction and view stock.
- **Arabic and English**, with right-to-left and left-to-right layouts.
- **Responsive design** for desktop and mobile.

## Screenshots

### Auctions

<img src="docs/screenshots/02-auctions.png" alt="Auctions page with filters" width="100%">

### Employee portal

<img src="docs/screenshots/03-employee.png" alt="Employee portal for managing parts" width="100%">

## About the project

Tashlih Plus began as a university systems analysis and design project. The wider project included UML documentation, use case diagrams and a competitive analysis of existing parts marketplaces. This repository holds the front-end prototype only: all data is sample content and there is no backend.

## Run it locally

```bash
git clone https://github.com/Abdullatif-kh/Tashlih-Plus.git
cd Tashlih-Plus
```

Then open `index.html` in a browser.

## Project layout

```
├── index.html          Home and part search
├── auctions.html       Car auctions
├── employee.html       Employee portal
├── css                 One stylesheet per page, plus shared styles
├── js                  Page scripts, language switching and mobile menu
└── images
```

Plain HTML, CSS and JavaScript.

## Author

Built by [Abdullatif Alkhanbashi](https://github.com/Abdullatif-kh).
