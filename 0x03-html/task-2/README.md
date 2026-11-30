# Task 2 - Semantic Structure and Multi-Page Website

In this task I made all four pages and gave them the same structure: a header with the nav, one main, and a footer. The nav uses a list and links to all four pages.

## Heading outline

**index.html**
- h1: Get Fit Gym
  - h2: Why train with us
  - h2: Our classes
  - h2: Membership plans
  - h2: How to join
  - h2: Where to find us

**about.html**
- h1: About Get Fit
  - h2: Our story
  - h2: What we believe in
  - h2: Meet our coaches
    - h3: Coach Selam Tesfaye
    - h3: Coach Dawit Bekele
  - h2: Member tip

**schedule.html**
- h1: Class Schedule
  - h2: This week's classes

**register.html**
- h1: Become a Member
  - h2: Registration form

No page skips a heading level. Each page has only one h1.

## Why I used each element

**Articles**
- **Coach Selam Tesfaye (article):** this profile makes sense on its own. It could be shared or posted somewhere else and still be understood.
- **Coach Dawit Bekele (article):** same reason, it's a complete profile about one coach that stands alone.

**Sections**
- **Our story (section):** it's a part of the about page about one topic, and it has its own heading.
- **What we believe in (section):** another separate topic with its own heading, but it only makes sense as part of this page, so it's a section and not an article.
- **Meet our coaches (section):** it groups the two coach articles together under one heading.

**Aside**
- **Member tip (aside):** the tip is related to the gym but it's extra information. The page still makes sense if you remove it.

**Divs**
- I didn't use any div. There was always a semantic element that fit better.

## strong vs b, em vs i
- `strong` means the text is **important**, like my safety warning on the about page. `b` only makes text look bold and doesn't add any meaning.
- `em` means **stress**, the way you'd say a word louder when talking. It can change the meaning of the sentence. I used it on "not" in "you do not need to be fit". `i` is just italic style, for things like a foreign word or a book title, but it doesn't add stress.
- Screen readers and search engines can understand `strong` and `em`, but `b` and `i` are only about how the text looks.

## Title and meta description in search results
When someone searches on Google, the **title** usually shows as the blue clickable link, and the **meta description** usually shows as the short grey text under it. Google sometimes picks its own text instead of the description. That's why every page has its own title and description that explain what that page is about.

## Screenshots
- screenshot.png - about.html in the browser
- screenshot-2.png - DevTools showing header, nav, main and footer