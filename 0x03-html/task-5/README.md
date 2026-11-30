# Task 5 - Accessibility, Validation and Debugging

## Accessibility changes I made
- Added a skip link as the first thing on every page. It jumps to `<main id="main-content">`.
- Added a back-to-top link (↑) in the footer of every page. It only has an arrow, so I gave it `aria-label="Back to top"` so screen readers can say what it does.
- Hid the 💪 emoji in the header with `aria-hidden="true"`. It's only decoration, and without this a screen reader would read "flexed biceps" before the gym name on every page.
- Added a decorative divider image on the home page with `alt=""`, so screen readers skip it.
- Checked that every link makes sense on its own. There is no "click here" anywhere.
- I didn't use any clickable div or span. Everything interactive is a real `a` or `button`.

## Problems in broken.html

1. **No doctype.** Without `<!DOCTYPE html>` the browser goes into "quirks mode" and can show the page in an old, buggy way. *Fix:* added `<!DOCTYPE html>` at the top.
2. **No lang on html.** Screen readers don't know which language to read the page in, so they might pronounce it wrong. *Fix:* added `lang="en"`.
3. **No charset meta.** The browser might show special characters wrongly. *Fix:* added `<meta charset="UTF-8">`.
4. **No title.** The title is required. It's what shows on the browser tab and is the first thing a screen reader says. *Fix:* added `<title>Upcoming Workshop - Radius Events</title>`.
5. **No viewport meta.** The page won't fit properly on phones. *Fix:* added the viewport meta tag.
6. **div used as a header.** `<div class="header">` has no meaning for screen readers, even if the class says "header". *Fix:* changed it to a real `<header>`.
7. **Two h1 headings.** The page should have one main heading. Two h1s make it unclear what the page is about. *Fix:* "Radius Events" became a normal paragraph in the header, and "Upcoming Workshop" is the only h1.
8. **Heading skips from h1 to h4.** Screen reader users jump through headings and think they missed something. *Fix:* changed `<h4>Details</h4>` to `<h2>`.
9. **No main landmark.** Screen reader users can't jump straight to the main content. *Fix:* wrapped the content in `<main>`.
10. **Image has no alt.** A screen reader may read the file name "hall.jpg" or nothing useful, and the validator reports it as an error. *Fix:* added alt text that describes the photo.
11. **b and i are nested wrong.** `<b>` opens first but closes before `<i>` closes. Tags must close in the opposite order they open. *Fix:* closed them in the right order.
12. **b and i used for meaning.** "Important" and "seats are limited" are real warnings, but b and i only change how text looks. *Fix:* used `<strong>` and `<em>` so the importance is in the code, not just the style.
13. **List items not closed.** HTML allows this, but it's harder to read and easy to make mistakes. *Fix:* added `</li>` to each item.
14. **Table has no headers.** "Day" and "Time" were normal `td` cells, so screen readers don't know they are headers, and there's no caption. *Fix:* added `caption`, `thead`, `tbody`, and made the headers `th` with `scope="col"`.
15. **"Click here" link text.** It doesn't say where the link goes. Screen reader users often list all links, and a list of "click here" is useless. *Fix:* changed it to "MDN Web Docs (opens in a new tab)".
16. **target="_blank" with no rel.** The new tab could get access to my page (tabnabbing), and users aren't told a new tab will open. *Fix:* added `rel="noopener noreferrer"` and "(opens in a new tab)" in the text.
17. **span instead of a label.** The "Email" text isn't connected to the input, so a screen reader just says "edit text" with no name, and clicking the word does nothing. *Fix:* used `<label for="email">`.
18. **Wrong input type, no name or id, no form.** `type="text"` doesn't check the email, and without `name` and a `form` the data can't be sent. *Fix:* changed it to `type="email"`, added `id`, `name` and `required`, and put it inside a `<form>`.
19. **Clickable div for "Send".** A div can't be reached with Tab or pressed with Enter or Space, and screen readers don't say it's a button. It also needs JavaScript, and `send()` doesn't exist. *Fix:* replaced it with `<button type="submit">Send</button>` inside the form, which works with no JavaScript.

## Keyboard test notes
I tested the whole site using only Tab, Shift+Tab, Enter, Space and the arrow keys.
- Before I added the skip link, I had to press Tab through all four nav links on every page before reaching the content. The skip link fixed this. Pressing Enter on it takes me to main.
- All nav links, the in-page link and the external link work with Enter.
- The video and audio controls work with Tab and Space. I could Tab into the map and keep tabbing to leave it, so I didn't get stuck.
- On the form, I could reach and fill every field. Radio buttons change with the arrow keys, checkboxes tick with Space, and the select changes with the arrow keys. Enter on Register submits, and the browser shows the validation messages.
- The back-to-top link works with Enter.

## One issue a tool found and one no tool could judge
- **Found by a tool:** the W3C validator found that the image in broken.html had no alt attribute, and that the b and i tags were nested wrong.
- **No tool could judge:** whether my alt text actually describes the picture correctly. The validator and Lighthouse only check that alt exists. They can't see the photo. Earlier in the project my alt said "dumbbells" but the photo actually showed treadmills, and no tool would have caught that. I had to check it myself.

## "No ARIA is better than Bad ARIA"
ARIA changes what screen readers announce, but it doesn't change how things work. If ARIA is used wrong, it tells screen reader users something false, which is worse than saying nothing. So the rule is to use normal HTML first, like a real `button` or `nav`, and only add ARIA when HTML can't do the job.

`aria-expanded` tells screen readers that a button opens and closes something, like a menu, and whether it's open now. If the button can't open anything yet, the screen reader would say "collapsed" and the user would expect something to open, but nothing happens. That's confusing and wrong information.
