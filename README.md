# Passport kiosk check, Node liveness version

Confirms the traveller in front of a self-service kiosk. I put this together in JavaScript for Node liveness.

Kiosk takes a photo, matches it, and calls a staff member if the check fails.

The matching runs in the FaceOnLive SDK, so the images stay on your own device or server.

## Getting it running

1. Run `npm start`. There are no dependencies to install.
2. Keep the liveness service running on port 8093.
3. Send a POST to /check with a JSON body like `{"image": "<base64 jpeg>"}`. This one has no web page.

## Files

- `package.json`
- `server.js`

## Things to know

There is no auth on this endpoint. Put it behind something before you expose it.

The engine docs are in the linked SDK repo. Start there if the output looks odd.
