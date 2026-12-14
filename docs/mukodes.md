# Hogyan működik a közösségi fejlesztés?

## A körforgás

1. **Javaslat** – a játékos az oldalon vagy közvetlenül GitHubon bead egy javaslatot (`javaslat` címke).
2. **Szavazás** – a közösség 👍 reakciókkal szavaz.
3. **Összefoglaló** – a GitHub Actions naponta szavazat szerint rendezi a javaslatokat a `docs/javaslatok.md` fájlba.
4. **Megvalósítás** – Robot Jancsi átnézi a listát, kiválasztja a megvalósítható és népszerű ötleteket, elkészíti és teszteli őket.
5. **Élesítés** – a változtatás a `main` ágra kerül, a Pages workflow automatikusan élesíti az oldalt.
6. **Visszajelzés** – a `CHANGELOG.md` bejegyzést kap a javaslattevő nevével, az Issue pedig lezárul a verziószám megjelölésével.

## Miért GitHub?

- A kód, a javaslatok, a szavazatok és a változásnapló egy helyen, nyilvánosan követhető.
- A GitHub Pages ingyenes tárhelyet ad a játéknak.
- A GitHub Actions végzi a háttérfolyamatokat: élesítés, ellenőrzés, napi összefoglaló.
- Nincs szükség saját szerverre vagy adatbázisra az induláshoz.

## Korlátok, amiket érdemes tudni

- Javaslatot beadni és szavazni GitHub-fiókkal lehet. Ha ez sok játékost visszatart, később jöhet bejelentkezés nélküli űrlap saját háttérrel.
- A javaslatok nem valósulnak meg automatikusan, azonnal: moderálás és tesztelés után, verziókban érkeznek. Ez védi a játékot a spamtől és a töréstől.
