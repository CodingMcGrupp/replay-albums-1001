Replay — Weighted Random Album Picker for 1001 Albums Generator

A simple web app that picks a random album from your 1001albumsgenerator.com ratings, weighted toward the albums you loved most.

What it does

The 1001 Albums Generator gives you one new album a day to listen to. Over time you build up a long list of rated albums — but there's no easy way to revisit them. Replay solves that by picking a random album from your history, weighted by how highly you rated it.

By default:


⭐⭐⭐⭐⭐ albums are 10x as likely to be picked

⭐⭐⭐⭐ albums are 7x as likely to be picked

⭐⭐⭐ albums are 1x as likely to be picked

⭐⭐ and ⭐ albums are excluded (weight of 0)


You can adjust all of these weights inside the app. Only albums you have already rated are eligible — unrated albums are never selected.

How to use it


Open the app at the link above
Enter your 1001albumsgenerator.com project name — it's the last part of your profile URL (e.g. 1001albumsgenerator.com/projects/YourName)
Tap Pick an Album
Tap Open in Spotify to listen, or Pick again for a different suggestion


Your project name and rating history are saved in your browser so the app loads instantly on future visits.

Adjusting the weights

Tap the Weights button to open the weights panel. You can set any star rating to any number — higher means more likely to be picked. Set a rating to 0 to exclude it entirely. Tap Save weights when done.

Add to your iPhone home screen

For the best experience on iPhone, add it as a home screen app:


Open the link in Safari (must be Safari, not Chrome)
Tap the Share button (box with arrow pointing up)
Tap Add to Home Screen
Name it "Replay" and tap Add


It will launch full screen like a native app.

Privacy

Your project name is stored only in your own browser (localStorage). No data is sent anywhere except directly to the 1001albumsgenerator.com API to fetch your ratings. The app has no server, no tracking, and no accounts.

Built with


Vanilla HTML, CSS, and JavaScript — no frameworks, no dependencies
1001albumsgenerator.com API
Hosted on GitHub Pages
