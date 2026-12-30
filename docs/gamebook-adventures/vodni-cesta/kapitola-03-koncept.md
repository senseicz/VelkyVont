# Kapitola 3: Splav a hraniční potok (koncept)

Pracovní soubor pro **Kapitolu 3 = Úsek 6** (od Bodu 7, Výtokový splav, proti proudu k Bodu 6, Dok Staré slévárny v Kotlech). Kapitola je **spolu**: Jarek jde s **Lukášem**. Je to první společná výprava. Tento dokument je kostra příběhu a mapa obrazovek. **Stav: napsáno** v `chapters/03-kapitola-03.json` (uzly `c3-…`). Tento koncept je po napsání jen referenční (kostra a rozhodnutí); při rozporu platí JSON.

Souvislosti: `adventure.md` (§ 0, § 3a, § 3b), `world.md` (**Město a jeho okraje**, geografie), `kapitola-02-koncept.md` (předchozí kapitola), `kapitola-04-koncept.md` (navazující sólo kapitola).

---

## 1. Zadání a rámec

| Bod | Rozhodnuto |
|---|---|
| Role | **Spolu**: Jarek + Lukáš. Lukáš je obyčejný kamarád, bez tajností. Je to první kapitola, kde pomáhá. |
| Den | **Pátek.** V sobotu ráno Lukáš s rodiči odjíždí **vlakem** na víkend za tetou. Proto se výprava koná hned po škole. |
| Vstup | Z rozcestníku po `c2-zaver`. Začíná v pátek ráno ve škole (společná úvaha: „kanál musí někde končit“). |
| Cíl | Dostat se **od konce kanálu proti proudu** až do Doku Staré slévárny a vyjít na uhelnou rampu v Kotlech. Odemknout **Bod 7** (splav) a **Bod 6** (dok). |
| Pointa na konci | Před nimi stojí zavřená vrata Dolního zdymadla, které leží **ve Stínadlech**. Cesta tedy vede zpátky domů pěšky přes Stínadla, ne přes splav. Zdymadlo je úkol pro Jarka samotného (Kapitola 4). |
| Hlavní hádanka | Jak se **ve dvou** dostat přes práh splavu proti proudu (lano s Lukášem, nebo opravené lávky). |
| Vedlejší linka | **Mapa města**: ujistit se, že potok za Stínadly je přirozený odtok, a najít nejrychlejší cestu k němu. Lukáš mapu nemá, má ji zeměpisář (drobná zápletka). |
| Druhá linka | Hlídání času: Lukáš musí být doma sbalit se na zítřek. Hodinky ukazují čas, pára z Kotlů hvízdá. |
| Délka | **65 obrazovek**, nejkratší průchod 33, běžný první průchod 40–50. |
| Mantinely | Žádná magie ani digitální technika, žádná smrt a zbraně. Dospělé obcházíme. Pád je mokro, ne konec. |
| Neobsahuje | Ježek v kleci, Vontské kroniky. Rychlé šípy a Kočičí pracky jen jako pověst. |

---

## 2. Příběh v kostce

Po Kapitole 2 sedí Jarek nad mapou a vidí, že cesta po proudu skončila zatopenou propustí. V pátek ráno to řekne Lukášovi. Lukáš, který zítra odjíždí na víkend k tetě, řekne to, co Jarek přehlédl: **voda musí někudy odtékat**. Jenže kudy? Žákovský atlas je moc hrubý a Lukášův plánek zná jen střed města. Zbývá velká mapa města v zeměpisném kabinetu. Jak se k ní dostat tak, aby se učitel nezačal ptát na všechno? Mapa kluky jen ujistí: potok za Stínadly je přirozený odtok. A nejrychlejší cesta k němu vede tramvají na druhou stranu údolí, ne přes celá Stínadla a zorané pole.

Odpoledne jedou tramvají, která objíždí Stínadla po vnějším okruhu, až na konečnou v nové zástavbě za údolím. Odtud sestupují svahem do údolí s hraničním potokem. Je to ne moc hluboký, ale výrazný zářez, který od Stínadel odděluje úzký pruh polí a lesa. Najdou zapomenutý hraniční patník a kamenný splav. Hluk padající vody je jediný hlasitý zvuk celého kanálu. Vodní práh se dá překonat jen ve dvou: Lukáš drží lano na břehu, nebo opraví lávky, po kterých se vejde dovnitř. Uvnitř se kamenný zához pomalu mění v cihlové zdivo. Zpoza zdí sílí hukot Kotlů, kovový cinkot a syčení páry. Kanál se otvírá do doku Staré slévárny. Dospělí v Kotlech jsou překážka (Jarkův otec tu pracuje na směny). Jarek se musí s Lukášovou pomocí proplížit.

Nahoře na rampě mají plný výhled: dok, železný žebřík, vlečková brána a **zavřená vrata Dolního zdymadla**. Bez Vetešníkova lístku nepůjdou otevřít. Lukáš, kterého teď trápí, že zítra odjede, navrhne: „Ty vaše Stínadla jsou tak stará, tam přece musí být někdo, kdo si pamatuje, jak se to zdymadlo otvírá.“ Domů nejdou přes splav, ale **pěšky přes Stínadla**: Jarek vede Lukáše křivolakými uličkami k Rozdělovací, kde se loučí. Zítra Lukáš odjíždí vlakem a Jarek bude muset dál **sám**. Mapa je o kus větší a přátelství pevnější.

**Téma kapitoly:** dva kluci z různých světů (Stínadla, Bílé domy) se doplňují, aniž by se vzájemně nahrazovali. Lukáš zná povrch, mapy, hodinky a klid. Jarek zná kameny, kluzké zdi a to, kudy se projde nepozorovaně. Na konci vede Lukáše domů **Stínadly**: poprvé je v nich host, ne cizinec.

---

## 3. Geografie kapitoly

Geografie města je popsána ve `world.md` (**Město a jeho okraje**). Pro tuto kapitolu platí:

```
 ŠKOLA (Bílé domy) ─ Rozdělovací třída ─ tramvaj objíždí Stínadla po vnějším okruhu
                                                    │
                                                    ▼
          konečná v nové zástavbě (druhá strana údolí) ─ svah dolů ─ ÚDOLÍ (kaňon) s hraničním potokem
                                                                       │  vrby, hnízdo, patník, rampa
                                                                       ▼
                                          BOD 7: VÝTOKOVÝ SPLAV (otvor, práh, hukot)   [vstup: lano / lávky]
                                                                       ▼
  kamenný zához ─ vodočet ─ boční výklenek (překladiště) ─ otevřená ulice nad kanálem (zábradlí, řetěz)
        │                                                          ▲
        ▼                                                          │ nouzový výstup (nahoru)
  přechod kámen → cihly ─ hukot Kotlů ─ kotva v tůni ──────────────┘
        │
        ▼
 BOD 6: DOK STARÉ SLÉVÁRNY (ve Stínadlech, vlažná voda, žebřík) ─► uhelná rampa ─► uhelný dvůr ─► vlečková brána
        │                                                                   │
        └─► pohled na zavřená vrata DOLNÍHO ZDYMADLA (úkol pro Kapitolu 4)   └─► pěšky ulicemi Stínadel k Rozdělovací
```

Důležité: **splav je na okraji Stínadel, dok v Kotlech uvnitř nich**. Cesta zpět vede Stínadly, ne přes údolí a tramvaj.

---

## 4. Mechaniky a využití inventáře

| Položka | Využití v kapitole |
|---|---|
| `lampa`, `baterie` | Lukáš má vlastní baterku do ruky. Jarek drží svou. |
| `provaz` | Klíčový při vstupu přes práh (lano). Lukáš ho drží. |
| `kreda` | Značky na cestě (zpětná cesta). |
| `mapa` | Společné kreslení na konci. |
| `svědctvi-lukase` | **Uděluje se tady** (§ 3b `adventure.md`), na konci kapitoly, po společném zážitku. |
| `splav` | Uděluje se na konci kapitoly (zaměření výtoku). |
| `vetechnik-balicek` | Nepovinný. Mění rozhovor u zdymadla (viz `dok-zdymadlo`). |

**Lukášovy nástroje** (příběhové, ne inventář): hodinky, měřicí pásmo od otce, dalekohled po dědovi, svačina. Mapu města nemá, musí ji získat (viz § 6.3).

**Společné akce:** u klíčových voleb jsou tři role: *Jarek vede*, *Lukáš hlídá/drží*, *oba spolu*. Lukáš nikdy nevyřeší hádanku za Jarka, jen otevře možnost.

**Čas:** Lukáš musí být večer doma sbalit se na zítřek. Tři kontrolní body: `c3-cas-1` (půl páté), `c3-cas-2` (čtvrt na šest) a `c3-cas-3` (půl sedmé: nejvyšší čas jít domů). Hvizd z Kotlů o šesté je druhý ukazatel a zároveň střídání směn (dělníci na dvoře).

---

## 5. Vedlejší artefakty (nepovinné, mimo inventář)

| # | Artefakt | Kde | Foglarova inspirace | Co s ním hráč může | Poznámka |
|---|---|---|---|---|---|
| 1 | **Zapomenutý hraniční patník**: na jedné straně tři vlnovky, na druhé cizí kamenická značka | `c3-patnik` | Hranice města a pověsti o hranicích | Prohlédnout, opsat, zakreslit | Označuje dřívější hranici města. Město od té doby narostlo dál. Nic neprokazuje. |
| 2 | **Láhev se vzkazem** v kamenné spáře u rampy: křídová značka „obrácený háček s křížkem“ | `c3-lahev` | Tajné vzkazy, značky | Přečíst (Jarek zná první stupeň), vrátit zpět | Značka pro „bezpečný průchod“. |
| 3 | **Hnízdo v dutém stromě**: plechová krabička s kuličkami, kreslená mapa potoka | `c3-vrby-hnizdo` | Klubovny a úkryty kluků | Nechat, vzít kuličku, nechat vzkaz | Patří neznámým dětem. |
| 4 | **Plechová tabule se dvěma nečitelnými písmeny** nad rampou | `c3-rampa` | Staré nápisy | Pokusit se přečíst | Z původního konceptu. |
| 5 | **Rampa se železnými úchyty a dvě lávky** | `c3-rampa` | Překladiště pramic | Vyzkoušet | Hlavní prvek hádanky. |
| 6 | **Vodočet** (rysky výšky hladiny) | `c3-kanal-vodocet` | Zápisy a měření | Změřit s Lukášem pásmem | Atmosféra. |
| 7 | **Lukášův dalekohled po dědovi** | `c3-udoli-vyhled` | Pozorování | Rozhlédnout se | Lukášův, ne objev. |
| 8 | **Kotva s řetězem** v tůni | `c3-kanal-kotva` | Staré lodě | Prohlédnout | Stará, nepoužitelná. |
| 9 | **Pokladní kniha překladiště** v plechové krabici | `c3-kanal-pristav` | Účty a zápisy | Číst (tuny uhlí, počet pramic) | Ukazuje rozsah dávné plavby. |
| 10 | **Parní hvizd z Kotlů** | `c3-kanal-hluk`, `c3-dok-1` | Kotelna, směny | Poznat čas podle hvizdu | Přirozené hodiny. |
| 11 | **Hrnek obrácený dnem vzhůru** na lávce | `c3-dvur-hrnek` | Značka tajné postavy | Všimnout si | Předehra k muži v kabátě (Kapitola 4). |
| 12 | **Zrezlé hodiny na zdi doku** (zastavené) | `c3-dok-1` | Zastavený čas | Podívat se | Atmosféra. |
| 13 | **Velká mapa města** v zeměpisném kabinetu | `c3-skola-mapa-cteni` | Mapy a plány | Prohlédnout, zapamatovat | Ukazuje Stínadla, pruh polí a lesa, údolí s potokem, novou zástavbu a konečnou. |

---

## 6. Hádanky a drobné zápletky kapitoly

### 6.1 Přechod přes práh (ve dvou)

**Zadání pro hráče:** práh splavu je vyšší než Jarek, voda hlasitě padá a tůň pod ním je hluboká. Dovnitř jde jen se Lukášem.

| Metoda | Co dělá Jarek | Co dělá Lukáš | Riziko |
|---|---|---|---|
| **Lano** | Šplhá po ostění vedle vodopádu. | Uvázal lano k vrbě a drží. | Hod: 3–6 projde, 1–2 sklouzne do tůně (mokrý, ale Lukáš ho vytáhne). |
| **Lávky** | Zpevní prkna, přenáší je. | Měří vzdálenost pásmem a vybírá nosná prkna. | Bez hodu, zdlouhavé (čas!). |
| **Nechat to** | | | „Dnes ne“ je vždy možné. |

Obě metody **vyžadují oba kluky**. Pokud se k tomu hráč dostane po neúspěchu, existuje vždy jistá cesta (lávky).

### 6.2 Zdymadlo u doku: kdo to zná?
V doku stojí před kluky zavřená vrata Dolního zdymadla. Podle toho, co Jarek ví, se scéna liší:

| Situace | Scéna | Výsledek |
|---|---|---|
| **Jarek ještě nebyl u Vetešníka** (nemá `vetechnik-balicek`) | `dok-napoveda`: kluci se pokusí vrata pohnout, marně. Lukáš: „Ty vaše Stínadla jsou tak stará, tam přece musí být někdo, kdo si pamatuje, jak se to zdymadlo otvírá.“ | Frustrace, ale směr: Vetešník. Uzel `c3-dok-napoveda` odemkne v rozcestníku volbu Vetešníka. Den končí. **Rozhoduje o začátku Kapitoly 4**: Vetešník je pak první krok. |
| **Jarek už Vetešníka navštívil** (má `vetechnik-balicek`) | `dok-listek`: Jarek pozná zdymadlo z lístku. | Zdymadlo patří až do Kapitoly 4, dnes se neotevírá. Jarek ví, že příště půjde sám (Lukáš odjíždí). Kapitola 4 pak začne rovnou v Kotlech, bez Vetešníka. |

### 6.3 Mapa města (drobná zápletka ve škole)
Kluci nepotřebují mapu kopírovat ani překreslovat. Stačí se na ni podívat a ujistit se, **kam asi voda odtéká** (potok je přirozený odtok) a **kudy je k němu nejrychleji**. Hrubý školní atlas potok za Stínadly nezachycuje, Lukáš má jen plánek centra. Velká mapa města visí v zeměpisném kabinetu. Tři způsoby, jak se k ní dostat:

| Způsob | Co se děje | Riziko |
|---|---|---|
| **Zeptat se zeměpisáře** (`skola-zemepisar`) | Učitel se zeptá, proč. Referát stačí. | Žádné, ale zdržení. |
| **Pomoci nosit mapy** (`skola-mapa-pomoc`) | Protislužba: po hodině odnést svitky. Na mapu se při tom dostanou. | Čas. |
| **Nahlédnout dveřmi kabinetu** (`skola-mapa-nahled`) | Podívat se o přestávce, než učitel přijde. Hod: 3–6 stihnou, 1–2 učitel přijde. | Učitel přijde, pak `skola-zemepisar`. |

Všechny tři cesty vedou ke čtení mapy (`skola-mapa-cteni`) a odtud k úvaze o trase (`skola-trasa`):

| Trasa | Úvaha | Výsledek |
|---|---|---|
| **Tramvají na druhou stranu údolí** | Tramvaj objíždí Stínadla po vnějším okruhu a konečná je hned nad údolím. | Správně, nejrychlejší. |
| **Pěšky přes Stínadla a pak přes pole** | Dlouhá cesta ulicemi a potom zorané pole, které je v tuto dobu bahnité a špatně průchozí. Zabralo by to hodiny. | Rozumné odmítnutí (`skola-trasa-pole`), ne past. |

---

## 7. Seznam obrazovek

Sloupce: **ID** | co se děje | volby (→ cíl) | podmínky a poznámky. Všechna ID mají prefix `c3-`. Tučně jsou **povinné** obrazovky nejkratšího průchodu. Kostky jsou zapsány jako „→ cíl (hod …)“.

### A. Škola, mapa a trasa (13)

| ID | Obsah | Volby | Podmínky / poznámky |
|---|---|---|---|
| **uvod** | Pátek ráno ve škole. Lukáš zítra v sedm odjíždí vlakem k tetě. Jarek chce říct o propusti. | → skola-uvaha; → rozcestnik „Dnes ne“ | Vstup z rozcestníku (`showAfterAny: [c2-zaver]`). |
| **skola-uvaha** | Jarek vypráví o zatopené propusti. Lukáš: „Když voda přitéká, musí i odtékat.“ | → skola-pravda; → skola-castecne | |
| skola-pravda | Jarek přizná, že lhal, když si bral baterie. Lukáš se jen ušklíbne: „Já to věděl.“ | → skola-dluh (`showAfterAny` [k0-baterie-pomoc]); → skola-mapa | |
| skola-castecne | Jarek zamlčí, odkud přesně to ví. Lukáš to nechá být, ale všimne si. | → skola-dluh (`showAfterAny` [k0-baterie-pomoc]); → skola-mapa | |
| skola-dluh | Jarek splatí protislužbu: výkaz a třídní kniha. Drobná scéna. | → skola-mapa | Připomenutí `k0-baterie-pomoc`. |
| **skola-mapa** | Kudy asi voda odtéká? Školní atlas je moc hrubý, Lukáš má jen plánek centra. Velká mapa města visí v zeměpisném kabinetu. | → skola-zemepisar; → skola-mapa-pomoc; → skola-mapa-nahled | Drobná zápletka (§ 6.3). |
| **skola-zemepisar** | Zeměpisář se zeptá, proč. Referát stačí a smějí se podívat. | → skola-mapa-cteni | |
| skola-mapa-pomoc | Po hodině odnést svitky map. Na mapu se při tom dostanou. | → skola-mapa-cteni | Protislužba. |
| skola-mapa-nahled | Nenápadně nahlédnout dveřmi kabinetu o přestávce, než učitel přijde. **Hod**: 3–6 stihnou, 1–2 učitel přijde. | → skola-mapa-cteni (hod 3–6); → skola-mapa-nahled-pad (hod 1–2) | Kostka. |
| skola-mapa-nahled-pad | Učitel se vrací a přistihne je u dveří. Musí vysvětlit. | → skola-zemepisar | Opakovatelné. |
| **skola-mapa-cteni** | Velká mapa města: Bílé domy, Rozdělovací, Stínadla, pruh polí a lesa, údolí s potokem (modrá čára), za ním nová zástavba a konečná tramvaje. Potok je přirozený odtok: sem musí voda z kanálu vytékat. Lukáš: děda o splavu vyprávěl. | → skola-trasa | Artefakt 13. |
| **skola-trasa** | Nejrychlejší cesta k potoku? Tramvají po vnějším okruhu na druhou stranu údolí, nebo pěšky přes celá Stínadla a pak přes pole. Jarek zkontroluje výbavu. | → tramvaj-1 „Tramvají na druhou stranu údolí“ (`requires` lampa, provaz, kreda); → skola-trasa-pole „Pěšky přes Stínadla a pole“; → rozcestnik „Dnes ne“ | Lukáš musí být brzy doma. |
| skola-trasa-pole | Lukáš to spočítá: Stínadla křížem krážem, potom zorané pole, které je v tuto dobu bahnitá past. Trvalo by to hodiny. | → skola-trasa | Rozumné odmítnutí, ne past. |

### B. Cesta ven z města a sestup do údolí (10)

| ID | Obsah | Volby | Podmínky / poznámky |
|---|---|---|---|
| **tramvaj-1** | Rozdělovací třída, nástup do tramvaje. Lukáš koupí lístky. Tramvaj nejede Stínadly, objíždí je po vnějším okruhu. | → tramvaj-pruvodci; → tramvaj-okno; → konecna | |
| tramvaj-pruvodci | Průvodčí se ptá: „Kampak, hoši?“ Pravda, nebo vymluva. | → konecna | Dospělí obcházíme. |
| tramvaj-okno | Jízda kolem Stínadel. Lukáš poprvé vidí jejich střechy a komíny z druhé strany. Jarek ukazuje, kde bydlí. | → konecna | Charakter přátelství. |
| **konecna** | Konečná v nové zástavbě na druhé straně údolí. Stavby, plot, cesta dolů. | → udoli-vyhled; → udoli-1 | |
| udoli-vyhled | Kopeček s výhledem. Lukášův dalekohled po dědovi. Údolí, potok, splav, dým z Kotlů. | → udoli-1 | Artefakt 7. |
| **udoli-1** | Svah dolů do údolí, křoví, stezka. Zástavba nahoře zůstává za nimi. | → vrby; → potok-1 | |
| vrby | Staré vrby, dutý strom. | → vrby-hnizdo; → potok-1 | |
| vrby-hnizdo | **Hnízdo**: plechovka s kuličkami a mapou potoka. | → potok-1 | Artefakt 3. |
| **potok-1** | Břeh potoka. Dál po proudu je pruh polí a lesa a za ním Stínadla. | → patnik; → rampa | |
| patnik | **Zapomenutý hraniční patník**: tři vlnovky, cizí značka. Označoval dřívější hranici města, které od té doby narostlo dál. | → rampa | Artefakt 1. |

### C. Splav a vstup (10)

| ID | Obsah | Volby | Podmínky / poznámky |
|---|---|---|---|
| **rampa** | Betonová rampa, lávky, plechová tabule. | → lahev; → splav-1 | Artefakty 4 a 5. |
| lahev | Láhev ve spáře, značka „obrácený háček s křížkem“. | → splav-1 | Artefakt 2. |
| **splav-1** | Kamenná zeď, klenutý otvor, voda hlasitě padá. Jak dovnitř? | → splav-merit; → vstup | |
| splav-merit | Lukáš měří otvor pásmem: „široký na dvě paže“. | → splav-1 | Naznačí šířku lodi. |
| **vstup** | Rozhodnutí: lano, lávky, nechat. | → vstup-lano; → vstup-lavky; → rozcestnik „Dnes ne“ | Vyžaduje oba. |
| vstup-lano | Lukáš uváže lano k vrbě. **Hod**: 3–6 projde, 1–2 pád. | → vstup-uvnitr (hod 3–6); → vstup-pad-1 (hod 1–2) | Kostka. |
| vstup-pad-1 | Tůň, chlad, Lukáš ho vytáhne za lano. | → vstup; → ustup-mokry „Dnes dost“ | První neúspěch. |
| vstup-lavky | Oprava lávek: prkna, pásmo, trpělivost. | → vstup-uvnitr | Jistá cesta. Zabere čas. |
| **vstup-uvnitr** | Vnitřek kanálu za prahem. Tma, hukot zezadu, tichá voda před sebou. | → cas-1 | |
| **cas-1** | Lukášovy hodinky: půl páté. | → kanal-1 | První kontrola času. |

### D. Úsek 6 uvnitř kanálu (13)

| ID | Obsah | Volby | Podmínky / poznámky |
|---|---|---|---|
| **kanal-1** | Kamenný zához, stěny, proud za zády. | → kanal-vodocet; → kanal-retez | |
| kanal-vodocet | **Vodočet**: rysky na stěně, Lukáš měří. | → kanal-1 | Artefakt 6. |
| **kanal-retez** | Vodicí řetěz na stěně, pomalu se přidržují. | → kanal-pristav; → ulice-1; → kanal-cihly | |
| kanal-pristav | Boční výklenek, **pokladní kniha** v plechové krabici. | → kanal-retez | Artefakt 9. |
| ulice-1 | Kanál se otevírá do ulice (zábradlí nahoře, dva metry nad hladinou). Nouzový výstup. | → ulice-lukas; → kanal-retez | |
| ulice-lukas | Lukáš vylezl nahoru a hlídá na chodníku. Jarek postupuje po řetězu. | → kanal-cihly | Role: Lukáš hlídá. |
| **kanal-cihly** | Přechod kámen → cihly. Zvuk Kotlů sílí. | → kanal-hluk; → kanal-spolu | |
| kanal-spolu | Klidná chvíle: dialog (škola, zítřejší odjezd, rodiče, co bude). Tři témata. | → kanal-hluk | Charakter přátelství. |
| **kanal-hluk** | Hukot bucharů, syčení páry. Čas poznají podle hvizdu. | → cas-2; → kanal-kotva | Artefakt 10. |
| kanal-kotva | **Kotva** s řetězem v tůni. | → cas-2 | Artefakt 8. |
| **cas-2** | Čtvrt na šest. Do večera zbývá hodina. | → dok-1; → ustup-pozde „Vrátit se“ | |
| ustup-pozde | Rozumný ústup. Lukáš musí domů. | → rozcestnik | Den se nezapočte. |
| ustup-mokry | Kluci mokří, zpátky domů. | → rozcestnik | Den se nezapočte. |

### E. Dok Staré slévárny, Bod 6 (13)

| ID | Obsah | Volby | Podmínky / poznámky |
|---|---|---|---|
| **dok-1** | Dok ve Stínadlech: vlažná voda, železný žebřík, zastavené hodiny, hvizd o šesté. | → dok-zdymadlo; → dok-mapa; → dok-zebrik | Artefakt 12. |
| dok-zdymadlo | Lukáš posvítí: zavřená vrata Dolního zdymadla. Jak se otevírají? | → dok-napoveda (`hideAfterAny` [c4-vet-balicek]); → dok-listek (`showAfterAny` [c4-vet-balicek]); → dok-1 | § 6.2. |
| dok-napoveda | Marná snaha. Lukáš: „Ty vaše Stínadla jsou tak stará, tam přece musí být někdo, kdo si pamatuje, jak se to zdymadlo otvírá.“ | → dok-1 | Odemkne v rozcestníku volbu Vetešníka. Frustrace, den končí. |
| dok-listek | Jarek pozná zdymadlo podle Vetešníkova lístku. Dnes na to už není čas. Příště sám. | → dok-1 | Zdůvodnění sólo Kapitoly 4. |
| **dok-zebrik** | Žebřík na uhelnou rampu. Lukáš leze první a signalizuje. | → dvur-1 | |
| **dvur-1** | Uhelný dvůr: hluk, střídání směn, dělníci s kapsami. Jarkův otec tu pracuje na směny. | → dvur-odvedeni; → dvur-ukryt; → dvur-hrnek | |
| dvur-odvedeni | Lukáš se ptá dělníka na cestu na Rozdělovací. Jarek se proplíží. | → dvur-ven | Role: Lukáš. |
| dvur-ukryt | Jarek se schová za hromadou uhlí. **Hod**: 3–6 projde, 1–2 chycen. | → dvur-ven (hod 3–6); → ustup-kotly (hod 1–2) | Kostka. |
| ustup-kotly | Mistr směny ho pozná („syn našeho topiče“) a odvede ven. | → rozcestnik | Den se nezapočte. |
| dvur-hrnek | Hrnek obrácený dnem vzhůru na rezavé lávce. Někdo tu byl. | → dvur-1 | Artefakt 11. |
| **dvur-ven** | Vlečková brána, otevřený zámek. Venku ulice Kotlů. | → cas-3 | Zpátky se nevrací. |
| **cas-3** | Půl sedmé. Nejvyšší čas jít domů. | → zaver-cesta | |
| dok-mapa | Společné kreslení mapy doku a zdymadla (sedí na lavici u rampy). | → dok-1 | Volitelné, kdykoli v doku. |

### F. Závěr (6)

| ID | Obsah | Volby | Podmínky / poznámky |
|---|---|---|---|
| **zaver-cesta** | Delší scéna (jeden uzel, asi 600 slov): pěšky domů přes Stínadla. Jarek ukazuje Lukášovi pár míst (Provaznická, Ostružnický dvůr s pumpou, Sirotčí dvůr, ústí Ztracené uličky s plotem k Bílým domům, věž v Podzvoničním) a **vypráví jen to, co skutečně ví**, tedy málo. Na konci poprvé mluví o Stínadlech *spolu*, ne nad sebou: základ pro přátelství. K Rozdělovací už se nemusí stát nic zvláštního. | → zaver-lukas | Pěšky, ne přes splav a ne tramvají. Návrat do světa Stínadel pro hráče. |
| **zaver-lukas** | Rozloučení na Rozdělovací. Lukáš: „Zítra v sedm vlak. V neděli večer jsem zpátky. Ale doma chci vidět mapu.“ Půjčí Jarkovi **hodinky**: „Vrať mi je v pondělí.“ | → zaver-svedectvi | Zdůvodnění sólo Kapitoly 4. |
| **zaver-svedectvi** | Jarek doma: mapa, Lukáš „zapsán“ do sebe. | → zaver | `grant`: `svědctvi-lukase`. |
| **zaver** | Mapa: Bod 6, Bod 7, zavřené zdymadlo. Co zakreslit? | → zaver-jiste; → zaver-odhad | Poctivost mapy. |
| **zaver-jiste** | Jen co viděli. `grant`: `splav`. | → rozcestnik | **Konec kapitoly.** Odemkne Kapitolu 4 (Kotly, a Vetešník, pokud ho Jarek ještě nezná). |
| zaver-odhad | I odhad. `grant`: `splav`. | → rozcestnik | Stejný mechanický následek. |

**Souhrn:** A 13 + B 10 + C 10 + D 13 + E 13 + F 6 = **65 obrazovek**.

---

## 8. Co hráč na první průchod nemusí vidět

| Část | Podmínka, aby se objevila |
|---|---|
| Splácení Lukášova dluhu (`skola-dluh`) | Dřív zvolit pomoc u Lukáše v prologu (`k0-baterie-pomoc`). |
| Cesta k mapě: pomoc, nahlédnutí, přistižení učitelem | Zvolit jinou cestu než přímý dotaz. |
| Odmítnutí cesty přes Stínadla a pole | Zvolit ji v `skola-trasa`. |
| Kopec s dalekohledem, hnízdo ve vrbách, patník, láhev | Zvolit boční odbočky. |
| Pohled z tramvaje na Stínadla | Zvolit `tramvaj-okno`. |
| Měření otvoru, vodočet, pokladní kniha, kotva | Zvolit boční odbočky v kanálu. |
| Nouzový výstup do ulice | Volba na `kanal-retez`. |
| Hrnek na lávce | Prozkoumat uhelný dvůr. |
| Lávky místo lana | Pád při lanu, nebo zvolit je rovnou. |
| Jedna ze dvou scén u zdymadla | Podle toho, zda hráč už byl u Vetešníka. |

---

## 9. Kostky, selhání a ústupy

| Místo | Hod | Selhání | Následek |
|---|---|---|---|
| `skola-mapa-nahled` | 3–6 stihnou | `skola-mapa-nahled-pad` | Učitel přistihne, vysvětlit, pak `skola-zemepisar`. |
| `vstup-lano` | 3–6 projde | `vstup-pad-1` | Mokrý, Lukáš ho vytáhne. Pak jistá cesta: lávky. |
| `dvur-ukryt` | 3–6 projde | `ustup-kotly` | Mistr směny ho odvede, den se nezapočte. |

**Zásady:**
1. **Žádné trvalé zablokování.** Po `vstup-pad-1` jsou lávky pořád k dispozici (jistá cesta).
2. Ústupy (`ustup-*`) **nezapočtou den**.
3. Lukáš je vždy po ruce (nesmí zmizet). Jeho „dnes ne“ se nehraje na strach, ale na čas.

---

## 10. Čas a Lukáš

- **Den:** pátek. Ráno škola a mapa, odpoledne výprava. V sobotu ráno Lukáš odjíždí s rodiči vlakem k tetě na víkend (vrací se v neděli večer).
- **Lukášova doba:** doma večer sbalit se. Kontroly času: `cas-1` (půl páté), `cas-2` (čtvrt na šest), `cas-3` (půl sedmé).
- **Hvizd z Kotlů o šesté:** střídání směn, přirozené hodiny (Lukáš má hodinky).
- **Zdůvodnění sólo Kapitoly 4:** Lukáš o víkendu u tety (řekne v `zaver-lukas`).

---

## 11. Napojení na zbytek hry

- **Vstup z rozcestníku:** volba „V pátek ve škole zkusit Lukáše: kudy ta voda odtéká?“ (`showAfterAny: [c2-zaver]`, `hideAfterAny: [c3-zaver]`).
- **Mapa:** Bod 7 a Bod 6 odemčeny (přístupové body 6 a 7).
- **Inventář:** `svědctvi-lukase`, `splav`.
- **Vetešník:** volba v rozcestníku (epizoda Kapitoly 4) se odemkne po `k1-rozhovor`, `ema` **nebo** `c3-dok-napoveda`.
- **Odemkne:** Kapitolu 4 (Dolní zdymadlo a Kotly, sólo). Volba v rozcestníku „Do Kotlů, k dolnímu zdymadlu“ (`showAfterAny: [c3-zaver]`).
- **Staré uzly:** soubor `02` (Splav, `k2-*`) se nahradí touto kapitolou. Starý text lze použít jako zdroj popisů (otvor, rampa, tabule, potok).

---

## 12. Technické poznámky pro JSON

- Všechny klíče `c3-…`. Dvě nové položky inventáře nejsou potřeba.
- Rozcestník (`chapters/01…json`) potřebuje novou volbu a úpravu podmínky u Vetešníka.
- Hod: `sides: 6`, rozsahy bez mezer, `success: true` u dobrého rozsahu.
- Opakování po neúspěchu: vlastní uzel (`vstup-pad-1`, `skola-mapa-nahled-pad`), nikdy počítadlo.
- Souborové dělení: `chapters/03-kapitola-03.json`.
- Slovo „okrsek“ se nepoužívá, správně je **čtvrť**.

---

## 13. Rozhodnutí a otevřené otázky

**Rozhodnuto:**
1. **Hraniční patník** je zapomenutý milník dřívější hranice města. Město od té doby narostlo dál (viz `world.md`).
2. **Dluh za baterie:** stačí drobná scéna.
3. **Zdymadlo bez Vetešníka:** konec dne a Lukášova nápověda (§ 6.2). S balíčkem pozná Jarek zdymadlo a ví, že příště půjde sám.
4. **Otec v Kotlech:** stačí mistr směny (žádný přímý střet v této kapitole).
5. **Název:** „Splav a hraniční potok“.

**Otevřené:**
1. **Odznak a zdymadlo.** Pokud si Jarek vzal Vontský odznak (Kapitola 2) a nezná postup u zdymadla, může u Vetešníka odznak vyměnit za lístek s pořadím (viz Kapitola 4, `vet-odznak-prodat`). Pro Kapitolu 3 to nemá přímý dopad.
2. **Zdymadlo** patří celé do Kapitoly 4 (potvrzeno). Lukášova nápověda v `dok-napoveda` určuje začátek Kapitoly 4: bez balíčku začne Vetešníkem, s balíčkem rovnou v Kotlech.
