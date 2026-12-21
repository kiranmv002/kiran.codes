# kiran.codes ⚡

my personal portfolio website.
built from scratch using html css and javascript.
nothing fancy, just clean and simple.

---

## 🚀 live site

coming soon — will deploy on github pages

---

## 🛠️ tech stack

- HTML5
- CSS3 — flexbox, grid, animations, media queries
- Vanilla JavaScript — scroll animations, intersection observer
- Google Fonts — Syne + DM Sans

---

## 📝 what i have done so far

### ✅ day 1 — base portfolio
file → `index.html`

- set up full portfolio with all sections
- dark slate background with teal accent color
- added navbar with logo and smooth scroll links
- built hero section with name, intro and two buttons
- added about section with real info and stats
- stats showing 2nd year, 200+ total commits, 3 projects built
- added skills section — html, css, js, react, nodejs, mongodb, c++, c, python, git
- added 3 real project cards with github links
  - js from zero — daily javascript practice
  - python mini projects — 160+ commits
  - c programming 30 days challenge
- added contact section with email and social links
- added footer
- made fully responsive on mobile with hamburger menu
- navbar highlights current section when scrolling
- key words in about section highlighted in teal color
- scroll animations — sections fade up when they come into view

### ✅ day 2 — separate files + new features
files → `style.css` `script.js`

- moved all css to style.css
- moved all javascript to script.js
- added typing animation in hero section
- cycles through 3 lines with blinking cursor
- added scroll to top button
- button appears when scrolled down 400px
- smooth scroll back to top on click

### ✅ day 3 — profile photo
files → `index.html` `style.css`

- added profile photo in about section
- photo on left, text and stats on right
- teal border glow on hover
- auto fallback avatar if no photo
- stats moved below about text in a row
- mobile responsive — photo resizes on small screens

### ✅ day 4 — dark light mode toggle
files → `style.css` `script.js`

- added theme toggle button in navbar
- click moon to switch to light mode
- click sun to switch back to dark mode
- remembers your choice on page refresh
- smooth transition between modes

### ✅ day 5 — add more projects
files → `index.html` `style.css`

- added kiran.codes as a project card
- added coming soon card with dashed border
- dashed border becomes solid on hover
- updated stats to 5 projects

### ✅ day 6 — contact form
files → `index.html` `style.css` `script.js`

- added contact form with name email and message fields
- connected to formspree — messages go to email
- fields glow teal on focus
- send button shows sending state
- success and error messages after submit
- form resets after successful send

### ✅ day 7 — skills progress bars
files → `index.html` `style.css` `script.js`

- replaced skill tags with animated progress bars
- two column layout with 5 skills each
- bars animate in when scrolled into view
- percentage shown next to each skill name
- gradient fill from teal to dark teal

### ✅ day 8 — smooth page loader
files → `index.html` `style.css` `script.js`

- added full screen loader on page open
- kiran.codes logo pulses while loading
- teal progress bar fills up
- loader fades out smoothly after 1.8 seconds
- portfolio appears underneath after load

### ✅ day 9 — custom 404 page
files → `404.html`

- created custom 404 page
- big 404 with teal highlight on 0
- floating animated dots in background
- go home and contact me buttons
- quick nav links at bottom
- works automatically on github pages

### ✅ day 10 — active nav highlight
files → `style.css` `script.js`

- nav links now use css class instead of inline style
- teal underline slides in under active section link
- underline also appears on hover
- smooth transition between sections
- cleaner code using classList instead of style.color

### ✅ day 11 — footer improvements
files → `index.html` `style.css`

- redesigned footer with 3 column layout
- left — logo and tagline
- middle — quick nav links
- right — social links
- bottom bar with copyright and credit
- mobile responsive — stacks to single column

### ✅ day 12 — back to top progress ring
files → `index.html` `style.css` `script.js`

- replaced plain scroll button with svg progress ring
- ring fills up as you scroll down the page
- ring empties as you scroll back up
- teal circle with up arrow in center
- scales up on hover
- smooth scroll to top on click

### ✅ day 13 — back to top progress ring
files → `index.html` `style.css` `script.js`

- replaced plain scroll button with svg progress ring
- ring fills up as you scroll down the page
- ring empties as you scroll back up
- teal circle with up arrow in center
- scales up on hover
- smooth scroll to top on click

### ✅ day 14 — project filter tabs
files → `index.html` `style.css` `script.js`

- added filter tabs above projects section
- filter by all javascript python c html
- active tab highlights in teal
- non matching cards hide instantly
- coming soon card always visible in all tab

### ✅ day 15 — smooth cursor effect
files → `index.html` `style.css` `script.js`

- custom teal dot follows cursor instantly
- teal ring follows with smooth delay
- ring and dot grow on hovering interactive elements
- shrinks on mouse click
- cursor hides when leaving the window
- hidden on mobile devices automatically

### ✅ day 16 — project modal popup
files → `index.html` `style.css` `script.js`

- click any project card to open modal
- modal shows icon title description tech stack
- active status shows pulsing teal dot
- completed status shows grey dot
- view on github button inside modal
- close with x button click outside or escape key
- smooth slide up animation with blur backdrop

### ✅ day 17 — animate on scroll improvements
files → `index.html` `style.css` `script.js`

- added fade-left — slides in from left
- added fade-right — slides in from right
- added fade-in — simple opacity fade
- added zoom-in — scales up from 92%
- added stagger class — children animate one by one
- about — photo from left text from right
- skills — zoom in with stagger delay
- projects — cards zoom in with stagger
- contact — info from left form from right
- observer now watches all animation types

### ✅ day 18 — resume download button
files → `index.html` `style.css`

- added resume button in navbar — teal outline style
- added resume button in hero section beside contact me
- both buttons download pdf on click
- navbar button hidden on mobile
- hover effects on both buttons
- pdf stored in assets folder

### ✅ day 19 — mobile nav improvements
files → `index.html` `style.css` `script.js`

- replaced dropdown with full screen overlay menu
- menu slides in from right with smooth animation
- big bold nav links with hover effect
- resume download button in mobile menu
- social links at bottom of menu
- close with x button or clicking any link
- page scroll locks when menu is open
- clean mobile experience on all screen sizes

### ✅ day 20 — mini projects section
files → `index.html` `style.css`

- added mini projects section between projects and contact
- 4 cards — todo app calculator weather app quiz app
- each card shows icon tech tag description and code link
- mini added to navbar footer and mobile menu
- hover lifts card with teal border

### ✅ day 21 — github activity section
files → `index.html` `style.css` `script.js`

- added github activity section
- 4 stat cards — repos stars followers commits
- stats loaded live from github api
- recent repos grid showing 6 latest repos
- each repo shows name description stars forks language
- view full github profile button
- github added to navbar
- mobile responsive 2 column grid

### ✅ day 22 — testimonials section
files → `index.html` `style.css` `script.js`

- added testimonials section with 4 cards
- auto playing carousel every 4 seconds
- prev next arrow buttons
- dot navigation — active dot stretches
- pauses on hover
- smooth slide transition
- avatar with initial letter in teal
- mobile responsive

### ✅ day 23 — learning timeline
files → `index.html` `style.css`

- added my journey timeline section
- 6 items — started coding to goal
- alternating left right layout
- vertical connecting line with dots
- active dot glows teal with shadow
- current item has teal border
- future item has dashed border
- fade left and right scroll animations
- mobile collapses to single column

### ✅ day 24 — scroll progress bar
files → `index.html` `style.css` `script.js`

- thin teal progress bar fixed at top of page
- fills left to right as you scroll down
- empties as you scroll back up
- gradient from teal to dark teal
- works alongside existing scroll to top ring
- smooth 0.1s transition

### ✅ day 25 — currently learning section
files → `index.html` `style.css`

- added currently learning section before testimonials
- 6 cards — react node dsa javascript mongodb python

---

## 📊 progress

| day     | what i did                            | status     |
|---------|---------------------------------------|------------|
| day 1   | full portfolio base with all sections | ✅ done    |
| day 2   | scroll to top and typing animation    | ✅ done    |
| day 3   | add profile photo                     | ✅ done    |
| day 4   | dark light mode toggle                | ✅ done    |
| day 5   | add more projects                     | ✅ done    |
| day 6   | contact form                          | ✅ done    |
| day 7   | skills progress bars                  | ✅ done    |
| day 8   | smooth page loader                    | ✅ done    |
| day 9   | custom 404 page                       | ✅ done    |
| day 10  | active nav highlight                  | ✅ done    |
| day 11  | footer improvements                   | ✅ done    |
| day 12  | back to top progress ring             | ✅ done    |
| day 13  | back to top progress ring             | ✅ done    |
| day 14  | project filter tabs                   | ✅ done    |
| day 15 | smooth cursor effect                   | ✅ done    |
| day 16 | project modal popup                    | ✅ done    |
| day 17 | animate on scroll improvements         | ✅ done    |
| day 18 | resume download button | ✅ done |
| day 19 | mobile nav improvements | ✅ done |
| day 20 | mini projects section | ✅ done |
| day 21 | github activity section | ✅ done |
| day 22 | testimonials section | ✅ done |
| day 23 | learning timeline | ✅ done |
| day 24 | scroll progress bar | ✅ done |

---

day 24 done. portfolio is getting more and more polished 🔥

— Kiran, B.Tech CSE 2nd year 🎓
