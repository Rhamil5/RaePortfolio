
# AI Coding Agent Instructions for Personal Website Project

## Audience & Approach
- Students are beginners learning HTML and CSS. All code must be simple and beginner-friendly.
- Use only basic HTML and CSS. Avoid advanced features (e.g., CSS Grid, Flexbox, JavaScript).
- Always add comments to explain code sections for learning purposes.

## Project Structure
- Main files: `index.html` (single-page site), `style.css` (site styling), `img/` (images for the site).
- No build tools, frameworks, or external dependencies. All code is static and runs in the browser.

## Coding Patterns & Conventions
- Use semantic HTML tags where possible (`<nav>`, `<main>`, `<section>`, etc.).
- CSS should use simple selectors and properties. Prefer class names for styling.
- Do not use CSS Grid, Flexbox, or advanced selectors. Stick to basic layout (e.g., margins, padding, text-align).
- Images are stored in `img/` and referenced with relative paths (e.g., `img/me.png`).
- Navigation is static; no dynamic routing or JavaScript.

## Developer Workflow
- Edit files directly in Codespaces or VS Code. No build or test commands are needed.
- Preview changes by opening `index.html` in a browser.
- Commit and push changes to GitHub regularly to avoid losing progress.

## Example Patterns
- To add a new section:
	- Use a semantic tag (e.g., `<section>`), add a class, and style in `style.css`.
	- Example:
		```html
		<section class="about">
			<!-- About me content here -->
		</section>
		```
		```css
		.about {
			/* Add styles here */
		}
		```

## AI Agent Guidance
- Always explain code changes with comments for student understanding.
- Keep code minimal and readable. Avoid unnecessary complexity.
- If updating existing code, preserve the beginner-friendly style and add comments for new sections.

## Reference Files
- `index.html`: Main page structure and content.
- `style.css`: All site styling.
- `img/`: Contains images used in the site.

## Do Not
- Do not introduce JavaScript, frameworks, or advanced CSS.
- Do not add build steps, tests, or external dependencies.

---
For questions or unclear requirements, ask for clarification before making major changes.