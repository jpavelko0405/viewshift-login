VIEWSHIFT PHONE APPROVAL — 0.53.8
Host index.html, pair.js and style.css on your own trusted HTTPS static hosting (e.g. GitHub Pages). Never enter Viewshift credentials on a site you do not control.
In Supabase Edge Function Secrets, set VIEWSHIFT_PAIR_URL to the exact deployed page URL, no query or fragment, max 66 characters. Example: https://yourname.github.io/viewshift/ (example only). The server includes #pair=... automatically. The API permits browser approval only from the configured origin.
In Roku Settings, select Sign in with phone (QR). Select remember only on a trusted TV. Scan the QR, confirm the 8-character code, and sign in. Email signup remains on Roku.
The page does not store tokens or credentials. The server authenticates a new TV session, encrypts it for temporary delivery, and redeems it once. This implementation is a test release; no live phone-to-TV test was performed.
