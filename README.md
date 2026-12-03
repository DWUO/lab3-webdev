# Web Dev I — Lab Assignment 3: Modern Responsive Portfolio (Upgraded from Lab 2)

Built on top of **Assignment 2 (`assignment-2`)** and upgraded with modern **Flexbox**, **CSS Grid**, **relative units (`rem`, `em`, `clamp()`, `%`, `vw`)**, **keyframe animations**, **hover transitions**, and **responsive media queries**.

## Improvements Over Assignment 2
1. **Hero Section Animations:** Added a continuous color-changing animation (`@keyframes roleColorShift`) on the developer role title and a `@keyframes fadeInUp` entrance effect.
2. **Relative Units Throughout:** Converted fixed `px` sizes, spacing, and typography to `rem`, `%`, and fluid `clamp()` sizing anchored to a `16px` root font-size.
3. **Fixed Mobile & Tablet Reflow:**
   - Changed mobile hero flex direction from `column-reverse` to `column` so text cleanly stacks **above** the profile image on small screens.
   - Kept mobile navigation visible and centered instead of hiding `.nav-links` on `<= 600px`.
4. **Content Expansion:** Expanded Skills to 6 cards (adding **Flexbox & CSS Grid** and **JavaScript**) and refined project descriptions & tags.
5. **Code Quality:** Removed the duplicate inline `<style>` block from HTML, organized `style.css` with CSS custom properties and section comments, fixed footer spelling/year, and added a floating `↑ Back to Top` button.

## Steps to View Responsive Behavior & Breakpoints Tested
Open `index.html` in Chrome/Edge and use **DevTools (`F12`) -> Toggle Device Toolbar (`Ctrl+Shift+M`)**:
- **Desktop (`>= 901px`, tested at `1280px` and `1440px`):** Side-by-side Hero (text left, photo right), 3-column Skills & Projects grids, 2-column About, Achievements, and Contact grids.
- **Tablet (`<= 900px`, tested at `768px`):** Hero stacks text above image; Skills & Projects shift to 2 columns; About, Achievements, and Contact stack to 1 column.
- **Mobile (`<= 600px`, tested at `375px` and `480px`):** Header stacks logo above wrapped navigation links; Skills & Projects stack into a single column (`1fr`).

## Files Included
- `index.html` — Clean semantic HTML5 structure
- `style.css` — External CSS3 stylesheet with Flexbox, Grid, animations, and media queries
- `pfp/profile.jpg` — Profile image carried forward from Lab 2
- `README.md` — Lab documentation and breakpoint testing notes
