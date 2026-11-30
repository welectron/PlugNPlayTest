# PlugNPlayTest

The WebUSB landing page for Etherpico boards, served by GitHub Pages at

    https://welectron.github.io/PlugNPlayTest/connect/

A board names this URL in its USB descriptors. With Chrome, Edge or ChromeOS
running, plugging the board in shows a notification "Go to …"; this page then
sends the browser on to the board's own connect page at
`http://192.168.7.1/portal.html`. Chrome accepts only an https landing page,
which the board itself cannot provide.

Published from the `main` branch, repository root (Settings → Pages). The
`.nojekyll` file makes Pages serve the files as they are.

The page's source of truth is `docs/connect/index.html` in the Etherpico
repository; copy changes here.
