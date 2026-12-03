# Form vs Function
 
**Live site:** [simrinrajani.github.io/binding](https://simrinrajani.github.io/binding/)
 
A small editorial website that brings together three essays about the relationship between visual expression and functionality in design, and the space where the two meet.
 
Type & Interaction 2026–2027 · Semester 1 · Project 3: *Binding*
By Simrin Rajani
 
---
 
## The brief
 
The core text is the reading from the earlier *Manuscript* project, Michael Rock's "Hooked on a Feeling," joined by two more readings from that respond to it.
 
Together the three essays form a theme: **form vs function**. Rock looks at how design works on feeling, Kapor argues for design that serves the people using it, and Schwulst opens up what a website can be.
 
## The articles
 
| Page | Essay | Author |
| --- | --- | --- |
| **Responsibility** | *A Software Design Manifesto* | Mitchell Kapor |
| **Tension** | *Hooked on a Feeling* | Michael Rock |
| **Possibility** | *My Website Is a Shifting House Next to a River of Knowledge. What Could Yours Be?* | Laurel Schwulst |
 
Each article links back to its original source.
 
## Design system
 
One system, three variations
 
**Type**
- **Archivo Black** for titles, headings, quotes and labels, always in uppercase
- **Open Sans** for reading text
 
**Color**
- Two colors only: `#0d0c0c` (dark) and `#f3f4ed` (light)
- Pages swap between them instead of adding new colors
- Used off-white and off-black for a less harsh contrast for readability
 
**The split**
Article headers are light above and dark below. Titles use `mix-blend-mode: difference`, so they flip color where they cross the line.
 
**The three pages**
- **Responsibility:** leans toward function. The simplest page: no split, solid type, built for reading.
- **Tension:** sits between the two. The split is exactly halfway, so the title is pulled between both sides.
- **Possibility:** leans toward form. The most expressive page: a low split, with solid and outlined words side by side.
 
## Image and SVG
 
- **`<img>`:** the animated *Form vs Function* title on the cover. Its letters switch between the looks of the three article pages: solid, split, outlined and inverted.
- **Inline `<svg>`:** the F/F logo in the navigation, written into the HTML and colored with CSS through the site's color variables. Like the article headers, it is split light and dark, with the letters flipping across the line.
 
## Accessibility
 
- **Reduced motion:** the cover title uses `<picture>` with a `prefers-reduced-motion` source, so anyone who has turned off motion sees a still version instead of the animated GIF.
- **Focus:** navigation links show a visible state on keyboard focus (`:focus-visible`), matching their hover.
- **Alt text and titles:** the cover image has alt text, and the inline logo has a `<title>`.
 
## Built with
 
-  HTML and CSS
- Mobile-first, with one breakpoint for desktop (`width > 800px`)
- Flexbox and grid for layout
- Fonts from [Google Fonts](https://fonts.google.com/)
 
## Tools and process
 
- **VS Code** for writing the HTML and CSS
- **Figma** for the F/F logo
- **Claude** for the animated cover title (GIF) and its still version, the logo's SVG code
- **GitHub Copilot** in VS Code for questions and troubleshooting
 
 
