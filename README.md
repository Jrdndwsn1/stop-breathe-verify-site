# Stop, Breathe, Verify: public site

This public site holds:

- `videos.json`: the list of lesson videos the app reads. A video appears in the app as soon as it is listed here.
- (later) the privacy policy and terms of use.

The app's code is in a separate private repository.

## Adding a lesson video

Add an entry to `videos.json`:

```json
{ "lesson": 3, "url": "https://youtu.be/VIDEO_ID", "title": "How AI changes scams" }
```

- `lesson`: the lesson number, 1 to 20.
- `url`: the video's YouTube link (any normal form, such as `https://youtu.be/…`). Upload it as **Unlisted** with embedding allowed; Private videos will not play.
- `title` (optional): read out by screen readers for the player.
