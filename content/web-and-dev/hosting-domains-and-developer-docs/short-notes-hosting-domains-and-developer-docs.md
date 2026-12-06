---
title: "Short notes: Hosting, domains and developer docs"
description: "Sections: list tld, .it, import external data, Import external data into Stripe, Supported use cases, Get started (and 1 more)."
info: "Use when you want the small notes that did not need a page of their own."
category: "reference"
tags: ["hosting", "reference", "self-hosting", "web-hosting", "notes", "web-and-dev"]
concepts: ["list tld", "import external data"]
date generated: "2026-12-05"
date: "2026-12-05"
source-set: "batch-1"
sources: ["quartz/kb/lists/list-tld.md (lines 1-253)", "quartz/docs/import-external-data.md (lines 1-47)"]
aliases: []
related: []
word-count: 512
draft: false
---

## list tld

<!-- source: quartz/kb/lists/list-tld.md (lines 1-253) -->

eliana.com
eliana.net
eliana.co
eliana.xyz
eliana.org
eliana.io
eliana.me
eliana.ai
eliana.top
eliana.info
eliana.in
eliana.dev
eliana.eu
eliana.gg
eliana.us
eliana.online
eliana.de
eliana.cc
eliana.cc#registrars
eliana.tech
eliana.app
eliana.pw
eliana.biz
eliana.work
eliana.tv
eliana.link
eliana.shop
eliana.pro
eliana.club
eliana.ca
eliana.it
eliana.site
eliana.click
eliana.uk
eliana.space
eliana.one
eliana.ru
eliana.ltd
eliana.co.uk
eliana.win
eliana.store
eliana.es
eliana.cloud
eliana.sh
eliana.art
eliana.stream
eliana.to
eliana.im
eliana.live
eliana.id
eliana.ch
eliana.rs
eliana.al
eliana.st
eliana.ws
eliana.download
eliana.li
eliana.design
eliana.email
eliana.su
eliana.re
eliana.life
eliana.se
eliana.host
eliana.fr
eliana.nl
eliana.at
eliana.fun
eliana.network
eliana.be
eliana.lol
eliana.blog
eliana.blog#registrars
eliana.ng
eliana.vip
eliana.world
eliana.ee
eliana.studio
eliana.moe
eliana.games
eliana.news
eliana.zone
eliana.wtf
eliana.bot
eliana.xxx
eliana.pl
eliana.ly
eliana.party
eliana.digital
eliana.cx
eliana.ovh
eliana.la
eliana.is
eliana.tk
eliana.science
eliana.cat
eliana.website
eliana.ae
eliana.icu
eliana.asia
eliana.ooo
eliana.cn

eli.
eli.ana
eli.analog
eli.analogous
eli.analogue
eli.analogy
eli.analyse
eli.analysed
eli.analyses
eli.analysing
eli.analysis
eli.analyst
eli.analysts
eli.analytic
eli.analytical
eli.analytics
eli.analyze
eli.analyzed
eli.analyzer
eli.analyzes
eli.analyzing
eli.anarchism
eli.anarchist
eli.anarchists
eli.anarchy
eli.anatomical
eli.anatomy

eli.analytics
eli.android
eli.anquan
eli.anz

### .it
admit
affidavit
albeit
amit
audit
await
babysit
bait
bandit
befit
benefit
biscuit
bit
brit
chit
circuit
cockpit
commit
complicit
conduit
counterfeit
credit
culprit
dammit
debit
deceit
deficit
deposit
digit
discredit
droit
edit
elicit
emit
exhibit
exit
explicit
exploit
fit
forfeit
fruit
gait
gambit
git
grapefruit
grit
habit
hermit
hit
hobbit
illicit
implicit
inhabit
inherit
inhibit
it
jumpsuit
kit
knit
lawsuit
legit
limit
lit
merit
mit
nit
nonprofit
omit
orbit
outfit
permit
petit
pit
plait
portrait
posit
profit
prohibit
pulpit
pundit
pursuit
quit
rabbit
recruit
refit
remit
revisit
sit
skit
slit
solicit
spirit
spit
split
strait
submit
subunit
suit
summit
swimsuit
tacit
tit
trait
transit
transmit
unfit
unit
unlit
visit
vomit
wait
whit
wit
writ

## import external data

<!-- source: quartz/docs/import-external-data.md (lines 1-47) -->

### Import external data into Stripe

Automatically import and map external data from other sources with no-code connectors.

Use the [Stripe Dashboard](https://dashboard.stripe.com/data-management) to automatically upload data from other sources into Stripe. Under **Data Management**, you can:

- Connect your Apple App Store data to import subscriber data.
- View the processing status of your Import Sets.
- Get detailed information on file processing after completion.
- Download and resolve Import Set errors.

#### Supported use cases

We support the following use cases:

- Importing an Apple App Store subscriber report to power [Revenue Recognition reports](https://dashboard.stripe.com/revenue-recognition).

- Importing a Google Play report to power Revenue Recognition reports.

- Importing a JSON file of bulk metered events to power [usage based billing](https://docs.stripe.com/billing/subscriptions/usage-based.md).

- Manually uploading a file as a one-time import.

- [Third-party transaction data imports](https://docs.stripe.com/tax/imports.md) to [Stripe Tax](https://docs.stripe.com/tax.md) for comprehensive tax reporting.

- Setting up recurring imports with a data connector, such as Amazon S3.

#### Get started

[Stripe connector for Amazon S3](https://docs.stripe.com/data/import-external-data/connectors/s3.md): Automate recurring file imports from your Amazon S3 bucket to Stripe.

[Stripe connector for Apple App Store®](https://docs.stripe.com/data/import-external-data/connectors/apple-app-store.md): Use the Apple App Store to Stripe to automate recurring file imports.

[Stripe connector for Google Play Store](https://docs.stripe.com/data/import-external-data/connectors/google-play.md): Automate recurring file imports from Google Play Store to Stripe.

##### Request access to ingesting data that isn’t currently supported.

Enter your email to request access.

```bash
curl https://docs.stripe.com/preview/register \
  -X POST \
  -H "Content-Type: application/json" \
  -H "Referer: https://docs.stripe.com/data/import-external-data" \
  -d '{"email": "EMAIL", "preview": "udap_ingestion_preview"}'
```
