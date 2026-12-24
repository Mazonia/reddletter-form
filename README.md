# Red Letter Gate

The event page for Red Letter Gate, a capture-the-flag challenge run by Geek Byte and ssshhadesCTF. Players read the brief, submit their name, email, user flag and root flag through the form, and join the WhatsApp and Discord communities.

[Open the page](https://redletterctf.geekbyte.tech/)

## How it works

- A single static page: `index.html`, `style.css` and `script.js`.
- The form submits to a Google Form, so submissions land in the organisers' Google Sheet. There is no server and no API key in this repository.
- Links to the event's WhatsApp group, Discord server and LinkedIn pages.

## Run it locally

Open `index.html` in a browser, or serve the folder:

```bash
python -m http.server 8000
```

Then open http://localhost:8000. Nothing needs installing.

## Change the form

The form's `action` and field names in `index.html` must match the Google Form. To use a different form, open it in Google Forms, get a pre-filled link, and copy its `entry.` field numbers into the matching inputs.

## Deploy

GitHub Pages serves the `main` branch at the custom domain in `CNAME`.

## Licence

MIT. See [LICENSE](LICENSE).
