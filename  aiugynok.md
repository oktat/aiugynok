# AI ügynök használata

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

Első körben a freebuff ügynököt fogjuk használni.
A telepítéshez ugyan kínál egy egyszerű utasítást,
de mi docker konténerben fogjuk futtatni, a biztonság kedvéért.
Konténer nélkül nem garantált, hogy nem lát ki a projekt könyvtárán kívül.

A Freebuff maga nem kínál homokozó (sandbox) mechanizmust.

A hivatalos biztonsági útmutató csak azt javasolja, hogy 
"git verziókezelést használjon", "ne tegyen jelszavakat a 
projektbe", "ellenőrizze a diffet".


_run_freebuff.bat_:

```cmd
docker run --rm -it ^
  -v "%CD%":/workspace ^
  -v freebuff-config:/root/.config/manicode ^
  -w /workspace ^
  node:22-bookworm-slim ^
  sh -c "apt update && apt install -y --no-install-recommends git ca-certificates && npm i -g freebuff && freebuff"
```

A következő GitHub tárolóban találunk néhány scriptet, ami
Docker konténerben futtatja a freebuffot.

* [https://github.com/oktat/ai_sandbox.git](https://github.com/oktat/ai_sandbox.git)

## 2. Biztonságos munkakörnyezet

* Külön git ágon dolgozzunk.
* A megfelelő állaptot tároljuk.
* Ha szükséges állítsuk vissza az utolsó működő állaptot.
* Használjuk diff-t.
* Használjuk a --sandbox kapcsolót, vagy futtassunk konténerben.

```bash
--sandbox
```

Éles .env fájlt nem adunk át.

### Biztonságios munkakörnyezet gyakorlat

Készítsünk Angular alkalmalzást, ami termékeket jelenít meg.

Szolgáltatás készítése. Figyeljük az ügynök munkáját.

Ugyanazt a munkafeladatot készítsük el három különböző prompttal.
Hasonlítsuk össze a kimenet minőségét.

Angular komponens készítése, Git használattal.

## 3. Jó feladatleírás

A kontextus ne legyen túl nagy.

Első körben előbb tervet kérünk és csak utána kódot.

* AGENTS.md - házirend
* prompt - napi megbízás

### Laravel fejlesztéshez példa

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

```markdown
# Kontextus
- Van egy meglévő standalone komponens (`src/app/features/tasks/tasks.component.ts`), amely jelenleg egy fix mock listát jelenít meg.

# Feladat
- Bővítsd ki a `TasksComponent`-et üres lista állapottal („Nincs még feladat”) és egy „Újratöltés” gombbal, amely újrahívja a `TaskService.getTasks()` metódust. Szerkeszd a meglévő komponenst (ne hozz létre új modult).

```

Mint a Laravele mintánál itt is, első promtba csak tervet kérünk. Ha AI-nak van /plan vagy /ask módja azt is használhatjuk.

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

Ingyenes CLI AI-ügynököknél (mint a Devin-CLI vagy a Freebuff) a legtöbb órai elakadás nem a modell „butaságából” jön, hanem a hiányos határkijelölésből. Az alábbi rövid katalógus gyorsan visszatereli az ügynököt a helyes útra anélkül, hogy újraindítanád a munkamenetet.

1 lehetőség:

* Tünet: Új migrációs hoz létre a meglévő szerkesztése helyett.
* Valószínű ok: Nem volt egyértelmű, hogy szerkesztésről van szó.
* Javítás: Töröld az új migrációt és csak a meglévőt szerkeszd.
* Megelőzés: Promptba: "ne hozz létre újat".

2 lehetőség:

* Tünet: Kitalál nem létező API-t vagy szervízmetódust.
* Valószínű ok: Nem látt a pontos nevet.
* Javítás: "Ne írj új HTTP-hívást, a meglévő ''TaskService.getTasks() metódust használd.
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

Stílus kérés.

## Devin-CLI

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

## Deploy

A Deploy (telepítés, üzembehelyezés) során ügyeljünk arra, hogy
az éles .env fájlt nem másoljuk a projekt könyvtárba.

Tartsuk azt külön például egy deploy könyvtárban.
