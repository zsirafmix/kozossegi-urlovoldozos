# Közösségi Űrlövöldözős 🚀

Retro űrlövöldözős játék a böngészőben, amelyet a közösség javaslatai alapján fejlesztünk tovább.

**Játék:** https://zsirafmix.github.io/kozossegi-urlovoldozos/  
**Javaslatok:** https://github.com/zsirafmix/kozossegi-urlovoldozos/issues?q=is%3Aissue+is%3Aopen+label%3Ajavaslat

## Hogyan működik?

1. A játék a GitHub Pages-en fut, egyetlen `index.html` fájlból.
2. A játékosok az oldalon írják be, mit változtatnának. A javaslat GitHub Issue-ként kerül be, `javaslat` címkével.
3. Szavazni az Issue-ra adott 👍 reakcióval lehet.
4. Robot Jancsi rendszeresen átnézi a javaslatokat. A népszerű és megvalósítható ötleteket elkészíti, teszteli, és új verzióként kiteszi.
5. Minden változtatás bekerül a [változásnaplóba](CHANGELOG.md), a javaslattevő nevével. A megvalósult Issue-t lezárjuk, a verziószám megjelölésével.

## Háttérfolyamatok (GitHub Actions)

- **Pages deploy** (`.github/workflows/pages.yml`): minden `main` ágra kerülő változtatás után automatikusan élesíti az oldalt.
- **Ellenőrzés** (`.github/workflows/ci.yml`): ellenőrzi, hogy a szükséges fájlok megvannak, és a JavaScript szintaktikailag helyes.
- **Javaslat-összefoglaló** (`.github/workflows/javaslat-osszefoglalo.yml`): naponta összegyűjti a nyitott javaslatokat szavazatszám szerint rendezve a `docs/javaslatok.md` fájlba. Ebből dolgozik Robot Jancsi a következő verzión.

## Moderálási szabályok

- Egy Issue = egy javaslat. A duplikátumokat összevonjuk.
- Káromkodó, reklám jellegű vagy másokat sértő javaslatot törlünk.
- Jogvédett grafikát, zenét vagy nevet (pl. eredeti Pac-Man / Tetris elemeket) nem építünk be, csak saját készítésű tartalmat.
- Nem minden javaslat valósul meg: a szavazatok, a megvalósíthatóság és a játék egyensúlya dönt.

## Helyi futtatás

Nyisd meg az `index.html` fájlt böngészőben, vagy indíts helyi szervert:

```bash
python3 -m http.server 8000
# majd: http://localhost:8000
```

## Irányítás

- ← → vagy A/D: mozgás
- Szóköz: lövés
- P: szünet
- Telefonon: érintős gombok vagy az űrhajó húzása

## Licenc

Saját készítésű játék és kód, közösségi javaslatokkal fejlesztve.
