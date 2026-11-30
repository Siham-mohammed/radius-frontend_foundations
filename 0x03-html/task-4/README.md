# Task 4 - Web Forms and Native Validation

In this task I built a registration form on register.html. It uses only HTML validation, no JavaScript. I also added a small search form that uses GET.

## Validation tests
All data I used was made up.

| # | Field | Input used | Expected result | Actual result |
|---|-------|-----------|-----------------|---------------|
| 1 | Full name | Left empty | Blocked, asks me to fill it in | Blocked: "Please fill out this field." |
| 2 | Full name | "Ab" | Blocked, name too short (min 3) | Blocked: "Please lengthen this text to 3 characters or more" |
| 3 | Email | "abebe.gmail.com" | Blocked, missing @ | Blocked: "Please include an '@' in the email address" |
| 4 | Username | "ab!" | Blocked, wrong format | Blocked: "Please match the requested format" + my title text |
| 5 | Number (days) | 9 | Blocked, more than 7 | Blocked: "Value must be less than or equal to 7." |
| 6 | Date of birth | 10/05/2015 | Blocked, after max date | Blocked: "Value must be 12/31/2010 or earlier." |
| 7 | Password | "abc12" | Blocked, less than 8 characters | Blocked: "Please lengthen this text to 8 characters or more" |
| 8 | Agreement checkbox | Not ticked | Blocked, must agree | Blocked: "Please tick this box if you want to proceed." |
| 9 | Membership plan | Left on "Choose a plan" | Blocked, must pick a plan | Blocked: "Please select an item in the list." |
| 10 | Training time radios | None selected | Blocked, must choose one | Blocked: "Please select one of these options." |
| 11 | All fields | Everything correct | Form sends | Sent, then error page because there's no server yet (expected) |

I also clicked every label. Clicking a label puts the cursor in its input, and clicking the label of a radio or checkbox selects or ticks it. This shows they are connected correctly.

## GET vs POST
- **GET** puts the form data in the URL after a `?`. When I searched for "yoga", the address bar ended with:
  `schedule.html?class=yoga`
  The part after `?` is the query string, `class` is the input's name and `yoga` is what I typed. GET is good for searches because you can bookmark or share the link, but it's bad for private data since everyone can see it in the URL and history.
- **POST** sends the data inside the body of the request, not in the URL. It's used for forms that send private info or change something on the server, like registering. That's why my registration form uses POST.

## submit vs reset vs button
- `type="submit"` sends the form. It's also the default if you don't write a type.
- `type="reset"` clears the form back to how it was when the page loaded.
- `type="button"` does nothing by itself. It's used with JavaScript to do something custom.

## Why browser validation is not enough
Browser validation only helps normal users fix mistakes. Anyone can get around it, for example by deleting `required` in DevTools, turning it off, or sending data straight to the server without using my form at all. So a real server must always check the data again itself. Otherwise people could send wrong or dangerous data.

## Screenshots
- screenshot.png - the full form
- screenshot-2.png - validation message for the email
- screenshot-3.png - validation message for the username
- screenshot-4.png - address bar after the GET search