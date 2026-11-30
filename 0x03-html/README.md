# Get Fit Gym - 0x03 HTML Project

This is a four-page website for **Get Fit**, a made-up gym in Bole, Addis Ababa. It's built with HTML only, with no CSS and no JavaScript.

## Pages
- **index.html (Home)** - welcomes visitors, explains why to train at Get Fit, lists the classes and membership prices, and shows how to join and where to find us.
- **about.html** - the gym's story, what we believe in, profiles of two coaches, and a member tip.
- **schedule.html** - the weekly class timetable in a table, photos with captions, a workout video, an audio welcome message, a map, a WHO quote and a code sample for sharing our link.
- **register.html** - a membership registration form with browser validation, and a small search form.

## How to run the site
**Option 1:** open `website/index.html` in any browser.

**Option 2:** run a local server:

    cd 0x03-html/website
    python3 -m http.server 8000

Then open http://localhost:8000 in the browser.

## Media credits
| File | Credit |
|------|--------|
| images/gym-floor.jpg | Photo by [name] on [site] - [link] |
| images/group-class.jpg | Photo by [name] on [site] - [link] |
| images/divider.png | Made by me in Paint |
| media/workout.mp4 | Video by [name] on Pexels - [link] |
| media/welcome.mp3 | My own recording |
| task-5/hall.jpg | Photo by [name] on [site] - [link] |
| Map on schedule.html | © OpenStreetMap contributors |

## Hardest problem I solved
My images were way too big. When I first added my gym photo, it covered the whole screen and I could only see the ceiling. I thought my image was wrong, but the real problem was that without CSS the browser shows photos at their real size, which was thousands of pixels wide. I couldn't use CSS, so I learned that `width` is an HTML attribute and used it to make the images smaller. I also learned that the alt text must match what's really in the photo, because my first alt text described dumbbells but the photo showed treadmills.