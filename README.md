# Speciální doučování Hradec Králové

Statický jednostránkový web pro Mgr. Alenu Förstlovou (pedagogická a speciálně
pedagogická péče, Hradec Králové a okolí). Věrná migrace původního WordPress
webu [specialni-doucovani-hk.cz](https://www.specialni-doucovani-hk.cz/) na
statické řešení bez databáze, administrace a WordPressu.

Postaveno na [Astro](https://astro.build) – žádný framework overhead,
žádné cookies, žádná analytika, žádný kontaktní formulář. Jediná závislost je
`astro`.

## Instalace

```bash
npm install
```

## Lokální spuštění

```bash
npm run dev
```

Web poběží na `http://localhost:4321`.

## Build

```bash
npm run build
```

Statický výstup se vygeneruje do složky `dist/`. Build lze zkontrolovat lokálně:

```bash
npm run preview
```

## Deploy na Vercel

1. Nahrát repozitář na GitHub (nebo jiný git provider).
2. Na [vercel.com](https://vercel.com) → **Add New Project** → vybrat repozitář.
3. Vercel automaticky rozpozná Astro (Framework Preset: Astro) – není třeba nic
   nastavovat, build command i output adresář se doplní automaticky.
4. Deploy proběhne automaticky při každém pushi do `main`.

## Napojení domény z Active24 na Vercel

Doména `specialni-doucovani-hk.cz` zůstává registrovaná u Active24, mění se
jen to, kam ukazuje (DNS), WordPress hosting se následně zruší.

1. **Nejdřív nasadit web na Vercel** (viz sekce výše) a ověřit, že běží na
   přidělené `*.vercel.app` adrese.
2. Ve Vercelu otevřít projekt → **Settings → Domains** → přidat obě domény:
   - `specialni-doucovani-hk.cz`
   - `www.specialni-doucovani-hk.cz`
3. Vercel po přidání zobrazí přesné DNS záznamy, které je potřeba nastavit
   (typicky `A` záznam na apex doménu a `CNAME` na `www`, hodnoty se mohou
   lišit – řídit se přesně tím, co ukáže Vercel v danou chvíli).
4. Přihlásit se do administrace domény na **Active24** → DNS záznamy dané
   domény → smazat/upravit stávající záznamy (které míří na WordPress hosting)
   a nastavit je podle hodnot z kroku 3.
5. Počkat na propsání DNS (může trvat od několika minut do ~24-48 hodin).
   Stav lze průběžně kontrolovat v sekci Domains ve Vercelu (zobrazí
   "Valid Configuration", až se DNS propíše).
6. Až bude nová doména funkční a ověřená (HTTPS certifikát vydá Vercel
   automaticky), teprve **poté zrušit původní WordPress hosting** u
   současného poskytovatele, aby web mezitím nevypadl.

## Struktura projektu

```
src/
  pages/
    index.astro     # celá stránka – obsah, styly, SEO, JSON-LD
public/
  images/
    hero.jpg         # hero obrázek (fallback)
    hero.webp        # hero obrázek (optimalizovaný, přednostní formát)
```
