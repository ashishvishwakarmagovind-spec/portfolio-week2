# Week 2 - Styled Portfolio Website (HTML + CSS)

## Project Overview
This is my Week 2 internship task: a **Styled Personal Portfolio Website** built using **HTML5 + external CSS**.  
The website includes semantic sections (About, Skills, Projects, Gallery, Contact), internal navigation, a responsive layout, and hover effects.

## Objectives
- Link an external `style.css` file to an existing HTML portfolio
- Apply CSS selectors (element, class, id, pseudo-classes)
- Use Flexbox/Grid for layout
- Add hover effects and smooth transitions
- Implement responsive design using media queries
- Apply a consistent color scheme and Google Fonts

## Setup Instructions (Run Locally)
1. Install **VS Code** (recommended).
2. Download/clone this repository.
3. Open the project folder in VS Code.
4. Run the project:
   - Option A (recommended): Install **Live Server** extension → Right click `index.html` → **Open with Live Server**
   - Option B: Double click `index.html` to open in your browser

## Code Structure
portfolio-week2/
├── index.html
├── style.css
├── README.md
├── images/
└── screenshots/


## Technical Details (How Requirements Were Met)
### External CSS
- Styling is written in `style.css` and linked in `index.html`.

### CSS Selectors Used
- Element selector: `body { ... }`
- Class selector: `.nav-list { ... }`
- ID selector: `#about img { ... }`
- Pseudo-classes: `:hover`, `:focus`

### Layout (Flexbox + Grid)
- Flexbox used for navigation layout: `.nav-list { display: flex; ... }`
- CSS Grid used for Gallery layout: `#gallery { display: grid; ... }`

### Hover Effects
- Hover applied to navigation links and buttons:
  - `nav a:hover { ... }`
  - `.btn:hover { ... }`

### Responsive Design
- Media query implemented for mobile screens:
  - `@media (max-width: 768px) { ... }`
- Navigation becomes vertical and Gallery changes to a single column.

### Fonts + Color Scheme
- Google Font: **Poppins**
- Color scheme defined using CSS variables in `:root` for consistency.

### Contact Form Note
This is an HTML-only form (no backend). It uses a `mailto:` action to open the default email client.

## Visual Documentation (Screenshots)
Screenshots are available in the `screenshots/` folder:
- Desktop view
- Mobile responsive view
- Hover effects
- Contact form validation (required fields)

## Testing Evidence
Manual testing performed:
1. Internal navigation links scroll to correct sections.
2. Hover effects work on nav links and buttons.
3. Layout works on desktop and mobile (DevTools responsive mode).
4. Form validation works (required fields, email format).
5. Images load correctly from `images/` folder.

## Author
**Vishwakarma Ashish Govind Prasad**
