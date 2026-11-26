# Aksamit Global - aplikacja na telefon (koszt: 0 zł)

Samodzielna wersja: otwiera się zwykłym linkiem, bez konta Claude, ma ikonę i działa też bez internetu.
Alerty zapisują się na telefonie każdej osoby osobno (bez zakładki Zespół). W Ustawieniach można wkleić „kod połączenia” (od właściciela serwera), a wtedy alerty same synchronizują się z serwerem powiadomień, bez ręcznego kopiowania.

## Wgranie (ok. 5 minut)
1. Na github.com załóż **nowe publiczne** repozytorium, np. `aksamit`. Ma być osobne od repozytorium serwera, bo darmowe GitHub Pages wymagają publicznego, a w serwerze są Twoje tematy powiadomień. W tej aplikacji nie ma żadnych haseł ani kluczy.
2. Wgraj do niego pliki z tego folderu: index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png (przycisk Add file → Upload files).
3. Settings → Pages → Source: „Deploy from a branch”, branch `main`, folder `/ (root)` → Save.
4. Po minucie link pojawi się na górze strony Pages: `https://TWOJ-LOGIN.github.io/aksamit/`.

## Instalacja na telefonie
- Android (Chrome): otwórz link → menu (trzy kropki) → „Zainstaluj aplikację” lub „Dodaj do ekranu głównego”.
- iPhone (Safari): otwórz link → Udostępnij → „Dodaj do ekranu początkowego”.

Powiadomienia o nowych ogłoszeniach nadal idą z serwera (paczka aksamit-server) przez aplikację ntfy.
