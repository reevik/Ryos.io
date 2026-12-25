---
layout: holding
title: Privacy · ryos.io
description: What ryos.io and the Paw app record about you, why, for how long, and how to have it removed.
permalink: /privacy/
---

<a href="{{ '/' | relative_url }}"><img class="logo" src="{{ '/images/logo/ryos-lockup.png' | relative_url }}" alt="ryos" width="120" height="107" style="width:120px"></a>

<div class="prose" markdown="1">

# Privacy Policy

*Last updated: 25 December 2026*

This page covers **ryos.io**, the website, and **Paw**, the terminal app
offered on it. It is written for the EU General Data Protection Regulation
(GDPR) and the German Telecommunications Digital Services Data Protection Act
(TDDDG).

## Who is responsible

Erhan Bağdemir is the controller for the processing described here. Write to
[erhan@reevik.net](mailto:erhan@reevik.net) about anything on this page. See
also the [Impressum]({{ '/impressum/' | relative_url }}).

## Short version

- **No cookies.** ryos.io sets none and stores nothing in your browser.
- **Anonymous visitor statistics** come from Plausible, which uses no cookies
  and stores no IP addresses.
- **Server logs** hold your IP address for **14 days**, then they are deleted
  automatically.
- **Paw runs on your computer.** It has no account, no analytics and no
  telemetry, and it sends nothing to ryos.io. What it does go online for is
  listed below.

## Hosting and server logs

ryos.io runs on a server rented from STRATO GmbH, Otto-Ostrowski-Straße 7,
10249 Berlin, Germany, which acts as processor under a data processing
agreement (Art. 28 GDPR). The data stays in Germany.

When your browser requests a page, the web server records your **IP
address**, the date and time, the requested address, the HTTP status and size
of the response, the referring page and your browser's user-agent string.
Error logs can hold the IP address and the request too. The server needs these
records to deliver the website and to find faults and fend off attacks
(Art. 6(1)(f) GDPR, legitimate interest in a secure, working website).

**Retention:** log files are deleted or trimmed automatically after
**14 days**. Log entries from an actual attack may be kept longer, for as long
as dealing with that incident needs. They are kept apart from the regular logs
and only the operator can read them.

## Visitor statistics (Plausible Analytics)

To see how many people visit and which pages they read, ryos.io uses
[Plausible Analytics](https://plausible.io/data-policy), run by Plausible
Insights OÜ, Västriku tn 2, 50403 Tartu, Estonia, on servers in the EU. Each
page loads a small script from plausible.io, which receives your IP address
and browser details to count the visit.

Plausible sets no cookies and stores nothing on your device, nor reads
anything from it. From your IP address and user agent it derives an
identifier that is hashed with a salt that changes every day. The IP address
itself is not stored, and the identifier cannot be reversed or follow you
across days or sites. What remains are aggregated figures: page views,
referrers, country, browser and device type.

Legal basis: Art. 6(1)(f) GDPR (legitimate interest in knowing how the website
is used). Plausible acts as processor under a data processing agreement
(Art. 28 GDPR). You can object at any time (see *Your rights*); a content or
tracker blocker in your browser also stops the script.

## Cookies and storage

ryos.io sets no cookies and stores nothing in your browser. Its fonts are your
system's own, and its images and styles come from ryos.io itself. The only
outside resource is the Plausible script described above.

## Downloading Paw

The download buttons and the source code links lead to Paw's repository on
GitHub, run by GitHub, Inc., USA. ryos.io itself hosts no download. When you
follow such a link, GitHub receives your IP address and browser details, and
its own [privacy statement](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement)
applies. GitHub is certified under the EU–US Data Privacy Framework.

## The Paw app

Paw runs entirely on your computer. Your sessions, conversations, memories,
factories and settings are files in `~/.paw` on your own disk, and the API
keys and sign-in tokens you give Paw are kept in your system's keychain. None of this is sent to
ryos.io or to anyone else, and ryos.io has no way to see it.

Paw goes online only for the following:

- **Model providers you choose.** Paw Agent sends your prompts, and what you
  hand it from your shell or files, straight to the provider you set up, such
  as Anthropic, GitHub Copilot, OpenAI, OpenRouter or Groq, or to a model on
  your own machine (Ollama). That provider's privacy terms apply. ryos.io is
  not in between.
- **Servers and plugins you add.** MCP servers, the Grafana plugin and other
  plugins talk to the addresses you configure for them.
- **Update check.** When it starts and every few hours, Paw asks GitHub's
  public API whether a newer version exists. GitHub sees your IP address. You
  can turn this off in **Settings › General › Updates**.
- **Plugin catalog.** Settings › Plugins loads the list of official plugins
  from Paw's GitHub repository when you open it.

Because ryos.io receives no data from Paw, there is nothing about your use of
the app for us to store, show or delete.

## Your rights

Under the GDPR you have the right to:

- access the data stored about you (Art. 15) and receive a copy (Art. 20),
- have it corrected (Art. 16), deleted (Art. 17) or its use restricted (Art. 18),
- object to processing based on legitimate interest (Art. 21),
- withdraw any consent at any time, with effect for the future (Art. 7(3)).

Email [erhan@reevik.net](mailto:erhan@reevik.net) to use any of these rights.

You also have the right to complain to a data protection supervisory
authority (Art. 77 GDPR). The authority responsible for ryos.io is the
Unabhängiges Landeszentrum für Datenschutz Schleswig-Holstein (ULD),
[www.datenschutzzentrum.de](https://www.datenschutzzentrum.de/).

No decision about you is made by automated means, and no profile of you is
built.

## Changes

This policy changes when the website or Paw does. The date at the top shows
the latest version.

</div>
