# Omnisense

Framework-free PHP packages: a contract per family, a package per provider, and bridges that plug them into Symfony, Laravel or plain PHP.

**Documentation, catalogue and compatibility table: [https://glitchr-omnisense.github.io/omnisense/](https://glitchr-omnisense.github.io/omnisense/)**

## The foundation

| Package | What it is |
|---|---|
| [omnibase](https://github.com/glitchr-omnisense/omnibase) | The core of the sites, and optional ready-made structures. |
| [omnibridge](https://github.com/glitchr-omnisense/omnibridge) | The glue between the foundation and a framework, a storage, a view layer or a static host. |
| [omnidocs](https://github.com/glitchr-omnisense/omnidocs) | One model of a manual, whatever wrote it: Markdown, Sphinx, Doxygen, JSDoc, PHP sources. |

## The families

Each family is a core (its contract and neutral models) and its providers, one repository each - browse them by topic.

| Family | What it does | Providers |
|---|---|---|
| [omniauth](https://github.com/glitchr-omnisense?q=topic%3Aomniauth) | Sign people in, by whichever factors. | 4 |
| [omnibank](https://github.com/glitchr-omnisense?q=topic%3Aomnibank) | Read a bank account. | 4 |
| [omnibill](https://github.com/glitchr-omnisense?q=topic%3Aomnibill) | Send and receive an electronic invoice. | 3 |
| [omnibus](https://github.com/glitchr-omnisense?q=topic%3Aomnibus) | Ship a parcel, whatever the carrier. | 23 |
| [omnidns](https://github.com/glitchr-omnisense?q=topic%3Aomnidns) | Manage a domain name where it is registered. | 4 |
| [omnidrive](https://github.com/glitchr-omnisense?q=topic%3Aomnidrive) | Read and write files, wherever they are kept. | 8 |
| [omnifilm](https://github.com/glitchr-omnisense?q=topic%3Aomnifilm) | Describe a work: film, series, episode. | 5 |
| [omnifood](https://github.com/glitchr-omnisense?q=topic%3Aomnifood) | Receive a restaurant's orders and reservations. | 5 |
| [omnifund](https://github.com/glitchr-omnisense?q=topic%3Aomnifund) | Read who funds a project. | 3 |
| [omnigame](https://github.com/glitchr-omnisense?q=topic%3Aomnigame) | Follow a game on the stores. | 5 |
| [omnilab](https://github.com/glitchr-omnisense?q=topic%3Aomnilab) | Read what science knows of a thing, or measures at a place. | 56 |
| [omnilex](https://github.com/glitchr-omnisense?q=topic%3Aomnilex) | Read the sources of law. | 4 |
| [omnimap](https://github.com/glitchr-omnisense?q=topic%3Aomnimap) | Draw a map, whoever provides it. | 3 |
| [omnimeet](https://github.com/glitchr-omnisense?q=topic%3Aomnimeet) | Open a video room and let someone in. | 2 |
| [omnipost](https://github.com/glitchr-omnisense?q=topic%3Aomnipost) | Publish on the social networks. | 2 |
| [omnireach](https://github.com/glitchr-omnisense?q=topic%3Aomnireach) | Read what outside tools know of a site's audience. | 5 |
| [omnireview](https://github.com/glitchr-omnisense?q=topic%3Aomnireview) | Read what customers say elsewhere. | 3 |
| [omnischolar](https://github.com/glitchr-omnisense?q=topic%3Aomnischolar) | Gather a researcher's publications. | 7 |
| [omnisearch](https://github.com/glitchr-omnisense?q=topic%3Aomnisearch) | Search, whatever the engine. | 1 |
| [omnishare](https://github.com/glitchr-omnisense?q=topic%3Aomnishare) | Share a page to the social networks, without their scripts. | 0 |
| [omnishield](https://github.com/glitchr-omnisense?q=topic%3Aomnishield) | Guard a form: captcha, spam, addresses known for abuse. | 6 |
| [omnishow](https://github.com/glitchr-omnisense?q=topic%3Aomnishow) | Play a video hosted elsewhere. | 1 |
| [omnisign](https://github.com/glitchr-omnisense?q=topic%3Aomnisign) | Have a document signed. | 3 |
| [omnisong](https://github.com/glitchr-omnisense?q=topic%3Aomnisong) | Let a musician's catalogue be heard. | 2 |
| [omnistate](https://github.com/glitchr-omnisense?q=topic%3Aomnistate) | Ask the public registers what they know. | 8 |
| [omniticket](https://github.com/glitchr-omnisense?q=topic%3Aomniticket) | Read the tickets sold elsewhere. | 5 |
| [omnitrade](https://github.com/glitchr-omnisense?q=topic%3Aomnitrade) | Take payments and sell, whatever the provider. | 6 |

## Start a provider

Use [omni-provider-template](https://github.com/glitchr-omnisense/omni-provider-template): `bin/init <family> <name> "<Title>"`, then `composer install && vendor/bin/phpunit` - the family's conformance suite passes before you write a line. The [provider guide](https://glitchr-omnisense.github.io/omnisense/guides/providers) walks the rest: implement, test, document, release.

## Conventions

- No framework component in the `require` of a family or a provider; each runs in plain PHP (`BareTest`). The bridges `omnibridge/*` are the packages that bring a framework, and the `omnipack/*` structures are Symfony bundles today.
- Each README says what was verified against the live service, and what was not.
- CI through the shared workflows of [glitchr-studio/ci](https://github.com/glitchr-studio/ci), pinned by commit.
- Packages on [Packagist](https://packagist.org/?query=omni); each repository states its licence.

Made by [Glitch Art](https://www.glitchr.io).
