# CV builder

A five-step form that turns your details into a clean, printable CV. It runs entirely in the browser.

**[Open the live app](https://nominewgit-hub.github.io/Professional-CV-Builder-Interactive-Resume-Generator/)**

![Preview step showing a finished CV with work experience, education and skills](docs/screenshot.png)

## What it does

- Guides you through personal details, education, skills, experience and preview
- Checks required fields, email addresses, and local or international phone numbers
- Saves as you type, and restores everything when you come back
- Exports your data to a file and imports it again
- Prints, or saves as a PDF with selectable text, through the browser's print dialog

Your details stay in your browser. Nothing is sent to a server.

## How it works

| File | Job |
| --- | --- |
| `js/app.js` | Steps, form entries, saving and printing |
| `js/validation.js` | Checks for each field |
| `js/storage.js` | Reading and writing browser storage |
| `js/cv-preview.js` | Turns the form data into the CV |

Everything you type is escaped before it is shown, so text such as `<b>` appears as typed and cannot run as code.

## Run it

Download the files and open `index.html` in a browser. There is nothing to install.

## Limits

- One CV design
- Saved data belongs to one browser on one device; use Export to move it
- Printing opens a new window, so the browser must allow pop-ups

## Credits

Icons by Font Awesome, typeface Inter.
