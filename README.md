# Stemtrainer

Een oefen-app voor stem (luidheid en toonhoogte, met een live stip) en ademhaling (meeademen met een golf). Werkt als app op iPhone en Android en blijft offline werken na het eerste bezoek.

## Op GitHub Pages zetten

1. Maak op github.com een nieuwe repository, bijvoorbeeld `stemtrainer` (openbaar).
2. Klik op **Add file › Upload files** en sleep **alle bestanden en de map `icons`** uit deze map erin. Klik op **Commit changes**.
3. Ga naar **Settings › Pages**. Kies bij *Source* **Deploy from a branch**, branch **main**, map **/(root)**, en klik op **Save**.
4. Na een minuut staat de app op `https://<jouw-gebruikersnaam>.github.io/stemtrainer/`.

## Installeren als app

- **iPhone/iPad:** open de link in **Safari** › deelknop › **Zet op beginscherm**.
- **Android:** open de link in **Chrome** › menu (⋮) › **App installeren** (of **Toevoegen aan startscherm**).

Bij de eerste keer START vraagt de app om de microfoon: kies **Sta toe**.

## Een nieuwe versie zetten

Vervang `index.html` in de repository en verhoog in `sw.js` het versienummer (`stemtrainer-v1` → `stemtrainer-v2`). Open de app daarna twee keer om de update binnen te halen.

## Goed om te weten

- Geluid bij de ademhaling: op de iPhone moet de stil-schakelaar aan de zijkant uit staan, anders hoor je niets.
- Instellingen en het logboek blijven op het toestel zelf bewaard (niet in de cloud).
- Deze oefen-app vervangt geen begeleiding door een logopedist.
