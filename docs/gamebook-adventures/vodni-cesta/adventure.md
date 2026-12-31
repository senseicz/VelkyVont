# Dobrodružství: Vodní cesta

Tento dokument slouží jako hlavní architektonický a narativní design dokument gamebookového dobrodružství **Vodní cesta** (`velky-vont-vodni-cesta`). Doplňuje obecný kánon světa v `world.md` a určuje pravidla, topologii, přístupové body, osu příběhu, uzlovou strukturu a herní mechaniky.

---

## 0. Terminologie

Pro dokumenty i rozhovory platí jednotné pojmy. Klíče uzlů v JSON zůstávají jediným technicky ověřeným označením, ostatní pojmy jsou konvence.

| Pojem | Význam |
|---|---|
| **Prolog** | Vše od titulní stránky (`intro`) až do okamžiku, kdy Jarek pozná, že jde o plavební kanál. Zahrnuje „nechat to být“ a konec *Běžný chlapec*, pokus bez výbavy, obstarání výbavy a první mini-výpravu z Cizího dvora (`k1-1` až `k1-3`). Návrh: jeho závěr tvoří i `k1-4` a `k1-5` (zával pod Rozdělovací, založení mapy), protože tím se poprvé otevře rozcestník. |
| **Kapitola** | Dějový celek po prologu, který vede k jednomu novému objevu nebo povrchovému bodu. Obvykle odpovídá jednomu úseku. Číslování a obsah dalších kapitol se určí při psaní. **Kapitola 1 = Úsek 3** (Cizí dvůr po Starou náplavku, s Emou), Jarek je v ní sám (viz § 3b). |
| **Úsek** | Topologický díl kanálu (Úsek 1–6). Jen geografie, ne pořadí hraní. |
| **Bod** | Přístupový bod z povrchu (Bod 1–7). Čísla odpovídají pořadí, v jakém je Jarek na mapě objeví, ne pořadí od řeky po proudu. |
| **Soubor** | Technické dělení JSON (`chapters/01-…json`). Nikdy se mu neříká „kapitola“. |
| **Uzel** | Jedna obrazovka hry, identifikovaná klíčem. |

Předpony uzlů: `k0-`, `k1-`, `nic-`, `kino`, `rozcestnik*`, `vstup-po-temu`, `pokoj-po-pokusu` patří prologu. `start`, `ema` a `u3-` patří kapitole 1. Kapitoly 2 až 6 mají `c2-` až `c6-`. Starý obsah s předponami `k8-` a `k9-` (Horní zdymadlo a Vtok z původní verze) byl nahrazen kapitolou 6 a je smazaný (zůstává v historii gitu). Čísla v předponách `k` nemají s čísly úseků ani kapitol nic společného.

### Přehled kapitol

Pořadí je dané příběhem (kapitola odemyká další), uvnitř kapitoly je hra nelineární. Koncepty jsou v samostatných souborech. Role vychází z § 3b.

| Kapitola | Úsek a body | Role | Stav a soubor | Uzlů |
|---|---|---|---|---|
| Prolog | titulní stránka až objev kanálu (včetně `k1-4` a `k1-5`) | sólo | napsáno (`00-prolog`) | 32 |
| 1 | Úsek 3: Cizí dvůr po Starou náplavku (Bod 2), Ema | sólo | napsáno (`01-kapitola-01`) | 14 |
| 2 | Úsek 4: Cechovní síň, Bod 3, zatopená propust | sólo | napsáno (`02-kapitola-02`), koncept `kapitola-02-koncept.md` | 72 |
| 3 | Úsek 6: Splav a hraniční potok, Bod 4 a Bod 5 | spolu | napsáno (`03-kapitola-03`), koncept `kapitola-03-koncept.md` | 65 |
| 4 | Úsek 5: Dolní zdymadlo, Kotly, muž v kabátě, epizoda Vetešník | sólo | napsáno (`04-kapitola-04`), koncept `kapitola-04-koncept.md` | 76 |
| 5 | Úsek 2: pod Rozdělovací třídou, Bod 6 | spolu | napsáno (`05-kapitola-05`), koncept `kapitola-05-koncept.md` | 70 |
| 6 | Úsek 1: Horní zdymadlo a Vpusť u řeky, Bod 7 | spolu | napsáno (`06-kapitola-06`), koncept `kapitola-06-koncept.md` | 65 |

**Stav:** všech šest kapitol i bilance jsou napsané a napojené. Zbývá jen průchod hrou v prohlížeči a z něj vyplývající opravy (viz § 10).

Řetěz odemykání: Prolog, 1, 2, 3, 4, 5, 6, bilance. Epizoda Vetešník je dostupná kdykoli po poznání jeho existence (`k1-rozhovor` nebo `ema`). Před objevením Dolního zdymadla (`c3-dok-zdymadlo`) má jen obecnou podobu – Jarek se ptá na staré věci z kanálu; otázka na ovládání zdymadla se objeví až po jeho objevení (nebo v kapitole 4).

---

## 1. Premisa a hrdina

### Kdo je Jarek
- **Věk:** 14 let.
- **Původ a bydliště:** Narodil se a žije ve Stínadlech. V jeho ulici vyrůstá málo dětí, proto dochází do školy za Rozdělovací třídu do novější zástavby. Patří ke generaci, která zažila odchod starších Vontů a přerušení kontinuity vědění.
- **Dovednosti a limity:** Chodí na plavecké hodiny a umí plavat. Z plovárny však zná jen klidnou, teplou a osvětlenou vodu – ne temný, ledový, stísněný kanál s kluzkými kamennými stěnami a neznámým dnem.
- **Cíl hrdiny:** Nechce se stát Velkým Vontem ani spasit Stínadla. Má klukovskou touhu a posedlost **zmapovat věc, na kterou se zapomnělo** – zjistit, kudy voda pod městem teče, kde se větví a kam odtéká.
- **Překážky a obavy:** Rodiče berou kanál jako běžnou součást života a nezakazují mu přibližovat se k vodě. Varují před skutečným nebezpečím (kluzké schody, hluboká studená voda, nikdo tam nehlídá). Otec navíc pracuje v Kotlech na směny. Pokud se něco stane, budou dohlížet přísněji a sešit s mapou ti mohou zabavit. Tma, chlad, strach z výšek a stísněných prostor jsou reálné limity.

### Mantinely příběhu
- Žádná magie, nadpřirozeno ani fantastické stroje.
- Žádná digitální technologie, telefony ani moderní vybavení.
- Žádné zbraně, smrt ani nevratná zranění. Pád do vody znamená mokré šaty, prochladnutí, ohrožení výbavy a nutnost ústupu.
- Dospělí se nepřemáhají silou – využívá se jejich nepozornosti, vyjednává se s nimi, nebo se jim vyhýbá.

---

## 2. Topologie vodní cesty a přístupové body

Fyzická trasa kanálu je fixní městská tepna. Kanál je v celém profilu naplněn vodou a protéká velmi pomalu (hladina působí téměř stojatě, hučí pouze splav na dolním konci a komory zdymadel při napouštění).

Voda nestéká pouze jedním uzavřeným tunelem – střídají se klenuté úseky pod domy, otevřená koryta mezi štíty a podzemní síně. 

Zásadním designovým pravidlem je, že **každý dokončený úsek končí novým výstupem na povrch**. Jakmile Jarek úsek jednou zdolá, získá trvalý přístupový bod z ulice a pro další výpravy už nemusí zdlouhavě procházet dříve probádané podzemí.

```
                       [BÍLÉ DOMY / ŘEKA]
                               │
       ═══════════════════════════════════════════════════════════════
       (Bod 7) Vtok pod nábřežím u řeky (přístup z nábřeží)
            │  [Úsek 1: Vnější přívod a Horní zdymadlo]
       (Bod 6) Šachta u Rozdělovací třídy (přístup z hraničního pásma)
            │  [Úsek 2: Klenba pod hranicí čtvrtí]
       ═══════════════════════════════════════════════════════════════
                   [STÍNADLA - HLAVNÍ DĚJISTVÍ]
       ═══════════════════════════════════════════════════════════════
       (Bod 1) Cizí dvůr Novákových (výchozí bod – přístup přes plot)
            │  [Úsek 3: Obytné podzemí & otevřený úsek bez říms]
       (Bod 2) Stará náplavka u Dvora Sedmi klik (žulové schody na dvůr)
            │  [Úsek 4: Cechovní síň & Soutok pod Barvířským náměstím]
       (Bod 3) Poklop u studny na Barvířském náměstíčku (kamenná šachta)
            │  [Úsek 5: Kanál do Kotlů & Dolní zdymadlo]
       (Bod 5) Dok Staré slévárny v Kotlech (uhelná rampa / uhelný sklep)
            │  [Úsek 6: Odtokový kanál ze Stínadel]
       ═══════════════════════════════════════════════════════════════
       (Bod 4) Výtokový splav (volný přístup z louky u potoka)
                               │
                       [HRANIČNÍ POTOK ──▶ ŘEKA MIMO MĚSTO]
```

### Seznam povrchových přístupových bodů

| Bod | Název bodu | Typ vstupu z povrchu | Odemčení v příběhu |
|---|---|---|---|
| **Bod 7** | **Vtok u řeky** | Sestup z nábřeží pod převislé vrby | Kapitola 6 (Vpusť u řeky). |
| **Bod 6** | **Šachta u Rozdělovací** | Servisní průlez u tramvajové trati | Kapitola 5 (pod Rozdělovací třídou). |
| **Bod 1** | **Cizí dvůr Novákových** | Přelezení plotu vedle Jarkova domu | K dispozici od začátku hry (K1). |
| **Bod 2** | **Stará náplavka (Dvůr Sedmi klik)** | Dřevěná vrátka a žulové schody do vody | Kapitola 1 (otevřený úsek bez říms). Volba v rozcestníku se objeví po `u3-navrat`. |
| **Bod 3** | **Barvířské náměstíčko** | Litinový poklop vedle vyschlé studny | Kapitola 2 (soutok v Cechovní síni). |
| **Bod 5** | **Stará slévárna v Kotlech** | Železný žebřík z uhelné rampy do zatopeného doku | Kapitola 3 (dok z druhé strany, od splavu). Kapitola 4 pak propojí Bod 5 se zdymadlem. |
| **Bod 4** | **Výtokový splav** | Volně přístupná louka a břeh u hraničního potoka | Kapitola 3 (od splavu proti proudu). |

---

## 3. Herní smyčka: Večerní rozcestník a mapa

Hra se neodehrává v jednom nepřetržitém zátahu. Každá výprava představuje jeden odpolední či podvečerní průzkum.

1. **Výprava:** Hráč zvolí z rozcestníku známý **přístupový bod** a **směr** (po proudu / proti proudu).
2. **Výsledek výpravy:**
   - *Úspěch:* Překonání překážek daného úseku, nalezení a odemčení nového povrchového bodu, zakreslení úseku do mapy a bezpečný návrat ulicemi domů.
   - *Předčasný ústup:* Vyčerpání baterie, namočení výbavy, ztráta odvahy v úzkém prostoru nebo vyrušení dospělými. Jarek ustupuje zpět na známý výchozí bod. Den se nezapočte, ale neznamená konec hry – hráč to může zkusit znovu s jinou taktikou.
3. **Plánování u stolu:**
   - Jarek sedí v pokoji nad sešitem.
   - Každý nově odemčený povrchový bod dává možnost vstoupit přímo do něj, aniž by musel znovu procházet předchozí úseky.

```mermaid
graph TD
    Intro[Prolog: Okno a cizí dvůr] --> ChoiceBoy{Rozhodnutí}
    ChoiceBoy -->|Vzdát to, 3x| CommonBoy[Konec: Běžný chlapec]
    ChoiceBoy -->|Jít k vodě bez výbavy| NoGear[Pokus bez výbavy, poučení]
    NoGear --> K0
    ChoiceBoy -->|Obstarat výbavu| K0[K0: Lampa, baterie, provaz, křída]
    K0 --> K1[K1: První vstup, objev plavebního kanálu]
    K1 --> Hub[Večerní rozcestník u mapy]

    Hub --> Kap1[Kap. 1, sólo: Úsek 3, otevřený úsek, Ema, Bod 2]
    Kap1 --> Hub
    Hub --> Kap2[Kap. 2, sólo: Cechovní síň, Bod 3, zatopená propust]
    Kap2 --> Kap3[Kap. 3, spolu: od splavu proti proudu, Bod 4 a Bod 5]
    Kap3 --> Kap4[Kap. 4, sólo o víkendu: Kotly, Dolní zdymadlo]
    Hub -.->|po k1-rozhovor / ema / c3-dok-napoveda| Vet[Epizoda Vetešník v Lampářské]
    Kap4 --> Kap5[Kap. 5, spolu: pod Rozdělovací, Bod 6]
    Kap5 --> Kap6[Kap. 6, spolu: Horní zdymadlo, Vpusť, Bod 7]
    Kap6 --> Bilance[Bilance a konce příběhu]
```

Plná čára je napsáno, čárkovaná plánováno (epizoda Vetešník je dostupná z rozcestníku). Pořadí kapitol 2 až 6 určuje příběh (kapitola odemyká další), uvnitř kapitoly je hra nelineární.

---

## 3a.```

---

## 3a. Čas a dny

Dobrodružství **není ukotveno v dějinách** (žádné století, desetiletí ani rok), ale **uvnitř příběhu čas platí**. Hra má kalendář dnů, školní týden a denní dobu. Autor i text musí vždy vědět, kolikátý je den a kolik je hodin.

### Základní pravidla
1. **Jedna výprava = jedno odpoledne nebo podvečer.** Jarek chodí do školy, takže výpravy začínají po vyučování a končí před setměním (rodiče, tma, svítilna).
2. **Noc je výjimka.** Noční vstup do cizího dvora nebo do podzemí je vědomé porušení zákazu rodičů a mívá následky (viz `zakaz-konec`, `pripraven-sam`). Texty smějí noční výpravy popisovat jen tehdy, když je Jarek skutečně volí.
3. **Neúspěch sám den neukončuje.** Pád do vody (`k1-sklouznuti`) znamená návrat domů a pokračování **až druhý den** (`k1-druhy-den`). Předčasný ústup naopak „den nezapočte“ (viz § 3): hráč se vrací na rozcestník bez zápisu do mapy a bez uzavřeného úseku.
4. **Dny mají pořadí, ne číslo.** Runtime nepočítá dny. Pořadí zajišťuje graf a odlišné texty (`k1-druhy-den`, večerní návrat, ráno). Pokud text zmiňuje „včera“, „zítra“ nebo „příští týden“, musí to být konzistentní s tím, co hráč mohl udělat, a nesmí tvrdit něco, co hra nezaručuje (například že hráč už vyslechl rozhovor).
5. **Přirozené časové kotvy** (využívat, neodporovat jim):
   - škola dopoledne, Lukáš a baterie po vyučování, dluh vrátit „před příštím vyučováním“,
   - paní Havlíčková: dluh „příští neděli večer“ (Provaznická),
   - otec pracuje na směny v Kotlech, noční směna = dům bez otce,
   - Dvůr Sedmi klik: brána bývá odemčená do desíti večer,
   - tramvaje a Rozdělovací třída: světlo a viditelnost, zákaz přecházet za světla platí jen pro stínadelské tradice,
   - svítilna a baterie: čas výpravy je omezený, dojde-li světlo, výprava končí.
6. **Smyčka rozcestníku** je vždy „večer u mapy“. Mezi dvěma výpravami uplynul nejméně jeden den. Dluhy a sliby (provaz, baterie, bedna pro Vetešníka) se proto počítají ve dnech a týdnech, ne v minutách.
7. **Spotřební výbava** (baterie) se dá doplnit druhý den ve školním kabinetu (v prologu se píše, že jich tam je mnoho). Ztráta baterie je tedy zdržení, ne konec.

### Co z toho plyne pro psaní
- Každý nový úsek začíná odpoledne a končí návratem před setměním (nebo odůvodněným pozdním příchodem).
- Texty nepoužívají „dnes večer“ tam, kde mohl hráč přijít kdykoli.
- Slib „zítra / příští týden“ musí mít v grafu místo, kde se dá splnit nebo porušit, jinak ho nepíšeme.
- Čas nesmí být zkratkou k vyřešení hádanky: hodiny na zdymadle stojí, hladina se mění po dešti, ne podle hodin.

---

## 3b. Lukáš: kdy je Jarek sám a kdy spolu

### Pravidla
1. **Lukáš a Jarek jsou obyčejní kamarádi.** Žádné skryté záměry, žádné napětí, žádná zvláštnost. Lukáš pomáhá z vlastní vůle (viz `world.md`), ale nenahrazuje hrdinu a nevyřeší hádanku.
2. **Kapitola je buď sólo, nebo s Lukášem. Určuje to příběh předem, ne hráč.** Hráč si nevybírá, jestli Lukáše vezme. Jarek o výpravě ví, kdo půjde.
3. **Důvod nepřítomnosti je vždy konkrétní, všední a patří do dne.** Ve škole a doma má Lukáš vlastní život: atletické závody, návštěva příbuzných s rodiči, učení před písemkou, rodinná povinnost. Důvod nesmí být o kamarádství ani o strachu.
4. **Text vysvětlení patří na začátek kapitoly.** Jarek se s Lukášem domluví dopředu nebo to ví ze školy, takže nepřítomnost není překvapení.
5. **Čas (viz § 3a):** Lukáš je dostupný po škole. S ním se jde na odpolední výpravu, a když je Jarek pozdě, výprava nebo její část odpadá.
6. **Svědectví Lukáše (`svědctvi-lukase`) se získává jen v kapitole, kde spolu byli.** Rozhovor ve škole (`k3`) ho sám nedává, protože slib bez společného zážitku je prázdný.
7. **Role v kapitole spolu:** pomocník a oporní bod (hlídá, drží lano, přináší věc, zná povrch za Rozdělovací). Hádanky zdymadel a poznávání trasy řeší Jarek.

### Rozdělení kapitol (potvrzeno, kapitoly 1 až 4 jsou napsané)

Pořadí ve hře je dáno rozcestníkem, ne tímto seznamem. Rozdělení platí pro každou kapitolu bez ohledu na to, kdy ji hráč odehraje.

| Kapitola | Úsek | Sólo / spolu | Proč a jak se to vysvětlí |
|---|---|---|---|
| Prolog | | sólo | Lukáš je jen ve škole (baterie). Hráč o kanálu ještě neví. |
| **1** | Úsek 3: Cizí dvůr, otevřený úsek, Stará náplavka, Ema | **sólo** | Rozhodnuto. Lukáš má atletické závody. Ema je tu pomocnice. |
| 2 | Úsek 4: Cechovní síň, Barvířské náměstíčko | sólo | Stínadla do hloubky. Lukáš se musí učit do školy. Končí výstupem na povrch (Bod 3), ale dál po proudu cesta nevede (viz níže). |
| **3** | Úsek 6: Splav a hraniční potok, od konce kanálu proti proudu | **spolu** | **Prohozeno s Kotly.** Za městem, v polích. Lukášův svět, lehká výprava, první společná. Tady získá Lukáš roli a Jarek svědectví. Odemkne ji společná úvaha po kapitole 2. |
| **4** | Úsek 5: Dolní zdymadlo, Kotly, muž v kabátě | sólo | Muž „nechce cizí dospělé“ a ani další kluky. Lukáš jede s rodiči za příbuznými. Začíná od Bodu 5 (uhelná rampa v Kotlech), který se odemkl v kapitole 3. |
| 5 | Úsek 2: pod Rozdělovací, Bod 6 | **spolu** | Lukáš stojí u šachty u tramvaje a drží druhý konec lana. |
| 6 | Úsek 1: Horní zdymadlo a Vpusť u řeky | **spolu** | Nábřeží a řeka jsou Lukášova strana. Finále kruhu. |

### Pořadí a odemykání kapitol 2 až 4

```
Kap. 2 (Cechovní síň, sólo) ── výstup Bod 3, dál po proudu NELZE
   │
   ▼  Jarek to řekne Lukášovi; společně usoudí: kanál musí někde končit
      a voda musí někudy vytékat
   ▼
Kap. 3 (Splav, spolu) ── od konce kanálu proti proudu; odemkne Bod 4 a Bod 5
   │
   ▼  Bod 5 (uhelná rampa v Kotlech) je výchozí bod pro
Kap. 4 (Dolní zdymadlo a Kotly, sólo) ── Úsek 5 se prochází od Bodu 5 proti proudu
```

- **Proč nejde pokračovat po proudu z kapitoly 2.** Návrh: pod Cechovní síní kanál klesá do zcela zatopené propusti (viz `world.md`: „propusti a zatopené chodby jsou pod vodou celé“). Jarek tudy nepronikne. Důvod musí být fyzický a přesvědčivý, ne zákaz.
- **Úvaha s Lukášem** je logická, ne informační: neví víc než Jarek, jen položí otázku, kterou Jarek přehlédl („Když voda do kanálu vtéká, musí i někde odtékat“). Lukáš tím pomáhá jako kamarád, bez zvláštních znalostí.
- **Hádanka Dolního zdymadla** (zavřít dolní vrata, napustit komoru, pak horní závora) se hodí na průchod **proti proudu**, tedy z Bodu 5. Pořadí kroků z lístku od Vetešníka tak sedí bez úprav.
- **Bod 5 a Bod 4** se odemykají už v kapitole 3. Kapitola 4 tedy odemyká propojení Bodu 5 s Bodem 3 (otevřené zdymadlo a obejitá zatopená propust), ne nový povrchový bod.

### Stav důsledků (vše z původního seznamu je vyřízeno nebo přesunuto do konceptů)
- Splav a Úsek 5 jsou přepsané jako kapitoly 3 a 4 (`03-kapitola-03`, `04-kapitola-04`), od konce kanálu proti proudu.
- Škola a Lukáš (`k3-*`) jsou začátek kapitoly 3 (`c3-uvod`). `svědctvi-lukase` se uděluje v `c3-zaver-svedectvi`.
- Rozcestník: volba ke splavu se odemkne po `c2-zaver`, volba do Kotlů po `c3-zaver`.
- Mechanika společného postupu (Jarek + Lukáš: lano, klepání na rouru, zdymadlo) je navržená v `kapitola-05-koncept.md` a `kapitola-06-koncept.md`.
- Otevřené: `konec-lukas` je podmíněný `svědctvi-lukase`, které hráč nově získá už v kapitole 3. Bilance se tomu přizpůsobí při přepisu (viz `kapitola-06-koncept.md`).

---

## 4. Osa příběhu a detail úseků

### Fáze 0: Prolog a volba „Běžný chlapec“
- **Scéna:** Jarek sleduje z okna cizí dvůr Novákových. Voda se tiše leskne, hladina lehce stoupá a klesá. Rodiče na otázky odpovídají spíš pokrčením ramen („voda ve sklepě, na kluzké schody dej pozor“).
- **Větev „Běžný chlapec“:** Hráč má hned na startu třikrát po sobě možnost říct si, že je to hloupost, nestojí to za malér a raději půjde do kina nebo zůstane u školních úkolů. Tři po sobě jdoucí volby vedou k bezpečnému zakončení *Běžný chlapec*.

### Fáze 1: Průnik do Cizího dvora bez výbavy (Poučení)
- Jarek odpoledne (ještě za světla, po škole) přeleze plot do Cizího dvora (Bod 1) k dřevěnému schodu u vody.
- Zkusí nahlédnout do klenutého ústí tunelu.
- **Okamžité vystřízlivění:** Voda je hluboká, kamenná římsa se ve tmě po dvou krocích ztrácí, panuje absolutní černá tma, ze stropu kape a každé šplouchnutí dělá rámus. Bez světla, provazu a značkování hrozí pád, utopení svítilny a prozrazení.
- **Výsledek:** Jarek se dobrovolně vrací do pokoje (`pokoj-po-pokusu`). Pochopí, že do podzemí smí vstoupit až s kompletní výbavou.
- **Mechanické zamezení opakování:** Po absolvování tohoto pokusu se v pokoji již volba „jít bez výbavy“ nenabízí (hráč má na výběr pouze obstarat výbavu v K0, jít s výbavou, nebo to vzdát). Volba v úvodním rozcestníku má `hideAfterAny: ["vstup-po-temu"]`, takže po pokusu zmizí i tehdy, když hráč výbavu zatím nemá. Obstarávací volby v rozcestníku, pokoji a uzlu `nic-1` mají `lockedIfAllOwned: ["lampa", "baterie", "provaz", "kreda"]`, takže zmizí až s kompletní výbavou.

### Fáze 2: K0 – Obstarání výbavy
Hráč musí zkompletovat 4 klíčové předměty z různých částí města přes lidi a malé protislužby:
1. **Lampa (malá černá svítilna):** Doma v šuplíku (je třeba drátkem opravit ulomený vypínač).
2. **Náhradní baterie:** U Lukáše ve škole za Rozdělovací třídou (výměna za slib a důvěru).
3. **Provaz:** V Provaznické (krátký úkol či vyjednávání s místní partou).
4. **Modrá křída:** V Kotlách (získání křídy odolné proti vlhku).

### Fáze 3: K1 – První výprava z Cizího dvora (Objev účelu kanálu)
- **Vstup a volitelná stopa na dvoře:**
  - Jarek přeleze plot Novákových (Bod 1) s kompletní výbavou.
  - V zadní kůlně se svítí a mluví tam dva dospělí.
  - **Volitelný krok (`k1-rozhovor`):** Jarek se může přikrčit za sudem na dešťovou vodu a vyslechnout rozhovor souseda Nováka s Vetešníkem z Lampářské ulice. Novák chce vyhodit staré železo vylovené ze dna kanálu, ale Vetešník ho přesvědčí, aby mu věci nechal: *„To jsou díly ze zdymadel, staré plavební řády... lidé zapomněli, jak se komory ovládaly, ale v mém krámu se to neztratí.“*
  - **Mechanický důsledek:** Pouze pokud hráč tento rozhovor vyslechne (nebo se o Vetešníkovi dozví později od Emy), odemkne se v rozcestníku volba pro návštěvu Vetešníka v Lampářské (`c4-vet-1`). Bez této stopy Jarek o Vetešníkovi neví a volba se v rozcestníku nenabízí.
- **Sestup k vodě a objev:**
  - Jarek sestoupí k dřevěnému schodu u vody a rozsvítí svítilnu. Vytáhne klubko provazu z Provaznické a uváže ho k zábradlí schodu jako vodicí lano pro bezpečný krok na kluzkou římsu.
  - Všímá si pomalého posunu listí zprava doleva a vydává se **proti proudu**.
  - **První hod kostkou (`k1-1b`):** jediná cesta dovnitř vede po kluzké římse. Brodění jako volba odpadá, protože kanál je hluboký a studený (viz world.md). Hod 1–2 = Jarek sklouzne (`k1-sklouznuti`): provaz ho jistí, ale je po pás mokrý, hluk se rozlehne pod klenbou a vrací se domů. Prolog pak pokračuje **druhý den** (`k1-druhy-den`) znovu od `k1-1b`. Pokud ještě neslyšel rozhovor Nováka s Vetešníkem, druhý den dostane druhou šanci (`hideAfterAny: k1-rozhovor`). Hod 3–6 = pokračuje do `k1-2b`. Selhání je učebnice pravidel: náhoda znamená mokro a zpoždění, ne konec.
  - Zjišťuje, že nejde o splaškovou stoku, ale o stará technická díla:
    - Zrezavělé vyvazovací litinové kruhy pro lodní lana zapuštěné v pískovcových kvádrech.
    - Očazené a okované dřevěné odrazníky chránící stěny před nárazy lodních boků.
    - Kamennou desku s vytesaným znakem plavební správy (tři vlnovky) a nápisem *PLAVEBNÍ KANÁL MĚSTSKÝ*.
- **Závěr:** Jarkovi dochází pravda: **Tohle je starý plavební kanál!**
- Výprava proti proudu naráží na zřícené fošny a zával pod klenbou (ze shora duní tramvaj na Rozdělovací třídě). Jarek udělá modrou křídou svou první značku a dobrovolně se vrací do pokoje.
- **Založení mapy:** V pokoji vytahuje čistý sešit, zakresluje Bod 1 (Cizí dvůr) a úsek proti proudu (`grant: mapa`). Teprve nyní se poprvé otevírá **večerní rozcestník u mapy**.

---

### Fáze 4: Stínadelské úseky po proudu

#### Úsek 3 (Kapitola 1, sólo): Od Cizího dvora ke Staré náplavce (Obytné podzemí & otevřený úsek)
- **Vstup:** Bod 1 (Cizí dvůr Novákových, směr po proudu).
- **Trasa:** Kanál vede pod základy obytných domů. Z klenby vedou staré shozy na popel a světlíky; je slyšet běžný život nájemníků, vrzání pumpy na Ostružnickém dvoře a kroky na pavlačích. Pohyb musí být naprosto tichý.
- **Nález ztrouchnivělé pramice:** V klenutém bočním přístavním výklenku Jarek objeví uvázanou starou pramici s plochým dnem. Dřevo je zčernalé a ztrouchnivělé, na dně stojí kalná louže a leží tam odrazové dřevěné bidlo.
- **Překážka – otevřený úsek bez říms:**
  - Kanál na několik desítek metrů vychází na denní světlo v úzké skalní/kamenné štěrbině mezi slepými štíty uličky Za Prádelnou.
  - Nahoře na ulici je jen rezavé zábradlí. Zde **zcela končí suchá římsa či patka** – stěny padají kolmo do černé hluboké vody.
  - **Volba překonání:**
    1. *Použití ztrouchnivělé pramice:* Jarek odváže vrak lodi a odpichuje se bidlem. Obrovské napětí – dřevo sténá a praská, škvírami se tlačí voda. **Hod kostkou:** 3–6 loď dojede ke břehu a drží jeho, sešit i svítilnu v suchu; 1–2 se dno prolomí kousek před břehem a Jarek musí doplavat.
    2. *Traverz s provazem podél kramlí:* Šplhání podél kolmé stěny s využitím starých kovaných kramlí a zajištěním provazem. Fyzicky náročné na sílu paží a odvahu nad hloubkou.
  - *Neúspěch / pád:* Znamená okamžité promáčení, ledovou vodu a zoufalý boj o záchranu svítilny a mapy při doplavání ke schodům.
- **Cíl výpravy:** Nález šesti žulových schodů stoupajících z vody na **Starou náplavku (Bod 2)** u Dvora Sedmi klik.
- **Odemčení:** Jarek zevnitř uvolní závoru dřevěných vrátek a setká se s Emou „Špunt“. Ema mu ukáže tajnou západku vrátek a otevře mu bezpečný průchod do stínadelských ulic. Bod 2 je zakreslen na mapě a v rozcestníku se objeví po `u3-navrat`.

#### Úsek 4: Ze Staré náplavky do Cechovní síně (Soutok pod Barvířským náměstím)
- **Vstup:** Bod 2 (Stará náplavka u Dvora Sedmi klik – žádné přelézání plotu u Novákových!).
- **Trasa:** Širší klenba historické části Stínadel.
- **Překážka – Cechovní síň a větvení ramen:**
  - Podzemní klenutá síň přímo pod Barvířským náměstíčkem, kde se sbíhá několik ramen (odpadní stoka, zazděný mlýnský náhon a hlavní plavební trasa).
  - **Hádanka sedimentů a proudění:** Jak poznat hlavní větev? Odpadní stoka nese černý kal a páchne; náhon je slepý a zanesený listím; hlavní kanál má na dně jemný křemičitý říční písek a plovoucí dřevěná tříska ukazuje pomalý tah vody.
  - V síni jsou staré cechovní značky barvířů a vybledlé křížové znamení Vontů.
- **Cíl výpravy:** Nalezení železných stupadel ve stěně vedoucích nahoru pod litinový **poklop u kašny/studny na Barvířském náměstíčku (Bod 3)**.
- **Odemčení:** Jarek uvolní zespodu západku poklopu a ověří si polohu na náměstíčku. V mapě přibývá **Bod 3: Barvířské náměstíčko**.
- **Pointa:** hlavní větev pokračuje do zcela zatopené propusti, dál po proudu to nejde (viz § 3b). Napsáno jako kapitola 2.

#### Úsek 5 (kapitola 4, sólo): Dolní zdymadlo a Kotly
- **Vstup:** Bod 5 (uhelná rampa a dok Staré slévárny v Kotlech, odemčený v kapitole 3). Úsek se prochází **proti proudu**.
- **Čas:** sobota a neděle. Lukáš je o víkendu u tety a Jarkovi půjčil hodinky. Po vstupu do sobotního hubu kapitola nemá východ do rozcestníku a všechna selhání jsou měkká.
- **Epizoda Vetešník (Lampářská):** za donášku bedny přes Rozdělovací dostane Jarek balíček (klíč, lístek s pořadím kroků, tyč správce zdymadla). Před objevením zdymadla se ptá jen na staré věci z kanálu; na ovládání zdymadla se ptá až po `c3-dok-zdymadlo`.
- **Překážka – Dolní zdymadlo:** masivní dvouvrátá komora. Hádanka pořadí kroků: zavřít dolní vrata, napustit komoru, teprve potom horní závora. S lístkem jde přímo, bez něj zkouškou.
- **Vedlejší linky:** muž v tmavém kabátě (jedna odpověď na jednu otázku), Jarkův otec na sobotní směně v Kotlech.
- **Cíl:** horní bazén a zatopená propust pod Cechovní síní. Její délku Jarek vyvodí z mapy. Nový povrchový bod nevzniká, spojení Bodu 3 a Bodu 5 se do mapy zakreslí čárkovaně.
- Podrobnosti: `kapitola-04-koncept.md`, soubor `04-kapitola-04`.

#### Úsek 6 (kapitola 3, spolu s Lukášem): Od splavu proti proudu do doku
- **Vstup:** Bod 4 (Výtokový splav). Začíná v pátek ve škole společnou úvahou, že voda musí někudy odtékat. V sobotu Lukáš odjíždí, proto se jde hned po škole.
- **Trasa:** za městem po údolí hraničního potoka proti proudu, kanál přes práh splavu až do doku Staré slévárny v Kotlech.
- **Hádanky:** společný průchod přes práh splavu (lano s Lukášem, nebo opravené lávky) a vedlejší linka s mapou města (velká mapa je v zeměpisném kabinetu).
- **Cíl a pointa:** uhelná rampa v Kotlech (Bod 5) a zavřená vrata Dolního zdymadla, které leží ve Stínadlech. Zpátky jde Jarek pěšky přes Stínadla. Zdymadlo je úkol kapitoly 4.
- **Výsledek:** Jarek má ověřeno, že tu voda opouští město. Odemyká se Bod 4 a Bod 5, uděluje se `splav` a `svědctvi-lukase`.
- Podrobnosti: `kapitola-03-koncept.md`, soubor `03-kapitola-03`.

---

### Fáze 5: Úseky proti proudu (Za Rozdělovací třídu k řece)

#### Podpůrné výpravy (dnes součást kapitol):
- **Škola a Lukáš** jsou začátek kapitoly 3 (`c3-uvod`).
- **Vetešník v Lampářské** je epizoda v kapitole 4 (`c4-vet-*`). Je dostupná i samostatně z rozcestníku po `k1-rozhovor`, `ema` nebo `c3-dok-napoveda`. Před objevením Dolního zdymadla má ranou variantu (`c4-vet-2-early`); plná otázka na zdymadlo se odemyká po `c3-dok-zdymadlo` (nebo v kapitole 4).

#### Úsek 2 (kapitola 5, napsáno): Od Cizího dvora pod Rozdělovací třídu
- **Vstup:** Bod 1 (Cizí dvůr Novákových, směr proti proudu).
- **Trasa:** Odstranění zřícených fošen z K1. Dlouhý, rovný klenutý tunel přímo pod tramvajovou tratí Rozdělovací třídy. Pravidelné dunění tramvají nad hlavou otřásá klenbou.
- **Cíl výpravy:** Servisní šachta v hraničním pásmu Rozdělovací třídy (Bod 6).

#### Úsek 1 (kapitola 6, spolu s Lukášem, napsáno): Od Rozdělovací třídy k Vtoku u řeky (Horní zdymadlo & Vpusť)
- **Vstup:** Bod 6 (šachta u Rozdělovací třídy). Začíná ve čtvrtek ve škole (dědova pohlednice), výprava je v neděli odpoledne.
- **Dva přístupy:** zdola (šachta, koryto, zdymadlo, portál) a shora (průzkum nábřeží). Vtok jde najít i shora, ale bez zdymadla se kruh nezavře (`konec-cela-trasa` se nenabídne).
- **Překážka – Horní zdymadlo:**
  - Samočinná protipovodňová tlaková vrata s plovákem a protizávažím.
  - Hádanka: vyčistit obtok od dříví (Lukáš tahá z lávky, Jarek čistí), vytáhnout zátku tyčí, počkat na vyrovnání hladin a vrata zajistit trámem.
- **Cíl výpravy – Vtok u řeky (Bod 7):**
  - Průzkum vyústění u hlavní městské řeky. Vtok je z horní promenády zcela neviditelný – zakrývá ho mohutný žulový výběžek a převislé vrbové větve. Česle zadržují naplaveniny, ale voda jimi nerušeně proudí z řeky do podzemí.
- **Výsledek:** Poslední díl skládačky zapadl na své místo. Trasa je kompletní od vtoku po splav.

---

## 5. Návrh nelinearity a mechanických hádanek

### Taktické větvení uvnitř úseků
Aby kapitoly nebyly jen jednosměrným tunelem, klíčové uzly nabízejí volbu způsobu překonání terénu:
- **Suchá cesta (římsy, zdi, lávky):**
  - Vyžaduje provaz a překonání strachu z výšky (`vysoky`).
  - Je tichá – nehrozí probuzení nájemníků ani hluk vody.
- **Mokrá cesta (brodění, plavání):**
  - Fyzicky náročná, hrozí namočení a poškození mapy/zápisníku, vybití či ztráta svítilny.
  - Je hlučná (šplouchání se nese klenbou), ale nevyžaduje šplhání po římsách.
- **Slepé a boční komory:**
  - Možnost prozkoumat vedlejší zatopenou kobku (nález staré cechovní tabulky, nářadí nebo zápisu správce zdymadla) s bezpečným návratem na hlavní trasu.

### Mechanické hádanky (žádné náhodné hody)
1. **Vyrovnání tlaků (Dolní zdymadlo v Kotlech):** Hráč musí porozumět tomu, proč vrata nejdou otevřít (obrovský hydrostatický tlak vody) a jak funguje napouštěcí ventil k vyrovnání hladin v komoře.
2. **Plovákový mechanismus (Horní zdymadlo):** Odstranění naplaveného dřeva z obtokového kanálu, aby se komora vyprázdnila a závaží dovolilo zvednout závoru.
3. **Rozpoznání větví v Cechovní síni (Soutok):** Určení správné plavební větve podle typu sedimentů na dně (jemný říční křemičitý písek z řeky vs. černý městský splaškový kal) a sledování tahu plovoucí třísky.

---

## 6. Inventář a poznatky (15 položek)

| Klíč | Název | Typ | Účel a význam |
|---|---|---|---|
| `lampa` | Malá černá svítilna | Výbava | Nezbytný zdroj světla v podzemí. |
| `baterie` | Náhradní baterie | Výbava | Rezerva pro případ vybití; podmínka pro dlouhé výpravy. |
| `provaz` | Čtyři metry tenkého provazu | Výbava | Překonání srázů, zajištění na kluzkých římsách. |
| `kreda` | Modrá křída z Kotlů | Výbava | Značení křižovatek pro bezpečný návrat; drží i na vlhkém kameni. |
| `mapa` | Rozkreslená mapa | Poznatek | Jarkův rostoucí plán kanálu; hlavní ukazatel postupu. |
| `pruchody` | Utajené průchody | Poznatek | Znalost sklepních obchvatů a suchých spojek (od Emy). |
| `doklady` | Důkazy o trase | Předmět | Opis nápisu z kamene, vzorek říčního písku a nákres značek. |
| `denik-zavesnika` | Deník správce zdymadla | Předmět | Staré záznamy manipulací se zdymadly a stavu vody. |
| `kredova-znacka` | Cizí modrá značka | Poznatek | Zjištění, že někdo tudy procházel už dříve. |
| `vetechnik-balicek` | Balíček od Vetešníka | Předmět | Tyč správce zdymadla se závažím a lístek s pořadím kroků. |
| `vpust` | Vpusť u řeky | Poznatek | Potvrzení a zaměření začátku kanálu u řeky (Bod 7). |
| `splav` | Splav a hraniční potok | Poznatek | Potvrzení a zaměření konce kanálu za městem (Bod 4). |
| `vysoky` | Výhled shora | Zkušenost | Překonaný strach z výšek (podmínka pro lávky ve slévárně a na římsách). |
| `svědctvi-emy` | Emino svědectví | Spojenectví | Podpora stínadelské dívky před rodiči a domovníkem. |
| `svědctvi-lukase` | Lukášovo svědectví | Spojenectví | Podpora kluka z Bílých domů pro vnější svět a školu. |

### Zdroje položek

| Položka | Kde se uděluje | Kde se používá |
|---|---|---|
| `lampa` | `rozcestnik-start` | podmínka vstupu do kanálu |
| `baterie`, `provaz`, `kreda` | prolog (`k0-*`), baterie i `c2-baterie-nova` | podmínky vstupu a výprav |
| `mapa` | `k1-5` | bilance |
| `splav`, `svědctvi-lukase` | `c3-zaver-*` | bilance |
| `vetechnik-balicek` | `c4-vet-balicek` | volba Vetešníka (`lockedIfOwned`) |
| `denik-zavesnika` | `c4-zd-pult` (volba) | volba v `c6-zd-mechanismus` |
| `svědctvi-emy`, `pruchody` | `ema` | `konec-ema` (jen `svědctvi-emy`) |
| `kredova-znacka`, `vysoky` | `c2-hlavni-1`, `c2-sin-nika` | volby v kap. 5 a 6 (`c6-zd-znacka`, výstup po stupadlech) |
| `vpust` | `c6-vtok-nalezen` | bilance |
| `doklady` | `c3-patnik` (volitelná volba) | bilance (`konec-castecny`) |

---

## 7. Bilance a konce příběhu

V uzlu `bilance` Jarek skládá výsledky svého celého pátrání. Do bilance vede `c6-zaver-jiste` i `c6-zaver-odhad`, takže se k ní hráč dostane jen po dokončení kapitoly 6. Konec `kino` (Běžný chlapec) je na začátku hry. Texty konců `konec-cela-trasa` a `konec-castecny` jsou po dopsání kapitol 5 a 6 aktualizované, ostatní (Ema, Lukáš, mapa) platí beze změny.

1. **Celá trasa (`konec-cela-trasa`):**
   - *Podmínka:* `mapa` + `vpust` + `splav` a návštěva `c6-zd-otevreno` (hráč prošel Horním zdymadlem).
   - *Výsledek:* Kompletní, detailní mapa celé podzemní vodní cesty od řeky až po hraniční potok. Jarek dokázal to, na co všichni dospělí zapomněli.
2. **Mapa předaná po stínadelsku (`konec-ema`):**
   - *Podmínka:* `mapa` + `svědctvi-emy`.
   - *Výsledek:* Mapa zůstává tajemstvím Stínadel; Ema pomůže Jarkovi obhájit jeho výpravy před dospělými ve čtvrti.
3. **Mapa předaná přes Rozdělovací třídu (`konec-lukas`):**
   - *Podmínka:* `mapa` + `svědctvi-lukase`.
   - *Výsledek:* Lukáš vezme mapu k dospělým na radnici či říční správě; poznatek překračuje hranice Stínadel.
4. **Mapa podzemní vody (`konec-mapa`):**
   - *Podmínka:* `mapa` (nekompletní).
   - *Výsledek:* Cenné zachycení stínadelského úseku, i když začátek či konec zůstaly neobjevené.
5. **Částečný konec (`konec-castecny`):**
   - *Podmínka:* `doklady` (opis značek z hraničního patníku, volitelná volba v `c3-patnik`).
   - *Výsledek:* Jarek má jen útržky a důkazy, ale ucelená trasa mu unikla.
6. **Běžný chlapec (`kino`):**
   - *Dosažení:* Volbou nezačínat hned v prologu.
   - *Výsledek:* Život bez podzemních tajemství, klid v rodině a běžné dospívání.
7. **Zákaz rodičů (`zakaz-konec`): vypuštěn.** Hra s pády a chycením pracuje s měkkými selháními (`ustup-*`: den se nezapočte), takže trvalý konec za porušení zákazu do ní nepatří. Zákaz rodičů zůstává příběhovou kulisou, ne koncem.

---

## 8. Struktura souborů a kapitol

Pro GamebookRuntime je dobrodružství rozděleno do číslovaných souborů v adresáři `chapters/`, které jsou registrovány v `adventure.json`. Čísla v názvech souborů **neodpovídají** číslům kapitol (viz § 10, položka o přejmenování).

| Soubor | Uzlů | Obsah a stav |
|---|---|---|
| `chapters/00-prolog.json` | 32 | Prolog: Běžný chlapec, K0 výbava (Kotly, Provaznická, škola), K1 Cizí dvůr a objev kanálu, večerní rozcestník. Hotovo. |
| `chapters/01-kapitola-01.json` | 14 | Kapitola 1: otevřený úsek bez říms, pramice, Stará náplavka u Dvora Sedmi klik, Ema (`start`, `ema`, `u3-*`). Hotovo. |
| `chapters/02-kapitola-02.json` | 72 | Kapitola 2: Cechovní síň, Barvířské náměstíčko, Bod 3. Hotovo. |
| `chapters/03-kapitola-03.json` | 65 | Kapitola 3: splav, údolí, dok v Kotlech, cesta zpět Stínadly (s Lukášem). Hotovo. |
| `chapters/04-kapitola-04.json` | 76 | Kapitola 4: Vetešník, Kotly, dok, Dolní zdymadlo, muž v kabátě. Hotovo. |
| `chapters/05-kapitola-05.json` | 70 | Kapitola 5: Bílé domy, Rozdělovací třída, zával, klenba pod tratí, šachta a Bod 6 (s Lukášem). Hotovo. |
| `chapters/06-kapitola-06.json` | 65 | Kapitola 6: nábřeží shora, koryto, Horní zdymadlo, portál, Vpusť u řeky (`VPUST – 1884`), s Lukášem. Hotovo. |
| `chapters/07-bilance-a-konce.json` | 6 | `bilance` a 5 konců. Přepíše se po kapitolách 5 a 6. |

Celkem 400 uzlů a asi 26 500 slov. Starý soubor s uzly `k8-*` a `k9-*` byl odstraněn, soubory jsou přečíslované podle kapitol. Podrobnosti ke kapitolám jsou v `kapitola-0X-koncept.md` (po napsání platí při rozporu JSON).

## 9. Skryté volby rozcestníku

Rozcestník (`rozcestnik`) skrývá volby přes `showAfterAny` a `hideAfterAny`, takže hráč vidí jen to, co už odemkl. Dnes nabízí: Bod 1 po proudu, Bod 2 (kap. 2), opakovaný vstup k Dvoru Sedmi klik, novou baterii ve škole, pátek ve škole (kap. 3), sobotu v Kotlech (kap. 4) a Vetešníka, pondělí ve škole (kap. 5), čtvrtek ve škole s pohlednicí (kap. 6) a po `c6-zaver-*` závěrečnou bilanci. Žádná volba už není záměrně skrytá bez cesty, která ji odemkne.

## 10. Rozhodnutí a seznam k dořešení

Stav po dopsání všech kapitol. Co vzešlo z „systémového“ pohledu (bez průchodu hrou) je rozhodnuté níže. Co vyjde z průchodu v prohlížeči, se doplní sem.

### A. Rozhodnuto
- **`doklady`** mají zdroj: volitelná volba „Opsat tři vlnovky a cizí značku do sešitu“ v `c3-patnik` (kapitola 3). Podmiňují `konec-castecny` (Část trasy). Položka se přejmenovala na „Opis značek z hraničního patníku“.
- **`pruchody`, `kredova-znacka`, `denik-zavesnika`, `vysoky`** jsou poznatky, které se projevují volbami a texty v dalších kapitolách (kapitoly 2, 5 a 6), ne podmínkami konců. `pruchody` ovlivňují cestu v kapitole 2 (kratší vstup přes sklep).
- **Emino svědectví** se uděluje hned v `ema`. Ema je pomocnice jedné kapitoly a konec `konec-ema` ho vyžaduje, takže nic víc se nemění.
- **Úsek 3 bez následků:** pád z pramice nic trvale nestojí. Selhání jsou v celé hře měkká (mokro, zdržení, ústup), to je záměr světa.
- **Zákaz rodičů** jako konec je vypuštěn (viz § 7).
- **Balíček od Vetešníka** se uděluje jen při přijetí práce. Věta „vrať to na místo“ je kulisa: tyč se dá pověsit na hák u dolního zdymadla (`c4-zd-otevreno`).
- **Bilance a konce:** `konec-cela-trasa` (po `c6-zd-otevreno`), `konec-ema`, `konec-lukas`, `konec-mapa`, `konec-castecny` a `kino` na začátku. Texty dvou konců byly aktualizovány.
- **Čas v textech:** zkontrolováno hledáním „dnes večer“, nic nevyžaduje opravu.
- **Terminologie:** `world.md` mluví o „slévárně“ (ne o teplárně), shodně s texty.
- **Soubory:** číslování odpovídá kapitolám (`00-prolog` až `06-kapitola-06`, `07-bilance-a-konce`).
- **Authoring skill:** doplněný o `lockedIfAllOwned`, `hideAfterAny` a pravidlo o neznámých polích ve VelkyVont i v runtime repozitáři (lokálně, ne commitnuto).

### B. Zbývá po průchodu hrou
- [ ] **Průchod v prohlížeči** celého příběhu (build a spuštění dělá uživatel v IDE). Poznámky z průchodu sem a do commitů.
- [ ] Opravy textů, překlepů a logiky, které z průchodu vyplynou.
- [ ] Doplnit `author` v `adventure.json` (je prázdný).

### C. Mimo rozsah dokumentu
- Runtime nemá automatické testy, logika skrývání a validace je ověřená jen ad hoc (repozitář GamebookRuntime).
- Z tohoto počítače nelze pushnout do soukromého repozitáře (firemní pravidla), commity zůstávají lokální. Zálohovat jinou cestou.
- Pro nasazení platí: nasadit runtime dřív než adventuru (nové volby vyžadují `lockedIfAllOwned` a `hideAfterAny`).
