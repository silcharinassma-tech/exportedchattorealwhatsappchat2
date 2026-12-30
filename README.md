# Chat Export Viewer

Read an exported WhatsApp chat in a familiar messenger layout instead of a plain text file. Open the `.txt` or `.zip` export in your browser and scroll through it with chat bubbles, dates and photos.

![A sample chat shown with green and white message bubbles](docs/screenshot.png)

*The chat in the screenshot is made up.*

## Features

- Opens `.txt` exports, and `.zip` exports with photos, videos and voice messages
- Lets you paste chat text instead of choosing a file
- Reads both Android and iPhone export formats
- Lets you choose which person is you, so your messages appear on the right
- Searches messages and jumps between matches
- Shows bold, italic, strikethrough, links, edited messages and deleted messages
- Supports group chats and several open chats at once
- Follows your device's light or dark theme and works on phones

## Use

1. Download this repository and open `index.html` in a browser. There is nothing to install.
2. Drop your chat export onto the page, or click **Choose file** or **Paste text**.
3. Next to **I am**, choose your name.
4. If the dates look wrong, switch **Dates** between day/month and month/day.

### Export a chat from WhatsApp

Open the chat in WhatsApp on your phone, find **Export chat** in the chat's menu or contact info, and choose whether to include media. Menu names can vary by version.

## Privacy

Your chats are read inside your browser and are not uploaded. They aren't saved either, so you need to open the file again after reloading the page.

The page loads a font from Google Fonts and the [JSZip](https://stuk.github.io/jszip/) library from cdnjs. Those requests don't include your chats. You need an internet connection to open `.zip` files.

Chat exports contain other people's messages. Don't add them to this repository. The `.gitignore` file skips `.txt` and `.zip` files when you use Git, but it doesn't apply to files uploaded through the GitHub website.

## Limitations

- System messages and "media omitted" notes are recognized in English only.
- The blue ticks are decoration. Exports don't include read receipts.

## How it works

Everything is in `index.html`: plain HTML, CSS and JavaScript with no build step.

## Disclaimer

This is an independent project. It is not affiliated with or endorsed by WhatsApp or Meta.

## License

[MIT](LICENSE)
