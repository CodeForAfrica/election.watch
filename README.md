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

The home page has the countdown, a ballot box that posts each ballot the voter gets (tap it, or hover with a mouse), four
tiles and the key dates. Each tile opens a short page:

- **How to vote:** what the electoral commission says you need on the day.
- **Who's who:** a searchable list of candidates, with Wikidata items where they exist; what parties and candidates
  promised, with ratings where a tracker has published them; who sits in the chamber; and how the country has voted, with
  turnout.
- **What's true:** published checks from PesaCheck, Africa Check, Dubawa and FactCheckHub, linked to the originals, and
  "Spot the trick before you share", a short course.
- **Send a claim:** sends a claim to PesaCheck's WhatsApp tip-line.

## Addresses

Pages follow `/<country>/<election>/<area>/<section>`, and the election, the area and the section are all optional. The
sections are `how-to-vote`, `candidates`, `promises`, `chamber`, `history`, `fact-checks`, `spot-the-trick` and
`send-a-claim`. On this preview that's `codeforafrica.github.io/election.watch/kenya/fact-checks`, for example. Each
country has its own page. Deeper addresses are served by `404.html`, which reads the address itself and opens the right
election, area and section.

## Who's behind it

Built by [Code for Africa](https://codeforafrica.org/), a member of [Plus](https://www.icfj.org/plus). Claims go to
the WhatsApp tip-line of [PesaCheck](https://pesacheck.org/), Code for Africa's fact-checking initiative. The
toolkit is built in South Africa as a template for Kenya, Nigeria and the wider Majority World.

## How it's made

Each page is one HTML file with its CSS, JavaScript and data inline. There's no framework and no build step to run
here. The files in this repository are generated from a working copy, so direct edits here will be overwritten.
