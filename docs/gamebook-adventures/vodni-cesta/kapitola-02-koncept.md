# Kapitola 2: Cechovní síň (koncept)

Pracovní soubor pro **Kapitolu 2 = Úsek 4** (Stará náplavka, Bod 4, po Barvířské náměstíčko, Bod 5). Kapitola je **sólo** (Jarek jde sám). Tento dokument je kostra příběhu a mapa obrazovek. **Stav: napsáno** v `chapters/02-kapitola-02.json` (uzly `c2-…`). Tento koncept je po napsání jen referenční (kostra a rozhodnutí); při rozporu platí JSON.

Souvislosti: `adventure.md` (hlavní design, § 0 terminologie, § 3a čas, § 3b Lukáš), `world.md` (kánon), `rozsireni-plan.md` (původní plán).

---

## 1. Zadání a rámec

| Bod | Rozhodnuto |
|---|---|
| Role | Sólo. Lukáš se učí na test (viz § 10). Ema je **jen na povrchu** (Dvůr Sedmi klik), do podzemí s Jarkem nejde. |
| Vstup | Bod 4 (Stará náplavka). Z rozcestníku po dokončení Kapitoly 1 (`u3-navrat`). |
| Cíl | Najít stupadla pod poklopem na Barvířském náměstíčku a vyjít na povrch: **Bod 5**. |
| Pointa na konci | Hlavní větev pokračuje dál po proudu do **zcela zatopené propusti**. Dál po proudu to nejde. Jarek to ví, ale musí na to jinou cestou (Kapitola 3 s Lukášem). |
| Hádanka | Rozpoznání hlavní větve v Cechovní síni podle sedimentu, tahu vody a dalších stop. Odpadní stoka nese černý kal, náhon je slepý a zanesený listím, hlavní kanál má jemný říční písek a třísku, která pomalu plove. |
| Délka | **72 obrazovek**, z toho nejkratší průchod 15, běžný první průchod 25–35. Hodně částí nejde vidět na první průchod. |
| Mantinely | Žádná magie ani digitální technika, žádná smrt a zbraně, dospělé obcházíme. Pád do vody je mokro, chlad a ústup. Brodění jako volba není (viz prolog). |
| Čas | Odpoledne po škole, návrat před setměním. Noc jen jako vědomé porušení zákazu. |
| Neobsahuje | Ježek v kleci, Vontské kroniky. Rychlé šípy a Kočičí pracky jen jako **pověst nebo stopa**, ne jako aktivní postavy (viz `world.md`). |

---

## 2. Příběh v kostce

Dvůr Sedmi klik je malý svět sám pro sebe: brána, jejíž kliky klamou, pavlače, provázková pošta, uhelný sklep se sedmi klíči a Ema, která se tu teprve zabydluje. Pod dvorem leží Stará náplavka, odkud Jarek poprvé vystoupil. Teď tam sestupuje podruhé a míří **po proudu**, hlouběji do historických Stínadel.

Podzemí je plné stop dávných obyvatel. V odtoku z prádelny se hřeje voda a za mřížemi někdo kdysi zřídil **klubovnu**. Barvíři po sobě zanechali štolu se zbytky pigmentu a prázdnou cechovní truhlou. Teprve v **Cechovní síni** se kanál rozdělí do tří ramen a Jarek musí poznat, kudy vede hlavní cesta. Odpadní stoka skrývá ztracené věci, jakoby je tam splavilo celé Stínadla. Náhon je slepý. Hlavní větev končí dvěma překvapeními: železnými stupadly nahoru a zatopenou propustí, která dál po proudu nepustí.

Vyleze na povrch pod poklopem na Barvířském náměstíčku. Je to nejmenší náměstíčko na světě, kde je slyšet všechno najednou. Mapa se rozroste o Bod 4 a Bod 5. Cesta po proudu se ale zastavila a Jarek potřebuje druhou hlavu.

**Téma kapitoly:** poctivé mapování. Jarek zakresluje jen to, co viděl. Vedlejší téma: *co zůstává po lidech, kteří tu byli před tebou* (cechy, kluci, nálezy) a co se s tím smí dělat (nechat, vzít, opsat).

---

## 3. Geografie kapitoly

```
 POVRCH
 ulice ─ průjezd/brána se sedmi klikami ─ DVŮR SEDMI KLIK (hub A)
              │   pavlač (pošta)    uhelný sklep (sedm klíčů)   Ema u pumpy
              │
              ├─► [výlet jiný den] BARVÍŘSKÉ NÁMĚSTÍČKO (hub B): lucerna, výloha, studna, poklop
              │
              ▼
 STARÁ NÁPLAVKA (Bod 4)
 │
 ├─ pravá římsa (tichá) ─┐
 ├─ shnilá lávka (hluk)  ├─► PRÁDELNÍ ODTOK ─► (odbočka) prádelna ─► KLUBOVNA
 │                       │       │
 │                       │       └─► (podmíněně) BARVÍŘSKÁ ŠTOLA ─► sklad ─► cechovní truhla
 ▼                       ▼
 CECHOVNÍ SÍŇ (hub C) ── pilíře (cechovní znaky, křížové znamení Vontů) ── nika s hlavolamem
   │
   ├─► levé rameno: ODPADNÍ STOKA (smrad, kal) ─► roštová komora (ztracené věci, odznak) ─► slepý konec
   ├─► pravé rameno: NÁHON (zazděný, listí) ─► mlýnská komora (vyřezaný šíp) ─► slepý konec
   └─► střední rameno: HLAVNÍ VĚTEV ─► stupadla (vzhůru k poklopu, Bod 5)
                                   └► zatopená propust (dál po proudu nejde)
```

---

## 4. Mechaniky a využití inventáře

| Položka | Využití v kapitole |
|---|---|
| `lampa` | Povinná pro sestup. Baterie může zhasnout v odpadní stoce (`c2-lampa`). |
| `baterie` | Volitelně vyměnit v `c2-lampa` (`remove`). Hráč se tak rozhoduje, kdy ji použít. |
| `provaz` | Zajištění na stupadlech (lepší šance), lezení k křížovému znamení. |
| `kreda` | Značky na cestě. **Bez značek se při ústupu zabloudí** (`c2-zabloudil`). |
| `mapa` | Kresba na závěr (`c2-zaver`), poctivě nebo domněle. |
| `pruchody` | Z Kapitoly 1. Kratší vstup přes uhelný sklep (`c2-sklep`). |
| `svědctvi-emy` | Ema se zastane ve dvoře (`c2-brana-ema`, `c2-brana-poplach`). |

Kapitola uděluje dvě dosud nezískatelné položky: **`kredova-znacka`** (v `hlavni-1`, stará modrá vlnovka na stěně hlavní větve) a **`vysoky`** (v `sin-nika`, po výstupu k křížovému znamení). Vedlejší artefakty (§ 5) se **nepřenášejí do inventáře**. Hra si je pamatuje jen návštěvou uzlu (`showAfterAny`, `hideAfterAny`), např. že si Jarek vzal odznak (`stoka-odznak-vzit`).

---

## 5. Vedlejší artefakty (nepovinné, mimo inventář)

Žádný z nich není potřeba k postupu. Kánon světa je zachován: nic nerozhoduje, co byl Velký Vont, co jsou Kroniky ani kdo byl Ježek.

| # | Artefakt | Kde | Foglarova inspirace | Co s ním hráč může | Poznámka |
|---|---|---|---|---|---|
| 1 | **Provázková pošta**: koš na provaze mezi pavlačemi s vzkazy v křídových značkách | `c2-pavlac`, `c2-posta` | Tajné spojení kluků, dohodnuté znaky | Přečíst vzkazy, nic nenechat nebo nechat vlastní značku | Čtení křídových značek je v kánonu zvláštní schopnost. Jarek čte jen první stupeň. |
| 2 | **Sedm klíčů na sedmi hřebících** v uhelném sklepě | `c2-sklep-klice` | Dům U Sedmi klik, tajné klíče | Prohlédnout, zkusit, vzkaz „Kdo bere, nechá jiný“ | Morální drobnost, žádný následek. |
| 3 | **Špuntův špunt**: korkový špunt plovoucí u schodů | `c2-naplavka` | Emina přezdívka | Vyvolat úsměv, říct Emě | Čistě atmosféra. |
| 4 | **Klubovna v prádelně**: stolek, cínový hrnek, dětská mapa čtvrtí na zdi | `c2-pral-klubovna` | Klubovny kluků a jejich zákony | Prohlédnout, opsat, nechat nedotčené | Zákon úkrytu: *kdo ho prozradí, zrazuje*. |
| 5 | **Lampář se zvonivým klíčem** a křivá plynová lucerna | `c2-nam-lampar` | Plynové lampy, večerní Stínadla | Vyslechnout historku o klucích u studny | Zároveň signál konce dne. |
| 6 | **Vyřezaný šíp s pěti pery** na trámu | `c2-nahon-2` | Pověst o Rychlých šípech | Dotknout se, nezakreslit | Nesmí potvrdit, že Rychlé šípy existovaly. Může ho vyřezat kdokoli. |
| 7 | **Škrábance kočičí tlapy** na víku cechovní truhly | `c2-stola-truhla` | Pověst o Bratrstvu kočičí pracky | Nevšímat si, zakreslit | Také jen stopa. |
| 8 | **Hlavolam**: mosazná krabička s pohyblivými prvky | `c2-sin-nika`, `c2-hlavolam*` | Záhada hlavolamu | Rozlousknout (správné pořadí) a najít papírek | Papírek **nic neřeší**: dětská říkanka. |
| 9 | **Poškozený vontský odznak** v usazenině | `c2-stoka-odznak` | Odznak jako identita a měna | Nechat, **vzít si ho**, nebo vrátit zpět | Nalezené odznaky mají původ a senioritu. Nesmí vést k odpovědi na žádnou otevřenou otázku. Rozhodnutí „vzít“ si hra pamatuje a využije se v Kapitole 4 (Vetešník, viz `kapitola-04-koncept.md`). |
| 10 | **Ginkgový list** na hladině síně | `c2-sin-1` | Tleskačovo místo, ginkgo | Všimnout si, zamyslet se, odkud | Záhada bez odpovědi (list mohl připlout drenáží z Ginkgové zahrady). |
| 11 | **Cechovní znaky barvířů** (ruka s kapkou) | `c2-nam-vyloha`, `c2-sin-pilire` | Cechy, řemesla | Rozeznat, použít při hlavolamu | Mezi hádankou a atmosférou. |
| 12 | **Vybledlé křížové znamení Vontů** | `c2-sin-pilire`, `c2-sin-kriz` | Vontové | Vylézt k němu (provazem), nebo ne | Mapuje výšku a strach. |

---

## 6. Hádanka rozpoznání větve (Cechovní síň)

**Zadání pro hráče:** tři ramena, hladina téměř stojí. Která je hlavní plavební trasa?

| Rameno | Stopy | Falešná stopa |
|---|---|---|
| **Levé: odpadní stoka** | Černý kal, zápach, pěna. Rychlejší kapání. | Má „široké ústí“, vypadá důležitě. |
| **Pravé: náhon** | Zazděné, zanesené listím, stojatá voda, barevné skvrny od barvířů. | **Barva = cech = hlavní voda** (mylná logika). Hlavní plavba ale s barvířským výplachem nesouvisí. |
| **Střední: hlavní větev** | Jemný světlý písek na dně, třeska plovoucí pomalu dovnitř, **jemný tah vzduchu proti tváři**. | Je nejtmavší a nejtišší, působí neutrálně. |

**Pozorovací uzly** (nepovinné, každý dá jednu stopu): `c2-sin-pozor-kal`, `c2-sin-pozor-listi`, `c2-sin-pozor-pisek`, `c2-sin-triska`. Z povrchu pomůže výlet `c2-nam-slyseni` (zvuky jsou slyšet z poklopu).

**Cena za omyl:**
- Odpadní stoka: zápach, zdržení a světlo slábne (`c2-lampa`).
- Náhon: slepá komora, nic nehrozí, ztracený čas.
- Žádné rameno nezablokuje hru. Z každého se Jarek vrací do síně.

---

## 7. Seznam obrazovek

Sloupce: **ID** | co se děje | volby (→ cíl) | podmínky a poznámky. Všechna ID mají prefix `c2-`. Pokud volba nemá podmínku, je vždy vidět. Tučně jsou **povinné** obrazovky nejkratšího průchodu.

### A. Povrch: Dvůr Sedmi klik (16)

| ID | Obsah | Volby | Podmínky / poznámky |
|---|---|---|---|
| **uvod** | První návštěva. Po škole. Lukáš se učí na test (§ 10), Jarek jde sám k Dvoru Sedmi klik. | → brana; → rozcestnik „Dnes ne“ | Volba v rozcestníku s `hideAfterAny: [c2-dvur]`. |
| uvod-znovu | Další návštěva. Kratší, jednou větou připomene, že Lukáš se učí. | → dvur; → rozcestnik | Volba v rozcestníku s `showAfterAny: [c2-dvur]`, `hideAfterAny: [c2-zaver]`. |
| **brana** | Brána se sedmi klikami, zvenku klamou. Ema říkala, že je odemčená. Jarek stojí před ní. | → brana-pozorovani; → brana-poplach; → brana-ema; → rozcestnik „Dnes ne“ | Hádanka bez rizika. |
| **brana-pozorovani** | Podle lesku a otisků pozná, které kliky obyvatelé jen drží a co skutečně otevírá. | → dvur | Úspěch. Trik doplnit při psaní. |
| brana-poplach | Rachocení všech klik. Z okna vykoukne paní domovnice s koštětem. | → brana-ema „Zavolat Emu“; → ustup-domov „Zmizet za roh“ | Dospělý nepřemáháme, obcházíme. |
| brana-ema | Ema otevře zevnitř. Krátká výměna, vtip o špuntu. | → dvur | Pro hráče, který hádanku nechce. Zmírní tempo. |
| **dvur** | Hub: pumpa, sklady, pavlač, uhelný sklep, Ema se kbelíkem. | → ema; → pavlac; → sklep; → naplavka; → nam (showAfterAny [ema-namesti]); → rozcestnik „Jít domů“ | Vždy má východ. |
| ema | Ema u pumpy. Tři témata. | → ema-hlavolam; → ema-sousedi; → ema-namesti; → dvur | Témata si hráč nemusí přečíst. |
| ema-hlavolam | Pověst: hlavolam, který kdysi rozdělil dva spolky. Nikdo ho prý neviděl. | → ema | Příprava na artefakt 8. |
| ema-sousedi | Kdo tu bydlí (domovnice, hodinář, vdova), kdy kdo chodí. Radí, jak se vyhnout dospělým. | → ema | Užitečné pro odbočku do prádelny. |
| ema-namesti | Barvířské náměstíčko: „je menší než pokoj, ale slyšíš tam všechno“. Poklop u studny, nikdo ho zvenku neotevřel. | → ema | Odemkne `nam` v hubu `dvur`. |
| pavlac | Pavlač, střechy prádelny, pohled na okolní dvory. | → posta; → dvur | Volitelné. |
| posta | **Provázková pošta**: koš na provaze, vzkazy křídou. | → pavlac | Artefakt 1. |
| sklep | Uhelný sklep, schody, černý mour. Odbočka. | → sklep-klice; → naplavka „Zadním schodištěm“; → dvur | Alternativní sestup k vodě. |
| sklep-klice | **Sedm klíčů** na hřebících, vzkaz „Kdo bere, nechá jiný“. | → sklep | Artefakt 2. |
| **naplavka** | Stará náplavka (Bod 4): šest žulových schodů, vrátka se západkou. Ema nechala špunt plavat u schodu. | → pod-1 (`requires` lampa, provaz, kreda); → sin-1 „Po svých značkách rovnou k síni“ (`showAfterAny` [pod-znacka]); → dvur | Artefakt 3. Sestup vyžaduje výbavu. |

### B. Povrch: Barvířské náměstíčko (5)

Povrchový výlet **jiný den než sestup**. Dává stopy do hádanky.

| ID | Obsah | Volby | Podmínky / poznámky |
|---|---|---|---|
| nam | Náměstíčko: křivá lucerna, zazděná výloha, studna, poklop. | → nam-slyseni; → nam-vyloha; → nam-poklop; → nam-lampar; → rozcestnik „Jít domů“ | `showAfterAny: [ema-namesti]` v hubu `dvur`. |
| nam-slyseni | Poslouchat u studny a poklopu: kapání vlevo, šum uprostřed, dutý hukot vpravo. | → nam | Stopa č. 5 hádanky (§ 6). |
| nam-vyloha | Zazděná výloha, cechovní znak barvířů. Za cihlami šmouha kříže. | → nam | Artefakt 11. Odemkne štolu (`c2-stola-1`). |
| nam-poklop | Litinový poklop, ze spodu zamčený západkou. Nejde otevřít. | → nam | Příprava na Bod 5. |
| nam-lampar | Soumrak. Lampář zapaluje křivou lucernu, vypráví o klucích u studny. Je čas jít domů. | → rozcestnik | Artefakt 5. Konec výletu. |

### C. Podzemí: od náplavky k síni (13)

| ID | Obsah | Volby | Podmínky / poznámky |
|---|---|---|---|
| **pod-1** | První metry po proudu. Široká klenba. Dvě cesty. | → pod-rimsa; → pod-lavka; → naplavka | Dvě cesty: tichá, nebo hlučná a rychlá. |
| **pod-rimsa** | Tichá římsa pod světlíky a shozy. Je slyšet dvůr. | → pod-znacka; → pod-2 | Bez hodu. |
| pod-znacka | Jarek označí cestu modrou křídou. | → pod-2 | **Důležité**: bez značky se při ústupu zabloudí. |
| pod-lavka | Shnilá lávka. Hlučná, rychlá. **Hod**: 3–6 projde, 1–2 prkno povolí. | → pod-2 (hod 3–6); → pod-lavka-pad (hod 1–2) | Kostka. |
| pod-lavka-pad | Mokrá noha po koleno, chlad. | → pod-rimsa „Zkusit římsu“; → ustup-mokry | Žádná permanentní past. |
| **pod-2** | Rozcestí v podzemí: odtok z prádelny, barvířská štola (skrytá), pokračování. | → sin-1; → pral-1; → stola-1 (`showAfterAny` [nam-vyloha, sin-pilire]) | |
| pral-1 | Teplý proud, mýdlová pěna, mříž. | → pral-2; → pod-2 | |
| pral-2 | Pohled do prádelny: páry, ženy u kotlů. Za nimi schodiště. | → pral-ok (hod 3–6); → pral-chycen (hod 1–2); → pod-2 | Kostka. Pomohou rady od Emy. |
| pral-ok | Proklouzl. Za mříží vede schodiště do sklepa. | → pral-klubovna; → pod-2 | |
| pral-chycen | Prádelnice ho vyžene s kárnými slovy. | → ustup-domov | Den se nezapočte. |
| pral-klubovna | **Klubovna**: stolek, cínový hrnek, mapa čtvrtí na zdi. Zákon úkrytu. | → pod-2 | Artefakt 4. Hráč smí opsat, nechat, nebo se nedotknout. |
| lampa | Světlo slábne. Vyměnit baterii (`remove`)? | → stoka-2 (pokračovat, `requires` baterie, `remove` baterie); → stoka-2 „Pokračovat po hmatu“ (jen s křídou); → ustup-pozde „Vrátit se“ | Volby: baterie, hmat, nebo ústup. Ztracenou baterii si hráč doplní druhý den ve škole (`baterie-nova`). |
| zabloudil | Bez značek se Jarek ztratí. Chvíli hmatá po zdech, pak označí křídou a najde cestu. | → naplavka | Vyvolá se z `sin-1`, pokud `pod-znacka` nebyla navštívena. |

### D. Barvířská štola (3), skrytá

| ID | Obsah | Volby | Podmínky / poznámky |
|---|---|---|---|
| stola-1 | Zabarvená štola: modré a červené stopy pigmentu. Zrezlá mříž. | → stola-sklad; → pod-2 | Viditelná jen po `nam-vyloha` nebo `sin-pilire`. |
| stola-sklad | Suché sudy s pigmentem, staré lavice. | → stola-truhla; → stola-1 | |
| stola-truhla | **Cechovní truhla** barvířů, prázdná, s kovovou kapkou. Na víku **škrábance kočičí tlapy**. | → stola-sklad | Artefakt 7 a 11. |

### E. Cechovní síň (13)

| ID | Obsah | Volby | Podmínky / poznámky |
|---|---|---|---|
| **sin-1** | Hub: klenba, tři ramena, pilíře, ginkgový list na hladině. | → sin-pilire; → sin-pozor-kal; → sin-pozor-listi; → sin-pozor-pisek; → sin-triska; → stoka-1; → nahon-1; → hlavni-1; → naplavka (`showAfterAny` [pod-znacka]); → zabloudil (`hideAfterAny` [pod-znacka]) | Artefakt 10. |
| sin-pilire | Cechovní znaky barvířů, číslice, vybledlé **křížové znamení Vontů** vysoko. | → sin-kriz „Vylézt k znamení (provaz)“; → sin-1 | `requires` provaz u lezení. Artefakt 11 a 12. |
| sin-kriz | Lezení po žebru klenby. **Hod**: 3–6 vyjde, 1–2 klouzne. „Dnes ne“ vždy. | → sin-nika (hod 3–6); → sin-kriz-pad (hod 1–2); → sin-1 | Kostka. Strach z výšky. |
| sin-kriz-pad | Jarek sklouzne po laně, dlaně popálené. Nic víc. | → sin-1 | |
| sin-nika | Za křížem dutina, v ní **hlavolam**. | → hlavolam; → sin-1 | Artefakt 8. `grant` při vstupu: **`vysoky`**. |
| hlavolam | Mosazná krabička se třemi barevnými posuvníky. | → hlavolam-a „Zkusit jedno pořadí“; → hlavolam-b „Zkusit podle znaků na pilíři“ (`showAfterAny` [sin-pilire]); → sin-1 | |
| hlavolam-a | Zasekne se. Cvaknutí zpět. | → hlavolam | Zkoušení pořadí (6 možností). |
| hlavolam-b | Správné pořadí (modrá, červená, žlutá podle znaků). Otevře se. Uvnitř papírek s říkankou. | → hlavolam-hotovo | |
| hlavolam-hotovo | Papírek: „Kdo čeká u studny, zná všechny cesty.“ Jarek ho vrací na místo, nebo ne. | → sin-1 | Nic neřeší. |
| sin-pozor-kal | Posvítit na levé rameno: kal, pěna, zápach. | → sin-1 | Stopa 1. |
| sin-pozor-listi | Pravé rameno: zanesené listí, barevné skvrny (falešná stopa). | → sin-1 | Stopa 2. |
| **sin-pozor-pisek** | Středem: jemný světlý písek na dně, tah vzduchu. | → sin-1 | Stopa 3. |
| sin-triska | Odlomit třísku z trámu a pustit ji na hladinu: pomalu pluje do středu. | → sin-1 | Stopa 4. |

### F. Odpadní stoka (5)

| ID | Obsah | Volby | Podmínky / poznámky |
|---|---|---|---|
| stoka-1 | Vstup do stoky: smrad, černý kal, pěna. **Hod** při přechodu římsy: 3–6 projde, 1–2 sklouzne do kalu. | → lampa (hod 3–6); → ustup-mokry (hod 1–2); → sin-1 | Kostka. Po vstupu světlo slábne. |
| stoka-2 | Roštová komora: ztracené věci (plechový vojáček, brýle, kompas, odznak). | → stoka-odznak; → stoka-konec; → sin-1 | |
| stoka-odznak | **Poškozený odznak** v usazenině. Nechat, vzít, vrátit. | → stoka-odznak-vzit „Vzít si ho“; → stoka-2 „Nechat ležet“ | Artefakt 9. |
| stoka-odznak-vzit | Jarek odznak vezme. Je těžší, než vypadal. Rozhodnutí má váhu. | → stoka-2 | Žádný předmět v inventáři. Hra si pamatuje návštěvu uzlu. Využito v Kapitole 4. |
| stoka-konec | Slepý konec: mříž, kal, sifon. Tohle není hlavní. | → stoka-2 | |

### G. Náhon (2)

| ID | Obsah | Volby | Podmínky / poznámky |
|---|---|---|---|
| nahon-1 | Zazděné ústí, barevné skvrny, listí. | → nahon-2 „Prolézt mezi cihlami“; → sin-1 | Falešná stopa. |
| nahon-2 | Mlýnská komora, trámy, **vyřezaný šíp**. Slepý konec. | → sin-1 | Artefakt 6. |

### H. Hlavní větev a výstup (8)

| ID | Obsah | Volby | Podmínky / poznámky |
|---|---|---|---|
| **hlavni-1** | Střední rameno. Kus dál vidíš stupadla ve stěně a před nimi zatopený oblouk. Na stěně stará modrá vlnovka s ostrým zlomem. | → hlavni-propust; → stupadla-1; → sin-1 | `grant` při vstupu: **`kredova-znacka`**. |
| hlavni-propust | Strop se noří do vody. Voda až ke klenbě. Dál nejde. Jarek zapíše. | → hlavni-1 | **Pointa kapitoly.** Dál po proudu nelze. |
| **stupadla-1** | Zrezlá stupadla vzhůru. Tři varianty nabídky podle historie (viz § 9). | → stupadla-2 (hod 2–6 s provazem); → stupadla-pad-1 (hod 1, první pokus); → stupadla-pad-2 (hod 1, druhý pokus); → stupadla-lano (po druhém pádu) | Kostka. Žádná permanentní blokace. |
| stupadla-pad-1 | Spadne na dno. Chlad. První neúspěch. | → stupadla-1 | |
| stupadla-pad-2 | Sklouzne znovu. Druhý neúspěch. | → stupadla-1 | |
| stupadla-lano | Jisté, pomalé, zdlouhavé vylézání s lanem uvázaným k dolní příčce. | → stupadla-2 | Zárukou postupu. |
| **stupadla-2** | Šachta, poklop, západka zespoda. Jarek ji uvolní. | → bod5 | |
| **bod5** | Barvířské náměstíčko z poklopu, soumrak, studna a křivá lucerna. Bod 5 je odemčen. | → zaver | |

### I. Závěr a ústupy (7)

| ID | Obsah | Volby | Podmínky / poznámky |
|---|---|---|---|
| **zaver** | Doma nad sešitem. Co zakreslit? | → zaver-jiste „Jen to, co jsem viděl“; → zaver-odhad „I domněnku, kudy to asi vede“ | Poctivost mapy. |
| **zaver-jiste** | Zakreslen Bod 4, Bod 5, propust označena jako „neprůchodná“. Nápad: potřebuji druhou hlavu. | → rozcestnik | **Konec kapitoly.** Odemkne Kapitolu 3. |
| zaver-odhad | Zakreslen odhad dalšího průběhu (čárkovaně). | → rozcestnik | Stejný mechanický následek. Tónově rozdílný. |
| ustup-mokry | Mokrý a prochladlý návrat domů. | → rozcestnik | Den se nezapočte. |
| ustup-pozde | Světlo dochází, rozumný ústup. | → rozcestnik | Den se nezapočte. |
| ustup-domov | Domovnice, prádelnice, vyhnání. | → rozcestnik | Den se nezapočte. |
| baterie-nova | Ve školním kabinetu si Jarek vezme novou baterii (v krabici jich je „víc, než škola kdy spotřebuje“, viz prolog). | → rozcestnik | Vstup z rozcestníku (`lockedIfOwned: [baterie]`). `grant`: `baterie`. Platí pro celou hru. |

**Souhrn:** A 16 + B 5 + C 13 + D 3 + E 13 + F 5 + G 2 + H 8 + I 7 = **72 obrazovek**.

---

## 8. Co hráč na první průchod nemusí vidět

| Část | Podmínka, aby se objevila |
|---|---|
| Barvířská štola (D) | Dřív navštívit `nam-vyloha` nebo `sin-pilire` (poznat cechovní znak). |
| Hlavolam (E) | Vylézt k křížovému znamení (`sin-kriz`), tedy mít provaz a překonat strach z výšky. |
| Klubovna (C) | Proklouznout kolem prádelnice (hod). Poradí Ema v `ema-sousedi`. |
| Povrchový výlet na náměstíčko (B) | Zeptat se Emy na náměstíčko. Jiný den. |
| Roštová komora s odznakem (F) a jeho převzetí | Překonat římsu v odpadní stoce (hod) a rozhodnout se odznak vzít. |
| Mlýnská komora s šípem (G) | Prolézt cihlami v náhonu. |
| Provázková pošta, klíče (A) | Jít na pavlač, do sklepa. |
| Variace „Jisté / odhad“ v závěru | Obě jsou vždy vidět, ale hráč si vybere jednu. |
| Zkratka „po svých značkách“ | Při druhé návštěvě, když na první vyznačil cestu křídou. |

---

## 9. Kostky, selhání a ústupy

| Místo | Hod | Selhání | Následek |
|---|---|---|---|
| `pod-lavka` | 3–6 projde, 1–2 prkno povolí | `pod-lavka-pad` | Mokrá noha, zkusit římsu, nebo ústup. |
| `pral-2` | 3–6 proklouzne, 1–2 chycen | `pral-chycen` | Vyhnán, ústup domů. |
| `sin-kriz` | 3–6 vyleze, 1–2 sklouzne | `sin-kriz-pad` | Popálené dlaně, zpět do síně. |
| `stoka-1` | 3–6 projde, 1–2 sklouzne do kalu | `ustup-mokry` | Smrad, návrat domů. |
| `stupadla-1` | 2–6 vyleze (s provazem) | `stupadla-pad-1` | Pád, zkouší znovu. Po druhém pádu přijde jistá varianta. |

**Zásady:**
1. **Žádné trvalé zablokování.** Runtime nemá počítadla, a `hideAfterAny` pracuje s celou historií hráče. Proto má každé opakované selhání **vlastní uzel** a po vyčerpání pokusů přijde **jistá, ale dražší cesta** (`stupadla-lano`).
2. Ústup domů (`ustup-*`) **nezapočte den** a nic nepřidá do mapy. Hráč se může vrátit.
3. Hlavní strach: místo hodu je u výšky (`sin-kriz`) vždy možnost „Dnes ne“. Strach není selhání.

---

## 10. Čas a Lukáš

- **Lukášova nepřítomnost:** píše zítra test z dějepisu, jde se učit (není to o strachu ani o kamarádství). Zmíní se v `uvod`, v `uvod-znovu` jednou větou.
- **Čas:** každá výprava je odpoledne. `nam-lampar` (soumrak) je přirozený konec povrchového výletu. `bod5` a `zaver` jsou za soumraku, doma před večeří.
- **Dva dny, dvě výpravy:** sestup (A, C, D, E–I) a povrchový výlet (B) jsou **dvě oddělené odpolední výpravy**.

---

## 11. Napojení na zbytek hry

- **Vstup z rozcestníku:** volba „Bod 4: po proudu“ s `showAfterAny: [u3-navrat]`, `hideAfterAny: [c2-dvur]` (první) a `showAfterAny: [c2-dvur]`, `hideAfterAny: [c2-zaver]` (opakovaně).
- **Konec kapitoly:** `c2-zaver-jiste` / `c2-zaver-odhad`. V rozcestníku se objeví volba „Zítra ve škole zkusit Lukáše: kudy ta voda odtéká?“ (`showAfterAny: [c2-zaver]`). Tuto volbu přijme Kapitola 3.
- **Mapa:** Bod 4 a Bod 5 odemčeny. Bod 6 se otevře až v Kapitole 3.
- **Doplnění baterie:** volba v rozcestníku „Ve škole si vzít novou baterii“ (`lockedIfOwned: [baterie]`) vede do `c2-baterie-nova`.
- **Inventář:** `kredova-znacka`, `vysoky`.
- **Staré uzly:** Úsek 4 v původním konceptu neexistuje, takže přepisovat není co. Hub rozcestníku je třeba doplnit o volby výše.

---

## 12. Technické poznámky pro JSON

- Všechny klíče `c2-…`. Žádné nové položky inventáře; uděluje se `kredova-znacka` a `vysoky` (uzlové `grant` v `hlavni-1` a `sin-nika`). U popisu `vysoky` v `adventure.json` upravit text (dnes odkazuje na horní zdymadlo).
- Hub `c2-dvur` a `c2-sin-1` jsou vratné uzly. **Každý musí mít vždy východ**, který nezávisí na `hideAfterAny` ani `lockedIfOwned`.
- Volby v rozcestníku (viz § 11) patří do `chapters/01…json` (uzel `rozcestnik`), ne do souboru kapitoly.
- Hod kostkou: `sides: 6`, rozsahy bez mezer, `success: true` u dobrého rozsahu, `next` jako záloha.
- Souborové dělení navrhuji: `chapters/02-kapitola-02.json`.

---

## 13. Rozhodnutí (uzavřeno)

1. **`kredova-znacka` a `vysoky`** se udělují v této kapitole (`hlavni-1`, `sin-nika`).
2. **Vontský odznak** (artefakt 9) si hráč může vzít. Hra si to pamatuje a odznak se využije v pozdější kapitole: v Kapitole 4 Vetešník vykupuje odznaky (viz `c4-vet-odznak`).
3. **Ema** zůstává jen na povrchu (Dvůr Sedmi klik).
4. **Rychlé šípy a Kočičí pracky** jako pověst jsou v pořádku. Hra je v první fázi šířena jen mezi blízkými známými. Licenční poznámka byla doplněna do `world.md`.
5. **Povrchový výlet** na Barvířské náměstíčko je samostatná odpolední výprava.
6. **Kapitola** končí vždy doma (`zaver`).
7. **Baterie** může hráč v `c2-lampa` natrvalo spotřebovat. Novou si vezme druhý den ve škole (`c2-baterie-nova`), v prologu se píše, že jich tam je mnoho.
8. **Název:** „Cechovní síň“.
