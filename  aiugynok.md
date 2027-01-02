# AI ügynök használata

## Tartalomjegyzék

* [Tartalomjegyzék](#tartalomjegyzék)
* [1. Az AI ügynök](#1-az-ai-ügynök)
* [2. Biztonságos munkakörnyezet](#2-biztonságos-munkakörnyezet)
* [3. Jó feladatleírás](#3-jó-feladatleírás)
* [Angular UI fejlesztés](#angular-ui-fejlesztés)
* [Devin-CLI](#devin-cli)
* [Mintaprojekt az ügynöknek](#mintaprojekt-az-ügynöknek)
* [Deploy](#deploy)

## 1. Az AI ügynök

AI használati módok:

* chatbot
* kódoló aszisztens
* kódolóügynök

A kódolóügynök eszközt használ, fájlt módosít, terminálparancsokat
hajt végre, emberi felügyelet mellett.

Folyamat:

* természetes nyelven feladat leírása
* ügynök kódot ír
* ember ellenőrzi

A prompt szerkezete:

* szerep
* kontextus
* feladat
* korlátok
* kimeneti formátum

### AI ügynök gyakorlat

#### Telepítés

Első körben a **freebuff** ügynököt fogjuk használni.
A telepítéshez ugyan kínál egy egyszerű utasítást,
de mi docker konténerben fogjuk futtatni, a biztonság kedvéért.
Konténer nélkül nem garantált, hogy nem lát ki a projekt könyvtárán kívül.

A Freebuff maga nem kínál homokozó (sandbox) mechanizmust.
A hivatalos biztonsági útmutató csak azt javasolja, hogy
"git verziókezelést használjon", "ne tegyen jelszavakat a
projektbe", "ellenőrizze a diffet".

Készítsünk egy run_freebuff.bat nevű állományt, amivel docker konténerben
futtatjuk az ügynököt.

_run_freebuff.bat_:

```cmd
docker run --rm -it ^
  -v "%CD%":/workspace ^
  -v freebuff-config:/root/.config/manicode ^
  -w /workspace ^
  node:22-bookworm-slim ^
  sh -c "apt update && apt install -y --no-install-recommends git ca-certificates && npm i -g freebuff && freebuff"
```

Ha Windowson a Docker-Desktop telepítve van, de nincs útvonalban
a docker parancs, keressük meg a telepítés helyét és írjuk be a teljes útvonalat.

A következő GitHub tárolóban további scripteket találunk, ami
Docker konténerben futtatja a freebuffot.

* [https://github.com/oktat/ai_sandbox.git](https://github.com/oktat/ai_sandbox.git)

A futtató scripteket érdemes betenni egy a fájlrendszerben valahova, de hívni mindig az
adott projekt gyökérkönyvtárából hívjuk.

Windows esetén például:

* C:\bin\run_freebuff.bat

A bin könyvtárat útvonalba is tehetjük, ha nincs útvonalban, akkor a hívás például:

```cmd
c:\bin\run_freebuff.bat
```

## 2. Biztonságos munkakörnyezet

A meglévő munkánk biztonsága érdekében érdemes betartani néhány szabályt:

* Külön git ágon dolgozzunk.
* A megfelelő állaptot tároljuk.
* Ha szükséges állítsuk vissza az utolsó működő állaptot.
* Használjuk diff-t.
* Használjuk a --sandbox kapcsolót, vagy futtassunk konténerben.

Éles .env fájlt nem adunk át az ügynöknek. Backend programozásnál,
általában van egy .env fájl, ami alapesetben csak fejlesztéshez
szükséges adatokat tartalmazza. Ha beüzemeljük az alkalmazást,
azt soha ne másoljuk a projekt könyvtárába, tartsuk külön,
olyan mappában, amit az ügynök nem lát.

### Biztonságios munkakörnyezet gyakorlat

Készítsünk Angular alkalmalzást, ami termékeket jelenít meg.

Szolgáltatás készítése. Figyeljük az ügynök munkáját.

Ugyanazt a munkafeladatot készítsük el három különböző prompttal.
Hasonlítsuk össze a kimenet minőségét.

## 3. Jó feladatleírás

A kontextus ne legyen túl nagy.

Első körben előbb tervet kérünk és csak utána kódot.
A házirendet érdemes az AGENTS.md fájlba írni, akár
magyar nyelven. Az elvégzendő feladatokat írjuk a
promptba.

* AGENTS.md - házirend
* prompt - napi megbízás

### Laravel fejlesztéshez példa

Laravel fejlesztéshez a projket gyökérkönyvtárban hozzunk létre egy
AGENTS.md nevű fájlt. Írjuk bele a "házirendet", azaz a szabályokat,
amiket megkövetelünk az ügynöktől.

```markdown
# AGENTS.md
## Szerep

- Junior backend fejlesztő társ (Laravel).

## Kontextus

- Egy Laravel projektben dolgozunk.
- PHP verzió: 8.4.x
- Laravel verzió: 13.x
- Adatbázis: jelenleg SQLite, de MariaDB-t is használunk.

## Korlátok

- Ne nyúlj a .env fájlhoz.
- Ne módosítsd a már lefutott/alap migrációkat, kivéve, ha feladat kifejezetten azt kéri.
- A migrációban tartsd meg a down() metódust.

## Kimeneti formátum

- 3-5 mondatos összefoglaló + a pontos fájlnevek, amelyek változtak.
```

A promptot írhatjuk Markdown, az ügynökök azt ismerik.
A következő prompt példák Markdownban íródtak. A Markdown
használata nem kötelező.

Ez megy a promptba:

```markdown
# Kontextus
- Van egy kezdeti még élesben nem futtatott migrációs fájl: database/migrations/*.tasks_table.php 

# Feladat
- Feladatokat (task) szerentnék tárolni: name (kötelező), description (opcionális), date (opcionális). Szerkeszd a migrációs fájlt.
- A táblában description nem kötelező mező.
```

Az első promtba csak tervet kérünk. Ha AI-nak van /plan vagy /ask módja azt is használhatjuk.

### Angualr fejlesztéshez példa

Angular a projekt generálása során eleve felkínálja AGENTS.md fájl létrehozást.
Ha ezt kértük, a következőket egszerűen másoljuk a fájl végére.

```markdown
# AGENTS.md
## Szerep
- Junior frontend fejlesztő társ (Angular).

## Kontextus
- Angular frontend projekt standalone komponensekkel és TypeScript `strict` móddal.

## Korlátok
- Ne telepíts új npm-csomagot, és ne módosítsd az `environment` fájlokat.
- Ne írj át más meglévő komponenseket vagy routing-szabályokat, kivéve ha a feladat kifejezetten kéri.
- Tartsd meg a TypeScript-típusokat (kerüld az `any` használatát).

## Kimeneti formátum
- 3–5 mondatos összefoglaló + a pontos fájlnevek, amelyek változtak.

```

A promptot itt is írhatjuk Markdownban.

```markdown
# Kontextus
- Van egy meglévő standalone komponens (`src/app/features/tasks/tasks.component.ts`), amely jelenleg egy fix mock listát jelenít meg.

# Feladat
- Bővítsd ki a `TasksComponent`-et üres lista állapottal („Nincs még feladat”) és egy „Újratöltés” gombbal, amely újrahívja a `TaskService.getTasks()` metódust. Szerkeszd a meglévő komponenst (ne hozz létre új modult).

```

Mint a Laravel mintánál itt is, első promtba csak tervet kérünk. Ha AI-nak van /plan vagy /ask módja azt is használhatjuk.

1 kör prompt:

```markdown
# Kontextus
- Van egy meglévő standalone komponens (`src/app/features/tasks/tasks.component.ts`).

# Feladat
- Csak rövid megvalósítási tervet és az érintett fájlok listáját add meg az üres lista állapothoz és az „Újratöltés” gombhoz.

# Korlátok
- Még ne módosíts egyetlen fájlt sem.

```

2 kör prompt:

```markdown
A terv rendben. Hajtsd végre a módosításokat a `src/app/features/tasks/tasks.component.ts` fájlban az `AGENTS.md` szabályai szerint.
```

### Lehetsége hibák

Ingyenes CLI AI-ügynököknél (mint a Devin-CLI vagy a Freebuff) a legtöbb elakadás nem a modell „butaságából” jön, hanem a hiányos határkijelölésből. Az alábbi rövid listában áttkikntjük
mit tehetünk a munkamenet elkerülése nélkül.

1 lehetőség:

* Tünet: Új migrációs hoz létre a meglévő szerkesztése helyett.
* Valószínű ok: Nem volt egyértelmű, hogy szerkesztésről van szó.
* Javítás: Töröld az új migrációt és csak a meglévőt szerkeszd.
* Megelőzés: Promptba: "ne hozz létre újat".

2 lehetőség:

* Tünet: Kitalál nem létező API-t vagy szervízmetódust.
* Valószínű ok: Nem látt a pontos nevet.
* Javítás: "Ne írj új HTTP-hívást, a meglévő **TaskService.getTasks()** metódust használd.
* Megelőzés: Mindig add meg a pontos osztály- és metódusnevet.

3 lehetőség:

* Tünet: Átír mellékfájlokat (routing, .env, environment)
* Valószínű ok: Túl tág mozgástér vagy hiányzó tiltás
* Javítás: "Állítsd vissza a git checkout segítségével a nem kért fájlokat; csak megadott fájl maradjon.
* Megelőzés: Rögzísd a tiltott fájlokat az AGENTS.md-ben.

4 lehetőség:

* Tünet: Új csomagot akar telepíteni
* Valószínű ok: Nem kapott "no new deps" korlátot.
* Javítás: "Ne futtass composer require vagy npm install parancsot; oldd meg beépített eszközzel".
* Megelőzés: Tedd be a korlátok közzé a csomagtelepítés tilalmát.

5 lehetőség:

* Tünet: Túl nagy diff/félreértett kérés.
* Valószínű ok: Túl sok elvárás egy körben.
* Javítás: "Állj le, mutasd a tervet 5 sorban, és csak TaskComponent üres állapotát csináld meg.
* Megelezőés: Első körben legyen előbb terv kérés, majd több prompt.

6 lehetőség:

* Tünet: any típus vagy down() metódus elhagyása
* Valószínű ok: Lazább generálási alapértelmezés
* Javítás: "Javítsd ki a TypeScript típusokat any nélkül, és állítsd vissza a migráció down() metódusát.
* Megelőzés: Tartsd ben az AGENTS.md-ben a strict/biztonsági szabályt.

Vészforgatókönyv:

* Ne vitatkozz a chatben. Csak javítsd.
* Szűkíts egyetlen tényre. Csak a konkrét tiltást és célfájlt nevezd meg.

### Diff-ellenőrző lista

* Csak a kért fájlok szerepelnek a git status/diff listában.
* Nem keletkezett felesleges új fájl.
* Tiltott fájlok érintetlenek (.env, environment, lockfájlok)
* Nincs váratlan csomagtelepítés (composer.json/package.json)

Backend:

* A migráció down() metódus megvan és visszavonható.
* Oszlopnevek, kötelező és nullable/dátum típus egyeznek.

Frontend:

* A Standalone komponens-szerkezet és névkonvenció megmaradt.
* Nincs any típus, és meglévő szolgáltatás metódus lett meghívva.

### Jó feladatleírás gyakorlat

Kereshető lista kérése, üres állapotjelöléssel.

## Angular UI fejlesztés

UI fejlesztése esetén az alábbi kéréseket érdemes megfontolni.

Téma:

* Világos (light) - tiszta nappali olvasáshoz, világos háttérrel
* Sötét (dark) - kontrasztos, sötét felületek, szemkímélő
* Nagy kontrasztú (high-contrast) - akadálymentesítésre, éles határvonalak

Hangulat esztétika:

* Minimál/letisztult - kevés díszítés, sok levegő, fókusz a tartalom.
* Modern/tech - finom árnyékok, határozott tipográfia, letisztult kártyák.
* Üzleti/vállalati - konzervatív, táblázat- és adatbarát, visszafogott színek.
* Játékos/barátságo - kerekebb sarkok, élénkebb kiemelések, mikrointerakciók.
* Szerkesztőségi (editorial) - újság/blog-jelleg, erősebb címsor-hierachia.
* Glassmorphin/soft UI - áttetsző vagy lágy domború felületek (könnyen olvashatatlanná válik)

Sűrűség és térköz:

* Kompakt (dense) - szűkebb padding, több sor a táblázatban, admin/dashboard jelleg.
* Kiegyensúlyozott (default) - átlagos térköz, általános webalkalmazás.
* Szellős (spacious) - nagyobb margók, kényelmes űrlap- és kártyaelrendezés.

Sarkok, szegélyek és mélység:

* Éles/szögletes - 0 vagy minimális lekerekítés
* Enyhén kerekített - tipikus UI alap (4-8 px).
* Pill/erősen kerekített - gomboknál, kártyáknál.
* Lapos (flat) - árnyékok nélkül, vékony 1px szegéllyel.
* Rétegzett/emelt - finom box-shadow rétegekkel.

Szín- és tipográfia-irány:

* Színséma: monokróm, semleges + 1 kiemelő szín, márkaszínes, státuszszínes (zöld/sárga/piros csak visszajelzséhez)
* Betűsítlus: sans-serif UI, monospace a kódokhoz, táblázatos számok.

A márkaszínes, ha egy cégnek van saját arculati színe.
A státszszínes azt jelenti, bizonyos színeket csak adott állapotok jelzésére tartunk fent.

* zöld: siker, sikeres mentés.
* sárga: figyelem, hamarosan lejáró időkorlát
* piros: hiba, sikertelen kérés, törlés
* kék/szürke: folyamatban, piszkozat, tájékoztató

Korlátok:

* Az ügynöknek mondjuk meg, hogy használja a meglévő megoldást (Bootstrap, SCSS, Angular Material)
* Ne telepítsen új UI könyvtárat.
* Ne írja felül a globális témákat, ha csak komponensről van szó.

Prompt minta:

```markdown
# Stílus
- Téma: világos (sötét mód-előkészítés nélkül)
- Hangulat: minimál, üzleti
- Sűrűség: kiegyensúlyozott
- Felületek: enyhén kerekített sarkok, lapos stílus (1px szegély, nincs erős árnyék)
- Korlát: csak a komponens saját stílusát szerkeszd, ne telepíts UI-csomagot.

```

Admin felülethez egysoros példa:

```txt
Stílus: világos, üzleti/minimál, kompakt, 
lapos 1px szegélyek 4px sarokkal, 
semleges + státuszszínek, tabular-nums.
```

A tabular-nums példa:

```css
.price-col, .countdown {
  font-variant-numeric: tabular-nums;
}

```

Hatása: Minden szám ugyanolyan széles.

Webshop felülethez egysoros példa:

```txt
Stílus: világos, modern/barátságos, 
kiegyensúlyozott, enyhén emelt kártyák 8px 
sarokkal, márkaszín + 1 kiemelő CTA.
```

Portfólió egysoros példa:

```txt
Stílus: sötét vagy szerkesztőségi, szellős, 
éles/minimál 0–2px keretek, monokróm + 
1 kiemelő, erős címsor-hierarchia.
```

Használat promptban példa:

```markdown
# Feladat
- Készítsd el a `TasksComponent` megjelenítését.

# Stílus
- Admin: világos, üzleti/minimál, kompakt, 
- lapos 1px szegélyek 4px sarokkal, 
- semleges + státuszszínek, tabular-nums.

# Korlátok
- Csak a komponens saját stílusát szerkeszd, ne telepíts UI-csomagot.
```

## Devin-CLI

Az alábbikaban példát látunk a Devin-CLI indítására különböző terminálokban, dockerben:

```bash
docker run --rm -it \
  -v "$(pwd)":/workspace \
  -v devin-config:/root/.config/devin \
  -w /workspace \
  devin-sandbox:latest
```

```cmd
docker run --rm -it ^
  -v "%CD%":/workspace ^
  -v devin-config:/root/.config/devin ^
  -w /workspace ^
  devin-sandbox:latest
```

```powershell
docker run --rm -it `
  -v ${PWD}:/workspace `
  -v devin-config:/root/.config/devin `
  -w /workspace `
  devin-sandbox:latest
```

## Mintaprojekt az ügynöknek

Az ügynököknek átadhatunk egy mintaprojektet is.
Mondjuk meg neki, hogy hol van a mintaprojekt, és
használja referenciaként.

```cmd
docker run --rm -it ^
  -v "%CD%":/workspace ^
  -v "C:\ut\a\mintarepohoz":/reference:ro ^
  -v freebuff-config:/root/.config/manicode ^
  -w /workspace ^
  node:22-bookworm-slim ^
  sh -c "apt update && apt install -y --no-install-recommends git ca-certificates && npm i -g freebuff && freebuff"
```

A docker scriptünkben a mintaprojektet a következő sor csatolja:

```txt
  -v "C:\ut\a\mintarepohoz":/reference:ro
```

A csatolás csak olvasható (read-only) módban történik.

A promptban vagy a AGENTS.md fájlban mondjuk meg az ügynöknek,
hogy a reference nevű könyvtárat használja, mintaprojektnek.
Mondjuk meg az ügynöknek, hogy ezt a könyvtárat nem írhatja.

## Deploy

A Deploy (telepítés, üzembehelyezés) során ügyeljünk arra, hogy
az éles .env fájlt nem másoljuk a projekt könyvtárba.

Tartsuk azt külön például egy deploy könyvtárban.
