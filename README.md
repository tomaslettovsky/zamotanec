# Zamotanec

Webová appka na pohybovou a lezeckou hru: losuje končetinu a k ní barvu, nebo typ chytu.

Kurzy venku · Tomáš Lettovský · [kurzyvenku.cz](https://kurzyvenku.cz)

## Herní režimy
- **Klasika**: losuje bez konce, změna klepnutím nebo časovačem 3–60 s, volitelná startovní pozice a odpočet
- **Výzva**: časovač se po každé změně zrychlí (Pohoda od 8 s, Ostrá od 15 s, Krutopřísná od 25 s, všechny až na 2 s), výsledek ukáže i výdrž, počítají se vydržené změny, osobní rekord zvlášť pro obtížnost, barvy/chyty a volné nohy
- **Parta**: 2–8 hráčů se střídá, appka si pamatuje pozici každého, kdo spadne, vypadává
- **Trénink**: kola lezení a pauzy podle času, v pauze přečte startovní pozici dalšího kola

## Funkce
- Losuje **barvy** (9, výchozí 4) nebo **chyty** (madlo, lišta, spoďák, oblina, stisk, bočák, dírka); u chytů a s „Jen ruce“ jen ruce
- Pravidla losu: stejná končetina nejvýš 2× po sobě, nikdy na položku, na které už je, déle čekající končetina má větší šanci
- Figurka (pohled zezadu) ukazuje, na čem je která končetina. Umístění chytů je jen ilustrační. Jde vypnout.
- Krok zpět (klepání a Parta), pauza zastaví a pak dopočítá zbytek intervalu
- Klepnutí s časovačem zopakuje poslední pokyn hlasem
- Ovládání klávesnicí nebo prezentérem: mezerník / šipka vpravo / PageDown = další, šipka vlevo / PageUp = zpět, Esc = konec
- Výzva odkazem: kamarád dostane stejné pokyny a skóre k překonání (vše je v odkazu, bez serveru)
- Parta: jméno hráče jde nahrát mikrofonem, hlas ho řekne před pokynem (uloženo jen v telefonu)
- Rozložení pro tablet, televizi a projektor na šířku
- Ikonka „i“ u každého nastavení otevře vysvětlení (texty v `INFO` v `index.html`)
- Moje výkony: odehrané hry, změny, čas ve hře a rekordy (uloženo jen v telefonu)
- Výsledek jde sdílet jako obrázek 1080×1920
- Hlas: nahrávky Tomáše (`audio/`), záloha systémová syntéza. Povzbuzování po 2–3 změnách, jde vypnout
- Když se pokyn s hláškou do intervalu nevejde, změna počká, až hlas domluví (i ve Výzvě)
- Nahrávky pokynů (`limb-*`, `color-*`, `hold-*`) jsou zrychlené 1,3× (ffmpeg `atempo`), hlášky v původní rychlosti
- Displej drží rozsvícený Screen Wake Lock API a záložní video
- Funguje offline a jde přidat na plochu

## Soubory
- `index.html`: celá appka (HTML, CSS, JS v jednom souboru)
- `manifest.webmanifest`, `img/`: ikony a nastavení pro plochu
- `audio/`: nahrávky (`limb-*`, `color-*`, `hold-*`, `cheer-*`; AAC, ořezané, srovnaná hlasitost). Nová hláška = nový soubor `cheer-N.m4a` + položka v `CHEERS` v `index.html` + řádek v `sw.js`.
- `sw.js`: offline mezipaměť. Při úpravě souborů zvýšit `VERSION`.

## Nasazení
GitHub Pages z větve `main`, složka `/ (root)`, vlastní doména https://zamotanec.kurzyvenku.cz (soubor `CNAME`, DNS záznam CNAME u Českého hostingu → `tomaslettovsky.github.io`).

## Poznámky
- Hlas (Web Speech API) v tichém režimu telefonu nehraje (ověřeno na iPhonu). Appka na to upozorňuje v nastavení.
