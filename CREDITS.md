# Credits

What AMI Astro Library is built with. The same list is in the app: the `?` button, then "About and credits".

## Data and model

| What | By | Licence |
|---|---|---|
| Object catalogue | OpenNGC by Mattia Verga, https://github.com/mattiaverga/OpenNGC, cut down to the columns the app needs | CC-BY-SA-4.0, https://creativecommons.org/licenses/by-sa/4.0/ |
| Picture model (downloaded only if you ask for it) | OpenAI CLIP ViT-B/32, Copyright (c) 2021 OpenAI | MIT |
| ONNX Runtime, which runs the model | Microsoft | MIT |

The catalogue file keeps OpenNGC's share-alike licence: if you pass it on, changed or not, credit OpenNGC and use
CC-BY-SA-4.0 for it.

## Libraries

| Library | Licence |
|---|---|
| FastAPI | MIT |
| uvicorn | BSD 3-Clause |
| NumPy | BSD 3-Clause, with parts under 0BSD, MIT, Zlib and CC0 |
| Pillow | MIT-CMU |
| rawpy | MIT |
| LibRaw, inside rawpy | LGPL 2.1 (LibRaw also offers CDDL 1.0) |
| Send2Trash | BSD 3-Clause |
| pywebview (the app's own window) | BSD 3-Clause |
| certifi | MPL 2.0 |

These libraries bring further packages with them, each under its own licence; a packaged release should ship their
licence files.
