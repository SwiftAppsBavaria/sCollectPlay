---
layout: lite
---

# Privacybeleid voor sCollectPlay en sCollectPlay Lite

Laatst bijgewerkt: 2026-12-08

## In het kort

sCollectPlay en sCollectPlay Lite verzamelen, bewaren en versturen **geen** persoonsgegevens. De
apps werken uitsluitend op je Mac of Windows-pc. Er zijn geen accounts, geen cloudverbinding, geen analysediensten
en geen reclame.

## Welke gegevens de app verwerkt

De app leest de mediabestanden in de mappen die je haar uitdrukkelijk hebt gegeven – door
ze in het openvenster te kiezen: een map om te scannen, een iTunes- of Apple Music-XML of een
sCollect-bibliotheek. Gelezen worden de bestandsnaam, de bestandsgrootte, de datum en de metadata van het bestand,
en bij een XML of een bibliotheek ook de catalogusgegevens.

Zonder jouw keuze opent de app geen enkel bestand. macOS dwingt dat af met de
App Sandbox.

## Wat de app op je Mac bewaart

- **Instellingen en vensterposities** in de beveiligde containermap van de app.
- **De toestemming van macOS om je mappen bij de volgende start weer te openen.** Bewaard worden
  mappaden, geen bestandsinhoud. Alleen zo hoeft de app er niet bij elke start opnieuw om te vragen.
- **In sCollectPlay bovendien:** de lijst met recent gebruikte mappen, XML-bestanden en
  bibliotheken, je eigen afspeellijsten, de sorteervolgorde en de stand van de kolombrowser –
  eveneens in de beveiligde containermap van de app.

Dit alles verdwijnt zodra je de app verwijdert.

## Twee toestemmingen die vragen kunnen oproepen

**Netwerktoegang.** De app vraagt erom omdat macOS het ingebouwde hulpvenster zonder deze
toestemming leeg laat – de hulp wordt weergegeven door een systeemonderdeel dat haar nodig heeft,
ook al laadt het alleen bestanden uit het programma zelf. De app roept uit zichzelf **geen
adres op het internet** op, downloadt niets en meldt niets.

Mappen op netwerkschijven (SMB, NFS) bereikt de app via het bestandssysteem van je Mac,
niet via een eigen verbinding.

**Apple Music aansturen.** Stuur je een selectie als afspeellijst naar Apple Music, dan opent de
app Apple Music met een afspeellijst die ze heeft aangemaakt en vervangt ze, als je dat wilt, een
bestaande met dezelfde naam. macOS vraagt daarvoor je toestemming, en dat gebeurt de eerste keer.
De app stuurt geen andere programma's aan.

## Je bestanden

De app schrijft geen tags en wijzigt geen metadata in je bestanden.

Open je een sCollect-bibliotheek, dan bewaart de app je beoordelingen en afspeelacties (met datum en tijd) in het bestand `rueckmeldungen.json` in de map van die bibliotheek, zodat sCollect ze kan overnemen. De bibliotheek zelf en de mediabestanden wijzigt ze niet, en niets hiervan verlaat je computer.

Alleen als je een bestand uitdrukkelijk verwijdert, zet de app het in de Prullenmand van macOS en haalt
het uit de lijst; komt het uit een sCollect-bibliotheek, dan wordt de catalogus van die bibliotheek
daarop aangepast. Op schijven zonder Prullenmand vraagt de app vooraf of het bestand
definitief moet worden verwijderd.

## Op Windows

De bovenstaande paragrafen beschrijven de Mac. Op Windows bewaren sCollectPlay en sCollectPlay Lite het volgende uitsluitend
lokaal, in de gegevensmap van de app (`%LOCALAPPDATA%\Packages\<package>\LocalState` en `Settings`):

- **Instellingen en de vensterpositie.**
- **De bron die je het laatst hebt gekozen** – gescande mappen, een iTunes-XML-bestand of een sCollect-bibliotheek – en het resultaat van de
  laatste scan.
- **De koppeling van de Mac-mappen van een bibliotheek aan mappen op je pc** (alleen mappaden).
- **In sCollectPlay bovendien:** je eigen afspeellijsten, de lijsten met recent gebruikte mappen, XML-bestanden en
  bibliotheken, de sorteervolgorde en de stand van de kolombrowser.
- **Een foutenlogboek** (`fehler.log`), dat op je pc blijft.

Dit alles wordt verwijderd wanneer je de app verwijdert.

De app leest mediabestanden en XML-bestanden alleen waar je ze kiest; een sCollect-bibliotheek wordt alleen gelezen – behalve het bestand `rueckmeldungen.json`, zoals beschreven onder „Je bestanden”. Ze maakt geen
eigen netwerkverbindingen, gebruikt geen analysediensten en toont geen reclame. Bestanden die Windows zelf niet kan afspelen,
geeft ze door aan het standaardprogramma voor dat bestandstype, dat je in Windows kiest.

Exporteer je in sCollectPlay een afspeellijst voor VLC of een apparaat, dan kopieert de app de bestanden ervan naar de map die je kiest.


Alleen als je een mediabestand uitdrukkelijk verwijdert, zet de app het in de Prullenbak van
Windows; op een schijf zonder Prullenbak, zoals een netwerkschijf, wordt het definitief verwijderd nadat de app het je heeft gevraagd.
Een sCollect-bibliotheek wordt daarbij niet gewijzigd.

## Microsoft Store

Op Windows verlopen aankoop (sCollectPlay), download en updates via de Microsoft Store; daarvoor geldt de privacyverklaring
van Microsoft. sCollectPlay Lite is gratis en noemt de volledige versie.

## Niets delen, geen analyse

Er is geen reclame, er zijn geen analysediensten, geen crashrapporten aan derden
en geen accounts.

## Contact

Andreas Heiligtag · support@swiftappsbavaria.com
