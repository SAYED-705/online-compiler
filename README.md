# Online Compiler (C and Python)

A single-page online compiler.

- **C**
  - **Real GCC (server):** your code is sent to a Judge0 server that runs `gcc`.
  - **Quick mode (browser):** a small C interpreter that runs offline in a Web Worker.
- **Python 3:** runs on the Judge0 server.

## Run locally
Double-click `index.html`.

## Use your own server (recommended)
Edit this line near the end of `index.html`:

    const JUDGE0_URL = 'https://ce.judge0.com';

and put the address of your own Judge0 server.

## Add another language
Add one entry to the `LANGS` list in `index.html` with `ready:true`, `ext`, `sample`, and a `j0` pattern that matches the language name on the server.
