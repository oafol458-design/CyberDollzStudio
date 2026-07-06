# CyberDollz Studio ✦ Lash Booking Site

A neon Y2K-styled booking site for CyberDollz Studio — services menu, Fresha-style
booking flow (service → date & time → details → confirm), studio policies, and the
loyalty card program.

The whole site is a single file: **`index.html`**. No build step, no dependencies.

## Editing your info

Everything you'll want to change lives at the top of the `<script>` block in
`index.html`, in the `CONFIG` and `SERVICES` sections:

- **`CONFIG`** — Instagram handle, booking email, open days, opening hours,
  slot length, and how far ahead clients can book.
- **`SERVICES`** — service names, prices, durations, and descriptions.
  Add, remove, or edit entries and both the menu and the booking flow update.

Policies and the loyalty card text are plain HTML in the `#policies` and
`#loyalty` sections.

## How bookings work

There's no backend (yet!) — when a client confirms, the site builds a booking
request message and gives them buttons to send it to you via **Instagram DM**
or **email**. You confirm the appointment by replying. The request is also
copied to their clipboard.

## Hosting on GitHub Pages

1. Repo **Settings → Pages**
2. Source: **Deploy from a branch**, branch `main`, folder `/ (root)`
3. Your site goes live at `https://<username>.github.io/CyberDollzStudio/`
