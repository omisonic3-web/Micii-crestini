# Micul Creștin Ortodox

Website educativ static pentru copii, cu specific ortodox, în limba română.

## Direcție

Proiectul este exclusiv un website static. Nu folosește Supabase, baze de date, autentificare sau servicii backend.

## Tehnologii și publicare

- HTML, CSS și JavaScript
- PWA instalabilă, cu manifest și pictogramă SVG
- GitHub Pages pentru găzduire statică
- Salvarea locală în browser a preferințelor și progresului
- Service worker pentru cache și acces offline după prima încărcare

## Module

- Acasă și calendar
- Cum ne rugăm
- Rugăciuni
- Povești și sfinți
- Sfânta Biserică
- Colinde
- Jocuri și quiz
- Fapte bune și progres zilnic
- Redare vocală prin funcția de sinteză vocală a browserului, dacă este disponibilă

## Plan de dezvoltare

1. Integrarea și verificarea prototipului HTML — versiune de bază realizată.
2. Pregătirea PWA și a cache-ului offline — realizată la nivel de fișiere.
3. Organizarea resurselor audio și vizuale locale.
4. Modernizarea și verificarea interfeței pe mobil, tabletă și desktop.
5. Extinderea jocurilor, quiz-urilor și sistemului de progres local.
6. Testarea funcționării offline pe dispozitive reale.
7. Publicarea prin GitHub Pages.

## Principii

- Website static, fără backend și fără Supabase.
- Conținut potrivit vârstei și prezentat cu respect față de tradiția ortodoxă.
- Interfață simplă, prietenoasă și accesibilă copiilor.
- Funcțiile esențiale trebuie să poată fi folosite offline.
- Audio-ul MP3 va funcționa după adăugarea fișierelor audio în repository; în lipsa lor, website-ul folosește vocea disponibilă în browser.

## Stare

Fișiere principale: `index.html`, `sw.js`, `manifest.json`, `icon.svg`. JavaScript-ul paginii și service worker-ul au trecut verificarea de sintaxă. Manifestul este JSON valid. Urmează testarea în browser, integrarea resurselor audio și verificarea comportamentului offline pe dispozitive.
