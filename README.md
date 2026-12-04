# Stop, Breathe, Verify: public site

This public site holds:

- `videos.json`: the list of lesson videos the app reads. A video appears in the app as soon as it is listed here.
- (later) the privacy policy and terms of use.

The app's code is in a separate private repository.

## Adding a lesson video

Add an entry to `videos.json`:

```json
{ "lesson": 3, "url": "https://example-video-host/…/playlist.m3u8", "title": "How AI changes scams" }
```

- `lesson`: the lesson number, 1 to 20.
- `url`: the video's https address from the video hosting service (an HLS `.m3u8` stream with captions, or an `.mp4`).
- `title` (optional): shown on the phone's lock screen while the video plays.
