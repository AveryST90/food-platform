# Try To Be FIT — site (trytobefit.md)

Platformă de rețete, frigider, listă de cumpărături, planificator de mese, familie și antrenori personali, în română, rusă și engleză.

**Site:** https://trytobefit.md · **Server (API):** https://api.trytobefit.md · Aplicațiile pentru iPhone și Android deschid același site.

> Acest depozit conține **doar interfața** (site static pe GitHub Pages). Conturile, datele, rolurile, drepturile, Premium-ul, familiile și relațiile antrenor–client sunt păstrate și verificate **pe server**, în depozitul privat `gusto-api` (Node.js + PostgreSQL). Versiunea veche, fără server (prototipul cu `localStorage`), nu mai este cea folosită pe site.

## Ce este în depozit

| Fișier / folder | Rol |
|---|---|
| `index.html` | Toată interfața (HTML, CSS și JavaScript în același fișier) |
| `404.html` | Copie identică a `index.html`, ca adresele de tipul `/frigider` sau `/lista` să se deschidă direct |
| `i18n-ru.js`, `i18n-en.js` | Traducerile în rusă și engleză (se încarcă doar pentru limba aleasă) |
| `sw.js` | Lucrul fără internet: lista și frigiderul se deschid și cu semnal slab |
| `reteta/`, `sitemap.xml`, `robots.txt` | Paginile publice ale rețetelor, pentru motoarele de căutare (le generează serverul) |
| `lib/` | Bibliotecile pentru PDF și scanarea codului de bare (jsPDF, html2canvas, ZXing), ținute pe site, nu pe alte servere |
| `img/`, `photo/`, `poze/`, `fonts/` | Imagini și fonturi. În `poze/` ajung doar pozele puse de echipă și fotografiile rețetelor publicate, niciodată pozele membrilor |
| `ci/verificare.mjs`, `.github/workflows/` | Verificarea automată la fiecare încărcare: codul se poate citi, paginile se deschid fără erori, `404.html` = `index.html` |

## Securitatea, pe scurt

Toate deciziile importante se iau pe server, la fiecare cerere. Interfața doar ascunde butoanele pe care cineva nu are voie să le folosească.

- **Sesiunea:** cookie `HttpOnly`, `Secure`, `SameSite=Lax`, valabil 30 de zile; pe server se păstrează doar amprenta (hash) tokenului. Ieșirea din cont închide sesiunea; schimbarea parolei le închide pe celelalte; un cont blocat nu mai poate folosi sesiunea.
- **Parolele:** bcrypt. Blocare temporară după multe parole greșite (pe cont și pe adresa IP) și cel mult 5 conturi noi pe oră de la aceeași adresă IP.
- **Rolurile** (membru, antrenor, moderator, administrator, administrator principal) și drepturile se verifică pe server. Nimeni nu își poate schimba propriul rol; un administrator nu poate modifica alți administratori.
- **Datele altora:** fiecare cerere este limitată la datele contului autentificat (jurnal, poze, mesaje, cheltuieli, familie). Un antrenor vede doar clienții lui.
- **Ștergerea contului** cere parola și șterge și pozele.
- **Premium și funcțiile plătite** le decide serverul: după limita lunară de rețete gratuite rețeta nu mai este trimisă deloc, valorile nutriționale se trimit doar cu funcția activă, iar funcțiile cu AI cer funcția activă și acordul persoanei. Plățile online nu sunt încă integrate; Premium se acordă de administratori.
- **Baza de date:** toate interogările folosesc parametri (fără SQL lipit din text).
- **Fișiere:** se primesc doar imagini JPEG, PNG sau WebP, verificate după conținut, de cel mult 1,2 MB; o cerere are cel mult 3 MB.
- **CORS:** serverul răspunde cu date doar paginilor de pe trytobefit.md.
- **Textele scrise de oameni** (nume, rețete, produse, mesaje) se afișează cu `esc()`. În codul butoanelor (`onclick="…"`) valorile intră doar prin `jsq()` (JSON + HTML), niciodată ca `'${…}'`.
- **Scripturi:** regula de securitate a paginii (CSP) nu lasă cod de pe alte servere.
- **Verificare:** pe 22.12.2026, pe un server de probă, toate cele 304 rute au fost încercate fără cont, cu roluri diferite, cu ID-urile altora și cu date greșite trimise intenționat. Niciun text privat nu a ajuns la altcineva și niciun rând al altcuiva nu s-a schimbat.

**De lucrat:** CSP încă permite `'unsafe-inline'` (din cauza butoanelor cu `onclick`), iar fișierul `index.html` urmează să fie împărțit treptat în module.

## Date în browser

`localStorage` păstrează o copie de lucru (ca lista și frigiderul să meargă și fără internet), limba, tema și marcajul sesiunii. Sursa de adevăr este serverul: copia se trimite la server când revine internetul.

Cu `?demo=1` în adresă, site-ul pornește în **modul demonstrativ**: totul rămâne în browserul respectiv, nu se trimite nimic la server și nu se poate ajunge la datele altcuiva.

## Publicare

1. **Add file → Upload files** în acest depozit.
2. Încarcă `index.html` și `404.html` (mereu împreună, identice); `i18n-ru.js`, `i18n-en.js` și dosarul `lib` doar când s-au schimbat.
3. **Commit changes**. Verificarea automată („Verificare site”) rulează singură; bifa verde înseamnă că e în regulă.
4. După 1–2 minute, deschide https://trytobefit.md și apasă **Ctrl + F5**.

**Niciodată** chei, parole sau tokenuri în acest depozit: este public. Ele stau doar în variabilele serverului.
