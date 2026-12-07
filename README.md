# election.watch by Plus

**Know before you vote.** A mobile election-accountability toolkit. It is a prototype: a South Africa pilot with
templates for Kenya and Nigeria, set up so that it can be configured for any election.

**Preview:** https://codeforafrica.github.io/election.watch/

- South Africa: https://codeforafrica.github.io/election.watch/south-africa/
- Nigeria: https://codeforafrica.github.io/election.watch/nigeria/
- Kenya: https://codeforafrica.github.io/election.watch/kenya/

This is a preview for review, not a launched service, and search engines are asked not to index it. Every record on
the page links to its source. Records still being checked carry a "To confirm" badge.

## What's on the page

- **Countdown:** days to the vote, a picture of the ballots each voter gets, and the key dates on a timeline.
- **Ask:** questions for your candidate: six for any candidate plus topic questions, ready to send on WhatsApp.
- **How to vote:** what the electoral commission says you need on the day.
- **Chambers:** who sits in the chamber being elected.
- **History:** how the country has voted, with turnout.
- **Promises:** what parties and candidates pledged, with ratings where a tracker has published them.
- **Fact-checks:** published checks from PesaCheck, Africa Check, Dubawa and FactCheckHub, linked to the originals.
- **Candidates:** a searchable list, with Wikidata items where they exist.
- **Send a claim:** sends a claim to PesaCheck's WhatsApp tip-line.
- **Prebunk:** a short course, "Spot the trick before you share".

The bar at the top of the preview switches between three cover animations that are under review.

## Addresses

Pages follow `/<country>/<election>/<area>`, and both the election and the area are optional. On this preview
that's `codeforafrica.github.io/election.watch/kenya/…`. Each country has its own page. Deeper addresses are
served by `404.html`, which reads the address itself and opens the right election and area.

## Who's behind it

Built by [Code for Africa](https://codeforafrica.org/), a member of [Plus](https://www.icfj.org/plus). Claims go to
the WhatsApp tip-line of [PesaCheck](https://pesacheck.org/), Code for Africa's fact-checking initiative. The
toolkit is built in South Africa as a template for Kenya, Nigeria and the wider Majority World.

## How it's made

Each page is one HTML file with its CSS, JavaScript and data inline. There's no framework and no build step to run
here. The files in this repository are generated from a working copy, so direct edits here will be overwritten.
