# Phil's Joinery and Cabinet Making preview website

A preview made by Autisync to show Phil's Joinery and Cabinet Making what their own website could be. It
says it is a preview and is hidden from search engines. Take it down if they say no.

## Vercel

Import this repository, framework preset **Other**, and deploy. It works straight away: without `CHAT_KEY` the chat and booking are a demonstration on the page and send nothing.

## Connect it to the CRM

1. Push and deploy the CRM, then on the server:

   ```
   cd ~/autisync && docker compose exec crm-backend npm run demo:preview -- phil
   ```

2. Copy the chat key it prints (`wc_...`) into Vercel as the environment variable
   `CHAT_KEY`, then redeploy.

Bookings then land in the account **Phil's Joinery and Cabinet Making (Preview)**, and a confirmation goes
to whatever email address was typed.

## Changing it

`src/index.html` is built from `website-previews-source` (the folder next to this one): `python build.py phil`.

Try it locally: `node build.mjs`, then `npx serve dist`.
