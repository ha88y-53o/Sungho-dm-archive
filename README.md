# Sungho DM Archive

A simple, cute, searchable static fan archive. The website is currently a starter page with no messages added yet.

## Add messages and media

Messages are stored in `messages.json`. Each entry can have:

- `date`: required, in `YYYY-MM-DD` format
- `text`: required message text
- `time`: optional time, such as `8:30 PM`
- `tags`: optional list of searchable tags
- `media`: optional path to an image or video file in this repository
- `mediaType`: use `image` or `video` when `media` is provided
- `mediaAlt`: optional description for accessibility

Example entry (replace the example with content you have permission to publish):

```json
[
  {
    "date": "2026-01-15",
    "time": "8:30 PM",
    "text": "Your message text goes here.",
    "tags": ["daily", "hello"],
    "media": "media/photo-01.jpg",
    "mediaType": "image",
    "mediaAlt": "A short description of the photo"
  }
]
```

This is a static public website. Anything committed to this public repository can be viewed by anyone, even before GitHub Pages is turned on. Only add content and media you have permission to publish.
