# 1317 Spray Tans, website preview

A preview of the 1317 Spray Tans website by Virgo Digital.

- `index.html` is the one-page site.
- `book/` is the booking demo. On this static host it runs on sample calendars, and anything typed in it is saved only in the visitor's own browser. The real Google Calendar booking is a separate app that isn't deployed yet.

Each page is a single file with its own styles and script, so there is no build step. Open the file or push to GitHub Pages.

## What is real and what is a placeholder

The menu, products, prep and aftercare are 1317's own, and so is the email address.

Prices, address, hours and Instagram are placeholders until 1317 confirms them. On the home page each one carries a `data-sample` attribute, so searching for `data-sample` finds every spot to update. In the booking demo, prices, appointment lengths, buffers and owner names come from `defaults()` in `book/index.html`. When everything is confirmed, remove the preview note in the footer and the `noindex` meta tag on both pages.

There is no phone number on the site. Add one only when 1317 supplies it.

## Design notes

- Fonts: Poppins for the wordmark and text, Instrument Serif capitals for display, standing in for Perandory Condensed.
- Colour: blush page, white paper bands, ink for type and actions. Bronze appears only in the sprayed moments.
- The hero draws the wordmark as a tan line inside an airbrushed cloud. It is painted on a canvas by `paint()` in `index.html`, seeded so it looks the same on every visit, and it sprays on once in five passes. With reduced motion it appears finished, and without JavaScript a plain gradient stands in.
- The same sprayed treatment is used for the Luxe shade swatches and the Rapid develop ramp, and nowhere else.
- Menu links carry the choice into the booking page: `book/?tan=luxe&shade=medium` opens with Luxe and the medium shade already picked.
- Spacing sits on a 4px grid. Buttons and chips are pills, inputs and time slots use a 10px radius, cards 16px.

The design pass followed the [unslop](https://github.com/heydamir/unslop) process by Damir Sokolovsky.
