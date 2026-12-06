# Form vs Function
 
**Live site:** [simrinrajani.github.io/binding](https://simrinrajani.github.io/binding/)
 
A small editorial website that brings together three essays about the relationship between visual expression and functionality in design, and the space where the two meet.
 
Type & Interaction 2026–2027 · Semester 1 · Project 3: *Binding*
By Simrin Rajani
 
---
 
The core text is the reading from the earlier *Manuscript* project, Michael Rock's "Hooked on a Feeling," joined by two more readings from that respond to it.
 
Together the three essays form a theme: **form vs function**. Rock looks at how design works on feeling, Kapor argues for design that serves the people using it, and Schwulst opens up what a website can be.
 
## The articles

- **Responsibility** *A Software Design Manifesto* Mitchell Kapor 
- **Tension** *Hooked on a Feeling* Michael Rock
- **Possibility** *My Website Is a Shifting House Next to a River of Knowledge. What Could Yours Be?* Laurel Schwulst
 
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

---

## LLM USE: 
- Claude link for the gif creation is in the code on line 67 on the index.html page
- Used github copilot in the IDE in ask mode for questions and troubleshooting, see below for conversations
  
<details>
<summary>Chats with github copilot:</summary>

"how can i make the header for article two be half and half color light on top and color dark on bottom so the split cuts in between hooked on and a feeling

4 days
12/3/2026, 12:28 AM
Instructions are understood. I’ll look at article two’s header markup and styles so I can point you to the smallest CSS change.

https://typography-interaction-2627.github.io/topic/css/
Instructions are understood. In article-2/style.css, add a background to the existing header rule using a linear gradient with a hard color stop:


The 50% stop splits the header’s height in half. Since the title is four separate lines in article-2/index.html, the halfway point may not land exactly between “on” and “A.” Adjust both 50% values together—for example, to 48% or 53%—until the seam lines up. The title’s existing mix-blend-mode: difference should help it contrast against both backgrounds.

For a refresher on CSS rules and properties, see the course’s Intro to CSS.

4 days
12/3/2026, 12:29 AM • 22s
•
Auto (gpt-6-luna) • 0.3 credits"

---

"need the text to show up dark on the light background in the top half so i moved mix-blend-mode to the overall header but now the text is not visibile- do i need to flip the colors

4 days
12/3/2026, 12:36 AM
Instructions are understood. You don’t need to flip the colors. The issue is that mix-blend-mode: difference is now on the whole header, so the header blends with the page behind it—not just the title with the gradient inside it.

In common.css, remove mix-blend-mode: difference from header and put it back on h1, keeping its text color light:

The light-colored title should then appear dark over the light part of your gradient and light over the dark part."

---

"but the paragraph text above the h1 disappears since it is light colored

4 days
12/3/2026, 12:37 AM
Instructions are understood. That top paragraph inherits the light text color from body, so it needs its own dark color. In article-2/style.css, target just the first paragraph in the header:

That keeps the byline paragraph light for the dark bottom half, while the h1 can keep its own mix-blend-mode: difference."

"is there a simpler way to do this?

4 days
12/3/2026, 12:37 AM
Instructions are understood. Yes—set the header’s default text color to dark, then make the byline light. In article-2/style.css:

The title keeps its own h1 color and blend mode, so this handles just the two paragraphs.

4 days
12/3/2026, 12:37 AM • 5s"

---

"how do i put the button for view original article in the center

4 days
12/3/2026, 1:15 AM
Instructions are understood. The link is a direct child of <main>, so target only that link in article-2/style.css:

display: block lets the auto inline margins center it, while width: fit-content keeps it button-sized. This won’t affect links inside the article."

---

"why is there overflow on the right like its scrolls over

4 days
12/3/2026, 2:34 AM
Instructions are understood. The likely cause is the navigation: in common.css, nav ul is a flex row, and its links have white-space: nowrap. On a narrow screen, the links can’t wrap, so the row extends past the right edge.

Try adding flex-wrap: wrap to nav ul. If the sideways scrolling remains, temporarily hide the nav in DevTools; that’ll tell you whether another element is causing it.

4 days
12/3/2026, 2:34 AM • 15s"

---

it only happens on article 3- is this because of the title

4 days
12/3/2026, 2:35 AM
Instructions are understood. I’ll check article three’s title markup and page-specific styles to see whether its heading is wider than the viewport.

Instructions are understood. Yes, the title is a likely cause: article three has several long title lines in article-3/index.html, and common.css sets the heading to at least 5rem (80px) on wider screens. A long line can then extend beyond the viewport.

To confirm, inspect the h1 in DevTools and temporarily lower its font size. If the sideways scrolling goes away, the title is the source. The fix would be to make the heading size respond more to the available width."

---

how can i fix it if the h1 is the source

4 days
12/3/2026, 2:39 AM
https://typography-interaction-2627.github.io/topic/responsive/
Instructions are understood. If the title is causing the overflow, make its font size respond to the viewport. In article-3/style.css, try:


This replaces the shared heading size on article three: it scales with the viewport, with a minimum and maximum size. Adjust the 8vw value until the longest line fits. See the course’s section on clamp().

4 days
12/3/2026, 2:39 AM • 11s"

---

"that didnt fix it

4 days
12/3/2026, 2:41 AM
Instructions are understood. The clamp() rule is applying, but 8vw can still make the title too large for the space inside the header—especially on a wide phone or a smaller desktop window. Try lowering the scaling value and cap in article-3/style.css:


If it still scrolls, inspect the page in DevTools at the width where it happens and check which element extends past the viewport. The heading might not be the only source of overflow. The course’s guide to clamp() explains how its minimum, scaling value, and maximum work.

4 days
12/3/2026, 2:41 AM • 14s"

---

still didnt fix- i dont think the header is the issue but then why is this the only page that has that problem

4 days
12/3/2026, 2:42 AM
Instructions are understood. I’ll compare article three’s content and layout with the other pages to find a page-specific element that could extend past the viewport.

Instructions are understood. You’re right to question the h1: article three has a likely overflow culprit in its content. A blockquote in article-3/index.html contains Facebook/Instagram/Tumblr/Yahoo!—a long string with no spaces for the browser to wrap at. The blockquote also has large horizontal padding in common.css, leaving less room for that text.

To test the cause, temporarily remove that slash-separated phrase and see whether the horizontal scrolling disappears. If it does, overflow-wrap: anywhere on the blockquote is one CSS option to let long strings wrap."

---

"why is nothnig in the footer changing

4 days
12/3/2026, 2:56 AM
Instructions are understood. I’ll compare the footer markup with its CSS selectors and check whether the current declarations can apply to it.

Instructions are understood. The footer has no <section> element, but the paragraph styles in common.css are nested under footer section, so they don’t match the footer’s paragraphs in article-3/index.html.

Target the paragraphs directly instead, for example with footer p { ... }. The footer > a rule should already match “Back to top”; if that link isn’t changing either, check that you’re editing the CSS imported by article three and that the browser has refreshed it."

---

"all htmls are the same now for footer but still the changes wont apply, please help me troubleshoot

4 days
12/3/2026, 2:59 AM
Instructions are understood. I’ll check the shared footer rules, stylesheet imports, and footer markup across the pages to identify why the styles aren’t taking effect.

Search for ^main \{|^footer\{|^/\* ----------------FOOTER

Instructions are understood. I found the issue in common.css: the main rule is still open when the footer styles start. That nests footer under main, but in your HTML the footer comes after </main>, so those footer rules don’t match.

Add a closing } just before the footer comment at common.css to close main.

One other thing: your footer markup has no <section>, so the existing footer section { ... } rules still won’t apply. You’d need to target the footer’s direct paragraphs, e.g. footer > p."

--- 

"the id name at the bottom of the footer i want it to be large and display font to mirror the title up top

4 days
12/3/2026, 3:09 AM
Instructions are understood. I’ll check the current footer markup and shared type styles so the selector targets just your name.

Instructions are understood. You already have a footer #name rule in common.css, but the h1 in article-3/index.html doesn’t have that ID, so the rule doesn’t match.

Add id="name" to the heading:


Then increase its font-size from var(--type-l) to var(--type-xl) in the existing rule. It’ll use the display font already specified there."

---

"how can i put a gap between the three li items on the landing page

3 days
12/3/2026, 7:25 AM
Instructions are understood. I’ll check how the landing page’s three list items are laid out and where to add spacing.

Instructions are understood. The items are styled in landing.css. Add a gap to the list’s parent <ul>—that creates space between the three <li> boxes without adding extra space inside them:


}
If you want them side by side instead, use display: flex in place of grid.

3 days"

---

"my svg in the nav is linked but isnt showing up properly

3 days
12/3/2026, 8:07 AM
Instructions are understood. I’ll check the nav markup, its CSS, and the SVG file to narrow down why it isn’t displaying as expected.

Instructions are understood. The SVG file itself looks valid, but it has no explicit display size. The reset only limits images’ maximum size; it doesn’t set their actual size.

Try adding this to landing.css:
nav img {
  display: block;
  inline-size: 2.5rem;
}

Adjust 2.5rem to the size you want. Also, I see the SVG used in the landing page’s nav, but the article pages still have the F/F text link in their nav markup. If you mean it isn’t showing on an article page, that’s why—the image hasn’t been added there yet."

---
"now the title gif isnt coming through

3 days
12/3/2026, 8:17 AM
Instructions are understood. I’ll check the landing page’s title markup and the available image files to see whether the GIF path or styling is the issue.

Instructions are understood. The src filename doesn’t match the actual file: in index.html, it ends in .gif.svg, but the image in images/ is named Form vs Function-title final.gif.

Change the src to match the real filename:
<img src="images/Form vs Function-title final.gif" alt="Form vs Function">

The .svg at the end is likely why it isn’t loading."

---

"why is there a weird empty gap between the nav an dheader

3 days
12/3/2026, 8:29 AM
Instructions are understood. I’ll check the shared header spacing and landing-page styles; the empty area may come from the header’s padding.

Instructions are understood. The gap comes from margin-block: var(--space-xxl) on header in landing.css. That adds a large margin above the header.

Remove that margin, or change it to margin-block-start: 0. If there’s still more space than you want, reduce the header’s padding-block too—that adds space inside the header around the title GIF.

*image* this seems to be adding an extrs space here looks like could be marigin/padding related- help me find the source

3 days
12/3/2026, 1:02 PM
Instructions are understood. The screenshot suggests the extra band may be the header’s spacing rather than the nav itself. I’ll check the current landing header styles and title markup.

Instructions are understood. The likely source is padding, not margin: header gets padding-block: var(--space-xxl) in both landing.css and common.css. On the landing page, the landing.css rule takes precedence, and --space-xxl is 8rem—so it adds a large space above and below the title image.

To test it, temporarily set padding-block-start: 0 in the landing page’s header rule. If the gap remains inside the image area, check whether the GIF itself has transparent space around its content."

---

my svg isnt showing up do i need to add something in css

3 days
12/3/2026, 3:22 PM
Instructions are understood. I’ll check the SVG reference in article three and confirm the filename and markup match.

Instructions are understood. You don’t need an external SVG link for this one—it’s inline in article-3/index.html. But its classes (logo-light, logo-dark, logo-frame) don’t have any CSS rules yet, and unlike the other pages’ <img> logos, it also has no set display size.

Add these rules to article-3/style.css:
.logo {
  display: block;
  inline-size: 3.3rem;
  block-size: auto;
}

.logo-light { fill: var(--color-light); }
.logo-dark { fill: var(--color-dark); }
.logo-frame {
  fill: none;
  stroke: var(--color-dark);
  stroke-width: 3;
}

The fill rules give the SVG shapes their intended colors; the size rule ensures the logo displays at a useful size.

3 days
12/3/2026, 3:22 PM • 12s"

---

"how to do reduced motion for accesibility in gif

3 days
12/3/2026, 3:28 PM
Instructions are understood. CSS can’t reliably pause an animated GIF. The accessible approach is to provide a static version and show it when the visitor prefers reduced motion.

Use a <picture> element in place of the GIF’s <img>:
<picture>
  <source srcset="images/title-still.png" media="(prefers-reduced-motion: reduce)">
  <img src="images/title.gif" alt="Form vs Function">
</picture>

Create a still image from the GIF and use its actual filename in srcset. Visitors who haven’t enabled reduced motion will see the GIF; those who have will see the still. See the course’s reduced-motion guidance.

I didn’t find a GIF reference in article-1/index.html; the animated title GIF is used on the landing page in index.html."

---

"in the landing page

3 days
12/3/2026, 3:28 PM
Instructions are understood. For the landing page, the GIF is at index.html. Wrap that <img> in a <picture> and add a still-image source for visitors who prefer reduced motion:


You’ll need to create title-still.png from a frame of the GIF and use that exact filename in srcset. If the reduced-motion preference isn’t set, the browser uses the GIF."

---

"whats creating the gutter space on mobile i want to decrease the gutter and rag

4 weeks
11/12/2026, 1:24 AM
Instructions are understood. The article’s margin-inline: var(--gutter) isn’t creating much space on mobile: --gutter is only 0.0002 × 1.5rem, or 0.0003rem, in style.css.

The visible inset is more likely from:

Paragraphs: padding: var(--space-M) adds 1.5rem on each side. You could reduce just the horizontal padding with padding-inline in the paragraph rule at style.css.
Blockquotes: padding-inline: var(--space-L) adds 3rem on each side, and the left/even-quote borders are 5rem wide (style.css).
If by “rag” you mean the uneven right edge of text, reducing the paragraph’s horizontal padding gives the text more width, which may make the rag less pronounced. --space-M is shared by other elements, so changing it globally will affect more than the article."

---

"why are the mark styles not showing up

4 weeks
11/12/2026, 1:49 AM
Instructions are understood. In style.css, mark is set to a white background with black text, so the highlighted phrases should stand out against the black page. The reset in reset.css clears browser defaults, but your mark rule is loaded afterward and should override it.

If you don’t see the highlight, inspect one of the <mark> phrases in DevTools and check Computed styles for background and color. If your rule is missing or crossed out, check whether direction-3.1/style.css loaded and whether another rule overrides it"

---

"how can i put the .bg-title behind the h1

3 weeks
11/12/2026, 3:15 PM
Instructions are understood. The .bg-title paragraph comes before the hgroup, so it’s currently in the normal page flow—not layered behind the heading. You can overlay it by making the header a positioning context, positioning .bg-title absolutely, and placing the h1 above it with z-index.

For example, start with:
header {
  position: relative;
}

.bg-title {
  position: absolute;
  inset-inline: 0;
  top: 50%;
  z-index: 0;
  text-align: center;
}

hgroup {
  position: relative;
  z-index: 1;
}
The top value is just a starting point; adjust it to align the background text with the heading. See the relevant rules in style.css and the element order in index.html."

---

"how do i make the --color-accent-1 sections look slanted

3 weeks
11/12/2026, 3:30 PM
Instructions are understood. Your --color-accent-1 backgrounds are on the h1 and blockquote elements in style.css. To give those colored areas slanted edges, try clip-path: polygon(...) on the elements:


h1,
blockquote {
  clip-path: polygon(0 8%, 100% 0, 100% 92%, 0 100%);
}

The four points define the corners: the top and bottom edges angle in opposite directions. Adjust the 8% and 92% values to change the slant. This clips the element itself, including its text, so keep the slant subtle to avoid cutting off content."

---

"why does direction 6 break

3 weeks
11/12/2026, 6:22 PM
Instructions are understood. The main issue is in direction-6/index.html: it imports styles.css, but the file is named style.css. That missing stylesheet means the page’s custom styles won’t load. Change the import to 'style.css'.

There’s also stray text after the first </style>: rel="stylesheet">. It isn’t a valid stylesheet link; remove it. In DevTools, the Network tab should show the styles.css request failing."

---

"why cant i see the back to top link in my footer on the landing page

2 weeks
11/19/2026, 1:50 PM
Instructions are understood. The link is in the footer, but landing.css positions it with position: absolute and top: var(--space-XL). Since the footer isn’t positioned, the link is placed near the top of the page, not in the footer.

To keep it in the footer’s normal layout, remove the absolute positioning and top/right rules. Alternatively, set footer { position: relative; } to position it relative to the footer. Also, href="#top" won’t jump anywhere yet because the page has no element with id="top"."

---

"how can i upload an image into the images folder

2 weeks
11/19/2026, 2:46 PM
Instructions are understood. The images/ folder exists and is empty.

In VS Code, open the Explorer, then drag your image from Finder onto the images folder. Or right-click the folder and choose Reveal in Finder, then copy the image into it.

Your HTML already refers to images/form-function.png, so either name the image form-function.png or update the src to match the filename you add.

2 weeks"

---

"why wont my body copy be in the middle

4 weeks
11/6/2026, 6:30 PM
index.html
https://typography-interaction-2627.github.io/topic/
Instructions are understood. In style.css, margin-inline: auto is on body, but the body already takes the full available width—so there’s no extra space for the browser to distribute and center it. Your copy is inside the <article> in index.html.

If you mean the copy column should sit in the middle, give the article a maximum width and center that:

article {
  max-inline-size: 40rem;
  margin-inline: auto;
}
If you mean the lines of text should be centered inside the column, that’s a separate rule: text-align: center.

---

still not working

4 weeks
11/6/2026, 6:32 PM
Instructions are understood. I found the issue: in style.css, the article’s max-inline-size uses --space-L, but that variable is invalid. Its definition has an extra var():
--space-L: calc(var(var(--space-M) * 3));

CSS variables use var(--name), not var(var(--name)). Try correcting that definition, then check whether the article’s computed max-inline-size is about 15rem. The margin-inline: auto on the article can center it once it has a valid width limit.

In DevTools, inspect the <article> and look at Computed → max-inline-size. Does it show a value, or is the declaration crossed out?

4 weeks
11/6/2026, 6:33 PM • 10s

---

how can i do just a blue underline for the block quotes and keep the text black

4 weeks
11/6/2026, 8:30 PM
style.css
Instructions are understood. Your blockquote rule already underlines the text. Set the underline’s color separately from the text color:

blockquote {
  color: black;
  text-decoration: underline;
  text-decoration-color: blue;
}
text-decoration-color colors only the underline; color keeps the quote text black. Add those declarations to the existing blockquote rule in style.css.

---

how can i turn the paragraph text in the article section into a two column grid

4 weeks
11/6/2026, 9:31 PM
Instructions are understood. In style.css, display: grid is on each <p>. That makes each paragraph its own grid container; it won’t split the paragraph’s text into two columns. Also, the grid-template-columns values are comma-separated, but CSS grid columns are space-separated.

If you want the article’s text to flow across two columns, use CSS columns on the article instead:
article {
  column-count: 2;
  column-gap: 2rem;
}

Since your article alternates paragraphs and blockquotes, that will affect both. Do you want the blockquotes to span the full width, or flow within the columns too?

---

blockquotes span full width

4 weeks
11/6/2026, 9:32 PM
Instructions are understood. To make the paragraphs flow in two columns while each quote spans the full article width, set the columns on article and add column-span: all to blockquote in style.css:
article {
  column-count: 2;
  column-gap: 2rem;
}

blockquote {
  column-span: all;
}

---

i want to start in mobile design

4 weeks
11/10/2026, 2:01 PM
style.css
Instructions are understood. Your current column-count: 2 is inside the paragraph rule, so each paragraph is being split into columns. For a mobile-first layout, keep paragraphs single-column by default, then switch the article to two columns at a wider screen size:

article {
  margin-inline: var(--space-S); /* smaller side margins on mobile */
  column-count: 1;
  column-gap: 2rem;
}

article p {
  /* Remove column-count and column-gap from here */
}

blockquote {
  column-span: all;
}

@media (width >= 48rem) {
  article {
    column-count: 2;
  }
}

Also remove display: grid and grid-template-columns from the nested article p rule—those don’t create text columns.

Your current article margin uses --space-L (15rem), which is likely too wide for mobile; the smaller --space-S gives the copy room.

---

why is the title not responsive/going off the page

4 weeks
11/10/2026, 11:16 PM
Instructions are understood. The title’s size comes from --type-xl, which is set to 6rem on mobile—about 96px. The title text is long, so it can exceed a narrow screen. Your clamp() sizing is only inside the 48rem media query, meaning it only applies on wider screens.

In style.css, try making the base title size fluid, so it scales with the viewport but has limits:

--type-xl: clamp(2.5rem, 10vw, 14rem);
You can then remove or adjust the separate --type-xl value in the desktop media query. If the title still overflows, check whether the word HOOKED is unbroken and wider than the space available; overflow-wrap: anywhere on h1 allows long text to wrap.

4 weeks
11/10/2026, 11:16 PM • 6s

---

how can i make the text color flip as it goes over to the right side with the white background

4 weeks
11/11/2026, 12:14 AM
Instructions are understood. You’re already using mix-blend-mode: difference on h1 in style.css. Make the starting text color explicit too:

h1 {
  color: white;
  mix-blend-mode: difference;
}
Against your black-and-white body gradient, the white text stays white over black and appears black over white. If it still doesn’t flip, check that the updated direction-3.1/style.css is the stylesheet the page is loading, and that no parent element has isolation: isolate or its own background that blocks blending.

4 weeks
11/11/2026, 12:15 AM • 26s


---

for the article body text that is in column 2

4 weeks
11/11/2026, 12:15 AM
Instructions are understood. Got it—you mean the article paragraph text, especially where it flows into column 2. Add the blending to the paragraph rule, not just h1, in style.css:


The text should appear white over the black half and black over the white half, including as it flows into the second column. Keep the paragraph background transparent so the body’s gradient shows through behind the text.

---

the paragraphs in the article section should be 50 /50 on black and white not mostly on black unless its too long

4 weeks
11/11/2026, 12:27 AM
Instructions are understood. The desktop rule makes the <p> elements themselves grid items, so each whole paragraph sits in one column. That’s why the text can be mostly on one side.

If you want each paragraph’s text to flow across both sides, use CSS columns on the paragraphs instead. In style.css, replace the desktop article grid rules with:
article p {
  column-count: 1;
}

@media (min-width: 48rem) {
  article p {
    column-count: 2;
    column-gap: calc(var(--space-M) * 2);
  }
}
Remove display: grid and grid-template-columns from the desktop article rule. Each paragraph will then flow into two columns on wider screens; the blockquotes remain full-width.

---

how can i do this with grid and not columns

4 weeks
11/11/2026, 12:28 AM
Instructions are understood. Grid can place elements in two halves, but it won’t split a paragraph’s text and flow the words from one half into the other. That’s what CSS columns do.

To use grid, you’d need to split each paragraph’s text into two separate elements in the HTML, then place those elements in a grid:


<div class="paragraph-grid">
  <p>First portion of the paragraph…</p>
  <p>Rest of the paragraph…</p>
</div>

.paragraph-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 2rem;
}

That split is manual—Grid won’t balance the text for you. If you want the text to flow naturally between the two halves, columns are the appropriate tool.

4 weeks

---

can i do it with flex

4 weeks
11/11/2026, 12:31 AM
Instructions are understood. Flexbox has the same limitation as Grid: it arranges separate elements, but won’t split one paragraph’s text and continue it in another column.

You could use Flexbox if you manually split each paragraph into two elements:
<div class="paragraph-row">
  <p>First portion…</p>
  <p>Second portion…</p>
</div>

.paragraph-row {
  display: flex;
  gap: 2rem;
}

.paragraph-row p {
  flex: 1;
}

The text won’t flow automatically between those <p> elements. For automatic text flow across two sides, CSS columns are the right fit.

---

how do i make this nav section look like a button

4 weeks
11/11/2026, 1:19 AM
Instructions are understood. Style the link as the button, so only the clickable area gets the button appearance. In style.css, remove the thick border and background from nav, then style nav a:
nav {
  text-align: center;
  padding-block: var(--space-M);
}

nav a {
  display: inline-block;
  padding: 0.75rem 1.25rem;
  color: white;
  background: black;
  border: 2px solid white;
  text-decoration: none;
}

nav a:hover,
nav a:focus-visible {
  color: black;
  background: white;
}

Your current border: white 2rem solid on nav creates a huge frame around the whole section. Styling the anchor gives the link itself the button shape and hover effect.

---

keep the text color --color-fg but the background color opacity at 0.35

4 weeks
11/11/2026, 3:02 AM
Instructions are understood. background-opacity isn’t a valid CSS property, and opacity fades the text along with the background. Use color-mix() to make just the background 35% opaque.

For the highlighted text (mark), replace its current rule in style.css with:
mark {
  color: var(--color-fg);
  background: color-mix(in srgb, var(--color-accent-1) 35%, transparent);
}

Remove opacity: 0.35 from that rule. If you meant the pink shape in body::after, use background: color-mix(in srgb, var(--color-fg) 35%, transparent); there instead, and remove background-opacity


</details>
  
