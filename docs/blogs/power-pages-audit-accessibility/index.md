---
layout: BlogDetail
sidebar: false
title: Power Pages - Audit Accessibility
subtitle: Audit Accessibility
description: Find the accessibility barriers on a Power Pages site before your users do.
image: /assets/banner-social.png
status: concept
date: 2026-12-13
tags: Power Pages
author: ARJAN RIJSDIJK
---



<!-- 

## Post

Recent viel mijn oog op een nieuwe skill in Power Platform skills. Microsoft heeft aan de Power Pages plugin namelijk de skill /audit-accessibility toegevoegd. Een waanzinnig mooie skill die je in staat stelt om op basis van axe-core een audit te doen op je Power Pages website.

Het ontwikkelen van applicaties wordst steeds makkelijker en sneller. We beschrijven de app met natural language en laten vervolgens AI het zware werk doen. In rap tempo hebben we dus een werkende website of app. Maar dan! Kan iedereen de app ook echt gebruiken, kan iemand die afhankelijk is van een screenreader ook door je website of app navigeren? Is je kleurgebruik dusdanig dat ook iemand met een visuele beperking de pagina nog goed kan lezen? Kan iemand die afhankelijk is van alleen een toetsenboord ook nog door je aanvraagformulier navigeren?

Allemaal vragen die we in de regel niet aan de voorkant meegeven aan AI. Maar wel allemaal vragen die je je bij de ontwikkeling van iedere website of app zou moeten afvragen. En nee, niet alleen omdat er ook nog eens wetgeving voor is, maar vooral omdat we voor iedereen toegankelijk software willen bouwen. 

-->


## Inleiding

Voordat ik in de `/audit-accessibility` skill duik, hieronder eerst een korte inleiding over accessibility, richtlijnen, wetgeving en een bruikbare tool.  

## About Accessibility

Accessibility makes websites and applications usable by everyone, including people with physical, visual, hearing, or cognitive disabilities. It promotes digital inclusion, improves the user experience for everyone, and helps organizations comply with laws and regulations.

Building accessibility into development and testing from the start helps you avoid costly fixes later.

> Accessibility is not a feature. It’s a fundamental part of software quality.

Here are a few practical examples of accessibility:

- **Color contrast:** Use enough contrast between text and its background to make the text easy to read.
- **Keyboard navigation:** Make sure users can operate the entire application without a mouse.
- **Alternative text:** Provide text alternatives for meaningful images so people using screen readers can understand their purpose.
- **Screen reader support:** Make sure screen readers correctly announce buttons, menus, and other interface elements.


### Legislation

The European Union has adopted two key directives to improve digital accessibility:

**Web Accessibility Directive (WAD):** Requires public sector bodies to make their websites and mobile applications accessible.

**European Accessibility Act (EAA):** Since June 28, 2025, accessibility requirements have applied to certain commercial products and services, including online stores, online banking, and digital ticketing.

The goal is to enable everyone, including people with disabilities, to use digital products and services independently. The Web Content Accessibility Guidelines (WCAG) provide a technical foundation for building and testing accessible digital experiences.

For many organizations, accessibility is not just a best practice. It is also a legal requirement.

Learn more about [EU accessibility requirements](https://www.consilium.europa.eu/en/policies/accessibility-goods-services).


### The Role of WCAG

The Web Content Accessibility Guidelines (WCAG) are an international standard for digital accessibility developed by the World Wide Web Consortium (W3C).

The guidelines are based on four principles:

- **Perceivable:** Users must be able to perceive the information presented to them.
- **Operable:** Users must be able to navigate and operate the interface.
- **Understandable:** Users must be able to understand both the information and how to use the interface.
- **Robust:** Content must work reliably with different technologies, including screen readers.

WCAG defines three conformance levels: A (the baseline), AA (which adds requirements), and AAA (the highest level).

WCAG 2.2 is a key standard for developing and testing accessible websites and applications. Level AA is a common benchmark for legal accessibility requirements.

Learn more about [WCAG](https://www.w3.org/WAI/standards-guidelines/wcag/?utm_source=chatgpt.com).


### axe-core

axe-core is an open-source accessibility testing engine developed by Deque Systems. This JavaScript library analyzes a web page's HTML, DOM, and CSS to automatically detect accessibility issues using rules based in part on WCAG.

Learn more about [axe-core](https://github.com/dequelabs/axe-core).

---


## My first attempt

Now that we have a better understanding of what accessibility means, it's time to try the new `/audit-accessibility` skill.

A quick look at the skill in the [repository](https://github.com/microsoft/power-platform-skills/tree/main/plugins/power-pages/skills/audit-accessibility) revealed a couple of familiar tools. The skill uses `playwright-core` to automate the browser and `axe-core`, which I described earlier, to run the accessibility audit.


### Basic Power Pages template

I initially planned to build a new Power Pages BYOC (Bring Your Own Code) site for this test, but I was more curious to see what the new skill would find on a site built with the default Power Pages template.

Here's what that site looks like.

![Power Pages Template Website](./assets/pp-template.png)


### Power Platform skills

As mentioned earlier, the `/audit-accessibility` skill is part of the Power Pages plugin. You need to install the plugin before you can use the skill. There are several ways to do this. I chose to install it through the plugin marketplace.

*Add the marketplace*

```
/plugin marketplace add microsoft/power-platform-skills
```

*Install the Power Pages plugin*

```
/plugin install power-pages@power-platform-skills
```

See the [installation instructions](https://github.com/microsoft/power-platform-skills/tree/main#installation) for more information about the available plugins and how to install them.



### Running the audit

With the site running locally in development mode in Visual Studio Code, I used GitHub Copilot CLI to run my first audit.

I kept my prompt simple and entered only the skill name.

![Audit prompt](./assets/1-audit-prompt.png)

After a short wait, the skill asked me for the URL to audit. My site was running locally at **127.0.0.1:5174**, so that's the address I entered.

The skill then checked whether the tools it needed were available. In my case, **playwright-core** and **axe-core** still needed to be installed.

![Audit prompt](./assets/2-audit-install.png)

Once the tools were installed, the skill asked me to choose between a **full audit** and a **quick audit**. I chose the full audit.

![Audit prompt](./assets/3-audit-choose.png)

After a short wait, my first audit was complete. The results showed two **Must fix** issues right away: one critical and one serious.

![Audit prompt](./assets/4-audit-done.png)








### Het rapport

Dit is echt fantastsich, een mooi HTML report komt beschikbaar


--- 

## De grote verassing

Wat opviel. De hele skill is dan wel onderdeel van Power Pages, maar draait helemaal op zichzelf en is dus voor alle apps te gebruiken. 

### Code app

Laat het voorbeeld met een code app zien

## Fix issues

Uiteraard heb je met alle terugkoppelin vanuit de audioit direct context in handen om je LLm te vragen accessibility issues te verhelpen. 











