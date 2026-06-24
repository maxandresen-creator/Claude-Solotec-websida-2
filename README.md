# Solotec Energiteknik — webbplats

Statisk webbplats i rent HTML/CSS/JS. Inget bygg-steg, inga beroenden — fungerar direkt.

## Filer
```
index.html      Hem
tjanster.html   Tjänster (Solceller, Batterilager, Elbilsladdare)
om-oss.html     Om oss
kontakt.html    Kontakt + formulär
styles.css      Allt utseende
script.js       Mobilmeny + formulärinskick
assets/         Logotyp och favicon
```

## Lägga till bilder från projekt
I `tjanster.html` finns tre platshållarrutor (`Bild kommer snart`) under "Bilder från våra installationer". Lägg bildfilerna i `assets/`, t.ex. `assets/projekt-1.jpg`, och byt ut platshållar-`div`en mot:
```html
<img src="assets/projekt-1.jpg" alt="Beskriv bilden här">
```

## Driftsättning på Netlify (rekommenderat — gratis, hanterar kontaktformuläret automatiskt)
1. Skapa ett gratis GitHub-konto om du inte redan har ett, och skapa ett nytt repository. Lägg in alla filer i den här mappen i det repot (drag-and-drop fungerar i GitHubs webbgränssnitt — "Add file" → "Upload files").
2. Gå till [netlify.com](https://netlify.com), skapa ett konto och välj "Import an existing project" → koppla ditt GitHub-repo.
3. Lämna build-inställningarna tomma (inget build command, ingen publish directory behövs — den körs som den är). Klicka Deploy.
4. Sidan är nu live på en `*.netlify.app`-adress. Formuläret på kontaktsidan fungerar automatiskt — Netlify upptäcker det och skickar ett mejl till det Netlify-konto du loggade in med vid varje inskick. Vill ni att det ska gå till `solkraft@solotec.se` istället: Site settings → Forms → Form notifications → lägg till en e-postavisering till önskad adress.
5. Koppla er egen domän: Site settings → Domain management → Add a domain. Netlify visar exakt vilka DNS-poster som ska läggas till hos er domänleverantör.

Varje gång filerna uppdateras i GitHub-repot byggs och publiceras sidan om automatiskt — inget manuellt steg krävs.

## Ändringar i framtiden
Skicka filerna (eller bara det du vill ändra) till Claude och beskriv ändringen i vanlig text — t.ex. "lägg till en fjärde tjänst" eller "byt ut texten under Om oss". Ladda sedan upp de uppdaterade filerna till GitHub-repot igen.
