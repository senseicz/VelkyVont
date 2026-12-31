# Kapitola 6: Horní zdymadlo a Vpusť u řeky (koncept)

Pracovní soubor pro **Kapitolu 6 = Úsek 1** (od Bodu 6, servisní šachty u Rozdělovací, proti proudu přes Horní zdymadlo až k Vtoku u řeky, **Bod 7**). Kapitola je **spolu**: Jarek jde s **Lukášem**. Je to finále celé trasy. Tento dokument je kostra příběhu a mapa obrazovek. **Stav: napsáno** v `chapters/06-kapitola-06.json` (uzly `c6-…`, 65 obrazovek). Tento koncept je po napsání jen referenční; při rozporu platí JSON. Odchylky jsou v § 14.

Souvislosti: `adventure.md` (§ 0, § 3a, § 3b, § 7 bilance), `world.md` (Horní zdymadlo, Vpusť u řeky), `kapitola-05-koncept.md` (Bod 6, výstup na třídu).

---

## 1. Zadání a rámec

| Bod | Rozhodnuto |
|---|---|
| Role | **Spolu**: Jarek + Lukáš. Lukáš je u řeky doma: zná nábřeží, přehradu, vrby a lidi. |
| Vstup | Z rozcestníku po `c5-zaver`. Začíná ve škole: Lukášův děda a pohlednice z nábřeží. |
| Cíl | Projít Horním zdymadlem, vyjít portálem na horní nábřeží a **najít Vtok u řeky** (**Bod 7**). Zavřít kruh: vtok, zdymadla, splav. |
| Pointa na konci | Kámen s nápisem **VPUST – 1884**, česle a pomalá hladina. Kdo o místě neví, projde stokrát. Lukáš: „Takže voda přitéká odsud.“ Jarek: „A nikdo se nezeptal.“ |
| Hlavní hádanky | (1) Horní zdymadlo: samočinná protipovodňová vrata, plovák a protizávaží, naplavené dříví v obtoku. (2) Vpusť: skrytá za žulovým výběžkem a vrbami, najít podle tří stop. |
| Dva přístupy | **Zdola** (šachta, koryto, zdymadlo, portál) a **shora** (průzkum nábřeží). Vtok lze najít i bez zdymadla, ale pak chybí uzavření kruhu (viz § 11). |
| Délka | **62 obrazovek**, nejkratší průchod jen shora (bez zdymadla) 12, s uzavřeným kruhem přes zdymadlo 30, běžný první průchod 38–50. |
| Mantinely | Žádná magie ani digitální technika. Dospělé obcházíme. Pád je mokro. |
| Neobsahuje | Ježek v kleci, Vontské kroniky. Rychlé šípy ani Kočičí pracky se zde nevyskytují. |

---

## 2. Příběh v kostce

Poslední díl skládačky leží u řeky. Lukáš donese pohlednici nábřeží z dědova šuplíku: vrby, žulová zeď a pod ní tmavý oblouk, který na současných pohledech nikdo nevidí. Děda říkal, že se „dalo projet celým městem až ven“.

V neděli odpoledne se vracejí do šachty u Rozdělovací. Tentokrát jdou **dolů oba**. Koryto se rozšiřuje na šířku lodi, kilometrovník ukazuje osmičku a hladina je klidná jako vždycky. Před nimi stojí **Horní zdymadlo**: masivní ocelová vrata, která se při vysoké vodě sama přitlačí a odemknou se jen vyrovnáním tlaku. Obtok je ucpaný naplaveným dřívím, zátka na něm nese starou modrou vlnovku. Spolupráce na lávce rozhoduje: Lukáš tahá, Jarek čistí.

Za vraty vede suchá stoupající chodba. Vzduch voní řekou. Pískovcový portál, kdysi zazděný a pak znovu vyboural někým, kdo tu byl dřív, ústí na **horní nábřeží**. Před kluky se po celé šíři otevírá řeka. Vtok je z promenády neviditelný: skrývá ho žulový výběžek a vrbové větve. Hledají ho podle tří stop (listí, písek, vrby) a podle Lukášovy pohlednice.

Na kameni pod klenbou stojí **VPUST – 1884**. Kruh je uzavřený. Večerní světlo, malý kluk s plochými kamínky, řeka, kterou do dnes dospělí nechtěli vysvětlit. Hráč pak může položit mapu na stůl.

**Téma kapitoly:** *kruh se zavírá a nikdo to neslaví*. Důležité není objevit něco, co nikdo nevidí, ale mít poctivě zaznamenané, kudy voda skutečně teče. Lukáš, který zná jen povrch, a Jarek, který zná podzemí, nakonec stojí na stejném místě.

---

## 3. Geografie kapitoly

```
 BÍLÉ DOMY ─ nábřeží (horní promenáda): vrby, žulová zeď, přehrada v dálce ─────────────┐
                                                                                         │ (volitelný průzkum shora)
 BOD 2: ŠACHTA U ROZDĚLOVACÍ                                                             │
   │  stupadla dolů (Lukáš poprvé dolů)                                                  │
   ▼                                                                                     │
 KORYTO: kilometrovník 8 ─ skalní kapsa (střepy) ─ záchranný kruh ─ plavební řád ─ vodočet │
   │                                                                                     │
   ▼                                                                                     │
 HORNÍ ZDYMADLO: lávka ─ plovák a protizávaží ─ obtok (dříví) ─ zátka s modrou vlnovkou     │
   │  vrata se zvednou                                                                   │
   ▼                                                                                     │
 SUCHÁ STOUPAJÍCÍ CHODBA ─ pískovcový portál ─ 20 schodů ─► HORNÍ NÁBŘEŽÍ ◄──────────────┘
                                                              │
                                                              ▼
                                               BOD 1: VTOK U ŘEKY (VPUST – 1884)
```

---

## 4. Mechaniky a využití inventáře

| Položka | Využití v kapitole |
|---|---|
| `mapa` | Zápis Bodu 7, zdymadla a trasy. Uzavření kruhu. |
| `splav` | Jarek ho už má (Kapitola 3). Podmínka pro `konec-cela-trasa`. |
| `vpust` | **Uděluje se v `vtok-nalezen`.** |
| `svědctvi-lukase` | Lukáš za Jarkem jde (uvod). Některé volby jen s ním. |
| `provaz` | Tahání dříví z obtoku, jištění lávky. |
| `kreda` | Značky v korytě. |
| `denik-zavesnika` | Pokud ho Jarek má (Kapitola 4), v `zd-mechanismus` rozšiřuje popis o poznámky o obtoku. |
| `vysoky` | Pokud ho má, zjednodušuje lávku (text). |
| `kredova-znacka` | Pokud ho má, v `zd-znacka` jde o stejný typ značky (text). |

**Lukášovy nástroje** (příběhové, ne inventář): dalekohled po dědovi, pásmo od otce, zápisník, **pohlednice z dědova šuplíku**, svačina.

**Spolupráce:** u zdymadla Lukáš **tahá** dříví z lávky a při zvedání vrat **zajišťuje** trámem. Jarek čistí obtok a otáčí zátkou. Při hledání vtoku Lukáš pozná **tvar nábřeží** podle pohlednice.

---

## 5. Vedlejší artefakty (nepovinné, mimo inventář)

| # | Artefakt | Kde | Foglarova inspirace | Co s ním hráč může | Poznámka |
|---|---|---|---|---|---|
| 1 | **Pohlednice nábřeží** z dědova šuplíku | `uvod-pohlednice` | Staré pohlednice, zapomenutá místa | Prohlédnout, ukázat | Pomáhá v `vtok-hledani`. |
| 2 | **Kilometrovník s číslicí 8** | `koryto-kilometrovnik` | Značení trasy | Prohlédnout | Z původního konceptu. |
| 3 | **Střepy džbánu s tmavomodrou polevou**, poskládané do řady ve skalní kapse | `koryto-skala` | Modrá jako vontská barva | Prohlédnout, nechat | Z původního konceptu. |
| 4 | **Záchranný kruh s nápisem „ELIŠKA“** | `koryto-lode` | Staré parníky | Přečíst, nechat | Jméno lodi z doby plavby. |
| 5 | **Plavební řád** na dřevěné desce, jméno na konci smazané | `koryto-rad` | Pravidla a předpisy | Číst | Odkazuje na otázku o plavebním řádu. Nic neprozradí. |
| 6 | **Zátka s mosazným čelem a modrou vlnovkou s pravoúhlým zlomem** | `zd-znacka` | Stopy předchůdců | Prohlédnout, zapsat | Z původního konceptu. |
| 7 | **Vybouraný portál** | `hor-portal` | Někdo tu byl a otevřel | Prohlédnout | Před lety. |
| 8 | **Kluk s plochými kamínky** | `nab-kluk`, `vtok-kluk` | Náhodný přihlížející | Mluvit | „Ono to tam vážně teče, co?“ |
| 9 | **Přehrada v dálce** | `nab-prehrada` | Důvod zániku plavby | Podívat se dalekohledem | Vysvětluje, proč kanál ztratil smysl. |
| 10 | **Vířivý šmouh na hladině** | `nab-hladina` | Čtení vody | Všimnout si | Stopa pro vtok. |
| 11 | **Nápis VPUST – 1884** | `vtok-napis` | Staré nápisy | Opsat | Z původního konceptu. |
| 12 | **Uzel na vrbovém proutku** | `vtok-vrby` | Dohodnutá značka kluků | Zasadit, nechat | Neznámá značka. |

---

## 6. Hádanky kapitoly

### 6.1 Horní zdymadlo (společně)

**Zadání:** vrata jsou zavřená a drží tlak. Silou nejdou. Je třeba pochopit plovák a obtok.

| Krok | Správně | Chybný krok a důsledek |
|---|---|---|
| 1 | **Pochopit mechanismus** (`zd-mechanismus`). | |
| 2 | **Vyčistit obtok** od naplaveného dříví (`zd-obtok`, společně: Lukáš tahá, Jarek čistí). | Vytáhnout zátku dřív: voda jen prosakuje, vrata se nehnou (`zd-zatka-spatne`). |
| 3 | **Vytáhnout zátku** tyčí (`zd-zatka`). | |
| 4 | **Počkat na vyrovnání** hladin (`zd-vyrovnani`). | |
| 5 | **Zajistit vrata** při zvedání (Lukáš trámem) a projít (`zd-vrata`). | |

**Selhání:** při čištění obtoku (hod) pád do vody je mokro, ne trest. Po druhém pádu přijde jistá cesta (`zd-obtok-jiste`: lano a kladka, pomaleji).

### 6.2 Vtok u řeky (stopy)
Vtok je z promenády neviditelný. Hráč hledá podle tří stop a pohlednice:

| Stopa | Kde | Co ukazuje |
|---|---|---|
| **Listí** posouvající se k jednomu místu | `vtok-listi` | Směr odběru vody. |
| **Světlý říční písek** pod hladinou | `vtok-pisek` | Dno, kudy voda teče. |
| **Převislé vrbové větve** nad žulou | `vtok-vrby` | Zakrývají oblouk. |
| **Pohlednice** | `uvod-pohlednice` | Tvar nábřeží dřív. |

Špatné tipy (`vtok-spatne`) jsou neškodné. Hráč se může vrátit k hledání.

---

## 7. Seznam obrazovek

Sloupce: **ID** | co se děje | volby (→ cíl) | podmínky a poznámky. Všechna ID mají prefix `c6-`. Tučně jsou **povinné** obrazovky nejkratšího průchodu. Kostky jsou zapsány jako „→ cíl (hod …)“.

### A. Škola a plán (5)

| ID | Obsah | Volby | Podmínky / poznámky |
|---|---|---|---|
| **uvod** | Pondělí po Kapitole 5. Lukáš: „Mám pro tebe něco z dědova šuplíku.“ | → uvod-dedecek; → rozcestnik „Dnes ne“ | Vstup z rozcestníku (`showAfterAny: [c5-zaver]`). |
| **uvod-dedecek** | Děda vyprávěl: „dalo se projet celým městem až ven.“ Lukáš ví jen útržky. | → uvod-pohlednice „Ukázat pohlednici“; → uvod-plan | |
| uvod-pohlednice | **Pohlednice nábřeží**: vrby, žula, pod ní tmavý oblouk. | → uvod-plan | Artefakt 1. |
| **uvod-plan** | Plán: neděle odpoledne, dolů oba. Kdo co potřebuje. | → uvod-cas | |
| **uvod-cas** | Čas: neděle po obědě, doma do sedmi. Dvě cesty: nejdřív nábřeží shora, nebo rovnou do šachty. | → nab-1; → sach-1; → rozcestnik | |

### B. Nábřeží shora (volitelné) (8)

| ID | Obsah | Volby | Podmínky / poznámky |
|---|---|---|---|
| nab-1 | Hub: horní promenáda, žulová zeď, vrby, řeka. | → nab-vrby; → nab-vybezek; → nab-kluk; → nab-prehrada; → nab-hladina; → nab-listi; → nab-schody; → vtok-1 „Zkusit najít vtok“; → sach-1 „Jít do šachty“; → rozcestnik „Dnes ne“ | Vždy má východ. |
| nab-vrby | Převislé vrbové větve, tichý stín. | → nab-1 | Stopa. |
| nab-vybezek | Žulový výběžek, pod ním tmavý kout. | → nab-1 | Stopa. |
| nab-kluk | Kluk v pleteném svetru hází kamínky. „Co hledáte?“ | → nab-1 | Artefakt 8. |
| nab-prehrada | Lukášův dalekohled: přehrada v dálce. | → nab-1 | Artefakt 9. |
| nab-hladina | Hladina, malé víry na jednom místě. | → nab-1 | Artefakt 10. |
| nab-listi | Listí plující k jednomu místu u zdi. | → nab-1 | Stopa. |
| nab-schody | Kamenné schody k vodě. Lukáš se zdráhá. | → nab-1; → ustup-chycen | Pochůzkář volá. |

### C. Šachta a koryto (10)

| ID | Obsah | Volby | Podmínky / poznámky |
|---|---|---|---|
| **sach-1** | Poklop u Rozdělovací, **tři vlnovky**. Oba dovnitř. | → sach-lukas-dolu | |
| **sach-lukas-dolu** | Lukáš poprvé dolů po stupadlech. Jarek jistí. | → koryto-1 | S `vysoky` snazší (text). |
| **koryto-1** | Hub: koryto široké na loď, klidná hladina. Hodinky. | → koryto-kilometrovnik; → koryto-skala; → koryto-lode; → koryto-rad; → koryto-hladina; → koryto-rozhovor; → koryto-cas „Jít k vratům“ | Hub koryta. |
| koryto-kilometrovnik | Kamenný sloupek s osmičkou. | → koryto-1 | Artefakt 2. |
| koryto-skala | Skalní kapsa, střepy s modrou polevou v řadě. | → koryto-1 | Artefakt 3. |
| koryto-lode | Záchranný kruh „ELIŠKA“ na výčnělku. | → koryto-1 | Artefakt 4. |
| koryto-rad | Dřevěná deska s plavebním řádem, jméno smazané. | → koryto-1 | Artefakt 5. |
| koryto-hladina | Rysky výšek na stěně, Lukáš měří pásmem. | → koryto-1 | |
| koryto-rozhovor | Klidná chvíle: o škole, o víkendu, o řece. | → koryto-1 | Charakter přátelství. |
| **koryto-cas** | Hodinky: čas na zdymadlo. | → zd-1; → ustup-pozde „Vrátit se“ | |

### D. Horní zdymadlo (14)

| ID | Obsah | Volby | Podmínky / poznámky |
|---|---|---|---|
| **zd-1** | Vrata zdymadla, lávka nad nimi, zavřená. | → zd-lavka | |
| **zd-lavka** | Lávka, zábradlí, kilometrovník, ocelová tyč. | → zd-mechanismus | |
| **zd-mechanismus** | Plovák, protizávaží, obtok. Kluci řeší, jak to funguje. S `denik-zavesnika` zmínka o obtoku. | → zd-obtok; → zd-zatka-spatne „Rovnou vytáhnout zátku“; → zd-znacka | |
| zd-znacka | Zátka s mosazným čelem a modrou vlnovkou. Někdo ji znal. | → zd-mechanismus | Artefakt 6. S `kredova-znacka` poznámka. |
| zd-zatka-spatne | Zátku vytáhnou. Voda jen prosakuje, vrata se nehnou. Obtok je ucpaný. | → zd-mechanismus | Chyba, ne trest. |
| **zd-obtok** | Obtok plný dříví. Lukáš tahá z lávky, Jarek čistí. | → zd-obtok-dreva | |
| **zd-obtok-dreva** | **Hod**: 3–6 proudí voda, 1–2 klouzne. | → zd-zatka (hod 3–6); → zd-obtok-pad-1 (hod 1–2, první pokus); → zd-obtok-pad-2 (hod 1–2, druhý pokus); → zd-obtok-jiste (po druhém pádu) | Kostka. Každý pokus má vlastní uzel (viz § 9). |
| zd-obtok-pad-1 | Jarek po kolena ve vodě. Lukáš ho vytáhne za provaz. | → zd-obtok-dreva; → ustup-mokry „Dnes dost“ | První pád. |
| zd-obtok-pad-2 | Podruhé do vody. | → zd-obtok-dreva; → ustup-mokry | Druhý pád. |
| zd-obtok-jiste | Jistá cesta: lano a kladka, pomaleji. | → zd-zatka | Po druhém pádu. |
| **zd-zatka** | Tyč do vybrání v zátce. Zátka povolí. Voda stoupá v komoře. | → zd-vyrovnani | |
| **zd-vyrovnani** | Čekání na vyrovnání hladin. Hodinky. Lukáš připraví trám. | → zd-vrata; → ustup-pozde | |
| **zd-vrata** | Vrata se zvedají. Lukáš je zajistí trámem. | → zd-otevreno | Role: Lukáš. |
| **zd-otevreno** | Vrata jsou nahoře. Cesta volná. | → hor-1 | Zdymadlo navštíveno. |

### E. Chodba a portál (6)

| ID | Obsah | Volby | Podmínky / poznámky |
|---|---|---|---|
| **hor-1** | Za vraty se koryto zužuje. Vůně říčního rákosí. | → hor-chodba | |
| **hor-chodba** | Suchá stoupající chodba, teplý vzduch z povrchu. | → hor-portal | |
| **hor-portal** | Pískovcový portál, kdysi zazděný a znovu vyboural. | → hor-schody | Artefakt 7. |
| **hor-schody** | Dvacet strmých schodů vzhůru. | → hor-vychod | |
| **hor-vychod** | Denní světlo. Horní nábřeží. Velká řeka. | → hor-lukas | |
| **hor-lukas** | Lukáš: „Tady jsem stokrát chodil.“ Kruh je skoro uzavřený. | → vtok-1 | |

### F. Vpusť u řeky (12)

| ID | Obsah | Volby | Podmínky / poznámky |
|---|---|---|---|
| **vtok-1** | Hub: nábřeží, žula, vrby. Kde je vtok? | → vtok-listi; → vtok-pisek; → vtok-vrby; → vtok-schody; → vtok-hledani; → rozcestnik „Dnes ne“ | Hub vtoku. |
| vtok-listi | Listí plující k jednomu bodu. | → vtok-1 | Stopa 1. |
| vtok-pisek | Světlý říční písek pod hladinou. | → vtok-1 | Stopa 2. |
| vtok-vrby | Vrbové větve, uzel na proutku. | → vtok-1 | Stopa 3. Artefakt 12. |
| vtok-schody | Schody k vodě. Lukáš hlídá nahoře. | → vtok-1; → ustup-chycen | Pochůzkář. |
| **vtok-hledani** | Kde asi? Tři místa. | → vtok-nalezen (správné); → vtok-spatne (špatná místa); → vtok-1 | Pohlednice pomáhá. |
| vtok-spatne | Nic. Kamenná zeď bez oblouku. | → vtok-hledani | Neškodné. |
| **vtok-nalezen** | Oblouk pod žulou, česle, pomalá voda. **`grant`: `vpust`.** | → vtok-rec; → vtok-napis; → vtok-kura; → vtok-kluk | Cíl kapitoly. |
| vtok-napis | **VPUST – 1884** vytesáno nad klenbou. | → vtok-nalezen | Artefakt 11. |
| vtok-kura | Kus kůry do vody. Pomalu vpluje do oblouku. | → vtok-nalezen | |
| vtok-kluk | Kluk s kamínky: „Ono to tam vážně teče, co?“ „Teče. Jen hodně pomalu.“ | → vtok-nalezen | Artefakt 8. |
| **vtok-rec** | „Voda přitéká z velké řeky. A nikdo se nezeptal.“ | → zaver-slunce | |

### G. Závěr a ústupy (7)

| ID | Obsah | Volby | Podmínky / poznámky |
|---|---|---|---|
| **zaver-slunce** | Západ slunce na nábřeží. Lukáš: „Půjdeme zítra do kina?“ Jarek: „Možná.“ | → zaver | Odkaz na „Běžného chlapce“. |
| **zaver** | Doma nad mapou. Poslední čáry. | → zaver-jiste; → zaver-odhad | Poctivost mapy. |
| **zaver-jiste** | Kruh: Vtok, Horní zdymadlo, Splav. Mapa je kompletní. | → bilance | **Konec kapitoly.** Dále bilance. |
| zaver-odhad | Zakreslena i domněnka (bílá místa vyplněna odhadem). | → bilance | Stejný mechanický následek. |
| ustup-pozde | Čas dochází, rozumný ústup. | → rozcestnik | Den se nezapočte. |
| ustup-mokry | Mokrý a promrzlý návrat. | → rozcestnik | Den se nezapočte. |
| ustup-chycen | Pochůzkář kluky pošle domů. | → rozcestnik | Den se nezapočte. |

**Souhrn:** A 5 + B 8 + C 10 + D 14 + E 6 + F 12 + G 7 = **62 obrazovek**. Nejkratší průchod jen shora (bez zdymadla) má 12 obrazovek, nejkratší s uzavřeným kruhem přes zdymadlo 30.

---

## 8. Co hráč na první průchod nemusí vidět

| Část | Podmínka, aby se objevila |
|---|---|
| Pohlednice (A) | V `uvod-dedecek` zvolit „Ukázat pohlednici“. |
| Nábřeží shora (B) | V `uvod-cas` zvolit „Nejdřív nábřeží shora“. |
| Kilometrovník, střepy, kruh, řád, vodočet | Boční odbočky v korytě. |
| Pády u obtoku | Neúspěch při čištění dříví. |
| Zátka s vlnovkou | Prohlédnout zátku v `zd-mechanismus`. |
| Uzel na proutku | Prohlédnout vrby u vtoku. |
| Kluk s kamínky | Zůstat na nábřeží. |
| Pochůzkář | Jít na schody k vodě. |

---

## 9. Kostky, selhání a ústupy

| Místo | Hod | Selhání | Následek |
|---|---|---|---|
| `zd-obtok-dreva` | 3–6 proudí | `zd-obtok-pad-1` | Mokrý, Lukáš vytáhne. |
| `zd-obtok-dreva` (druhý pokus) | 3–6 proudí | `zd-obtok-pad-2` | Podruhé mokrý. |
| `zd-obtok-dreva` (třetí pokus) | | `zd-obtok-jiste` | Jistá cesta: lano a kladka. |

**Zásady:**
1. **Žádné trvalé zablokování.** Po `zd-obtok-pad-2` přijde jistá cesta `zd-obtok-jiste`. Technicky: dvě volby s kostkou (první `hideAfterAny: [zd-obtok-pad-1]`, druhá `showAfterAny: [zd-obtok-pad-1]`, `hideAfterAny: [zd-obtok-pad-2]`) a jistá (`showAfterAny: [zd-obtok-pad-2]`).
2. Špatné tipy (`vtok-spatne`) jsou neškodné.
3. Ústupy (`ustup-*`) **nezapočtou den**.
4. Lukáš se nikdy nehádá a nezdržuje. „Dnes ne“ vždy možné.

---

## 10. Čas a Lukáš

- **Den:** neděle odpoledne. Pondělí ve škole: pohlednice.
- **Lukášova doba:** doma do sedmi. Kontroly času: `koryto-cas`, `zd-vyrovnani`.
- **Západ slunce:** přirozený konec dne. Světlo na nábřeží působí jako závěr celé trasy.
- **Kino:** Lukášova otázka v `zaver-slunce` je jemný odkaz na konec „Běžný chlapec“ (alternativa k pátrání), ale zde nic nerozhoduje.

---

## 11. Napojení na zbytek hry a bilance

- **Vstup z rozcestníku:** „V pondělí se zeptat Lukáše na dědovy věci“ (`showAfterAny: [c5-zaver]`, `hideAfterAny: [c6-zaver-jiste, c6-zaver-odhad]`).
- **Inventář:** `vpust`. `splav` už má. `mapa` rozšířena.
- **Mapa:** Bod 7 odemčen. Trasa kompletní.
- **Bilance** (`chapters/07…json`, uzel `bilance`): vstup po `c6-zaver-jiste` nebo `c6-zaver-odhad`. Podmínky konců:
  - `konec-cela-trasa`: `mapa` + `vpust` + `splav` a `showAfterAny: [c6-zd-otevreno]` (nahrazuje starý `k8-7`).
  - `konec-ema`: `mapa` + `svědctvi-emy` (`showAfterAny: [ema]`).
  - `konec-lukas`: `mapa` + `svědctvi-lukase` (`showAfterAny: [c3-zaver-svedectvi]`, nahrazuje `k3-3`).
  - `konec-mapa`: `mapa`.
  - `konec-castecny`: `doklady`. **Zdroj `doklady` chybí** (§ 13 otázka 3).
- **Hráč bez zdymadla:** pokud vtok najde shora a zdymadlo přeskočí, `konec-cela-trasa` se nenabídne. Ostatní konce ano.
- **Staré uzly:** `k8-*` (Horní zdymadlo) a `k9-*` (Vpusť) se nahradí touto kapitolou. Starý text je zdrojem popisů (portál, česle, nápis, kluk s kamínky).

---

## 12. Technické poznámky pro JSON

- Všechny klíče `c6-…`. Žádné nové položky inventáře.
- Hod: `sides: 6`, rozsahy bez mezer, `success: true` u dobrého rozsahu.
- Opakování po neúspěchu: `zd-obtok-pad-1` a `-2` jsou vlastní uzly.
- Vstup do vtoku z více míst (`nab-1`, `hor-lukas`) vede do stejného `vtok-1`.
- Souborové dělení: `chapters/06-kapitola-06.json`.

---

## 13. Otevřené otázky

1. **Pohlednice:** má pomáhat výrazně (viditelný oblouk), nebo jen nepřímo (tvar výběžku)?
2. **Kino:** má volba v `zaver-slunce` mít nějaký odlesk v bilanci (třeba lehčí, přátelský konec s Lukášem), nebo zůstane jen příběhovým gestem?
3. **`doklady`:** zdroj chybí (smazán s osiřelými uzly). Navrhuji ho udělit v Kapitole 3 (hraniční mezník) nebo zde (opis nápisu VPUST – 1884). Co preferuješ?
4. **Zdymadlo vs. vtok:** je v pořádku, že hráč může vtok najít shora a zdymadlo přeskočit?
5. **Název kapitoly:** „Horní zdymadlo a Vpusť u řeky“ je pracovní.

---

## 14. Odchylky při psaní (JSON)

1. **Obrazovek je 65** (concept 62): přibyly `koryto-cas-pozde`, `zd-znacka-shoda` (porovnání se značkou z hlavní větve, jen s `c2-hlavni-1`) a `zd-denik` (deník správce zdymadla, jen s `c4-zd-denik`).
2. **Čas:** vstup do kapitoly je ve **čtvrtek** (ne v pondělí), protože kapitola 5 končí slovy „zítra ve škole“. Výprava je v neděli po obědě.
3. **Čas na nábřeží:** návštěva `c6-nab-1` vede u koryta do `koryto-cas-pozde` (půl páté, bez možnosti rozhlédnout se). Bez návštěvy je `koryto-cas` (půl třetí) a volba „Ještě se rozhlédnout“ tam je.
4. **Pohlednice** pomáhá nepřímo: ukazuje žulový výběžek, vrby a tmavý proužek pod okrajem (ne viditelný oblouk).
5. **Tyč** u zátky: s `vetechnik-balicek` si hráč vybere „tyč od Vetešníka“ (cesta je totožná), jinak tyč z lávky.
6. **Kino:** Lukášova otázka v `zaver-slunce` zůstala jen příběhovým gestem, bilance na ní nic nezakládá.
7. **`doklady`:** nebyly uděleny (rozhodnutí o zdroji je odloženo až na přepis bilance, viz `adventure.md` § 10).
8. **Starý obsah** `k8-*` a `k9-*` (soubor `06`) byl odstraněn. Rozcestník už nemá volbu `k9-1` a `bilance` se ukáže po `c6-zaver-jiste` nebo `c6-zaver-odhad`.
