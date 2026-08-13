# Secure Surprise Proposal

This version is for Cloudflare Pages + Pages Functions.

The public GitHub files contain:
- no password
- no proposal message

The password and message are stored as encrypted Cloudflare secrets.

Create these Cloudflare secrets:

PROPOSAL_PASSWORD
Value: Aly

PROPOSAL_SESSION_TOKEN
Value: a long random value, e.g. generate one with `openssl rand -hex 32`

PROPOSAL_MESSAGE
Value:
To the girl I adore most…

To the girl with whom I can truly be myself…

To the girl who captured my heart and awakened feelings I can no longer hide…

To the girl who means more to me than words could ever explain…

To you, Saji. ❤️

Do not put these values into GitHub.

Deployment: connect this repository to Cloudflare Pages. The /functions directory supplies the server-side authentication and protected /proposal route.
