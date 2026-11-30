# Task 1 - Project Setup and Home Page

## My organisation
I chose a gym called **Get Fit**. It's a made-up gym in Bole, Addis Ababa. It has weights, cardio machines and group classes like yoga and spin.

## Who will visit the site
- People who never went to a gym before and need help starting
- People who work and can only come early morning or evening
- Runners who want to train for races
- Members who want to check class times

## My pages
- **index.html** - the home page. It welcomes people, says why they should join, shows the classes, prices and how to join.
- **about.html** - talks about the gym's story, introduces some coaches and shows our facilities.
- **schedule.html** - has the weekly class timetable, some photos, a video, an audio clip and a map.
- **register.html** - has the form to sign up for a membership and a small search box.

## Questions

**What is the difference between a tag, an element and an attribute?**
A tag is what I type with the angle brackets, like `<p>` or `</p>`. An element is the full thing together, the opening tag, the content and the closing tag, like `<p>Hello</p>`. An attribute gives extra info about an element and goes inside the opening tag, like `alt="..."` on an image or `lang="en"` on html.

**Which void elements did you use, and why do they have no closing tag?**
I used `meta`, `img` and `br`. They don't have a closing tag because they can't have anything inside them. For example an image gets everything it needs from its attributes (`src` and `alt`), so there is nothing to put between tags.

**What does rel="noopener" protect against?**
When a link opens in a new tab, the new website can get access to my page through something called `window.opener` and change it to a different page, like a fake login page. This is called tabnabbing. `noopener` stops that. I also added `noreferrer` so the other site doesn't see which page the visitor came from.

**What can differ between the HTML you wrote and what the Elements panel shows?**
The Elements panel doesn't show my file exactly, it shows how the browser understood it. If I make a mistake, like forgetting to close a tag, the browser fixes it by itself, so it looks right in DevTools even if my code is wrong. It also changes things like `&copy;` into the real © symbol, and it can add things I didn't write, like `tbody` inside a table.

## Screenshots
- screenshot.png - my home page in the browser
- screenshot-2.png - DevTools showing the structure of