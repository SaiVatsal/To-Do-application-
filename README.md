# To-Do

A browser to-do list built with HTML, CSS, and JavaScript.

## Features

- Add tasks with the button or Enter key.
- Mark tasks complete and filter All, Active, or Completed.
- Double-click task text to edit it.
- Delete tasks or clear completed items.
- Keep tasks in the browser's `localStorage`.
- Fetch a daily quote, with a local fallback if the request fails.

## Run locally

Clone or download the repository and open [`index.html`](index.html) in a browser. There is no package installation or build step.

For a consistent local HTTP origin, you can also run:

```bash
python -m http.server 8000
```

Then visit [localhost:8000](http://localhost:8000).

## Project files

| File | Purpose |
| --- | --- |
| [index.html](index.html) | Page structure |
| [style.css](style.css) | Styling |
| [script.js](script.js) | Task state, interactions, storage, and quote loading |

## Data and limitations

Tasks are stored in the current browser and origin; they do not sync between devices. Clearing site data removes them. The daily quote uses an external service, but task storage is local.

Screenshots referenced by the earlier README are not present in this repository. Browser behavior and accessibility should be tested separately.
