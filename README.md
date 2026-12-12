# TaskFlow | Personal Task Manager

A responsive task manager interface. Stage 1 built the HTML structure, and Stage 2 (this version) styles it with CSS using Flexbox, Grid, CSS variables, and mobile-first media queries. JavaScript comes next.

## Preview

**Desktop**

![TaskFlow desktop view](screenshots/desktop.png)

**Mobile**

![TaskFlow mobile view](screenshots/mobile.png)

## Live Demo

Coming soon. I will deploy it after the JavaScript stage.

## Features

- Sticky header with logo, navigation links, and profile info
- Dashboard with four statistic cards that change from 1 to 2 to 4 columns
- Add-task form with grouped fields, focus states, and a styled submit button
- Task cards with color-coded priority and status badges
- Different looks for completed and overdue tasks, and separate Edit and Delete buttons
- Category cards, each with its own accent color
- Search and filter bar that stacks on phones and becomes one row on larger screens
- Light and dark mode with a toggle switch in the header (CSS only, no JavaScript)
- Smooth scrolling from the navigation links
- Responsive layout tested at 375px, 768px, and 1280px

## Built With

- HTML5 (semantic elements, forms, lists)
- CSS3 (Flexbox, Grid, named grid areas, variables, media queries)

## Project Structure

```
task-manager/
├── index.html
├── README.md
├── css/
│   └── style.css
├── screenshots/
│   ├── desktop.png
│   └── mobile.png
└── assets/
    └── images/
```

## Getting Started

```bash
git clone https://github.com/diro25/Task-manager.git
cd Task-manager
# open index.html in your browser
```

## What I Learned

- Using a `box-sizing: border-box` reset and CSS variables to keep styles consistent
- Building a navbar with Flexbox and card layouts with Grid (`repeat(auto-fill, minmax())`)
- Writing mobile-first CSS with `min-width` media queries
- Debugging with browser DevTools, such as finding a 404 on the stylesheet in the Network tab
- Making a light/dark mode switch with CSS variables and a checkbox (no JavaScript)

## Future Improvements

- Add JavaScript to add, edit, delete, search, and filter tasks
- Update the dashboard numbers automatically
- Save tasks in the browser with Local Storage
- Deploy the app with GitHub Pages

## Author

**Diriba**

- GitHub: [@diro25](https://github.com/diro25)
- LinkedIn: add your LinkedIn link here

## License

This project is open source and available under the [MIT License](https://opensource.org/licenses/MIT).