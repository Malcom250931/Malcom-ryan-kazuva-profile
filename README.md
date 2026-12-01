# Malcom Kazuva – Profile Page

A semantic HTML5 profile and mini-portfolio page for a Computer Information Systems student.

**Student:** Malcom Kazuva (250931) · kazuvam@africau.edu
**Course:** Web Technologies (CIS2103), Africa University

## Prompt log
See [PROMPT_LOG.md](PROMPT_LOG.md) for the prompt, the AI's raw output, my edited version and my reflection.

## Accessibility
- Every image has meaningful `alt` text (`Portrait photo of Malcom Kazuva`).
- Every form input has a `<label>` linked with `for`/`id`; placeholders are only examples.
- Text colour contrast (WCAG AA needs 4.5:1 for normal text):

| Text | Background | Ratio |
|---|---|---|
| Body text `#1f2937` | white card | 14.7 : 1 |
| White text | blue `#1d4ed8` (header, buttons) | 6.7 : 1 |
| Headings `#1e3a8a` | white card | 10.4 : 1 |
| Skill text `#1e3a8a` | tile `#dbeafe` | 8.5 : 1 |

### Peer review issue and fix
- **Issue found by my peer reviewer:** My peer reviewer said the page is well structured and easy to navigate, and gave feedback on its visual design, the skills section, project links and the quick facts. The point that affects accessibility was that the contact form gave **no confirmation message after submission**, so a visitor (especially a screen-reader user) gets no feedback after pressing Send.
- **Fix I applied:** I added a confirmation message below the form (`<p role="status" aria-live="polite">`). After a valid submission it appears with a green background and dark text (contrast about 8.3 : 1) and is announced to screen readers. The form still validates natively without JavaScript; only the confirmation uses a few lines of JavaScript.
- **Other feedback considered:** the stronger colour scheme and hover effects were added in my stylesheet. Project and GitHub links will be added when I have projects to show.

## Project structure
```
index.html    – semantic HTML5 page
styles.css    – external stylesheet
profile.jpg   – profile photo (has descriptive alt text)
PROMPT_LOG.md – AI prompt log
README.md
```
