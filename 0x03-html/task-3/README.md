# Task 3 - Tables, Media and Content Elements

In this task I finished schedule.html. It now has a class timetable, two figures, a video, an audio clip, a map, a quote and a code sample.

## Why my table is real data
My table shows the weekly class timetable of Get Fit. Each row is one day and each column is a type of information (day, class, time, coach). This is real tabular data because you read it like a grid. For example, you can find "Wednesday" and go across to see which class is on, at what time, and with which coach. I didn't use the table for layout.

## What scope tells a screen reader
`scope="col"` tells the screen reader that the header belongs to the whole column, and `scope="row"` tells it the header belongs to the whole row. So when someone lands on a cell like "18:30 - 19:30", the screen reader can say "Wednesday, Time, 18:30 - 19:30" instead of just reading the number with no context. Without scope, a blind user could get lost in the table.

## Why figure and figcaption are better than a div with an image and a paragraph
`figure` and `figcaption` tell the browser and screen readers that the caption belongs to the image. With a div and a p, they are just two things next to each other and nothing connects them. With figure, the caption is linked to the picture, so the meaning is clear.

## What a visitor sees if the browser can't play the video
If the browser doesn't support the video element at all, it shows the text I put inside the video tag: a message and a link to download the video, so the visitor can still watch it on their device. If the browser supports video but not my file type, it usually shows an empty or broken player, which is why using a common type like mp4 and giving the correct `type` is important.

## Media credits
| File | Source | Credit |
|------|--------|--------|
| images/gym-floor.jpg | [link to the photo] | Photo by [name] on [Pexels/Unsplash] |
| images/group-class.jpg | [link to the photo] | Photo by [name] on [Pexels/Unsplash] |
| media/workout.mp4 | [link to the video] | Video by [name] on Pexels |
| media/welcome.mp3 | My own recording | Recorded by me |
| Map | openstreetmap.org | © OpenStreetMap contributors |

## Why an iframe source must be trusted
An iframe loads a whole other website inside my page. If that website is not safe, it could show bad content, try to trick visitors into typing their passwords, or track them. My visitors would think it's part of my site. That's why I only used OpenStreetMap, which is a well-known and trusted site.

## Screenshots
- screenshot.png - the complete table
- screenshot-2.png - the video and audio players
- screenshot-3.png - the map and the code sample