# chargeif.com

The website for ChargeIf, an app that tells UK plug-in hybrid drivers whether it's worth going to charge while they wait.

It's plain HTML and CSS with no build step. Everything the site serves is in `docs/`, because GitHub Pages can publish that folder without a workflow.

~~~sh
npx serve docs
~~~

Keep it free of analytics, cookies, trackers and third-party embeds. The site says it has none.

## Credits

- Charger data: [Open UK EV Charger Map](https://mcrdavid.github.io/OEVM/), [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/)
- Map data in the app screens: © Google, © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright)
- Promo voice: elevenlabs.io, on a free plan for non-commercial use only
