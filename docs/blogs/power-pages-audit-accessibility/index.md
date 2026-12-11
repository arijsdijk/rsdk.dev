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



## Post



Recent viel mijn oog op een nieuwe skill in Power Platform skills. Microsoft heeft aan de Power Pages plugin namelijk de skill /audit-accessibility toegevoegd. Een waanzinnig mooie skill die je in staat stelt om op basis van axe-core een audit te doen op je Power Pages website.

Het ontwikkelen van applicaties wordst steeds makkelijker en sneller. We beschrijven de app met natural language en laten vervolgens AI het zware werk doen. In rap tempo hebben we dus een werkende website of app. Maar dan! Kan iedereen de app ook echt gebruiken, kan iemand die afhankelijk is van een screenreader ook door je website of app navigeren? Is je kleurgebruik dusdanig dat ook iemand met een visuele beperking de pagina nog goed kan lezen? Kan iemand die afhankelijk is van alleen een toetsenboord ook nog door je aanvraagformulier navigeren?

Allemaal vragen die we in de regel niet aan de voorkant meegeven aan AI. Maar wel allemaal vragen die je je bij de ontwikkeling van iedere website of app zou moeten afvragen. En nee, niet alleen omdat er ook nog eens wetgeving voor is, maar vooral omdat we voor iedereen toegankelijk software willen bouwen. 



---




# Inleiding





## About Accessibility 

Wat is accessibility
Accessibility zorgt ervoor dat iedereen een website of applicatie kan gebruiken, ongeacht fysieke, visuele, auditieve of cognitieve beperkingen. Het draagt bij aan digitale inclusiviteit en verbetert tegelijkertijd de gebruikerservaring voor iedereen. Daarnaast helpt het organisaties te voldoen aan wet- en regelgeving.
Door accessibility vanaf het begin mee te nemen in het ontwikkel- en testproces, voorkom je kostbare aanpassingen achteraf.
Accessibility is not a feature. It’s a fundamental part of software quality.

Een aantal contrete voorbeelden van accessibility zijn color contrast:

- Color contrast. Voldoende contrast tussen tekst en achtergrond, zodat tekst goed leesbaar is.
- Keyboard navigation. Een applicatie volledig kunnen bedienen zonder muis.
- Alternative text. Afbeeldingen voorzien van een beschrijving voor screenreaders.
- Screen reader support. Knoppen, menu's en andere elementen correct laten voorlezen.


De Europese Unie heeft twee belangrijke richtlijnen opgesteld om digitale toegankelijkheid te waarborgen:
- Web Accessibility Directive (WAD): verplicht overheidsorganisaties om hun websites en mobiele applicaties digitaal toegankelijk te maken.
- European Accessibility Act (EAA): stelt sinds 28 juni 2025 ook toegankelijkheidseisen aan bepaalde producten en diensten binnen de commerciële sector, zoals webshops, online bankieren en digitale ticketverkoop. 
  Consilium

Het doel is dat iedereen, ongeacht een beperking, zelfstandig gebruik kan maken van digitale producten en diensten. De WCAG-richtlijnen (Web Content Accessibility Guidelines) vormen een belangrijke technische basis voor het realiseren en toetsen van digitale toegankelijkheid.

Accessibility is daarmee niet langer alleen een best practice, maar voor veel organisaties ook een wettelijke verplichting.



### De rol van WCAG

WCAG staat voor Web Content Accessibility Guidelines en is een internationale standaard voor digitale toegankelijkheid, ontwikkeld door het World Wide Web Consortium (W3C).

De richtlijnen zijn gebaseerd op vier fundamentele principes, ook wel POUR genoemd:
- Perceivable (Waarneembaar): informatie moet voor iedereen waarneembaar zijn.
- Operable (Bedienbaar): iedereen moet de interface kunnen bedienen.
- Understandable (Begrijpelijk): informatie en bediening moeten begrijpelijk zijn.
- Robust (Robuust): content moet betrouwbaar werken met verschillende technologieën, waaronder screenreaders.
WCAG kent drie conformiteitsniveaus: A (basis), AA (uitgebreid) en AAA (hoogste niveau).

WCAG 2.2 is een belangrijke standaard voor het ontwikkelen en testen van toegankelijke websites en applicaties. Niveau AA is doorgaans het uitgangspunt bij wettelijke toegankelijkheidseisen.


### axe-core

Uitleg over wat axe-core is


## Skill

Uitleg over de Power Pages skill

## Basic Power Pages template

Leg uit dat je gestart bent met een basic Power Pages template 

## Audit uitvoeren

Laat zien hoe je gestart bent, welke acties en terugkoppeling van de skill

Leg tevens uit dat je gebruik maakt van GitHub Copilot CLI

Leg ook uit dat je dit al kunt uitvoeren tijdens je development proces

## Het rapport

Dit is echt fantastsich, een mooi HTML report komt beschikbaar

## De grote verassing

Wat opviel. De hele skill is dan wel onderdeel van Power Pages, maar draait helemaal op zichzelf en is dus voor alle apps te gebruiken. 

## Code app

Laat het voorbeeld met een code app zien

## Fix

Uiteraard heb je met alle terugkoppelin vanuit de audioit direct context in handen om je LLm te vragen accessibility issues te verhelpen. 











