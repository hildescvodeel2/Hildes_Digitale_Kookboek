# Werkafspraken

- Leg in het Nederlands en in gewone taal uit wat je gedaan hebt. Ik ben geen programmeur.
- Schrijf commitberichten en pull requests ook in het Nederlands.
- Gebruik alleen gewone HTML, CSS en JavaScript, zonder frameworks, installaties of build-stap.
- Zet voorlopig alles in index.html.
- Verander alleen wat ik vraag. Twijfel je, vraag het dan eerst.
- Mijn app staat online via Vercel. Elke wijziging moet daar zonder extra instellingen werken.

---

# Plan: Hildes Favorieten

## Idee
Mijn app helpt hobbykoks om recepten automatisch te digitaliseren, te organiseren en terug te vinden, zodat ze al hun recepten uit tijdschriften, foto's, scans en documenten overzichtelijk op één plaats kunnen bewaren en gebruiken.

Het is een verzameling van favoriete recepten die ik her en der gevonden heb (tijdschriften, websites, de app van Sandra Bekkari), geen eigen kookboek.

Waarom zelf bouwen, terwijl apps als Paprika of Mealie bestaan: mijn eigen warme stijl, mijn eigen categorieën, en zelf een app leren bouwen.

## Gebruikers en rollen
- Versie 1: alleen ikzelf, met inloggen (nodig omdat ik op gsm, tablet en computer werk).
- Toestellen: gsm, tablet en computer. Eerst ontworpen voor de gsm.
- Geen rollen in versie 1: ik ben de enige gebruiker.
- Later: familie, vrienden en collega's kijken mee (zie "Later"). We bouwen nu al zo dat dat kan.

## Ambitie
- Hobbyproject voor persoonlijk gebruik, en om te leren bouwen.
- Geen verkoop, geen betalende app.
- Budget: liefst gratis, hoogstens enkele euro's per maand, met een harde grens.
  - AI-scans via de Anthropic API met vooraf betaald tegoed. Is het op, dan stopt het scannen; nooit extra kosten.
  - Mijn Claude Pro-abonnement dekt de scans van de app niet.
  - Supabase en Vercel: gratis plan.

## Versie 1 (moet)
1. Aanmelden en inloggen.
2. Een recept toevoegen via foto of bestand (scan, screenshot, document). De AI leest ingrediënten, hoeveelheden en bereiding uit.
3. Nakijken en verbeteren voor het bewaren, met de originele foto ernaast, een automatisch receptnummer en een waarschuwing bij dubbels.
4. Zoeken (op titel, ingrediënt of trefwoord) en filteren (op maaltijd, gerecht, sterren en favorieten).
5. Beoordelen: 1 tot 5 sterren of "nog niet beoordeeld", favoriet, "reeds gemaakt" en eigen notities.

## Zou mooi zijn
- Porties herberekenen (1 tot 8 personen).
- Voedingswaarden tonen.
- Seizoensfilters.
- Boodschappenlijst samenstellen.
- Knop om al mijn recepten te downloaden als reservekopie.

## Later (parkeerlijst)
- Weekmenu maken.
- Slim zoeken met verschillende schrijfwijzen (courgette / zucchini).
- Dubbels herkennen op ingrediënten, niet alleen op naam.
- **Nu al voorbereiden:** recepten delen met familie, vrienden en collega's (zij bekijken en filteren mijn recepten). Daarom heeft elk recept nu al een eigenaar, en zijn privévelden aangeduid.
- **Nu al voorbereiden:** meerdere gebruikersaccounts. Inloggen zit al in versie 1.
- **Nu al voorbereiden:** favorieten delen met familie. Sterren, favoriet en "reeds gemaakt" worden dan per gebruiker bewaard.
- Recepten importeren van websites.

## Nooit
- Een recept wissen zonder bevestiging.
- Handmatig ingevoerde gegevens overschrijven zonder toestemming.
- Persoonlijke opmerkingen openbaar maken.
- Een gescand recept bewaren zonder dat ik het eerst nagekeken heb (geen foute hoeveelheden opslaan).
- Een recept weigeren omdat het op een ander lijkt: de app waarschuwt, ik beslis.
- De app openbaar maken voor iedereen (recepten uit tijdschriften en apps zijn van iemand anders).
- Geheime sleutels (Anthropic, Supabase) in de code op GitHub zetten.

## Gegevens
**Gebruiker** (Supabase regelt het inloggen)
- naam, e-mailadres

**Recept** — hoort bij één gebruiker (eigenaar)
- Verplicht: receptnaam, ingrediënten (minstens één), bereidingswijze
- Automatisch: receptnummer (#0001, #0002, ...), datum toegevoegd, eigenaar
- Niet verplicht:
  - maaltijd: één of meer uit een vaste lijst (ontbijt, lunch, avondeten, ...)
  - gerecht: één of meer uit een vaste lijst (voorgerecht, soep, hoofdgerecht, dessert, ...)
  - aantal personen
  - sterren: 1 tot 5, of leeg = "nog niet beoordeeld"
  - favoriet ja/nee, reeds gemaakt ja/nee, datum laatst gemaakt
  - originele scan (verkleind bewaard), foto van het gerecht
  - bron: soort (tijdschrift, website, app, collega, familie) en omschrijving
  - kooktijd, moeilijkheidsgraad
  - opmerkingen: **privé**, nooit zichtbaar voor anderen

**Ingrediënt** — hoort bij één recept; één recept heeft veel ingrediënten
- Verplicht: naam
- Niet verplicht: hoeveelheid (leeg bij "naar smaak"), eenheid uit een vaste lijst (g, kg, ml, l, el, kl, stuks, snuifje, naar smaak), deel van het recept (bv. "deeg", "vulling"), volgorde
- Bij omzetting: originele tekst tussen haakjes, bv. "240 ml (1 kopje)"

Samenhang: één gebruiker heeft veel recepten, één recept heeft veel ingrediënten. Persoonsgegevens: alleen naam en e-mailadres (AVG: zo weinig mogelijk).

## Schermen en gebruikersverhalen
- Als gebruiker wil ik een recept fotograferen, zodat de app het automatisch kan opslaan.
- Als gebruiker wil ik recepten op ingrediënt kunnen zoeken, zodat ik sneller geschikte gerechten vind.
- Als gebruiker wil ik recepten beoordelen, zodat ik mijn favoriete gerechten terugvind.
- Als gebruiker wil ik notities bij recepten bewaren, zodat ik later verbeteringen kan aanbrengen.
- Als gebruiker wil ik kunnen filteren op type gerecht, zodat ik sneller inspiratie vind.

Schermen:
1. **Aanmelden**
2. **Mijn recepten**: raster van receptenkaarten, zoekbalk bovenaan, filters in een uitklapmenu (maaltijd, gerecht, sterren, favorieten).
3. **Recept toevoegen**: knoppen "foto nemen" en "bestand kiezen".
4. **Nakijken**: originele foto naast wat de AI las, twijfels gemarkeerd, sterren geven, waarschuwing bij dubbels, knop "Bewaren". Hetzelfde scherm dient om later te bewerken.
5. **Receptdetail**: het recept als mooie receptenkaart, met receptnummer en knop "bewerken".
6. **Instellingen**

## Huisstijl
- Naam: Hildes Favorieten
- Sfeer: warm, gezellig, uitnodigend
- Kleuren:
  - achtergrond crème #F7F1E7
  - hoofdkleur warm oranje #D96A2D (knoppen)
  - accent goud #E3A344 (sterren)
  - zacht roze #EF8A8A en licht perzik #F7C5B3 (vlakken, details)
  - tekst donkergroen #31483B
- Lettertypes (Google Fonts): Playfair Display voor titels, Montserrat voor tekst
- Toon: "je", vriendelijk en kort
- Inspiratie: vintage kookboeken, landelijke kooktijdschriften, warme receptenblogs, handgeschreven receptenkaarten
- Grote foto's, rustige lichte achtergrond, zachte afgeronde vormen, veel witruimte, recepten als receptenkaarten

## Tools
Claude Code, GitHub, Vercel, Supabase, Anthropic API

## Aandachtspunten en risico's
- AI leest ingrediënten, tijden of hoeveelheden fout → altijd nakijkscherm, alles aanpasbaar.
- Slechte fotokwaliteit → originele foto blijft zichtbaar om te vergelijken.
- Dubbele recepten → waarschuwing bij gelijkaardige naam.
- Veel recepten worden onoverzichtelijk → zoeken en filters in versie 1.
- AI-kosten → vooraf betaald tegoed met limiet. De eerste maand (grote stapel inscannen) is duurder.
- Gratis Supabase-plan: beperkte opslagruimte en pauze bij lang niet gebruiken → foto's verkleinen voor bewaren.
- Gegevens kwijt → papieren originelen in een map met het receptnummer erop; later een downloadknop.
- Rechten op recepten van anderen → bron bewaren, app niet openbaar, bij delen geen gescande foto's tonen.
- Geheime sleutels nooit in de code op GitHub.
- Ook testen op gsm, niet alleen op de computer.
- Eén ding per keer bouwen en testen; een werkende versie gaat voor een perfecte.

## Open vragen
- Moeten maaltijd, gerecht en aantal personen toch verplicht zijn? (In het invulblad stonden ze bij verplicht; nu voorgesteld als niet verplicht, zodat een scan altijd bewaard kan worden.)
- Welke waarden komen precies in de vaste lijsten voor maaltijd en gerecht?
