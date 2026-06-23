# Course Mariner — Voorbereidingstracker

Een React-webapp om je 8-maanden voorbereiding op de Course Mariner te volgen:
trainingsrooster, gewicht/bulk, voeding, herstel (Garmin handmatig), badges, PR's en motivatie.
Je gegevens worden lokaal in je browser opgeslagen (localStorage).

## Lokaal draaien

```bash
npm install
npm run dev
```

Open daarna de URL die Vite toont (meestal http://localhost:5173).

## Deployen op Vercel

1. Push deze map naar een GitHub-repository.
2. Ga naar vercel.com → New Project → importeer de repo.
3. Vercel detecteert automatisch Vite. Laat de instellingen staan:
   - **Framework Preset:** Vite
   - **Build Command:** `npm run build`
   - **Output Directory:** `dist`
4. Klik Deploy. Klaar.

Als je eerder een 404 kreeg: dat kwam doordat de repo alleen een los `.jsx`-bestand
bevatte zonder build-setup. Deze repo heeft een `index.html`, een entry point en een
Vite-configuratie, dus Vercel weet nu wat het moet bouwen en serveren.

## Belangrijk

- Je gegevens staan in de browser waarin je de app gebruikt. Andere browser of apparaat = eigen gegevens.
- Garmin koppelt niet automatisch; voer je slaap/HRV/rustpols handmatig in op de Herstel-tab.
- Dit is geen medisch advies. Overleg met een (sport)arts of diëtist, zeker richting de keuring.
