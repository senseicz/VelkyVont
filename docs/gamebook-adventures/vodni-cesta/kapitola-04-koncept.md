# Kapitola 4: Dolní zdymadlo a Kotly (koncept)

Pracovní soubor pro **Kapitolu 4 = Úsek 5** (od Bodu 5, Dok Staré slévárny v Kotlech, přes Dolní zdymadlo proti proudu až k zatopené propusti pod Cechovní síní). Kapitola je **sólo** a **časově uzavřená na víkend**: Lukáš odjel v sobotu ráno vlakem k tetě a vrací se v neděli večer. Součástí je **epizoda Vetešník** (Lampářská), která poskytuje nástroje a znalosti pro zdymadlo. Tento dokument je kostra příběhu a mapa obrazovek. **Stav: napsáno** v `chapters/04-kapitola-04.json` (uzly `c4-…`). Tento koncept je po napsání jen referenční (kostra a rozhodnutí); při rozporu platí JSON.

Souvislosti: `adventure.md` (§ 0, § 3a, § 3b), `world.md`, `kapitola-02-koncept.md` (zatopená propust), `kapitola-03-koncept.md` (dok, zavřené zdymadlo, půjčené hodinky).

---

## 1. Zadání a rámec

| Bod | Rozhodnuto |
|---|---|
| Role | **Sólo.** Lukáš je o víkendu u tety. Před odjezdem půjčil Jarkovi **hodinky** („vrať mi je v pondělí“). Mají být vidět v kontrolách času. |
| Čas | **Sobota a neděle.** Kapitola musí být splněna do nedělního večera, kdy se Lukáš vrací. V pondělí ve škole vrací Jarek hodinky (Kapitola 5). |
| Pravidlo víkendu | Po vstupu do sobotního hubu (`c4-sobota`) **kapitola nemá východ do rozcestníku**. Žádný ústup neruší den. Všechna selhání jsou měkká a vždy vedou dál. Hráč se může rozhodnout jen *co* udělá v sobotu a že přejde na neděli. |
| Vstup | Z rozcestníku po `c3-zaver` („V sobotu do Kotlů a k dolnímu zdymadlu“). Epizoda Vetešník je dostupná i samostatně z rozcestníku po `k1-rozhovor`, `ema` nebo `c3-dok-napoveda`. Před objevením Dolního zdymadla (`c3-dok-zdymadlo`) má jen ranou variantu bez otázky na ovládání zdymadla (`c4-vet-2-early`). |
| Cíl | Otevřít Dolní zdymadlo a dostat se do horního bazénu až k **zatopené propusti**. Zjistit, že mezi Bodem 3 (Kapitola 2) a Bodem 5 jde o jediný zatopený oblouk. |
| Pointa na konci | Propust je z obou stran stejná. Délku **vyvodí z mapy**: dvě strany se míjejí na necelých dvacet kroků. Spojení je zakresleno čárkovaně, bez možnosti projít. |
| Hlavní hádanka | Pořadí kroků u zdymadla (zavřít dolní vrata, napustit komoru, teprve potom horní závora). S Vetešníkovým lístkem jde přímo, bez něj zkouškou. |
| Vedlejší linka | **Muž v tmavém kabátě** (jedna odpověď na jednu otázku). Není nutná. |
| Rodinná linka | **Jarkův otec** pracuje v Kotlech na sobotní směně. Setkání není střet, ale zvláštní tichý okamžik. Žádný přísnější následek. |
| Délka | **76 obrazovek**, nejkratší průchod 21 (s balíčkem) až 22 (bez), běžný první průchod 35–50. |
| Mantinely | Žádná magie ani digitální technika, žádná smrt ani zbraně. Dospělé obcházíme. Voda ve zdymadle nikoho neunáší, jen zebe. |
| Neobsahuje | Ježek v kleci, Vontské kroniky jako předmět. Rychlé šípy a Kočičí pracky ne (v této kapitole se nevyskytují). |

---

## 2. Příběh v kostce

**Sobota.** Lukáš už sedí ve vlaku a Jarek je poprvé po dlouhé době sám. Stojí před ním zavřené Dolní zdymadlo a na ruce má Lukášovy hodinky. Má celý den. Může zajít k **Vetešníkovi** do Lampářské: za donášku bedny přes Rozdělovací mu Vetešník dá starý klíč, lístek s pořadím kroků a tyč správce zdymadla. Pokud si Jarek vzal odznak z Kapitoly 2, může ho Vetešníkovi vyměnit za postup u zdymadla. Odpoledne může zajít do Kotlů a prozkoumat je zvenku: kluk u pece, hučák, kotelna s docházkovými známkami. Pracuje tu i **Jarkův otec**. Sobotní směna končí brzy a hráč se dozví, že **v neděli v Kotlech nikdo není**.

**Neděle.** Kotly jsou tiché. Jen ve vrátnici spí hlídač a vlečková brána je zavřená na zámek, jehož klíč visí na hřebíku. Jarek sestoupí do doku, kde stojí zdymadlo. Je masivní a nejde násilím: vrata drží tlak vody a musí se otevírat **v pořádku**. Zdymadlo se dá otevřít podle lístku, nebo vlastními chybami. V doku se mu ozve **muž v tmavém kabátě**, který zná značky a potřebuje ruku s kameny v odtoku. Za pomoc odpoví na jednu otázku a víc ne.

Až se vrata otevřou, Jarek vstoupí do horního bazénu. Staré kůly, říční písek a křídové značky ukazují, že tudy chodil ještě někdo. Na konci stojí zatopený oblouk, který zná z druhé strany. Z mapy vyvodí, že je to jedna a ta samá propust. Otevřít nejde, ale mapa je poctivější než kdy dřív. V neděli večer se Lukáš vrací domů a zítra mu Jarek vrátí hodinky.

**Téma kapitoly:** *kdo tu byl před tebou* a *co se vrací na místo*. Vetešníkův dluh („Vrať to na místo“) a deník správce zdymadla s půjčkou tyče spolu souvisejí. Jarek smí tyč vrátit na hák u pultu.

---

## 3. Geografie kapitoly

```
 SOBOTA                                              NEDĚLE
 LAMPÁŘSKÁ ─ Vetešník (epizoda: bedna, balíček)      KOTLY (tichá neděle): vlečková brána ─ uhelný dvůr
 KOTLY (sobotní směna): kotelna, hučák, kluk,                │ žebřík
         otec, docházkové známky                              ▼
                                                     BOD 6: DOK STARÉ SLÉVÁRNY ─ rezavá lávka ─ obslužná chodba (muž v kabátě)
                                                              │
                                                              ▼
                                                     DOLNÍ ZDYMADLO: dolní vrata ─ komora (rysky) ─ lávka správce (pult, deník) ─ horní vrata
                                                              │
                                                              ▼
                                                     HORNÍ BAZÉN: kůly ─ písek ─ křídové značky ─► ZATOPENÁ PROPUST
                                                                              (z druhé strany znáš z Kapitoly 2: Cechovní síň, Bod 3)
```

---

## 4. Mechaniky a využití inventáře

| Položka | Využití v kapitole |
|---|---|
| `vetechnik-balicek` | Klíč, lístek s pořadím kroků, tyč správce zdymadla. Dává zkratku (`zd-listek`) a lepší šanci u horních vrat. Získá se **jen při přijetí práce, nebo výměnou za odznak** (nikdy při odmítnutí). |
| `denik-zavesnika` | **Uděluje se zde** (`zd-pult`). Název pro hráče: Deník správce zdymadla. |
| `lampa`, `baterie`, `provaz`, `kreda` | Obvyklé. Provaz zajišťuje lávku, křída značí cestu. |
| `mapa` | Klíčová pro závěrečné vyvození délky propusti (`horni-mereni`). |
| `svědctvi-lukase` | Jarek ho už má. V této kapitole má jen kosmetickou roli (hodinky). |

**Hodinky od Lukáše:** tři kontroly času (`kotly-1`, `dok-1`, `horni-1`).

**Bez balíčku:** tyč na háku u pultu chybí (někdo ji půjčil). Jarek najde na lávce u pultu náhradní páčidlo (`zd-lavka`), které má horší šanci u horních vrat (4–6 místo 2–6). Postup tedy nikdy není zablokován.

**Žádný ústup neruší den.** Víkendová struktura je pevná. Vynuceně měkká selhání:
- pád do vody u zdymadla (`zd-voda`, `zd-voda-2` s tyčí, `zd-voda-p`, `zd-voda-2p` s páčidlem) znamená chlad a zdržení, ne konec (Jarek se osuší u kamen v kotelně nebo si prostě pomůže, text to popíše),
- setkání s otcem v sobotu nanejvýš ukončí sobotní průzkum Kotlů (otec ho odvede domů, `kotly-domov`) a hráč pokračuje nedělí.

---

## 5. Vedlejší artefakty (nepovinné, mimo inventář)

| # | Artefakt | Kde | Foglarova inspirace | Co s ním hráč může | Poznámka |
|---|---|---|---|---|---|
| 1 | **Pult správce zdymadla** se zastavenými hodinami a promočeným sešitem | `zd-pult` | Zastavený čas | Podívat se, kolik ukazují | Hodiny dávno nikdo nenatáhl. Stojí proto, že se o ně přestal někdo starat. |
| 2 | **Prázdný hák na tyč** | `zd-pult` | „Co chybí“ | Všimnout si | Naznačuje Vetešníkův dluh. |
| 3 | **Docházkové známky** na tabuli v kotelně, mezi nimi otcovo číslo | `kotly-kotelna` | Dělnické Stínadla | Podívat se, dotknout se | Citlivá chvíle. |
| 4 | **Parní hučák**: kód píšťal (dlouhá = začátek, tři krátké = pozor) | `kotly-hucak` | Signály a kódy | Naučit se kód | Vysvětlí Kotly a prozradí, že v neděli se nedělá. |
| 5 | **Rezavá lávka s hrnkem dnem vzhůru** | `muz-hrnek` | Značka tajné postavy | Všimnout si | Navazuje na Kapitolu 3. |
| 6 | **Značka SEM** (vlnovka s ostrým zlomem) a **obrácený háček s křížkem** | `muz-hrnek`, `muz-konec` | Vontské křídové značky | Přečíst (první stupeň) | Kompatibilní s Kapitolou 3. |
| 7 | **Nástěnný kalendář s tečkami každé pondělí** | `muz-dvere` | Rituály tajné postavy | Číst | Nic neodhaluje. |
| 8 | **Kůly na vyvazování šífů** | `horni-kuly` | Plavební památky | Prohlédnout | Atmosféra. |
| 9 | **Křídové značky na pravé stěně** (staré, někdo tudy chodil) | `horni-znacky` | Stopy předchůdců | Zapsat, zvážit | `kredova-znacka` hráč už má z Kapitoly 2. Tady značky jen pokračují. |
| 10 | **Úzkokolejné kolejnice** na uhelném dvoře | `dvur` | Průmyslové Stínadla | Prohlédnout | Atmosféra. |
| 11 | **Provozní zápis „neohlášený šíf, pečeť na horních vratech drží“** | `zd-denik` | Záhady v zápisech | Číst | Nevysvětluje se. |
| 12 | **Pískovcové kvádry zříceného ostění** v odtoku | `muz-kameny` | Fyzická práce | Zvedat | Spolupráce s mužem. |

---

## 6. Hádanka zdymadla

**Zadání pro hráče:** vrata drží obrovský tlak, silou nejdou. Je třeba pochopit pořadí.

| Krok | Správně | Chybný krok a důsledek |
|---|---|---|
| 1 | Zkontrolovat, že **dolní vrata** jsou zavřená (`zd-dolni`). | Nezavřít: komora se nenaplní. |
| 2 | **Napustit** komoru napouštěcím stavidlem (`zd-napust`). | Napustit bez zavřených dolních vrat: klapka jen hučí a zapadne (`zd-spatne-stavidlo`). |
| 3 | Až hladina dosáhne horní rysky, otočit **horní závoru** (`zd-horni`). | Zatáhnout za řetěz předčasně: protizávaží táhne zpět (`zd-spatne-retez`). |

**Zkratky a nástroje:**
- S lístkem od Vetešníka (`zd-listek`) hráč přeskočí zkoušení a jde rovnou správně.
- S Vetešníkovou tyčí je šance u horní závory **2–6**. S náhradním páčidlem **4–6**.
- Selhání (pád do komory) je jen mokro: `zd-voda`, `zd-voda-2`. Po druhém pádu přijde jistá cesta (`zd-jiste`). Jarek se vždy nějak osuší (kamna v kotelně, slunce na lávce) a pokračuje.

---

## 7. Seznam obrazovek

Sloupce: **ID** | co se děje | volby (→ cíl) | podmínky a poznámky. Všechna ID mají prefix `c4-`. Tučně jsou **povinné** obrazovky nejkratšího průchodu. Kostky jsou zapsány jako „→ cíl (hod …)“.

### A. Sobota: ráno a epizoda Vetešník (15)

| ID | Obsah | Volby | Podmínky / poznámky |
|---|---|---|---|
| **uvod** | Sobota ráno. Lukáš už sedí ve vlaku, Jarek má hodinky na zápěstí a celý víkend před sebou. Zavřené zdymadlo ho nepustí z hlavy. Pokud Lukáš v `c3-dok-napoveda` poradil, vede první krok k Vetešníkovi. | → vet-1; → kotly-1; → sobota-vecer „Sobotu přeskočit“; → rozcestnik „Dnes ne“ | **Jediný východ do rozcestníku.** `vet-1`: `showAfterAny` [k1-rozhovor, ema, c3-dok-napoveda], `hideAfterAny` [vet-balicek]. |
| sobota | Hub soboty po návratu z Vetešníka nebo z Kotlů. Hodinky: kolik je. | → vet-1 (stejné podmínky); → kotly-1; → sobota-vecer „Jít domů, je večer“ | Žádný východ do rozcestníku. |
| vet-1 | Lampářská: krám, petrolejka, Vetešník. | → vet-2 „Říct rovnou: jak se otevírá zdymadlo“ (`showAfterAny` [c3-dok-zdymadlo, c3-zaver]); → vet-2-early „Říct rovnou: staré věci z kanálu“ (`hideAfterAny` [c3-dok-zdymadlo, c3-zaver]); → vet-1b „Prohlédnout krám“ | Přepis `k4-1`. Epizodu lze zahájit i přímo z rozcestníku; před objevením zdymadla se ptá jen na staré věci z kanálu. |
| vet-1b | Prohlídka: visací zámky, lžičky, kluci s blokem. | → vet-2 „Zeptat se na zdymadlo“ (`showAfterAny` [c3-dok-zdymadlo, c3-zaver]); → vet-2-early „Zeptat se na staré věci z kanálu“ (`hideAfterAny` [c3-dok-zdymadlo, c3-zaver]) | Atmosféra. |
| vet-2-early | Raná varianta: Vetešník mluví o starém kanálu a zdymadlech obecně, pak nabídne práci s bednou. | → vet-bedna; → vet-2b; → vet-odznak (`showAfterAny` [c2-stoka-odznak-vzit], `hideAfterAny` [vet-balicek]) | Používá se před `c3-dok-zdymadlo`. |
| vet-2 | Vetešník vysvětlí: kanál, plavba, přehrada, zdymadlo. Nabídne práci: bedna na zadní dvůr. | → vet-bedna „Vzít bednu“; → vet-2b „Zeptat se na protislužbu“; → vet-odznak (`showAfterAny` [c2-stoka-odznak-vzit], `hideAfterAny` [vet-balicek]) | |
| vet-odznak | Vetešník si všimne odznaku v Jarkově kapse: „Takový kus se hledá.“ Nabídne výměnu: odznak za lístek s pořadím kroků pro zdymadla (a zbytek balíčku), bez nošení bedny. | → vet-odznak-prodat „Vyměnit odznak za postup u zdymadla“; → vet-2 / vet-2-early „Nechat v kapse“ podle fáze | Jen když hráč odznak vzal a ještě nemá balíček. Využití rozhodnutí z Kapitoly 2. Morální zkratka (viz `world.md`). Neovlivňuje konec. |
| vet-odznak-prodat | Jarek odznak vymění. Vetešník je spokojený a vstrčí mu balíček. Jarek cítí, že něco ztratil. | → vet-balicek | Alternativa k nošení bedny. Žádný předmět odznaku v inventáři. |
| vet-2b | „Jinak to nepůjde.“ Rozhodnutí. | → vet-bedna; → vet-odmitnout | |
| vet-odmitnout | Odmítne. Vetešník dá jen slovní nápovědu (komora existuje), bez balíčku. | → sobota (`showAfterAny` [c3-zaver]); → rozcestnik (`hideAfterAny` [c3-zaver]) | **Žádný balíček.** Návrat k němu možný. |
| vet-bedna | Těžká bedna přes Rozdělovací třídu, v sobotu na očích. | → vet-kabat; → vet-bedna-dvur | Ztráta tváře (cena). |
| vet-kabat | Na protějším chodníku muž v dlouhém tmavém kabátě. Pohledy se střetnou. | → vet-bedna-dvur | Krátké setkání bez rozhovoru. |
| vet-bedna-dvur | Dvůr za Rozdělovací, žena v šátku převezme. „Díky.“ | → vet-balicek | |
| **vet-balicek** | Vetešník vstrčí balíček: klíč, lístek s pořadím, tyč. „Vrať to na místo, až zjistíš, kdo to měl v ruce před tebou.“ | → vet-zpet; → sobota (`showAfterAny` [c3-zaver]); → rozcestnik (`hideAfterAny` [c3-zaver]) | `grant`: `vetechnik-balicek`. |
| vet-zpet | Návrat za poslední řádek. „Sám nevím, kdo to měl.“ | → sobota (`showAfterAny` [c3-zaver]); → rozcestnik (`hideAfterAny` [c3-zaver]) | |

### B. Sobota odpoledne: Kotly zvenku (9)

| ID | Obsah | Volby | Podmínky / poznámky |
|---|---|---|---|
| kotly-1 | Hub: Kotly, hluk, pára, komín. Hodinky: poledne. Sobotní směna. | → kotly-kluk; → kotly-hucak; → kotly-kotelna; → sobota „Vrátit se do soboty“ | Hodinky (první kontrola). |
| kotly-kluk | Starší kluk u pece (zná Jarka z K0). Tipy: kdy je směna, kudy se chodí. **V neděli se nedělá, jen hlídač.** | → kotly-1 | Hint pro neděli. |
| kotly-hucak | Hučák: kód píšťal. Hvizd ukončí sobotní směnu. | → kotly-1 | Artefakt 4. |
| kotly-kotelna | Pohled do kotelny. Tabule docházkových známek, otcovo číslo. | → kotly-1; → kotly-otec-1 „Počkat do konce směny“ | Artefakt 3. |
| kotly-otec-1 | Hvizd, dělníci vycházejí. Otec míří k bráně. | → kotly-otec-2 „Neuhnout“; → kotly-1 „Zmizet za sudem“ | |
| kotly-otec-2 | Otec ho spatří. Stojí. Krátká výměna, neptá se. | → kotly-otec-pravda „Říct pravdu“; → kotly-otec-cast „Říct část pravdy“; → kotly-domov „Neodpovědět“ | Citlivá chvíle. Nic mechanicky, jen tón. |
| kotly-otec-pravda | „Chci zjistit, kudy teče voda.“ Otec dlouho mlčí: „Dole je hluboko. A kluzko.“ Není to zákaz, spíš starost. „Vrať se na večeři.“ | → kotly-1 | Tón, žádný následek. |
| kotly-otec-cast | „Šel jsem se podívat do Kotlů.“ Otec přikývne, nezeptá se. „Večeře je v sedm.“ | → kotly-1 | Tón, žádný následek. |
| kotly-domov | Otec ho beze slov odvede domů. Sobotní průzkum končí. | → sobota-vecer | Žádný trest. Neděle platí. |

### C. Sobotní večer a nedělní ráno (4)

| ID | Obsah | Volby | Podmínky / poznámky |
|---|---|---|---|
| **sobota-vecer** | Doma večer. Mapa na stole, hodinky tikají. Zítra zdymadlo. | → nedele-rano | **Povinné.** Přechod dne. |
| **nedele-rano** | Nedělní ráno, ticho. Kotly jsou prázdné, jen hlídač dřímá ve vrátnici. | → vlecka | Povinné. |
| **vlecka** | Vlečková brána, zámek otevřený, klíč na hřebíku. Hlídač v dálce nevšímavý. | → dvur | |
| **dvur** | Uhelný dvůr, kolejnice, rampa. Žebřík do doku. Prázdno. | → dok-1 | Artefakt 10. |

### D. Neděle: dok a zdymadlo (19)

| ID | Obsah | Volby | Podmínky / poznámky |
|---|---|---|---|
| **dok-1** | Dok: vlažná voda, vrata zdymadla před ním, nedělní ticho. Hodinky. | → muz-hrnek; → zd-1; → cesta-domu | Hub doku. |
| **zd-1** | Zdymadlo zblízka: komora, rysky na sloupku, kolo s protizávažím. | → zd-lavka; → zd-hub (`showAfterAny` [zd-lavka]); → dok-1 | |
| **zd-lavka** | Lávka správce zdymadla, pult. Prkna vrzají. Na prknech leží zrezlé **páčidlo** (nouzový nástroj). | → zd-pult; → zd-1 | Provaz pro jištění je soft (jen text). Páčidlo je vždy po ruce, protože lávku hráč projít musí (`zd-hub` se odemyká až po ní). |
| **zd-pult** | Pult, zastavené hodiny, prázdný hák, sešit. | → zd-denik „Číst sešit“; → zd-1 | `grant`: `denik-zavesnika` (volba). Artefakty 1 a 2. |
| zd-denik | Zápisy: výšky hladiny, počet šífů, „neohlášený šíf, pečeť drží“, půjčka tyče. | → zd-pult | Artefakt 11. |
| **zd-hub** | Co udělat nejdřív? | → zd-dolni; → zd-spatne-stavidlo; → zd-spatne-retez; → zd-listek (`requires` vetechnik-balicek); → zd-1 | |
| **zd-dolni** | Dolní vrata jsou zavřená, zjištěno. | → zd-napust; → zd-hub | |
| zd-spatne-stavidlo | Napustí bez zavření: klapka hučí a zapadne. | → zd-hub | Chyba, ne trest. |
| zd-spatne-retez | Zatáhne předčasně: protizávaží táhne zpět. | → zd-hub | Chyba, ne trest. |
| zd-listek | Podle lístku: celé pořadí se vybaví. | → zd-napust | Zkratka. |
| **zd-napust** | Komora se plní. Rysky mizí: 0, 1, 2, 3. | → zd-horni | |
| **zd-horni** | Nasadit nástroj na horní řetěz a otočit. S tyčí od Vetešníka: hod 2–6. S páčidlem: hod 4–6. | → zd-otevreno (hod 2–6, tyč); → zd-voda (hod 1, první pokus s tyčí); → zd-voda-2 (hod 1, druhý pokus s tyčí); → zd-otevreno (hod 4–6, páčidlo); → zd-voda-p (hod 1–3, první pokus s páčidlem); → zd-voda-2p (hod 1–3, druhý pokus s páčidlem); → zd-jiste (po druhém pádu) | Kostka. Varianty podle `showAfterAny`/`hideAfterAny` nad uzly pádů, tyč `showAfterAny` [vet-balicek], páčidlo `lockedIfOwned` [vetechnik-balicek]. |
| zd-voda | Lávka povolí, Jarek po pás ve studené komoře (s tyčí). Vyleze, osuší se na sluníčku na lávce. | → zd-horni | První pád s tyčí. Měkký, bez východu. |
| zd-voda-2 | Podruhé do vody (s tyčí). Zimou cvakají zuby, ale jde dál. | → zd-horni | Druhý pád s tyčí. |
| zd-voda-p | Pád do vody (s páčidlem), text jako `zd-voda`, ale páčidlo zůstane na prknech. | → zd-horni | První pád s páčidlem. |
| zd-voda-2p | Druhý pád s páčidlem: „S tímhle nářadím to nepůjde silou.“ | → zd-horni | Druhý pád s páčidlem. |
| zd-jiste | Pomalu a jistě: dvojí použití nástrojů a lana. | → zd-otevreno | Jistá cesta. |
| **zd-otevreno** | Vrata se zvednou. Jarek může dál. | → horni-1; → zd-vratit (`requires` vetechnik-balicek); → dok-1 | |
| zd-vratit | Tyč zpátky na hák. „Vrať to na místo.“ | → zd-otevreno | Dluh splněn. Kosmetika. |

### E. Neděle: muž v tmavém kabátě (18)

| ID | Obsah | Volby | Podmínky / poznámky |
|---|---|---|---|
| muz-hrnek | Rezavá lávka v doku, hrnek dnem vzhůru, značka SEM. | → muz-dvere; → dok-1 | Artefakty 5 a 6. |
| muz-dvere | Plechové dveře. Kalendář s tečkami. Zevnitř hlas: „Slyšel jsem tě na žebříku.“ | → muz-1; → dok-1 „Neotvírat“ | **Muž oslovuje Jarka první.** Artefakt 7. |
| muz-1 | Zatopená obslužná chodba. Muž sedí, zraněná noha. „Umíš plavat?“ | → muz-pomoc; → muz-nechat | |
| muz-nechat | Jarek odejde. Žádný trest. | → dok-1 | |
| muz-pomoc | Podat ruku. Studená voda, opřít ho. | → muz-prace; → muz-jmeno | |
| muz-jmeno | „Na jméno se neptej.“ | → muz-prace | |
| muz-prace | Odtok zanesený kameny. Je potřeba je zvednout. | → muz-kameny | |
| muz-kameny | Zvedání kvádrů. **Hod**: 3–6 zvednou, 1–2 vyklouzne. | → muz-pomocnik (hod 3–6); → muz-voda (hod 1–2) | Kostka. Artefakt 12. |
| muz-voda | Kvádr sklouzne, Jarek po kolena ve vodě. | → muz-kameny | Opakovatelné. |
| muz-pomocnik | Přijde urostlý chlap v železničářské blůze, sochorem pomůže. | → muz-rest | |
| muz-rest | Odpočinek. „Chceš se na něco zeptat?“ | → muz-otazky; → muz-konec „Neptat se“ | |
| muz-otazky | Pět otázek, odpověď na jednu. | → muz-odp-1; → muz-odp-2; → muz-odp-3; → muz-odp-4; → muz-odp-5 | Jen jedna odpověď. |
| muz-odp-1 | Kdo byl poslední Velký Vont? „Co po něm zůstalo, na to se ptej.“ | → muz-konec | Nic neprozradí. |
| muz-odp-2 | Otevře nově vypilovaný odznak zámek? „Odznak je jen kus plechu, dokud mu lidé nevěří.“ | → muz-konec | Nerozhodne. Může se později upravit. |
| muz-odp-3 | Co znamená značka na zdi? „Směr čisté vody a cesta pro znalé.“ | → muz-konec | Neodhaluje, kdo ji vyznačil. |
| muz-odp-4 | Byl správce zdymadla Vont? „Pocházel ze Stínadel, obsluhoval stavidla.“ | → muz-konec | Neřekne o odznaku. |
| muz-odp-5 | Kdo držel plavební řád? „Ten, kdo znal cestu od řeky po splav.“ | → muz-konec | Bez jména. |
| muz-konec | Muž zmizí. Na zdi obrácený háček s křížkem. Při druhé otázce: „Jednou jsem řekl, co jsem věděl.“ | → dok-1 | Konec vedlejší cesty. |

### F. Neděle: horní bazén a propust (7)

| ID | Obsah | Volby | Podmínky / poznámky |
|---|---|---|---|
| **horni-1** | Za otevřenými vraty: široké koryto, tesané kvádry, hodinky. | → horni-kuly; → horni-znacky; → horni-pisek; → horni-propust; → zd-otevreno | Hub bazénu. |
| horni-kuly | Dřevěné kůly na vyvazování šífů. | → horni-1 | Artefakt 8. |
| horni-znacky | Křídové značky na pravé stěně, staré. | → horni-1 | Artefakt 9. Značky pokračují od Kapitoly 2. |
| horni-pisek | Světlý říční písek a bílý úlomek škeble: voda od velké řeky. | → horni-1 | Atmosféra. |
| **horni-propust** | Zatopený oblouk, z druhé strany znáš z Kapitoly 2. Voda až ke klenbě. | → horni-mereni; → horni-1 | **Pointa kapitoly.** |
| **horni-mereni** | Porovnání s mapou: dvě strany se míjejí na necelých dvacet kroků. Jedna propust. | → horni-zpet | `requires` mapa (každý ji má). |
| **horni-zpet** | Zpátky zdymadlem do doku. | → dok-1 | |

### G. Neděle večer: závěr (4)

| ID | Obsah | Volby | Podmínky / poznámky |
|---|---|---|---|
| **cesta-domu** | Žebřík, rampa, brána, ulice. Hodinky: odpoledne. | → zaver (`showAfterAny` [horni-propust]); → dok-1 „Ještě se vrátit“ (`hideAfterAny` [horni-propust]) | Zaručuje, že kapitola je hotová jen po propusti. |
| **zaver** | Doma nad mapou, nedělní večer. Čárkovaná čára mezi Bodem 3 a Bodem 5. Lukáš je dnes večer zpátky. | → zaver-jiste; → zaver-odhad | Poctivost mapy. |
| **zaver-jiste** | Zakresleno: jen co se vidělo, propust „neprůchodná, asi dvacet kroků“. Zítra hodinky Lukášovi. | → rozcestnik | **Konec kapitoly.** Odemkne Kapitolu 5. |
| zaver-odhad | Zakreslen i odhad pokračování. | → rozcestnik | Stejný mechanický následek. |

**Souhrn:** A 14 + B 9 + C 4 + D 19 + E 18 + F 7 + G 4 = **75 obrazovek**. Nejkratší průchod: s balíčkem 21 obrazovek (`uvod` → `sobota-vecer` → `nedele-rano` → `vlecka` → `dvur` → `dok-1` → `zd-1` → `zd-lavka` → `zd-hub` → `zd-listek` → `zd-napust` → `zd-horni` → `zd-otevreno` → `horni-1` → `horni-propust` → `horni-mereni` → `horni-zpet` → `dok-1` → `cesta-domu` → `zaver` → `zaver-jiste`), bez balíčku 22 (navíc `zd-dolni`).

---

## 8. Co hráč na první průchod nemusí vidět

| Část | Podmínka, aby se objevila |
|---|---|
| Epizoda Vetešník (A) | Slyšet o něm (`k1-rozhovor`, `ema`, nebo Lukášova nápověda) a chtít ho navštívit. |
| Sobotní průzkum Kotlů (B) | Zvolit `kotly-1` v sobotu. |
| Otcova scéna (B) | Počkat do konce směny (`kotly-kotelna` → `kotly-otec-1`). |
| Kluk u pece, hučák | Boční odbočky v Kotlech. |
| Muž v kabátě (E) | Všimnout si hrnku v doku a odvážit se zaklepat. |
| Deník správce zdymadla | Číst sešit u pultu. |
| Vrácení tyče | Mít balíček a rozhodnout se vrátit ho na hák. |
| Kůly, značky, písek | Boční odbočky v horním bazénu. |
| Zkratka podle lístku | Mít balíček od Vetešníka. |

---

## 9. Kostky, selhání a víkendový rámec

| Místo | Hod | Selhání | Následek |
|---|---|---|---|
| `zd-horni` (s tyčí) | 2–6 projde | `zd-voda` | Mokro, zkusit znovu. |
| `zd-horni` (s páčidlem) | 4–6 projde | `zd-voda` | Mokro, zkusit znovu. |
| `muz-kameny` | 3–6 zvednou | `muz-voda` | Kvádr sklouzne, opakovat. |

**Zásady:**
1. **Žádné trvalé zablokování.** Po druhém pádu (`zd-voda-2` nebo `zd-voda-2p`) přijde jistá cesta `zd-jiste`. Pády s tyčí a s páčidlem jsou oddělené uzly, aby šlo podmínky psát bez kombinování.
2. Chyby u zdymadla (`zd-spatne-*`) jsou učení, ne trest.
3. **Žádný ústup neruší víkend.** V kapitole nejsou uzly `ustup-*`. Jediné vynucené ukončení sobotního průzkumu je `kotly-domov` a vede na neděli.
4. Setkání s otcem (`kotly-otec-2`) nikdy nevede k trvalému zákazu. Je to citlivý moment tónu.
5. Hráč ztratí možnost odejít do rozcestníku po vstupu do `sobota` až do `zaver-jiste`/`zaver-odhad`. (Uložit hru je vždy možné.)

---

## 10. Čas a Lukáš

- **Sobota:** Vetešník otevřený dopoledne, sobotní směna v Kotlech končí brzy odpoledne. Otec je v práci.
- **Neděle:** Kotly jsou tiché. Jarek má celý den na zdymadlo. Lukáš se vrací večer.
- **Lukáš:** celý víkend u tety (odjel vlakem v sobotu ráno). Před odjezdem půjčil hodinky („vrať mi je v pondělí“). Hráč vidí jeho přítomnost jen v textu hodinek.
- **Pondělí:** hodinky vrací Jarek Lukášovi (Kapitola 5, `c5-uvod-hodinky`).

---

## 11. Napojení na zbytek hry

- **Vstup z rozcestníku:** „V sobotu do Kotlů a k dolnímu zdymadlu“ (`showAfterAny: [c3-zaver]`, `hideAfterAny: [c4-zaver-jiste, c4-zaver-odhad]`). Epizoda Vetešník má vlastní volbu (původní `k4-1` se přesměruje na `c4-vet-1`).
- **Inventář:** `vetechnik-balicek` (jen při přijetí práce, nebo výměnou za odznak), `denik-zavesnika` (název pro hráče: Deník správce zdymadla).
- **Mapa:** čárkovaná čára mezi Bodem 3 a 5.
- **Odemkne:** Kapitolu 5 (pod Rozdělovací, spolu s Lukášem). Volba v rozcestníku po `c4-zaver`.
- **Staré uzly:** `k4-*` (Vetešník) se přepíše do `c4-vet-*`. `k5-*` a `k6-*` (zdymadlo, teplárna) se nahradí touto kapitolou.

---

## 12. Technické poznámky pro JSON

- Všechny klíče `c4-…`. Žádné nové položky inventáře.
- Hod: `sides: 6`, rozsahy bez mezer, `success: true` u dobrého rozsahu.
- Podmínky u `zd-horni`: dvě varianty hodu (s tyčí a s páčidlem) jako dvě volby s `requires`/`lockedIfOwned`. Opakované pády přes `showAfterAny`/`hideAfterAny` (`zd-voda`, `zd-voda-2`).
- **Dvojí východ** u uzlů epizody Vetešník (`vet-odmitnout`, `vet-balicek`, `vet-zpet`): do `c4-sobota`, jen když hráč dokončil Kapitolu 3 (`showAfterAny: [c3-zaver]`); jinak do rozcestníku (`hideAfterAny: [c3-zaver]`). Díky tomu jde epizodu hrát samostatně dřív.
- `dok-listek` v Kapitole 3 se přepíše z `k4-4` na `c4-vet-balicek`.
- Souborové dělení: `chapters/04-kapitola-04.json`.

---

## 13. Rozhodnutí (uzavřeno)

1. **`kredova-znacka`:** uděluje se v Kapitole 2. Tady jen pokračující značky.
2. **Pět otázek muže:** v pořádku (odpověď u odznaku zmíní „zámek“ bez Kronik). Případně se upraví později.
3. **Odznak z Kapitoly 2:** Jarek ho může u Vetešníka vyměnit za postup u zdymadla. Prodej neovlivní žádný konec.
4. **Otec:** žádný přísnější následek, zůstává zvláštní tichý okamžik.
5. **Vetešník:** Jarek si balíček drží, ale může tyč vrátit na hák (`zd-vratit`).
6. **Hodinky:** po kapitole se vrací Lukášovi (Kapitola 5, v pondělí).
7. **Název:** „Dolní zdymadlo a Kotly“.
8. **Víkend:** kapitola se odehraje v sobotu a v neděli, bez ústupů a s měkkými selháními.
