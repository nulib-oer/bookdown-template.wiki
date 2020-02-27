# Accessibility Best Practices

## Basic Open Textbook Outline

* Front-matter
  - Title
  - Copyright
  - Table of Contents
* Preface
  - Dedication
  - Summary
  - Acknowledgments
* Chapter
  - Topic Section
  - Figure
  - Table
  - Review question
  - Key terms / Glossary
  - References
* Appendix

## HTML

### Page Elements

- [ ] Headings clearly define the structure of a page.
  - h1 --> one per page (title of the book)
  - h2 --> describes a major section of a page
  - h3 --> describes a subsection of an h2 section 
  - h4 --> describes a subsection of the h3 subsection (Exercises / questions)

- [ ] All pages have language codes
  - The root HTML element contains a lang attribute: lang="en-us"

- [ ] All links have title tags to tell the user where the link will go
  - All images have alt tags to express the essential visual information
  - Don't always default to figure/title name, don't duplicate
  - Make sure the surrounding text in the paragraphs explain what's happening in the figure. If not, make up the missing information in the alt text

- [ ] Be mindful of spacing
  - Sometimes line breaks will announce a the space verbally for screen readers

- [ ] Use semantic HTML 5 elements wherever possible
  - Use section and aside tags for callouts or navigation
  - Examples: nav, data, code, figure, caption, button, blockquote, dialog

- [ ] Use ARIA roles, states, and properties whenever semantic HTML is insufficient

- [ ] Render math equations with MathML wherever possible
  - Configure MathJax to use native MathML where supported, and fall back to HTML/CSS as needed

### Colors 

- [ ] Colors have a minimum contrast ratio of 4.5:1 between text and background colors.

### Operations

- [ ] Interactive HTML elements, such as links, buttons, and forms, can be executed with a keyboard
  - Page displays a visual indicator, such as a rectangle, for the position of the keyboard focus.

### Testing
- [ ] Screen reader: JAWS or NVDA
- [ ] WAVE
- [ ] Firefox Developer Tools: Accessibility Inspector
- [ ] WebAIM Color

## PDF

### Page Elements
- [ ] All links have title tags to tell the user where the link will go
- [ ] All images have alt tags to express the essential visual information

### Testing
- [ ] Adobe Acrobat: Accessibility Tool
  - Reading Order
  - Tags (likely a manual check)
  - headings
  - Figures
  - Tables