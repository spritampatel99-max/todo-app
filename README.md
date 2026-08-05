# To-Do App

A clean, polished to-do application built with vanilla HTML, CSS, and JavaScript. No dependencies, no build tools needed.

## Features

✨ **Simple & Polished**
- Add, complete, and delete tasks
- Smooth checkbox animations with spring physics
- Responsive, centered 480px layout
- Dark mode support via `prefers-color-scheme`

💾 **Persistent**
- All tasks saved to localStorage
- Pre-populated with 3 example tasks on first load
- Automatic saving on every action

🎨 **Beautiful**
- System font stack for native feel
- Polished animations and transitions
- Task completion stats
- Empty state messaging
- HTML/XSS safe

## Getting Started

1. Clone the repository
2. Open `index.html` in your browser
3. Start adding tasks!

No installation, no server, no build process required.

## How to Use

- **Add a task** – Type in the input field and press Enter or click "Add"
- **Complete a task** – Click the checkbox to mark it complete (with smooth animation)
- **Delete a task** – Click the × button
- **View progress** – Stats footer shows total and completed tasks

## Technical Details

- **Single file** – Entire app in one `index.html`
- **Zero dependencies** – Pure HTML, CSS, and JavaScript
- **localStorage API** – No backend required
- **Semantic HTML** – Accessibility-friendly markup
- **CSS Variables** – Easy customization
- **XSS Protection** – HTML escaping on all user input

## Browser Support

Works on all modern browsers that support:
- CSS Grid & Flexbox
- localStorage API
- `prefers-color-scheme` media query

## Customization

Edit the `DEFAULT_TASKS` array in the script to change initial tasks:

```javascript
const DEFAULT_TASKS = [
  { id: 1, text: 'Your task here', completed: false },
  // ...
];
```

Change colors by modifying CSS variables in `:root`:

```css
:root {
  --bg: #ffffff;
  --accent: #2563eb;
  --success: #10b981;
  /* ... */
}
```

## License

Free to use and modify. No attribution required.
