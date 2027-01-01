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

Előbb tervet kérünk és csak utána kódot.

## Jó feladatleírás gyakorlat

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
