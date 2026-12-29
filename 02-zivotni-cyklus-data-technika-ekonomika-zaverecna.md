# Kapitola 2 — Část druhá (hlavy IV až VIII) a část třetí: životní cyklus, dekomponování, strukturování dat, technické požadavky, hodnocení ekonomické výhodnosti, přechodná, zrušovací a závěrečná ustanovení (§ 14–33)

**Téma kapitoly:** Kapitola komentuje hlavy IV až VIII části druhé (§ 14 až 30) a část třetí (§ 31 až 33) vyhlášky č. 360/2023 Sb., o dlouhodobém řízení informačních systémů veřejné správy, v místní konsolidaci účinné od 1. července 2024 (původní znění; zdroj neuvádí konec účinnosti a novela v místní sbírce nalezena nebyla, pozdější změny proto nelze ani tvrdit, ani vyloučit). Zatímco hlavy I až III (kapitola [01-informacni-koncepce-rizeni-provozni-dokumentace.md](01-informacni-koncepce-rizeni-provozni-dokumentace.md)) upravují řízení na úrovni orgánu veřejné správy jako celku, hlava IV přenáší povinnosti na úroveň **jednotlivého informačního systému**: rozděluje odpovědnost mezi věcného a technického správce (§ 14), vymezuje šest fází životního cyklu (§ 15) a činnosti obou správců v jednotlivých fázích (§ 16 až 21). Hlava V upravuje dekomponování systémů ve funkčním, technologickém a provozním dělení (§ 22), hlava VI strukturování dat (§ 23), hlava VII technické požadavky – sdílení údajů v otevřeném a strojově čitelném formátu, oddělení prostředí, povinné užití centrálních sdílených služeb a požadavky na technologické platformy (§ 24 až 27) – a hlava VIII hodnocení ekonomické výhodnosti provozu a způsobu provozu, včetně předběžného posouzení cloud computingu (§ 28 až 30), na něž navazuje příloha s metodou celkových nákladů na vlastnictví (kapitola [03-priloha.md](03-priloha.md)).

Hlavy IV až VII se opírají o zmocnění v § 12 odst. 1 písm. b) zákona č. 365/2000 Sb., o informačních systémech veřejné správy a o změně některých dalších zákonů (dále jen „zákon“), stanovit mimo jiné „požadavky na řízení informačních systémů veřejné správy, včetně dekomponování informačních systémů veřejné správy, technické požadavky na informační systémy veřejné správy, pravidla pro strukturování dat v informačních systémech veřejné správy“ podle § 5a odst. 2 zákona; hlava VIII se opírá o § 12 odst. 1 písm. a) zákona, který Digitální a informační agentuře (dále jen „Agentura“) svěřuje stanovit požadavky na strukturu a náležitosti hodnocení ekonomické výhodnosti podle § 5 odst. 2 písm. j) a k) a § 6o odst. 4 zákona „a postup při jejich provádění“. Obě zmocnění v místní konsolidaci zákona účinné od 1. listopadu 2026 dosud platí. Jako prováděcí předpis jiného správního úřadu (čl. 79 odst. 3 Ústavy) smí vyhláška povinnosti uložené zákonem jen konkretizovat; u některých ustanovení této kapitoly – zejména povinnosti zvolit výhodnější variantu cloud computingu (§ 30) a technických požadavků bez přechodného období (§ 25 až 27) – je proto třeba vždy zvažovat, zda nepřekračují meze zmocnění (výkladová otázka u příslušných §). Pojem „bezpečnostní úroveň“, který vyhláška užívá v § 17, 25 a 28, zákon definuje ve vazbě na informační systém, „k zajištění jehož provozu má být využíván cloud computing“ (§ 2 odst. 2 písm. a) zákona); bezpečnostní úrovně nyní stanoví vyhláška č. 411/2025 Sb., o bezpečnostních úrovních informačních systémů veřejné správy, účinná od 1. listopadu 2025 (nízká, střední, vysoká, kritická), a dřívější vyhláška č. 315/2021 Sb., o bezpečnostních úrovních pro využívání cloud computingu orgány veřejné moci, byla zrušena § 72 bodem 15 zákona č. 264/2025 Sb., o kybernetické bezpečnosti.

Část třetí obsahuje přechodná ustanovení se třemi lhůtami počítanými ode dne nabytí účinnosti vyhlášky (4 roky pro informační koncepci a provozní dokumentaci, 1 rok pro zpřístupnění údajů v otevřeném a strojově čitelném formátu, 6 měsíců pro doménu .gov.cz u stávajících systémů), zrušovací ustanovení (vyhláška č. 529/2006 Sb. byla zrušena § 32 vyhlášky č. 360/2023 Sb.) a ustanovení o účinnosti dnem 1. července 2024.

**HLAVA IV**

**ŘÍZENÍ ŽIVOTNÍHO CYKLU INFORMAČNÍHO SYSTÉMU**

### § 14 — Organizace řízení životního cyklu informačního systému

> **§ 14 — Organizace řízení životního cyklu informačního systému**
>
> (1) Orgán veřejné správy určuje pro řízení každého informačního systému věcného správce a technického správce.
>
> (2) Věcný správce stanovuje požadavky na služby informačního systému a poskytování služeb informačního systému splňujících tyto požadavky.
>
> (3) Technický správce zajišťuje
>
> - a) návrh a realizaci informačního systému z hlediska splňování
>
> - 1. požadavků na služby informačního systému podle odstavce 2 a
>
> - 2. požadavků na technické a programové prostředky kladených na ně právními předpisy upravujícími informační nebo komunikační technologie, informační koncepcí orgánu veřejné správy a provozní dokumentací, a jde-li o informační systém spravovaný orgánem veřejné správy, pro nějž jsou závazná usnesení vlády, rovněž informační koncepcí České republiky a jinými usneseními vlády týkajícími se informačních nebo komunikačních technologií,
>
> - b) zpracování provozní dokumentace a její aktuálnost.

**Výklad:**

#### Funkce ustanovení a vazba na zákon

§ 14 otevírá hlavu IV (řízení životního cyklu informačního systému) a zavádí dvě vnitřní role, na nichž stojí celá hlava: **věcného správce** a **technického správce**. Zákon tyto pojmy nezná; zná jen „správce informačního systému veřejné správy“, tj. osobu nebo její součást, která poskytuje služby informačního systému a za systém odpovídá (§ 2 odst. 1 písm. c) zákona), a „provozovatele“, který zajišťuje funkčnost technických a programových prostředků a jímž může správce pověřit i jiné osoby (§ 2 odst. 1 písm. d) zákona). Vyhláška tedy nezakládá nové subjekty práva, ale v mezích zmocnění stanovit „požadavky na řízení informačních systémů veřejné správy“ (§ 12 odst. 1 písm. b) zákona) určuje, jak má orgán veřejné správy jako správce svou odpovědnost vnitřně rozdělit. Navenek – vůči Agentuře, atestačnímu středisku i uživatelům – odpovídá nadále orgán.

Úprava nahrazuje dřívější role „správce systému“ a „bezpečnostního správce systému“ podle § 12 vyhlášky č. 529/2006 Sb.; ty byly vymezeny jako zaměstnanci nebo jiné fyzické osoby. Nová úprava formu nositele role neurčuje, takže věcným a technickým správcem může být určen útvar i konkrétní osoba.

#### Určení správců (odst. 1)

Orgán „určuje pro řízení každého informačního systému“ oba správce. Povinnost se týká každého systému, na nějž se vyhláška vztahuje, tedy i systémů pořízených před 1. červencem 2024; přechodné ustanovení § 31 se na ni nevztahuje. Formu určení vyhláška nestanoví; s ohledem na kontrolu Agenturou (§ 4 odst. 2 písm. a) zákona) a na atestaci (§ 5a odst. 4 zákona) je vhodné určení provést vnitřním předpisem nebo rozhodnutím vedoucího orgánu a promítnout je do provozní dokumentace (zejména do postupů a procesů podle § 12 odst. 1 písm. f)).

Zda mohou obě role vykonávat tentýž útvar nebo táž osoba, vyhláška výslovně neřeší. Rozdělení působnosti – věcný správce stanoví požadavky, technický správce je realizuje a sám vyhodnocuje jejich plnění (§ 20 odst. 2 písm. a)) – svědčí o záměru vytvořit vzájemnou kontrolu; u malých orgánů však nelze slučování rolí vyloučit (výkladová otázka). Technickým správcem by neměl být externí dodavatel: ten je provozovatelem, kterého technický správce řídí (§ 19 odst. 2 písm. n)).

#### Věcný správce (odst. 2)

Věcný správce je nositelem „věcné“ (agendové) stránky systému: stanovuje požadavky na služby informačního systému a odpovídá za poskytování služeb, které těmto požadavkům odpovídají. Obvykle jde o útvar, který vykonává agendu, jíž systém slouží. Jeho činnosti v jednotlivých fázích rozvádějí § 16, § 17 odst. 1, § 18 odst. 1 a 5, § 19 odst. 1, § 20 odst. 1 a § 21 odst. 3; na úrovni orgánu jim odpovídá stanovení závazných parametrů služeb (§ 9 odst. 1).

#### Technický správce (odst. 3)

Technický správce zajišťuje návrh a realizaci systému tak, aby splňoval požadavky věcného správce (písm. a) bod 1) a požadavky na technické a programové prostředky vyplývající z právních předpisů upravujících informační nebo komunikační technologie, z informační koncepce orgánu a z provozní dokumentace; u systémů orgánů, pro něž jsou závazná usnesení vlády, také z informační koncepce České republiky a jiných usnesení vlády (bod 2). Formulace bodu 2 doslova přebírá měřítko, podle něhož Agentura posuzuje, zda informační systémy splňují požadavky (§ 4 odst. 2 písm. h) zákona). Technický správce je tak vnitřně odpovědný právě za ten soulad, který Agentura kontroluje. Dále zajišťuje zpracování provozní dokumentace a její aktuálnost (písm. b)); tato povinnost se promítá do § 11 a 12 a do odpovědnosti za úplnost dokumentace při převzetí (§ 18 odst. 6 písm. c)).

#### Meze zmocnění a důsledky rozporu

Vnitřní organizace řízení systému je typickým „požadavkem na řízení informačních systémů“. Vyhláška by meze zmocnění překročila, kdyby rolím přiznávala vnější oprávnění nebo přenášela odpovědnost orgánu na jiné subjekty; nic takového z § 14 neplyne. Nesplnění povinnosti určit správce je nedostatkem, k jehož nápravě může Agentura uložit opatření s lhůtou nejvýše 6 měsíců (§ 5c odst. 1 a 2 zákona); přestupkem podle § 7 odst. 5 zákona není.

#### F. Kazuistika

**1. Modelová situace.** Hypotetická obec s rozšířenou působností provozuje agendový systém pro vedení přestupkové agendy, který na svých serverech provozuje externí dodavatel. Odbor správní zadává dodavateli změny e-mailem, odbor informatiky o nich nemá přehled a provozní dokumentace odpovídá stavu před třemi lety. Při kontrole Agentury nikdo z úřadu nedokáže doložit, kdo za systém odpovídá; vedoucí odboru informatiky tvrdí, že „správcem je dodavatel“.

**2. Právní otázka.** Splnila obec povinnost podle § 14 a kdo odpovídá za aktuálnost provozní dokumentace?

**3. Použitelné právo.**
- *Komentované ustanovení:* § 14 odst. 1 až 3 vyhlášky.
- *Související ustanovení vyhlášky:* § 11 a 12 (provozní dokumentace), § 18 odst. 6 písm. c), § 19 odst. 2 písm. n) (řízení provozovatele), § 31 odst. 1.
- *Související ustanovení zákona:* § 2 odst. 1 písm. c) a d), § 4 odst. 2 písm. a) a h), § 5c odst. 1 a 2 zákona.

**4. Subsumpce.** Obec jako orgán veřejné správy je správcem systému (§ 2 odst. 1 písm. c) zákona); dodavatel je provozovatelem (§ 2 odst. 1 písm. d) zákona), nikoli technickým správcem. Věcný ani technický správce určen nebyl, povinnost podle odst. 1 tedy splněna není. Povinnost zajistit aktuálnost provozní dokumentace (odst. 3 písm. b)) nemá v orgánu nositele; přechodné období podle § 31 odst. 1 se týká struktury a náležitostí dokumentace, nikoli určení správců.

**5. Řešení.** Obec by měla vnitřním předpisem určit věcným správcem odbor správní a technickým správcem odbor informatiky, stanovit, že požadavky na změny předává dodavateli jen technický správce, a uložit mu aktualizaci provozní dokumentace. Hrozí uložení opatření k nápravě (§ 5c zákona).

**6. Varianty.** (a) Obec má jediného pracovníka informatiky, který je zároveň vedoucím agendy – sloučení rolí vyhláška výslovně nezakazuje; je vhodné zdokumentovat důvody a kompenzační kontrolu (výkladová otázka). (b) Systém spravuje kraj a obec jej jen užívá – správcem je kraj, který určuje správce; obec je uživatelem (§ 2 odst. 1 písm. e) zákona).

#### G. Protiargumenty a rizika

- *„Za systém odpovídá dodavatel.“* Neutralizace: provozovatel zajišťuje funkčnost prostředků, odpovědnost správce nese orgán (§ 2 odst. 1 písm. c) a d) zákona); technický správce provozovatele řídí (§ 19 odst. 2 písm. n)).
- *„Určení správců nemusí být písemné.“* Neutralizace: forma sice předepsána není, bez doložení však orgán splnění povinnosti při kontrole ani atestaci neprokáže.
- *Riziko:* vyhláška nevymezuje vztah věcného a technického správce při sporu o požadavky ani přípustnost slučování rolí – výkladová otázka, kterou je vhodné řešit vnitřním předpisem.

#### H. Praktický závěr

Ke každému informačnímu systému musí orgán určit věcného správce (požadavky na služby) a technického správce (realizace, soulad s předpisy a koncepcemi, provozní dokumentace). Odpovědnost navenek zůstává orgánu.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Je ke každému systému doloženo určení věcného a technického správce?
- [ ] Je odlišen technický správce (orgán) od provozovatele (dodavatel)?
- [ ] Odpovídá za aktuálnost provozní dokumentace technický správce a je dokumentace skutečně aktuální?
- [ ] Jsou požadavky na služby stanoveny věcným správcem a předávány dodavateli řízeně?
- [ ] Jsou případně sloučené role odůvodněny a kompenzovány kontrolou?

**Typicky rozhodné podklady:** vnitřní předpis nebo rozhodnutí o určení správců, organizační řád, provozní dokumentace, smlouva s provozovatelem, evidence požadavků na změny.

### § 15 — Fáze životního cyklu informačního systému

> **§ 15 — Fáze životního cyklu informačního systému**
>
> Fázemi životního cyklu informačního systému jsou
>
> - a) strategické plánování vytvoření a rozvoje informačního systému,
>
> - b) plánování a příprava vytvoření a rozvoje informačního systému,
>
> - c) realizace vytvoření a rozvoje informačního systému,
>
> - d) produkční provoz informačního systému,
>
> - e) vyhodnocení životního cyklu informačního systému a
>
> - f) ukončení životního cyklu informačního systému.

**Výklad:**

§ 15 vyjmenovává šest fází životního cyklu informačního systému. Výčet je úplný („Fázemi … jsou“) a navazuje na definice v § 2 písm. m) a n): **etapou** je období mezi dvěma okamžiky uvedení nové nebo výrazně obměněné sady služeb do produkčního provozu a **fází** část etapy s odlišným účelem, metodami, činnostmi a výstupy. Fáze se tedy v rámci každé etapy opakují; rozvoj systému otevírá novou etapu se stejnými fázemi, nikoli nový systém.

**Vazba fází na další ustanovení.** Činnosti správců jsou k fázím přiřazeny takto: strategické plánování (písm. a)) – § 16; plánování a příprava (písm. b)) – § 17 a § 30; realizace (písm. c)) – § 18; produkční provoz (písm. d)) – § 19 a 20, nad nimiž stojí společný nadpis „Produkční provoz informačního systému“ (v citaci zařazený před § 19); ukončení (písm. f)) – § 21. Pro fázi vyhodnocení životního cyklu (písm. e)) vyhláška samostatné ustanovení nemá; hodnoticí činnosti obsahuje § 20, který je však výslovně formulován pro „fázi produkčního provozu“. Zda § 20 obsahově pokrývá i fázi písm. e), nebo zda je tato fáze ponechána na úpravě orgánu, je výkladovou otázkou; praktické je chápat ji jako souhrnné vyhodnocení etapy, které využívá výstupy podle § 20 a sady dokumentace hodnocení podle § 11 odst. 1 písm. f). Na písmena § 15 výslovně odkazuje § 29 odst. 1, který podle fází určuje, kdy se provádí hodnocení ekonomické výhodnosti.

**Zmocnění.** Členění životního cyklu je součástí „požadavků na řízení informačních systémů“ (§ 12 odst. 1 písm. b) zákona). Samo o sobě povinnosti nezakládá; jeho význam je systematický – určuje, kdy a kterým správcem mají být splněny povinnosti podle § 16 až 21 a 29 až 30. Zákon fáze nevymezuje, užívá však pojmy, které na ně navazují (vytváření a rozvoj podle § 2 odst. 1 písm. f) a g), zkušební provoz podle § 5 odst. 2 písm. h) a § 5 odst. 5 zákona).

#### F. Kazuistika

**1. Modelová situace.** Hypotetický kraj hodlá nahradit zastaralý systém pro správu silničních správních agend. Vedoucí projektu chce rovnou vypsat veřejnou zakázku podle podkladů dodavatele, aniž by aktualizoval informační koncepci a zpracoval studii proveditelnosti a předběžné posouzení cloud computingu.

**2. Právní otázka.** V jaké fázi životního cyklu se kraj nachází a jaké kroky musí předcházet zadání zakázky?

**3. Použitelné právo.** § 15 písm. a) až c), § 16, § 17 odst. 1 písm. f), § 29 odst. 1 písm. a) a § 30 vyhlášky; § 2 odst. 2 písm. f) zákona (architektonická změna).

**4. Subsumpce.** Náhrada systému otevírá novou etapu. Vypsání zakázky náleží do fáze realizace (písm. c)) nebo nejdříve do závěru fáze plánování a přípravy (písm. b)); předcházet mu musí strategické plánování (písm. a)) s aktualizací informační koncepce a investičním záměrem (§ 16) a fáze plánování a přípravy se studií proveditelnosti (§ 17 odst. 1 písm. f)) a předběžným posouzením nákladů s využitím katalogu cloud computingu (§ 30).

**5. Řešení.** Kraj by měl postup přeskupit podle fází, zdokumentovat výstupy každé fáze do příslušných sad provozní dokumentace (§ 11 odst. 1) a provést hodnocení ekonomické výhodnosti před architektonickou změnou (§ 29 odst. 1 písm. a)).

**6. Varianty.** (a) Jde jen o drobnou úpravu bez nové sady služeb – nová etapa nevzniká a postupuje se v rámci řízení změn ve fázi produkčního provozu (§ 19 odst. 2 písm. g) a k)). (b) Systém je určeným informačním systémem – ve fázi strategického plánování je navíc nutné souhlasné vyjádření Agentury k investičnímu záměru (§ 16 odst. 1 písm. b)).

#### G. Protiargumenty a rizika

- *„Fáze jsou jen metodické doporučení.“* Neutralizace: na fáze vážou konkrétní povinnosti správců (§ 16 až 21) a načasování hodnocení (§ 29 odst. 1); vynechání fáze znamená nesplnění těchto povinností.
- *Riziko:* chybí samostatná úprava fáze vyhodnocení (písm. e)) a hranice mezi rozvojem (nová etapa) a běžnou změnou není vyhláškou kvantifikována – výkladová otázka.

#### H. Praktický závěr

Každá etapa systému prochází šesti fázemi; podle fáze se určuje, které povinnosti a kterým správcem mají být splněny a kdy se hodnotí ekonomická výhodnost.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Ve které etapě a fázi se systém nachází?
- [ ] Byly splněny povinnosti předchozích fází (§ 16 až 18)?
- [ ] Je hodnocení ekonomické výhodnosti načasováno podle § 29 odst. 1?
- [ ] Jsou výstupy fází založeny v provozní dokumentaci?

**Typicky rozhodné podklady:** harmonogram projektu, aktualizovaná informační koncepce, investiční záměr, studie proveditelnosti, sady provozní dokumentace.

### § 16 — Strategické plánování vytvoření a rozvoje informačního systému

> **§ 16 — Strategické plánování vytvoření a rozvoje informačního systému**
>
> (1) Věcný správce ve fázi strategického plánování vytvoření a rozvoje informačního systému
>
> - a) identifikuje motivace k vytvoření nebo rozvoji informačního systému, porovná je se stávajícím stavem architektury orgánu veřejné správy a prostřednictvím aktualizace informační koncepce orgánu veřejné správy provede strategické naplánování vytvoření nebo rozvoje tohoto systému,
>
> - b) v návaznosti na plán v informační koncepci orgánu veřejné správy vypracuje a schválí investiční záměr a v případě určeného informačního systému obdrží souhlasné vyjádření Digitální a informační agentury a
>
> - c) stanoví cíle, kterých chce dosáhnout vytvořením nebo rozvojem informačního systému nebo se odkáže na platné strategické cíle orgánu veřejné správy nebo cíle České republiky, jejichž splnění bude podpořeno plánovaným informačním systémem.

**Výklad:**

§ 16 upravuje první fázi životního cyklu (§ 15 písm. a)) a ukládá ji výlučně věcnému správci. Ustanovení je ve zdroji označeno jako odstavec 1, další odstavec neobsahuje; věcný význam to nemá.

**Motivace a informační koncepce (písm. a)).** Věcný správce identifikuje motivace k vytvoření nebo rozvoji systému (například legislativní změnu, novou službu pro veřejnost, nespokojenost uživatelů, konec podpory technologie), porovná je se stávajícím stavem architektury orgánu (§ 3 odst. 2 písm. a)) a strategické naplánování provede „prostřednictvím aktualizace informační koncepce orgánu veřejné správy“. Vyhláška tím váže každý nový nebo rozvíjený systém na plán realizace změn informačních systémů (§ 3 odst. 2 písm. d)); aktualizace se provádí změnovým listem nebo novou koncepcí (§ 4 odst. 3) a aktualizovanou koncepci orgán předkládá Agentuře do 3 měsíců (§ 5a odst. 2 zákona).

**Investiční záměr (písm. b)).** V návaznosti na plán v informační koncepci věcný správce vypracuje a schválí investiční záměr a u určeného informačního systému „obdrží souhlasné vyjádření“ Agentury. Určeným informačním systémem je systém, který využívá služby referenčního rozhraní nebo mu služby poskytuje, má vazby na takový systém, nebo je určen k poskytování služeb fyzickým nebo právnickým osobám s předpokládaným počtem uživatelů s přístupem se zaručenou identitou alespoň 5 000 ročně (§ 2 odst. 1 písm. v) zákona). Povinnost předložit Agentuře investiční záměry akcí pořízení nebo architektonických změn určených systémů a uskutečnit je až po souhlasném vyjádření Agentury nebo souhlasném rozhodnutí vlády plyne přímo ze zákona (§ 4 odst. 2 písm. b), § 5 odst. 2 písm. b) a g) zákona); při nesouhlasném vyjádření rozhoduje vláda (§ 3 písm. c) zákona). Realizace bez požadovaného souhlasu se považuje za porušení rozpočtové kázně (§ 5c odst. 3 zákona). Vyhláška tyto povinnosti nezakládá, jen je zařazuje do fáze strategického plánování a přiřazuje věcnému správci.

Pojem „investiční záměr“ vyhláška nedefinuje. Rozpočtová pravidla jej znají jako podklad registrace investiční akce obsahující věcné, časové a finanční určení akce a její technicko-ekonomické zdůvodnění (§ 12 odst. 7 zákona č. 218/2000 Sb., o rozpočtových pravidlech a o změně některých souvisejících zákonů, v místní konsolidaci účinné od 1. listopadu 2026). Vyhláška však požaduje investiční záměr u každého systému, tedy i u orgánů, které nefinancují akci ze státního rozpočtu (například obce v samostatné působnosti). Obsah takového záměru vyhláška nestanoví; přiměřené je vyjít z uvedených náležitostí rozpočtových pravidel (výkladová otázka). Zda může prováděcí předpis tuto povinnost uložit i mimo rámec rozpočtových pravidel, je otázkou mezí zmocnění; jako „požadavek na řízení informačních systémů“ (§ 12 odst. 1 písm. b) zákona) ji lze obhájit, pokud nevyžaduje víc než interní plánovací dokument.

**Cíle (písm. c)).** Věcný správce stanoví cíle, kterých chce systémem dosáhnout, nebo se odkáže na platné strategické cíle orgánu nebo cíle České republiky (k informační koncepci České republiky srov. § 5a odst. 1 zákona). Cíle nejsou formalitou: věcný správce ve fázi produkčního provozu vyhodnocuje jejich plnění (§ 20 odst. 1 písm. d)), a měly by proto být formulovány ověřitelně.

#### F. Kazuistika

**1. Modelová situace.** Hypotetická obec s rozšířenou působností připravuje v samostatné působnosti nový portál pro objednávání služeb a podávání žádostí, do něhož se občané budou přihlašovat prostředkem pro elektronickou identifikaci; odhadem jej ročně využije 12 000 uživatelů. Odbor informatiky chce zahájit výběr dodavatele hned, „protože jde o samostatnou působnost a peníze obce“. Informační koncepce portál neobsahuje a investiční záměr zpracován nebyl.

**2. Právní otázka.** Jaké kroky musí věcný správce ve fázi strategického plánování učinit a je třeba souhlasné vyjádření Agentury?

**3. Použitelné právo.**
- *Komentované ustanovení:* § 16 odst. 1 písm. a) až c) vyhlášky.
- *Související ustanovení vyhlášky:* § 3 odst. 2 písm. d), § 4 odst. 3, § 20 odst. 1 písm. d).
- *Související ustanovení zákona:* § 2 odst. 1 písm. u) a v), § 3 písm. c), § 4 odst. 2 písm. b), § 5 odst. 2 písm. b) a g), § 5a odst. 2 a § 5c odst. 3 zákona.

**4. Subsumpce.** Portál je určen k poskytování služeb fyzickým osobám s předpokládaným počtem uživatelů s přístupem se zaručenou identitou alespoň 5 000 ročně, jde tedy o určený informační systém (§ 2 odst. 1 písm. v) bod 3 zákona). Povinnost předložit investiční záměr Agentuře (§ 5 odst. 2 písm. b) zákona) zákon pro samostatnou působnost nevylučuje. Chybí aktualizace informační koncepce (písm. a)), investiční záměr i souhlasné vyjádření (písm. b)) a stanovení cílů (písm. c)).

**5. Řešení.** Věcný správce zajistí změnový list informační koncepce, předloží ji Agentuře do 3 měsíců, vypracuje a schválí investiční záměr a předloží jej Agentuře; projekt lze uskutečnit až po souhlasném vyjádření Agentury nebo rozhodnutí vlády (§ 5 odst. 2 písm. g) zákona). Současně stanoví měřitelné cíle (například podíl žádostí podaných elektronicky).

**6. Varianty.** (a) Portál bude mít jen několik set uživatelů a nemá vazby na referenční rozhraní – nejde o určený systém, souhlas Agentury není třeba, investiční záměr a aktualizace koncepce však ano. (b) Agentura vydá nesouhlasné vyjádření – o investičním záměru rozhoduje vláda (§ 3 písm. c) zákona), návrh jí předkládá Rada vlády pro informační společnost, nesouhlasí-li orgán s vyjádřením (§ 3a odst. 2 písm. c) zákona).

#### G. Protiargumenty a rizika

- *„V samostatné působnosti nepotřebujeme souhlas Agentury.“* Neutralizace: § 5 odst. 2 písm. b) a g) zákona u investičních záměrů výjimku pro samostatnou působnost nestanoví; zmírnění pro samostatnou působnost se týká projektů (§ 5 odst. 2 písm. f) zákona) a zahájení poskytování služby (§ 5 odst. 2 písm. i) zákona).
- *„Investiční záměr je pojem rozpočtových pravidel, obce se netýká.“* Neutralizace: vyhláška jej požaduje u každého systému; obsah lze přiměřeně odvodit z rozpočtových pravidel. Meze zmocnění zůstávají výkladovou otázkou.
- *Riziko:* bez ověřitelných cílů nelze provést vyhodnocení podle § 20 odst. 1 písm. d).

#### H. Praktický závěr

Strategické plánování vede věcný správce: aktualizuje informační koncepci, vypracuje a schválí investiční záměr (u určeného systému se souhlasem Agentury) a stanoví ověřitelné cíle.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Je systém zahrnut v plánu realizace změn informační koncepce (změnový list)?
- [ ] Byla aktualizovaná koncepce předložena Agentuře do 3 měsíců?
- [ ] Je systém určeným informačním systémem (§ 2 odst. 1 písm. v) zákona)?
- [ ] Existuje schválený investiční záměr a případně souhlasné vyjádření Agentury?
- [ ] Jsou cíle stanoveny ověřitelně nebo odkazem na platné strategické cíle?

**Typicky rozhodné podklady:** změnový list informační koncepce, doklad o předložení Agentuře, investiční záměr a jeho schválení, vyjádření Agentury, odhad počtu uživatelů.

### § 17 — Plánování a příprava vytvoření a rozvoje informačního systému

> **§ 17 — Plánování a příprava vytvoření a rozvoje informačního systému**
>
> (1) Věcný správce ve fázi plánování a přípravy vytvoření a rozvoje informačního systému
>
> - a) identifikuje a stanovuje požadavky na služby informačního systému, zpracování informací a bezpečnostní úrovně informačního systému,
>
> - b) vyhodnocuje a schvaluje řešení informačního systému podle předložených variant řešení informačního systému,
>
> - c) plánuje zajištění zdrojů potřebných pro plánování a přípravu vytvoření a rozvoje informačního systému,
>
> - d) identifikuje požadavky na zpracování datového výstupu určeného k dlouhodobému uchovávání,
>
> - e) schvaluje plán ukončení provozu informačního systému a
>
> - f) zajišťuje vypracování studie proveditelnosti k posouzení možných variant nebo zjištění podmínek pro realizovatelnost nových nebo významně měněných informačních systémů.
>
> (2) Technický správce ve fázi plánování a přípravy vytvoření a rozvoje informačního systému
>
> - a) zpracovává a předkládá varianty řešení informačního systému podle požadavku věcného správce, přičemž posuzuje možnost využití stávajících infomačních systémů,
>
> - b) zpracovává architekturu informačního systému na úrovni podrobnosti metody architektury úřadu a metody architektury řešení a specifikace možných řešení,
>
> - c) využívá výstupů provedených ověřovacích konceptů potřebných pro pořizování nebo změnu informačního systému,
>
> - d) vytváří plán ukončení provozu informačního systému a
>
> - e) vytváří plán uchovávání dat.

**Výklad:**

§ 17 upravuje druhou fázi životního cyklu (§ 15 písm. b)), v níž se strategický záměr mění v konkrétní řešení. Rozdělení rolí je zřetelné: technický správce zpracovává a předkládá (varianty, architekturu, plány), věcný správce vyhodnocuje a schvaluje.

#### Věcný správce (odst. 1)

- **Požadavky (písm. a)).** Věcný správce stanovuje požadavky na služby, zpracování informací a bezpečnostní úrovně systému. Zákon bezpečnostní úroveň vymezuje u systému, k jehož provozu má být využíván cloud computing (§ 2 odst. 2 písm. a) zákona), a zařazení do ní ukládá před uzavřením smlouvy s poskytovatelem cloud computingu (§ 6l odst. 3 zákona); postup a čtyři úrovně (nízká, střední, vysoká, kritická) stanoví vyhláška č. 411/2025 Sb. Vyhláška č. 360/2023 Sb. však bezpečnostní úroveň požaduje obecně, nejen u cloudových řešení (srov. též § 12 odst. 2 písm. c)). Pro systémy bez cloud computingu je proto použití stupnice vyhlášky č. 411/2025 Sb. jen přiměřené (výkladová otázka).
- **Výběr řešení (písm. b)).** Věcný správce vyhodnocuje a schvaluje řešení „podle předložených variant“; předpokládá se tedy více variant (odst. 2 písm. a)).
- **Zdroje (písm. c))** pro samotnou fázi plánování a přípravy (personální kapacity, rozpočet na studie a ověřovací koncepty).
- **Dlouhodobé uchovávání (písm. d)).** Věcný správce identifikuje požadavky na datový výstup určený k dlouhodobému uchovávání. Souvisí s tím povinnost správce informačního systému, který není elektronickým systémem spisové služby, zajistit uchovávání informací a výběr archiválií mimo skartační řízení; postupy, výstupní datové formáty a metadata stanoví Národní archiv (§ 3a zákona č. 499/2004 Sb., o archivnictví a spisové službě a o změně některých zákonů, v místní konsolidaci účinné od 1. listopadu 2026). Rozsah a formát výstupu se stanoví ve fázi realizace (§ 18 odst. 1 písm. b)).
- **Plán ukončení provozu (písm. e))** schvaluje věcný správce již při přípravě systému; vytváří jej technický správce (odst. 2 písm. d)). Plán vychází ze strategie ukončování provozu na úrovni orgánu (§ 10).
- **Studie proveditelnosti (písm. f))** se zajišťuje u „nových nebo významně měněných“ systémů k posouzení variant nebo podmínek realizovatelnosti. Co je „významná“ změna, vyhláška nekvantifikuje; vodítkem může být pojem architektonické změny (§ 2 odst. 2 písm. f) zákona). Náklady studie patří do položky A1 přílohy.

#### Technický správce (odst. 2)

Technický správce zpracovává varianty řešení podle požadavku věcného správce a posuzuje přitom možnost využít stávající systémy (písm. a); ve zdroji je zjevná písařská chyba „infomačních“ bez věcného významu). Tím se na úrovni systému provádí povinnost orgánu vyhodnocovat využitelnost existujících řešení a otevřeného zdrojového kódu eGovernmentu (§ 7 písm. f)) a centrálních sdílených služeb (§ 8 odst. 1 písm. f)). Dále zpracovává architekturu systému na úrovni metody architektury úřadu a metody architektury řešení (písm. b), § 2 písm. c) a d); srov. § 12 odst. 3), využívá výstupy ověřovacích konceptů (písm. c), § 7 písm. c)), vytváří plán ukončení provozu (písm. d)) a plán uchovávání dat (písm. e)).

#### Vazba na hodnocení ekonomické výhodnosti a zmocnění

Ve fázi plánování a přípravy provádí orgán předběžné posouzení plánovaných nákladů metodou celkových nákladů na vlastnictví s využitím nabídek z katalogu cloud computingu (§ 30) a před architektonickou změnou hodnocení podle § 29 odst. 1 písm. a). Varianty podle odst. 2 písm. a) jsou proto zároveň variantami pro tato hodnocení. Ustanovení se opírá o zmocnění k požadavkům na řízení informačních systémů (§ 12 odst. 1 písm. b) zákona) a konkretizuje povinnost provést hodnocení ekonomické výhodnosti před pořízením systému (§ 5 odst. 2 písm. k) zákona).

#### F. Kazuistika

**1. Modelová situace.** Hypotetická obec s rozšířenou působností připravuje nový systém pro správu místních poplatků. Odbor informatiky předložil jedinou variantu – vývoj na míru u dosavadního dodavatele – bez posouzení, zda nelze využít řešení jiného orgánu, nabídku z katalogu cloud computingu nebo komponentu s otevřeným zdrojovým kódem. Plán ukončení provozu ani plán uchovávání dat neexistují; vedoucí finančního odboru (věcný správce) variantu „podepsal“.

**2. Právní otázka.** Byly splněny povinnosti správců ve fázi plánování a přípravy?

**3. Použitelné právo.**
- *Komentované ustanovení:* § 17 odst. 1 písm. a), b), d) až f) a odst. 2 písm. a), d) a e) vyhlášky.
- *Související ustanovení vyhlášky:* § 7 písm. f), § 10, § 29 odst. 1 písm. a), § 30.
- *Související předpisy:* § 5 odst. 2 písm. k) a § 6l odst. 3 zákona; § 3a zákona č. 499/2004 Sb.

**4. Subsumpce.** Věcný správce má schvalovat řešení „podle předložených variant“ a technický správce má varianty zpracovat s posouzením stávajících systémů (odst. 2 písm. a)); jediná varianta bez takového posouzení tomu neodpovídá. Chybí plán ukončení provozu (odst. 1 písm. e), odst. 2 písm. d)) a plán uchovávání dat (odst. 2 písm. e)), identifikace požadavků na datový výstup k dlouhodobému uchovávání (odst. 1 písm. d)) i předběžné posouzení podle § 30.

**5. Řešení.** Technický správce zpracuje alespoň varianty vlastního provozu, cloudové služby z katalogu a sdíleného řešení jiného orgánu, doplní architekturu a oba plány; věcný správce stanoví požadavky včetně bezpečnostní úrovně a variantu vybere na základě hodnocení ekonomické výhodnosti. Teprve poté je vhodné přistoupit k zadání zakázky.

**6. Varianty.** (a) Systém je nový a rozsáhlý – je nutná studie proveditelnosti (odst. 1 písm. f)). (b) Vybrána je cloudová varianta – před uzavřením smlouvy musí orgán zařadit systém do bezpečnostní úrovně (§ 6l odst. 3 zákona, vyhláška č. 411/2025 Sb.); nesplnění je přestupkem (§ 7 odst. 5 písm. c) zákona).

#### G. Protiargumenty a rizika

- *„Jiná varianta než stávající dodavatel nepřichází v úvahu.“* Neutralizace: povinnost předložit varianty a posoudit stávající systémy je výslovná; i nerealistickou variantu je třeba vyhodnotit a důvody vyřazení zdokumentovat.
- *„Plán ukončení je předčasný.“* Neutralizace: vyhláška jej vyžaduje již ve fázi přípravy, aby smlouva zajistila export dat a součinnost při ukončení.
- *Riziko:* pojmy „významně měněný“ systém a bezpečnostní úroveň mimo cloud computing nejsou jednoznačně vymezeny – výkladová otázka.

#### H. Praktický závěr

Ve fázi plánování a přípravy technický správce zpracuje varianty, architekturu a plány ukončení a uchovávání dat, věcný správce stanoví požadavky, schválí variantu a plán ukončení a zajistí studii proveditelnosti.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Byly předloženy varianty včetně posouzení stávajících systémů a otevřeného kódu?
- [ ] Jsou stanoveny požadavky na služby, zpracování informací a bezpečnostní úroveň?
- [ ] Existuje schválený plán ukončení provozu a plán uchovávání dat?
- [ ] Jsou identifikovány požadavky na datový výstup k dlouhodobému uchovávání?
- [ ] Byla zpracována studie proveditelnosti (nový nebo významně měněný systém)?
- [ ] Bylo provedeno předběžné posouzení podle § 30?

**Typicky rozhodné podklady:** dokument variant a jejich vyhodnocení, architektonický popis, plán ukončení a plán uchovávání dat, studie proveditelnosti, zápis o schválení věcným správcem.

### § 18 — Realizace vytvoření a rozvoj informačního systému

> **§ 18 — Realizace vytvoření a rozvoj informačního systému**
>
> (1) Věcný správce ve fázi realizace vytvoření a rozvoje informačního systému
>
> - a) zajišťuje zdroje potřebné k realizaci vytvoření nebo rozvoji informačního systému,
>
> - b) stanovuje rozsah a formát datového výstupu k dlouhodobému uchovávání a
>
> - c) stanovuje uživatelské role, náplň vykonávaných činností a přístupová oprávnění.
>
> (2) Technický správce ve fázi realizace vytvoření a rozvoje informačního systému zajišťuje
>
> - a) pořízení nebo technické zhodnocení informačního systému splňujícího požadavky kladené na jeho služby,
>
> - b) splnění požadavků kladených na provoz informačního systému,
>
> - c) zveřejnění zdrojového kódu vytvořeného během projektu v rozsahu, v jakém jej nemůže být zneužito k narušení nebo zničení informačního systému,
>
> - d) řízení změn informačního systému,
>
> - e) řízení kontinuity provozu informačního systému a
>
> - f) zřízení podpory uživatelům informačního systému.
>
> (3) Technický správce ve fázi realizace vytvoření a rozvoje informačního systému zajišťuje, aby projekt, jehož součástí je dodávka více než jedné komponenty, byl rozdělen na dílčí plnění obsahující dodávku jednotlivých komponent. Činí tak způsobem, aby bylo možné po dodávce každé komponenty projekt ukončit, pokud ztratil své původní opodstatnění.
>
> (4) Technický správce ve fázi realizace vytvoření a rozvoje informačního systému při zahajování provozu informačního systému s využitím jeho zkušebního provozu
>
> - a) zajišťuje akceptaci produkčního prostředí informačního systému, akceptační protokoly, seznam chyb a postup jejich odstranění,
>
> - b) provádí testy
>
> - 1. výkonu,
>
> - 2. reakcí na poruchy a přetížení a
>
> - 3. integrace a kvality poskytovaných služeb,
>
> - c) provádí testy mechanismů
>
> - 1. k zajištění integrity dat a procesů jejich zpracování,
>
> - 2. detekce chyb, jejich ohlášení a postupu nápravy,
>
> - 3. detekce škodlivého programového prostředku a škodlivé komunikace a
>
> - 4. hlášení a předcházení výskytu škodlivého programového prostředku nebo škodlivé komunikace,
>
> - d) zajišťuje kontrolu a upřesnění plánu ukončení provozu předchozího informačního systému,
>
> - e) vytváří a předává zkušební datový výstup k dlouhodobému uchovávání.
>
> (5) Věcný správce při dokončení fáze vytvoření a rozvoje informačního systému
>
> - a) školí budoucí uživatele informačního systému a
>
> - b) identifikuje vady informačního systému a zajišťuje jejich odstranění.
>
> (6) Technický správce při dokončení fáze vytvoření a rozvoje informačního systému
>
> - a) zajišťuje provoz produkčního prostředí informačního systému,
>
> - b) identifikuje vady informačního systému a zajišťuje jejich odstranění a
>
> - c) zodpovídá za úplnost a aktuálnost provozní dokumentace informačního systému při jejím převzetí.

**Výklad:**

§ 18 je nejpodrobnějším ustanovením hlavy IV a upravuje fázi realizace vytvoření a rozvoje (§ 15 písm. c)) od zajištění zdrojů přes dodávku a zkušební provoz až po převzetí do produkce. Nadpis používá spojení „Realizace vytvoření a rozvoj“, zatímco § 15 písm. c) „realizace vytvoření a rozvoje“; jde o terminologickou odchylku bez věcného dopadu.

#### Věcný správce v realizaci (odst. 1)

Věcný správce zajišťuje zdroje pro realizaci (písm. a)), stanovuje rozsah a formát datového výstupu k dlouhodobému uchovávání (písm. b); navazuje na identifikaci požadavků podle § 17 odst. 1 písm. d) a na § 3a zákona č. 499/2004 Sb.) a stanovuje uživatelské role, náplň činností a přístupová oprávnění (písm. c)). Návrh rolí a oprávnění je tedy věcným rozhodnutím vlastníka agendy, nikoli dodavatele; jejich technické nastavení zajišťuje technický správce.

#### Technický správce v realizaci (odst. 2)

Technický správce zajišťuje pořízení nebo technické zhodnocení systému splňujícího požadavky na služby (písm. a)), splnění požadavků na provoz (písm. b)), řízení změn (písm. d)), řízení kontinuity provozu (písm. e)) a zřízení podpory uživatelům (písm. f)).

Zvláštní pozornost zasluhuje **zveřejnění zdrojového kódu** vytvořeného během projektu „v rozsahu, v jakém jej nemůže být zneužito k narušení nebo zničení informačního systému“ (písm. c); gramatická nepřesnost citovaného znění nemá vliv na smysl). Pravidlem je zveřejnění, výjimkou bezpečnostně citlivé části (například konfigurace, kryptografické klíče, popis obranných mechanismů). Povinnost se týká kódu „vytvořeného během projektu“, nikoli převzatých standardních produktů. Navazuje na pojem otevřeného zdrojového kódu eGovernmentu (§ 2 písm. g)) a na povinnost orgánu vyhodnocovat jeho využitelnost (§ 7 písm. f)). Splnitelnost závisí na smluvním zajištění: orgán musí již v zadávacích podmínkách a smlouvě zajistit práva ke zdrojovému kódu a k jeho zveřejnění. Chybějící oprávnění vůči dodavateli nelze vyhláškou nahradit; vyhláška zakládá povinnost orgánu, nikoli dodavatele. Způsob zveřejnění (například veřejný repozitář) vyhláška neurčuje.

#### Dělení projektu na dílčí plnění (odst. 3)

Projekt, jehož součástí je dodávka více než jedné komponenty (§ 2 písm. f)), musí technický správce rozdělit na dílčí plnění obsahující dodávku jednotlivých komponent, a to tak, aby bylo možné projekt po dodávce každé komponenty ukončit, „pokud ztratil své původní opodstatnění“. Ustanovení míří proti velkým nedělitelným dodávkám a závislosti na dodavateli a navazuje na dekomponování (§ 22).

Vyhláška nevyžaduje, aby každá komponenta byla samostatnou veřejnou zakázkou. Dílčí plnění lze uspořádat i v jedné smlouvě (etapy s akceptací a s právem objednatele ukončit plnění po kterékoli etapě). Rozdělí-li zadavatel veřejnou zakázku na části, nesmí tím obejít povinnosti podle zákona o zadávání veřejných zakázek (§ 35 zákona č. 134/2016 Sb.) a předpokládaná hodnota se stanoví součtem hodnot všech částí (§ 18 odst. 1 téhož zákona); vyhláška tato pravidla nemění. Kdy projekt „ztratil své původní opodstatnění“, vyhláška nevymezuje; vodítkem jsou cíle podle § 16 odst. 1 písm. c) a výsledky hodnocení ekonomické výhodnosti.

#### Zahajování provozu se zkušebním provozem (odst. 4)

Při zahajování provozu s využitím zkušebního provozu technický správce zajišťuje akceptaci produkčního prostředí, akceptační protokoly, seznam chyb a postup jejich odstranění (písm. a)) a provádí dvě skupiny testů: testy výkonu, reakcí na poruchy a přetížení a integrace a kvality poskytovaných služeb (písm. b)) a testy mechanismů k zajištění integrity dat a procesů jejich zpracování, detekce chyb, jejich ohlášení a postupu nápravy, detekce škodlivého programového prostředku a škodlivé komunikace a hlášení a předcházení jejich výskytu (písm. c)). Dále kontroluje a upřesňuje plán ukončení provozu předchozího systému (písm. d)) a vytváří a předává zkušební datový výstup k dlouhodobému uchovávání (písm. e)).

Zkušební provoz vyhláška nedefinuje; probíhá v produkčním prostředí (§ 2 písm. i)), ale není produkčním provozem (§ 2 písm. j)). Zákon v nezbytném rozsahu dovoluje při zkušebním provozu využívat údaje, které se v systému vedou nebo povedou (§ 5 odst. 5 zákona). U určeného informačního systému musí orgán zahájení zkušebního provozu souvisejícího s pořízením nebo architektonickými změnami předem oznámit Agentuře, vést o něm záznam a zpřístupnit jej Agentuře dálkovým přístupem (§ 5 odst. 2 písm. h) zákona); poskytování služby smí zahájit až po vyjádření Agentury, že systém odpovídá projektu, s výjimkou služby týkající se výlučně samostatné působnosti (§ 5 odst. 2 písm. i) zákona). Testy a akceptační protokoly podle odst. 4 jsou typickým obsahem takového záznamu a sady dokumentace stavu systému při uvedení do produkčního provozu (§ 11 odst. 1 písm. c)). Zda odst. 4 dopadá i na zahájení provozu bez zkušebního provozu, je výkladovou otázkou; text váže povinnosti na zahajování provozu „s využitím jeho zkušebního provozu“.

#### Dokončení fáze (odst. 5 a 6)

Při dokončení fáze věcný správce školí budoucí uživatele (odst. 5 písm. a)) a oba správci identifikují vady a zajišťují jejich odstranění (odst. 5 písm. b), odst. 6 písm. b)) – věcný z hlediska služeb, technický z hlediska technického řešení. Technický správce zajišťuje provoz produkčního prostředí (odst. 6 písm. a)) a „zodpovídá za úplnost a aktuálnost provozní dokumentace … při jejím převzetí“ (odst. 6 písm. c)); převzetí dokumentace od dodavatele je proto vhodné podmínit akceptací jejího obsahu podle § 12.

#### Zmocnění a meze

Ustanovení konkretizuje „požadavky na řízení informačních systémů“ (§ 12 odst. 1 písm. b) zákona). Povinnosti zveřejnit zdrojový kód a dělit projekty jsou nejvýraznějšími zásahy do smluvní volnosti orgánu. Jsou však adresovány orgánu jako správci a týkají se způsobu řízení jeho projektů, takže v mezích zmocnění je lze udržet; nezakládají přímé povinnosti dodavatelům a neomezují pravidla zadávání veřejných zakázek.

#### F. Kazuistika

**1. Modelová situace.** Hypotetický kraj zadává vytvoření nového dotačního systému tvořeného třemi komponentami: portálem pro žadatele, systémem pro hodnocení žádostí a integrací na základní registry. Návrh smlouvy dodavatele počítá s jedinou akceptací celého díla po dvou letech, licencí bez práva zveřejnit zdrojový kód a se spuštěním „ostrého provozu“ bez zkušebního provozu a bez testů zátěže. Systém bude určeným informačním systémem.

**2. Právní otázka.** Odpovídá navržené uspořádání požadavkům § 18?

**3. Použitelné právo.**
- *Komentované ustanovení:* § 18 odst. 2 písm. c), odst. 3, odst. 4 a odst. 6 písm. c) vyhlášky.
- *Související ustanovení vyhlášky:* § 2 písm. f), g), i) a j), § 7 písm. f), § 22.
- *Související předpisy:* § 5 odst. 2 písm. h) a i) a § 5 odst. 5 zákona; § 18 odst. 1 a § 35 zákona č. 134/2016 Sb.

**4. Subsumpce.** Projekt zahrnuje dodávku více komponent, musí být proto rozdělen na dílčí plnění s možností ukončení po každé komponentě (odst. 3); jediná akceptace celého díla tomu neodpovídá. Licence bez práva zveřejnění znemožňuje splnit odst. 2 písm. c) u kódu vytvořeného v projektu. Bez zkušebního provozu a testů výkonu a reakcí na přetížení nelze doložit splnění odst. 4; u určeného systému navíc chybí oznámení a záznam podle § 5 odst. 2 písm. h) zákona.

**5. Řešení.** Kraj by měl smlouvu upravit: rozdělit plnění na etapy podle komponent s akceptací a právem ukončení, zajistit práva ke zdrojovému kódu a jeho zveřejnění s výjimkou bezpečnostně citlivých částí, sjednat zkušební provoz s testy podle odst. 4 písm. b) a c), převzetí úplné provozní dokumentace a zkušební datový výstup k dlouhodobému uchovávání. Zahájení zkušebního provozu oznámí Agentuře a služby spustí až po jejím vyjádření.

**6. Varianty.** (a) Systém slouží výlučně samostatné působnosti kraje – zahájení poskytování služby není vázáno na vyjádření Agentury (§ 5 odst. 2 písm. i) zákona), povinnosti podle § 18 však trvají. (b) Kraj rozdělí zakázku na tři samostatná zadávací řízení – předpokládaná hodnota se stanoví součtem hodnot částí a dělení nesmí sloužit k obcházení zákona.

#### G. Protiargumenty a rizika

- *„Zdrojový kód je obchodním tajemstvím dodavatele.“* Neutralizace: povinnost se týká kódu vytvořeného během projektu; práva k němu je třeba sjednat již v zadávací dokumentaci a smlouvě. Bez nich orgán povinnost splnit nemůže, což jde k jeho tíži.
- *„Dělení projektu zdraží dodávku.“* Neutralizace: vyhláška dělení vyžaduje bez výjimky; zvýšené náklady se zohlední v hodnocení ekonomické výhodnosti, nikoli v rezignaci na dělení.
- *Riziko:* rozsah „nezneužitelného“ kódu a podmínka „ztráty opodstatnění“ nejsou vymezeny – výkladová otázka, kterou je vhodné smluvně konkretizovat.

#### H. Praktický závěr

Realizace musí být rozdělena po komponentách s možností ukončení, kód vytvořený v projektu se zveřejňuje (s bezpečnostními výjimkami), zkušební provoz zahrnuje akceptaci a předepsané testy a technický správce přebírá úplnou a aktuální provozní dokumentaci.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Je projekt rozdělen na dílčí plnění po komponentách s právem ukončení?
- [ ] Zajišťuje smlouva práva ke zdrojovému kódu a jeho zveřejnění?
- [ ] Byly provedeny testy výkonu, poruch a přetížení, integrace a bezpečnostních mechanismů?
- [ ] Byl u určeného systému oznámen zkušební provoz a vyčkáno vyjádření Agentury?
- [ ] Byly stanoveny role a oprávnění a vytvořen zkušební datový výstup?
- [ ] Byla převzata úplná a aktuální provozní dokumentace?

**Typicky rozhodné podklady:** smlouva a zadávací dokumentace, harmonogram etap a akceptační protokoly, protokoly o testech, seznam chyb, oznámení Agentuře a záznam o zkušebním provozu, repozitář zveřejněného kódu.

**Produkční provoz informačního systému**

### § 19

> **§ 19**
>
> (1) Věcný správce ve fázi produkčního provozu informačního systému
>
> - a) zajišťuje zdroje potřebné k zajištění produkčního provozu informačního systému,
>
> - b) průběžně školí uživatele informačního systému,
>
> - c) zajišťuje příjem a evidenci požadavků na změny funkcí a služeb informačního systému od uživatelů informačního systému,
>
> - d) vyhodnocuje plnění stanovených požadavků na služby informačního systému a
>
> - e) stanovuje prioritu evidovaných požadavků na změny funkcí a služeb informačního systému.
>
> (2) Technický správce ve fázi produkčního provozu informačního systému zajišťuje
>
> - a) provozování produkčního prostředí,
>
> - b) plánování a pravidelnou kontrolu dostupnosti a zajištění zdrojů potřebných k provozování informačního systému,
>
> - c) pravidelnou kontrolu integrity dat,
>
> - d) pravidelné zálohování a uchovávání dat bez přerušení provozu informačního systému,
>
> - e) pravidelné testy obnovy všech funkcí, kódů a dat informačního systému do nového prostředí,
>
> - f) komponenty v provozuschopném a bezpečném stavu,
>
> - g) příjem a evidenci požadavků na změny funkcí a služeb informačního systému,
>
> - h) příjem hlášení provozních událostí a vyhodnocování závažnosti dopadu nalezených chyb, poruch a nedostatků informačního systému, vytváření a upřednostnění servisních požadavků,
>
> - i) vyhledávání škodlivých programových prostředků a škodlivé komunikace,
>
> - j) sledování a analýzu dopadů provozních událostí,
>
> - k) nasazování ověřených, funkčních a formálně akceptovaných verzí s předem otestovanou integrací bez ohrožení kvality a dostupnosti služeb informačního systému,
>
> - l) vytváření a předávání datového výstupu k dlouhodobému uchovávání,
>
> - m) stanovenou úroveň kontinuity pro služby informačního systému, pro podporu služeb jiných informačních systémů a pro provoz informačních systémů a
>
> - n) řízení provozovatele informačního systému.

**Výklad:**

#### Systematické zařazení

§ 19 a § 20 stojí pod společným nadpisem „Produkční provoz informačního systému“, který je v citaci uveden před § 19 a patří k oběma ustanovením. § 19 upravuje činnosti správců ve fázi produkčního provozu (§ 15 písm. d)), tedy provozu, při kterém jsou poskytovány služby, s výjimkou zkušebního provozu (§ 2 písm. j)); § 20 upravuje vyhodnocování v této fázi. Na úrovni orgánu odpovídají § 19 povinnosti v oblasti provozu (§ 8 odst. 1) a poskytování služeb (§ 9); pravidla provozu se promítají do provozního řádu (§ 12 odst. 6).

#### Věcný správce (odst. 1)

Věcný správce zajišťuje zdroje pro produkční provoz (písm. a)), průběžně školí uživatele (písm. b)), přijímá a eviduje požadavky uživatelů na změny funkcí a služeb (písm. c)), vyhodnocuje plnění požadavků na služby (písm. d)) a stanovuje prioritu evidovaných požadavků (písm. e)). Věcný správce tedy rozhoduje o tom, co se bude měnit a v jakém pořadí; technický správce požadavky rovněž přijímá a eviduje (odst. 2 písm. g)) a zajišťuje jejich technické provedení.

#### Technický správce (odst. 2)

Povinnosti technického správce lze seskupit takto:

- **Provoz a zdroje:** provozování produkčního prostředí (písm. a)), plánování a pravidelná kontrola dostupnosti a zajištění zdrojů (písm. b)), komponenty v provozuschopném a bezpečném stavu (písm. f)), řízení provozovatele (písm. n)).
- **Data:** pravidelná kontrola integrity dat (písm. c)), pravidelné zálohování a uchovávání dat „bez přerušení provozu“ (písm. d)), vytváření a předávání datového výstupu k dlouhodobému uchovávání (písm. l)).
- **Obnova a kontinuita:** pravidelné testy obnovy „všech funkcí, kódů a dat informačního systému do nového prostředí“ (písm. e)) a stanovená úroveň kontinuity pro služby systému, pro podporu služeb jiných systémů a pro provoz (písm. m)).
- **Změny a incidenty:** příjem a evidence požadavků na změny (písm. g)), příjem hlášení provozních událostí, vyhodnocování závažnosti dopadu chyb, poruch a nedostatků a vytváření a upřednostnění servisních požadavků (písm. h)), sledování a analýza dopadů provozních událostí (písm. j)), nasazování ověřených, funkčních a formálně akceptovaných verzí s předem otestovanou integrací (písm. k)).
- **Bezpečnost:** vyhledávání škodlivých programových prostředků a škodlivé komunikace (písm. i)).

Nejnáročnější je požadavek písm. e): test obnovy nemá ověřit jen čitelnost zálohy, ale schopnost obnovit **všechny** funkce, kódy a data do **nového** prostředí. Prakticky jde o pravidelně ověřovanou schopnost systém znovu sestavit mimo stávající infrastrukturu, což zároveň snižuje závislost na provozovateli. Periodicitu („pravidelné“) vyhláška nestanoví; má ji určit provozní dokumentace s ohledem na stanovenou úroveň kontinuity.

#### Vztah ke kybernetické bezpečnosti a zmocnění

Řízení kontinuity, vyhledávání škodlivého kódu a analýza provozních událostí se překrývají s požadavky zákona č. 264/2025 Sb., o kybernetické bezpečnosti, a jeho prováděcích předpisů (například vyhláška č. 409/2025 Sb. a vyhláška č. 410/2025 Sb. o bezpečnostních opatřeních poskytovatele regulované služby v režimu vyšších, resp. nižších povinností). Správci, kteří nejsou poskytovateli regulované služby, zavádějí přiměřeně bezpečnostní opatření stanovená pro režim nižších povinností (§ 5b zákona v místní konsolidaci účinné od 1. listopadu 2026); orgány bez povinností podle zákona o kybernetické bezpečnosti stanoví postupy v bezpečnostní dokumentaci (§ 12 odst. 5 vyhlášky). § 19 je třeba vykládat tak, aby s těmito režimy nebyl v rozporu; konkrétní obsah opatření komentář nerozvádí. Ustanovení se opírá o § 12 odst. 1 písm. b) zákona (požadavky na řízení informačních systémů).

#### F. Kazuistika

**1. Modelová situace.** Hypotetická obec s rozšířenou působností využívá agendový systém sociálního odboru, který pro ni provozuje dodavatel ve svém datovém centru. Smlouva upravuje denní zálohování, nikoli testy obnovy; dodavatel odmítá poskytnout zálohu „mimo svou infrastrukturu“. Nové verze nasazuje přímo do produkce v pracovní době, aniž by je obec akceptovala. Po výpadku trvajícím dva pracovní dny nebyla k dispozici analýza příčiny.

**2. Právní otázka.** Které povinnosti technického správce podle § 19 odst. 2 nejsou plněny a jak mají být smluvně zajištěny?

**3. Použitelné právo.**
- *Komentované ustanovení:* § 19 odst. 2 písm. d), e), j), k), m) a n) vyhlášky.
- *Související ustanovení vyhlášky:* § 8 odst. 1 písm. d), § 12 odst. 6 (provozní řád), § 14 odst. 3.
- *Související předpisy:* § 2 odst. 1 písm. d) a § 5b zákona; zákon č. 264/2025 Sb.

**4. Subsumpce.** Chybějí pravidelné testy obnovy všech funkcí, kódů a dat do nového prostředí (písm. e)); nasazování neakceptovaných verzí bez otestované integrace odporuje písm. k); absence analýzy výpadku znamená neplnění písm. j); stanovená úroveň kontinuity (písm. m)) není ve smlouvě promítnuta. Odpovědnost nese technický správce obce, který má provozovatele řídit (písm. n)); okolnost, že činnosti fakticky vykonává dodavatel, ho nezbavuje.

**5. Řešení.** Obec by měla smlouvu doplnit o pravidelné testy obnovy do nového prostředí s protokolem, o proces řízení vydání (testovací prostředí, akceptace, okna pro nasazení), o analýzu provozních událostí a o parametry kontinuity, a promítnout je do provozního řádu. Do doby změny smlouvy je vhodné vyžadovat alespoň mimořádný test obnovy.

**6. Varianty.** (a) Systém je poskytován jako SaaS – technický správce nemusí obnovu provádět sám, musí však smluvně zajistit doložení jejích testů a možnost získat data a konfiguraci (srov. kategorii X a I2 přílohy). (b) Obec je poskytovatelem regulované služby – opatření se řídí primárně zákonem o kybernetické bezpečnosti, § 19 se uplatní vedle něj.

#### G. Protiargumenty a rizika

- *„Zálohování a obnova jsou věcí dodavatele.“* Neutralizace: technický správce „zajišťuje“ testy obnovy a řídí provozovatele; smlouva je nástrojem splnění, ne důvodem k vyvinění.
- *„Test obnovy do nového prostředí je technicky nereálný.“* Neutralizace: vyhláška výjimku nezná; míru a periodicitu lze přizpůsobit stanovené úrovni kontinuity, nikoli test vynechat.
- *Riziko:* vyhláška nestanoví periodicitu testů ani úroveň kontinuity – musí je stanovit provozní dokumentace; souběh s kybernetickou regulací vyžaduje koordinaci (výkladová otázka).

#### H. Praktický závěr

V produkčním provozu věcný správce řídí požadavky a jejich prioritu, technický správce zajišťuje provoz, integritu, zálohy a testy obnovy do nového prostředí, řízené nasazování verzí, analýzu událostí, kontinuitu a řízení provozovatele.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Jsou požadavky na změny evidovány a prioritizovány věcným správcem?
- [ ] Probíhají pravidelné testy obnovy všech funkcí, kódů a dat do nového prostředí?
- [ ] Jsou nasazovány jen ověřené a akceptované verze s otestovanou integrací?
- [ ] Je stanovena a smluvně zajištěna úroveň kontinuity?
- [ ] Jsou provozní události hlášeny, vyhodnocovány a analyzovány?
- [ ] Vytváří a předává se datový výstup k dlouhodobému uchovávání?

**Typicky rozhodné podklady:** provozní řád, smlouva o provozu a úrovni služeb, protokoly o testech obnovy, záznamy o nasazení verzí, evidence požadavků a incidentů, analýzy výpadků.

### § 20

> **§ 20**
>
> (1) Věcný správce ve fázi produkčního provozu informačního systému vyhodnocuje
>
> - a) plnění stanovených požadavků na služby informačního systému,
>
> - b) přínosy služeb informačního systému,
>
> - c) ekonomickou výhodnost služeb informačního systému a
>
> - d) plnění cílů stanovených ve fázi strategického plánování vytvoření a rozvoje informačního systému.
>
> (2) Technický správce ve fázi produkčního provozu informačního systému vyhodnocuje
>
> - a) plnění věcným správcem stanovených požadavků na služby informačního systému a
>
> - b) zajištění bezpečnosti informačního systému a aplikuje bezodkladně potřebná bezpečnostní opatření.

**Výklad:**

§ 20 (pod společným nadpisem „Produkční provoz informačního systému“, viz § 19) upravuje vyhodnocování ve fázi produkčního provozu. Uzavírá řídicí cyklus: požadavky a cíle stanovené ve strategickém plánování a přípravě (§ 16 odst. 1 písm. c), § 17 odst. 1 písm. a)) se za provozu vyhodnocují.

**Věcný správce (odst. 1)** vyhodnocuje plnění stanovených požadavků na služby (písm. a)), přínosy služeb (písm. b)), ekonomickou výhodnost služeb (písm. c)) a plnění cílů stanovených ve fázi strategického plánování (písm. d)). Vyhodnocení ekonomické výhodnosti navazuje na hlavu VIII – na ukazatele hospodárnosti, efektivnosti a účelnosti a jejich cílové hodnoty (§ 28 odst. 1 písm. b)) a na vyhodnocení metodou celkových nákladů na vlastnictví po zahájení poskytování služeb (§ 29 odst. 5) – a provádí zákonnou povinnost hodnotit ekonomickou výhodnost způsobu provozu (§ 5 odst. 2 písm. j) zákona).

**Technický správce (odst. 2)** vyhodnocuje plnění požadavků na služby stanovených věcným správcem (písm. a)) a zajištění bezpečnosti systému, přičemž „aplikuje bezodkladně potřebná bezpečnostní opatření“ (písm. b)). Druhá část písm. b) není hodnoticí, ale výkonnou povinností: zjištěný bezpečnostní nedostatek se musí bezodkladně řešit, nikoli jen zaznamenat.

**Periodicita a výstupy.** Vyhláška nestanoví, jak často se vyhodnocuje. Odkaz na „minulá účetní období“ v § 28 odst. 1 písm. b) svědčí alespoň pro roční cyklus u ekonomických ukazatelů; u parametrů služeb je vhodné navázat na zveřejňování podle § 9 odst. 2. Výstupy patří do sady dokumentace hodnocení informačního systému (§ 11 odst. 1 písm. f)) a do přehledu ukazatelů v charakteristice systému (§ 12 odst. 2 písm. d)). Ke vztahu § 20 a fáze vyhodnocení životního cyklu (§ 15 písm. e)) viz výklad k § 15 (výkladová otázka). Ustanovení se opírá o § 12 odst. 1 písm. b) zákona a v části ekonomické výhodnosti i o písm. a).

#### F. Kazuistika

**1. Modelová situace.** Hypotetický kraj provozuje třetím rokem systém pro evidenci sociálních služeb. Investiční záměr stanovil cíl zkrátit dobu vyřízení registrace o polovinu. Žádné vyhodnocení dosud neproběhlo; penetrační test objednaný technickým správcem odhalil kritickou zranitelnost, jejíž oprava byla odložena „do příští verze“ za půl roku.

**2. Právní otázka.** Jaké povinnosti správců podle § 20 nejsou plněny?

**3. Použitelné právo.** § 20 odst. 1 písm. a) až d) a odst. 2 písm. b) vyhlášky; § 11 odst. 1 písm. f), § 16 odst. 1 písm. c), § 28 a § 29 odst. 5 vyhlášky; § 5 odst. 2 písm. j) zákona.

**4. Subsumpce.** Věcný správce nevyhodnotil plnění požadavků, přínosy, ekonomickou výhodnost ani cíl stanovený ve strategickém plánování (odst. 1). Technický správce bezpečnost vyhodnotil, ale potřebné opatření neaplikoval bezodkladně (odst. 2 písm. b)).

**5. Řešení.** Technický správce zajistí neprodlenou opravu nebo dočasné kompenzační opatření. Věcný správce provede vyhodnocení za uplynulá období včetně ukazatelů podle § 28 odst. 1 písm. b), porovná dobu vyřízení s cílem a výsledky založí do sady dokumentace hodnocení; při nesplnění cíle navrhne změny (§ 19 odst. 1 písm. e)).

**6. Varianty.** (a) Cíl byl formulován neměřitelně („zlepšit služby“) – vyhodnocení podle odst. 1 písm. d) je obtížné; vada vznikla již ve fázi strategického plánování. (b) Oprava zranitelnosti vyžaduje architektonickou změnu – před ní je třeba hodnocení podle § 29 odst. 1 písm. a); bezodkladná kompenzační opatření tím nejsou dotčena.

#### G. Protiargumenty a rizika

- *„Vyhodnocení provedeme až při obnově systému.“* Neutralizace: § 20 je zařazen do fáze produkčního provozu; vyhodnocuje se za provozu, nikoli až na konci etapy.
- *„Oprava počká na plánovanou verzi.“* Neutralizace: odst. 2 písm. b) vyžaduje „bezodkladné“ aplikování potřebných opatření.
- *Riziko:* chybí stanovená periodicita a metrika přínosů – výkladová otázka; vhodné je upravit je v provozní dokumentaci.

#### H. Praktický závěr

Za provozu věcný správce vyhodnocuje služby, přínosy, ekonomickou výhodnost a cíle, technický správce plnění požadavků a bezpečnost a bezodkladně přijímá potřebná bezpečnostní opatření.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Existuje vyhodnocení plnění požadavků, přínosů a cílů?
- [ ] Je vyhodnocena ekonomická výhodnost (§ 28, § 29 odst. 5)?
- [ ] Jsou bezpečnostní nedostatky řešeny bezodkladně?
- [ ] Jsou výstupy založeny v sadě dokumentace hodnocení?

**Typicky rozhodné podklady:** zprávy o vyhodnocení, investiční záměr s cíli, výkazy ukazatelů, zprávy o bezpečnostních testech a záznamy o přijatých opatřeních.

### § 21 — Ukončení životního cyklu informačního systému

> **§ 21 — Ukončení životního cyklu informačního systému**
>
> (1) Technický správce ve fázi ukončení životního cyklu informačního systému zajišťuje
>
> - a) transformaci údajů a export dat podle potřeb z informačního systému způsobem umožňujícím jejich dlouhodobé uchovávání nebo přenesení do informačního systému, který má původní informační systém nahradit, a
>
> - b) přenos aktuálních dat, kódů a prostředí v útlumovém režimu, je-li plánován.
>
> (2) Technický správce provádí export dat podle odstavce 1 písm. a) v rozsahu údajů, které informační systém zpracovával k okamžiku ukončení jeho produkčního provozu s ověřením integrity dat. Správce provádí export dat přednostně v otevřeném formátu.
>
> (3) Věcný správce stanovuje pro provoz prostředí v útlumovém režimu pravidla pro aktivaci, údržbu a aktualizaci kódů a komponent, přístup uživatelů informačního systému a využívání a poskytování údajů, bude-li technický správce takové prostředí vytvářet a udržovat.

**Výklad:**

§ 21 upravuje poslední fázi životního cyklu (§ 15 písm. f)). Realizuje plán ukončení provozu vytvořený a schválený již ve fázi plánování a přípravy (§ 17 odst. 1 písm. e), odst. 2 písm. d)) a upřesněný při zahajování provozu nástupnického systému (§ 18 odst. 4 písm. d)); rámcem je strategie ukončování provozu na úrovni orgánu (§ 10).

**Transformace, export a útlumový režim (odst. 1).** Technický správce zajišťuje transformaci údajů a export dat „podle potřeb“ způsobem umožňujícím jejich dlouhodobé uchovávání nebo přenesení do systému, který má původní systém nahradit (písm. a)), a přenos aktuálních dat, kódů a prostředí v útlumovém režimu, je-li plánován (písm. b)). Útlumový režim vyhláška nedefinuje; z odst. 3 plyne, že jde o omezený provoz prostředí po skončení produkčního provozu, typicky pro nahlížení do historických záznamů.

**Rozsah a formát exportu (odst. 2).** Export podle odst. 1 písm. a) se provádí v rozsahu údajů, které systém zpracovával k okamžiku ukončení produkčního provozu, „s ověřením integrity dat“, a to „přednostně v otevřeném formátu“. Otevřený formát vyhláška nedefinuje; jako výkladové vodítko lze použít vymezení zákona č. 106/1999 Sb., o svobodném přístupu k informacím, podle něhož jde o formát datového souboru nezávislý na konkrétním technickém a programovém vybavení a zpřístupněný veřejnosti bez omezení znemožňujícího využití informací (§ 3a odst. 2 tohoto zákona, který definici zavádí jen pro své účely). Slovo „přednostně“ připouští jiný formát jen tam, kde otevřený formát pro daná data neexistuje nebo by neumožnil zachovat jejich význam či vazby; důvody je vhodné zdokumentovat. Věta druhá hovoří o „správci“ bez přívlastku; s ohledem na větu první jde nejspíše o technického správce (výkladová otázka bez praktického dopadu, protože navenek odpovídá orgán).

**Pravidla útlumového režimu (odst. 3).** Bude-li technický správce prostředí v útlumovém režimu vytvářet a udržovat, stanoví věcný správce pravidla pro aktivaci, údržbu a aktualizaci kódů a komponent, přístup uživatelů a využívání a poskytování údajů. Jde o věcné rozhodnutí o tom, kdo a k čemu smí historická data dále používat; s ohledem na ochranu osobních údajů (§ 23 odst. 5) je vhodné přístup omezit na nezbytné role.

**Archivní souvislosti a zmocnění.** U informačních systémů, které nejsou elektronickými systémy spisové služby, musí správce zajistit uchovávání informací a umožnit výběr archiválií mimo skartační řízení; výstupní datové formáty stanoví Národní archiv (§ 3a zákona č. 499/2004 Sb. v místní konsolidaci účinné od 1. listopadu 2026). Export podle § 21 proto musí respektovat i tyto požadavky. Náklady ukončení zachycuje kategorie I přílohy (archivace, zakonzervování a útlum řešení; příprava dat pro migraci z řešení při ukončení; likvidace komponent řešení). Ustanovení se opírá o § 12 odst. 1 písm. b) zákona.

#### F. Kazuistika

**1. Modelová situace.** Hypotetické statutární město přechází z vlastního systému pro evidenci a výběr místních poplatků na novou cloudovou službu. Pro vymáhání nedoplatků potřebuje ještě pět let nahlížet do starých záznamů; nový systém převezme jen otevřené případy. Technický správce navrhuje vypnout starý systém a ponechat „pro jistotu“ zálohu databáze ve formátu původního databázového stroje.

**2. Právní otázka.** Jak má město postupovat při ukončení životního cyklu starého systému?

**3. Použitelné právo.**
- *Komentované ustanovení:* § 21 odst. 1 až 3 vyhlášky.
- *Související ustanovení vyhlášky:* § 10, § 17 odst. 1 písm. e), § 18 odst. 4 písm. d), § 23 odst. 5, příloha (kategorie I).
- *Související předpisy:* § 3a zákona č. 499/2004 Sb.; § 3a odst. 2 zákona č. 106/1999 Sb. (výkladové vodítko k otevřenému formátu).

**4. Subsumpce.** Záloha v proprietárním formátu není exportem s ověřením integrity v otevřeném formátu (odst. 2). Otevřené případy je třeba transformovat a přenést do nového systému (odst. 1 písm. a)). Potřeba nahlížet do historických záznamů svědčí pro útlumový režim (odst. 1 písm. b)), pro nějž musí věcný správce stanovit pravidla (odst. 3).

**5. Řešení.** Technický správce provede úplný export údajů zpracovávaných ke dni ukončení produkčního provozu v otevřeném formátu s protokolem o ověření integrity (například kontrolní součty a počty záznamů), přenese otevřené případy do nového systému a zřídí útlumové prostředí s omezeným přístupem. Věcný správce stanoví, kdo a k jakému účelu smí do útlumového prostředí přistupovat a kdy bude ukončeno. Export se připraví i s ohledem na výběr archiválií.

**6. Varianty.** (a) Útlumový režim plánován není – stačí export a přenos; prostředí se zlikviduje (položka I3 přílohy). (b) Pro některá data otevřený formát neumožní zachovat vazby – lze užít jiný formát, důvody se zdokumentují a připojí se popis struktury.

#### G. Protiargumenty a rizika

- *„Záloha databáze stačí.“* Neutralizace: vyhláška vyžaduje export s ověřením integrity, přednostně v otevřeném formátu; záloha čitelná jen původní technologií účel dlouhodobého uchovávání ani přenosu neplní.
- *„Útlumový režim nepotřebuje pravidla.“* Neutralizace: odst. 3 je vyžaduje vždy, je-li útlumové prostředí vytvářeno.
- *Riziko:* pojmy útlumový režim a otevřený formát vyhláška nedefinuje a výraz „podle potřeb“ v odst. 1 písm. a) je neurčitý – výkladová otázka; rozsah exportu je však v odst. 2 vymezen úplností k okamžiku ukončení.

#### H. Praktický závěr

Při ukončení technický správce transformuje a exportuje všechna data zpracovávaná ke dni ukončení, s ověřením integrity a přednostně v otevřeném formátu, a případně přenese prostředí do útlumového režimu, pro který věcný správce stanoví pravidla.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Existuje schválený plán ukončení provozu a je aktuální?
- [ ] Je export úplný ke dni ukončení produkčního provozu a s ověřenou integritou?
- [ ] Byl použit otevřený formát, případně zdokumentováno, proč ne?
- [ ] Jsou stanovena pravidla pro útlumový režim (aktivace, údržba, přístup, využívání údajů)?
- [ ] Jsou zohledněny požadavky na výběr archiválií?

**Typicky rozhodné podklady:** plán ukončení provozu, protokol o exportu a ověření integrity, popis datové struktury, pravidla útlumového režimu, smlouva o součinnosti dodavatele.

**HLAVA V**

**DEKOMPONOVÁNÍ INFORMAČNÍCH SYSTÉMŮ**

### § 22

> **§ 22**
>
> (1) Orgán veřejné správy provádí dekomponování informačních systémů ve 3 nezávislých a vzájemně se kombinujících děleních, kterými jsou
>
> - a) funkční dělení; funkčním dělením se rozumí dělení podle různých funkcí komponent při poskytování služeb informačního systému,
>
> - b) technologické dělení; technologickým dělením se rozumí dělení podle technologických platforem sloužících pro vytvoření, rozvoj a provoz informačních systémů a
>
> - c) provozní dělení; provozním dělením se rozumí dělení na prostředí podle jejich různého využití v životním cyklu informačních systémů.
>
> (2) Orgán veřejné správy provádí dekomponování informačního systému na všech vrstvách architektury informačních systémů.
>
> (3) Odstavce 1 a 2 se na dekomponování prvků sdílené infrastruktury použijí obdobně.
>
> (4) Orgán veřejné správy každé prostředí jednoznačně identifikuje. Údaje v produkčním prostředí nelze změnit prostřednictvím neprodukčního prostředí.

**Výklad:**

#### Účel a zmocnění

Hlava V provádí zákonný pojem „dekomponování informačních systémů veřejné správy“, který zákon výslovně svěřuje prováděcímu předpisu (§ 5a odst. 2 a § 12 odst. 1 písm. b) zákona), aniž by jej definoval. Dekomponováním se rozumí rozložení systému na části (komponenty a prostředí) tak, aby bylo možné je samostatně popsat, hodnotit, pořizovat, provozovat a nahrazovat. Smyslem je snížit závislost na jediném dodavateli a umožnit postupnou obnovu systému po částech; dekompozice je předpokladem dělení projektů na dílčí plnění (§ 18 odst. 3), hodnocení ekonomické výhodnosti po komponentách (§ 28 odst. 2 věta druhá) a přehledu dekomponování v charakteristice systému (§ 12 odst. 2 písm. c)).

#### Tři dělení (odst. 1)

Orgán provádí dekomponování „ve 3 nezávislých a vzájemně se kombinujících děleních“:

- **funkční dělení** (písm. a)) podle funkcí komponent při poskytování služeb (například podatelna, spisová část, výpočet poplatků, integrace na registry); jednotkou je komponenta, tj. jednoznačně oddělitelná část zabezpečující cílevědomou a systematickou informační činnost (§ 2 písm. f));
- **technologické dělení** (písm. b)) podle technologických platforem pro vytvoření, rozvoj a provoz (například databázová platforma, aplikační server, cloudová služba);
- **provozní dělení** (písm. c)) na prostředí podle jejich využití v životním cyklu (například vývojové, testovací, školicí, produkční prostředí; § 2 písm. h) a i)).

Dělení jsou „nezávislá“ (každé se provádí samostatně) a „vzájemně se kombinující“ (určitá funkční komponenta běží na určité platformě v určitém prostředí). Výsledkem je víceosý popis systému, nikoli jediný seznam modulů.

#### Vrstvy architektury a sdílená infrastruktura (odst. 2 a 3)

Dekomponování se provádí „na všech vrstvách architektury informačních systémů“ (odst. 2). Vrstvy vyhláška nevyjmenovává; vychází z metody architektury úřadu a metody architektury řešení (§ 2 písm. c) a d)), takže jejich vymezení je věcí zvolené architektonické metodiky (výkladová otázka). Na prvky sdílené infrastruktury (§ 2 písm. l)) se odst. 1 a 2 použijí obdobně (odst. 3), takže i sdílené datové centrum, síť nebo platforma musí být popsány ve funkčním, technologickém a provozním dělení.

#### Identifikace prostředí a ochrana produkčních údajů (odst. 4)

Každé prostředí musí být jednoznačně identifikováno a údaje v produkčním prostředí „nelze změnit prostřednictvím neprodukčního prostředí“. Jde o absolutní technický požadavek: z vývojového ani testovacího prostředí nesmí vést cesta (rozhraní, sdílené účty, sdílená databáze), kterou by bylo možné měnit produkční data. Požadavek dopadá i na produkční údaje ve smyslu § 2 písm. k) bod 2 (řídicí, auditní a kryptografická data). Navazuje na něj podrobnější úprava propojování prostředí v různých bezpečnostních úrovních (§ 25). Zjištěné nedostatky jsou předmětem kontroly Agentury a opatření k nápravě (§ 5c zákona).

#### F. Kazuistika

**1. Modelová situace.** Hypotetický kraj provozuje patnáct let starý monolitický systém pro správu dotací. Chce vyměnit pouze zastaralý portál pro žadatele a ponechat ostatní části; stávající dodavatel tvrdí, že systém je „nedělitelný“, a nabízí jen kompletní novou verzi. Provozní dokumentace neobsahuje přehled dekomponování. Při auditu se navíc zjistí, že administrátor dodavatele opravuje chyby v produkčních datech skriptem spouštěným z testovacího prostředí, které má přímé spojení do produkční databáze.

**2. Právní otázka.** Splňuje kraj povinnosti podle § 22 a jak může postupovat při výměně dodavatele?

**3. Použitelné právo.**
- *Komentované ustanovení:* § 22 odst. 1, 2 a 4 vyhlášky.
- *Související ustanovení vyhlášky:* § 2 písm. f), h), i) a k), § 12 odst. 2 písm. c), § 18 odst. 3, § 25, § 28 odst. 2.
- *Související ustanovení zákona:* § 5a odst. 2, § 5c a § 12 odst. 1 písm. b) zákona.

**4. Subsumpce.** Kraj neprovedl dekomponování ve třech děleních a přehled dekomponování v provozní dokumentaci chybí (§ 12 odst. 2 písm. c)). Tvrzení o nedělitelnosti nemá oporu v popisu systému, který měl orgán vytvořit. Změna produkčních údajů skriptem z testovacího prostředí je přímým porušením odst. 4 věty druhé.

**5. Řešení.** Kraj zajistí funkční, technologické a provozní dělení (s pomocí dodavatele nebo nezávislého architekta) a na jeho základě vymezí portál jako komponentu s popsaným rozhraním; výměnu pak lze zadat jako samostatné plnění (§ 18 odst. 3) s hodnocením ekonomické výhodnosti po komponentách. Spojení testovacího prostředí s produkční databází musí být bezodkladně odstraněno a opravy dat prováděny řízeně v produkčním prostředí se záznamem.

**6. Varianty.** (a) Portál skutečně nelze oddělit bez zásahu do jádra – i tak je nutné dekompozici provést a zdokumentovat; výsledek se promítne do plánu realizace změn informační koncepce. (b) Systém sdílí infrastrukturu s dalšími systémy kraje – dekompozice se obdobně provede i u sdílených prvků (odst. 3).

#### G. Protiargumenty a rizika

- *„Dekompozici zná jen dodavatel.“* Neutralizace: povinnost dekomponovat má orgán; součinnost dodavatele je třeba zajistit smluvně, absence znalostí na straně orgánu je rizikem, které vyhláška chce odstranit.
- *„Úpravy z testu jsou rychlejší.“* Neutralizace: odst. 4 výjimku nepřipouští.
- *Riziko:* vrstvy architektury a podrobnost dekompozice nejsou vyhláškou stanoveny – výkladová otázka; přiměřená podrobnost by měla umožnit samostatnou výměnu komponent.

#### H. Praktický závěr

Každý systém musí být rozložen ve funkčním, technologickém a provozním dělení na všech vrstvách architektury, prostředí jednoznačně identifikována a produkční údaje nesmí být měnitelné z neprodukčního prostředí.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Existuje funkční, technologické a provozní dělení systému?
- [ ] Je dekompozice provedena na všech vrstvách architektury a u sdílených prvků?
- [ ] Jsou prostředí jednoznačně identifikována?
- [ ] Je technicky vyloučena změna produkčních údajů z neprodukčního prostředí?
- [ ] Je přehled dekomponování v charakteristice systému (§ 12 odst. 2 písm. c))?

**Typicky rozhodné podklady:** architektonický popis, přehled komponent a prostředí, síťová a přístupová schémata, záznamy o přístupech do produkčních dat, smlouva o součinnosti dodavatele.

**HLAVA VI**

**STRUKTUROVÁNÍ DAT V INFORMAČNÍCH SYSTÉMECH**

### § 23

> **§ 23**
>
> (1) Orgán veřejné správy strukturuje data vedená v informačním systému na údaje
>
> - a) základních registrů,
>
> - b) jiných agend,
>
> - c) vlastní a
>
> - d) provozní.
>
> (2) Orgán veřejné správy strukturuje data vedená v informačním systému podle způsobu jejich sdílení na údaje
>
> - a) veřejně přístupné,
>
> - b) poskytované na žádost a
>
> - c) zpřístupňované pro výkon agendy.
>
> (3) Orgán veřejné správy strukturuje data vedená v informačním systému podle jejich obsahu na údaje
>
> - a) identifikační,
>
> - b) evidenční a
>
> - c) statistické.
>
> (4) Orgán veřejné správy odděluje údaje vedoucí k jednoznačné identifikaci fyzické osoby od evidenčních údajů.
>
> (5) Orgán veřejné správy strukturuje data tak, aby bylo možno naplnit požadavky právních předpisů upravujících ochranu osobních údajů.

**Výklad:**

#### Účel a zmocnění

Hlava VI provádí zmocnění k „pravidlům pro strukturování dat v informačních systémech veřejné správy“ (§ 5a odst. 2 a § 12 odst. 1 písm. b) zákona). § 23 ukládá orgánu klasifikovat data vedená v systému podle tří nezávislých hledisek (původ, způsob sdílení, obsah) a stanoví dvě pravidla ochrany osobních údajů. Klasifikace je podkladem pro přehled evidovaných údajů a jejich struktury v provozní dokumentaci (§ 12 odst. 4 písm. g)), pro zpřístupnění údajů (§ 24) a pro oddělení údajů při přístupu mezi prostředími (§ 25).

#### Tři hlediska strukturování (odst. 1 až 3)

**Podle původu (odst. 1)** se data člení na údaje základních registrů, jiných agend, vlastní a provozní. Základními registry jsou registr obyvatel, registr osob, registr územní identifikace a registr práv a povinností (§ 3 zákona č. 111/2009 Sb., o základních registrech, v místní konsolidaci účinné od 1. ledna 2026); agendou je ucelená oblast působení orgánu veřejné moci (§ 2 písm. e) téhož zákona). Rozlišení umožňuje u každého údaje určit, zda jej orgán sám vytváří a odpovídá za něj, nebo jej přebírá z jiného zdroje, a navazuje na povinnost uskutečňovat vazby na systémy jiného správce prostřednictvím referenčního rozhraní (§ 5 odst. 2 písm. d) zákona). Provozními údaji zákon rozumí součást každého informačního systému (§ 2 odst. 1 písm. b) zákona); jde o údaje vznikající provozem systému (například záznamy o přístupech).

**Podle způsobu sdílení (odst. 2)** se data člení na veřejně přístupné, poskytované na žádost a zpřístupňované pro výkon agendy. Členění odpovídá režimům, v nichž se údaje dostávají ven ze systému: zveřejňování (například podle zákona č. 106/1999 Sb.), poskytování na žádost a sdílení mezi orgány pro výkon agend. Vyhláška sama o tom, do které skupiny údaj patří, nerozhoduje; určuje to zákon, který údaj upravuje. Klasifikace má jen zajistit, aby systém dokázal s každou skupinou zacházet odpovídajícím způsobem.

**Podle obsahu (odst. 3)** se data člení na identifikační, evidenční a statistické.

#### Oddělení identifikačních údajů a ochrana osobních údajů (odst. 4 a 5)

Údaje vedoucí k jednoznačné identifikaci fyzické osoby musí orgán oddělit od evidenčních údajů (odst. 4). Jde o požadavek na datový model: identifikační údaje (jméno, datum narození, identifikátory) se vedou odděleně a s evidenčními údaji se propojují například přes neutrální klíč. Oddělení usnadňuje pseudonymizaci, kterou nařízení (EU) 2016/679 vymezuje jako zpracování osobních údajů tak, že je již nelze přiřadit konkrétnímu subjektu údajů bez dodatečných informací uchovávaných odděleně (čl. 4 bod 5), a odpovídá požadavku na ochranu údajů již od návrhu (čl. 25 téhož nařízení). Navazuje na § 25 odst. 2 písm. d) (pseudonymizace nebo anonymizace při přístupu z prostředí s nižší bezpečnostní úrovní). Odst. 4 nevyžaduje fyzicky oddělené databáze; postačí logické oddělení, které umožní pracovat s evidenčními údaji bez identifikačních (výkladová otázka míry oddělení).

Odst. 5 ukládá strukturovat data tak, aby bylo možno naplnit požadavky předpisů o ochraně osobních údajů (zejména nařízení (EU) 2016/679 a zákona č. 110/2019 Sb., o zpracování osobních údajů). Ustanovení samo nové povinnosti nezakládá; je pravidlem návrhu datových struktur, které má umožnit například výmaz, omezení zpracování nebo výdej údajů subjektu údajů.

#### F. Kazuistika

**1. Modelová situace.** Hypotetický kraj vede v dotačním systému jedinou tabulku, v níž jsou u každé žádosti jméno, datum narození a adresa fyzické osoby – žadatele spolu s údaji o projektu, výši dotace a hodnocení. Kraj chce výsledky dotačního řízení zveřejňovat jako otevřená data a poskytovat statistiky ministerstvu; při každém exportu musí ručně odstraňovat osobní údaje a dochází k chybám.

**2. Právní otázka.** Odpovídá datová struktura § 23 a jak ji upravit?

**3. Použitelné právo.**
- *Komentované ustanovení:* § 23 odst. 1 až 5 vyhlášky.
- *Související ustanovení vyhlášky:* § 12 odst. 4 písm. g), § 24 odst. 1, § 25 odst. 2 písm. d).
- *Související předpisy:* čl. 4 bod 5 a čl. 25 nařízení (EU) 2016/679; zákon č. 106/1999 Sb.; § 3 zákona č. 111/2009 Sb.

**4. Subsumpce.** Identifikační údaje fyzických osob nejsou odděleny od evidenčních (odst. 4). Chybí klasifikace podle sdílení – které údaje jsou veřejně přístupné (výsledky řízení v rozsahu stanoveném zákonem), které se poskytují na žádost a které jen pro výkon agendy (odst. 2) – i podle obsahu (odst. 3). Adresa, kterou lze převzít ze základních registrů, není rozlišena podle původu (odst. 1).

**5. Řešení.** Kraj upraví datový model: identifikační údaje oddělí od evidenčních, každý údaj označí podle původu, způsobu sdílení a obsahu a promítne klasifikaci do přehledu evidovaných údajů v provozní dokumentaci. Export otevřených dat a statistik pak bude generován jen z údajů označených jako veřejně přístupné nebo statistické, bez ručních zásahů.

**6. Varianty.** (a) Žadateli jsou jen právnické osoby – odst. 4 se týká identifikace fyzických osob; klasifikace podle odst. 1 až 3 však zůstává povinná. (b) Údaje o žadateli jsou referenčními údaji registru osob – orgán je má přebírat, nikoli vést jako vlastní (odst. 1 písm. a)).

#### G. Protiargumenty a rizika

- *„Oddělení vyžaduje nový systém.“* Neutralizace: postačí logické oddělení v datovém modelu; přechodné ustanovení pro § 23 neexistuje, změnu je vhodné zařadit do nejbližšího rozvoje (výkladová otázka časového rozsahu povinnosti u stávajících systémů).
- *„Klasifikace podle sdílení rozhoduje o zveřejnění.“* Neutralizace: o tom, zda se údaj zveřejní, rozhoduje zákon upravující daný údaj; vyhláška jen požaduje strukturu, která to umožní.
- *Riziko:* pojmy „identifikační“, „evidenční“ a „statistické“ údaje vyhláška nedefinuje – výkladová otázka.

#### H. Praktický závěr

Data se strukturují podle původu, způsobu sdílení a obsahu; identifikační údaje fyzických osob se oddělují od evidenčních a struktura musí umožnit plnění požadavků ochrany osobních údajů.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Jsou údaje klasifikovány podle původu, sdílení a obsahu?
- [ ] Jsou identifikační údaje fyzických osob odděleny od evidenčních?
- [ ] Přebírají se údaje základních registrů a jiných agend, místo aby byly vedeny jako vlastní?
- [ ] Umožňuje struktura plnit práva subjektů údajů a pseudonymizaci?
- [ ] Je klasifikace promítnuta do přehledu evidovaných údajů v provozní dokumentaci?

**Typicky rozhodné podklady:** datový model, přehled evidovaných údajů, záznamy o činnostech zpracování, posouzení vlivu na ochranu osobních údajů, specifikace exportů.

**HLAVA VII**

**TECHNICKÉ POŽADAVKY NA INFORMAČNÍ SYSTÉMY**

### § 24 — Technické požadavky na zajištění sdílení údajů

> **§ 24 — Technické požadavky na zajištění sdílení údajů**
>
> (1) Údaje vedené v informačním systému jsou zpřístupněny v otevřeném a strojově čitelném formátu, a to ve formě datových souborů nebo prostřednictvím programovacího aplikačního rozhraní.
>
> (2) Údaje vedené v informačním systému jsou poskytovány podle otevřené formální normy pro rozhraní katalogů otevřených dat, kterou zveřejňuje Digitální a informační agentura způsobem umožňujícím dálkový přístup.
>
> (3) Technické a programové prostředky, které slouží pro sdílení údajů mimo referenční rozhraní, umožňují
>
> - a) sdílení údajů mezi informačními systémy jednoho správce prostřednictvím integračního rozhraní a
>
> - b) sdílení údajů jako službu, jejíž technické a technologické specifikace jsou veřejně dostupné a využitelné bez dalších omezení a zvýšených nákladů.

**Výklad:**

#### Účel a zmocnění

§ 24 otevírá hlavu VII (technické požadavky na informační systémy; zmocnění v § 12 odst. 1 písm. b) zákona). Stanoví, **v jaké podobě** mají být údaje z informačního systému zpřístupňovány a sdíleny. Neurčuje, **komu a které** údaje se zpřístupní; to vyplývá ze zákonů upravujících jednotlivé údaje a z klasifikace podle § 23 odst. 2. Takový výklad je nutný i z hlediska mezí zmocnění: technický požadavek nemůže založit novou povinnost zveřejnit údaje, které zákon za veřejné nepovažuje.

#### Otevřený a strojově čitelný formát (odst. 1)

Údaje jsou zpřístupněny v otevřeném a strojově čitelném formátu, a to jako datové soubory nebo prostřednictvím programovacího aplikačního rozhraní. Vyhláška pojmy nedefinuje. Výkladovým vodítkem jsou definice zákona č. 106/1999 Sb. (formulované jen pro účely tohoto zákona): strojově čitelný formát má strukturu, která umožňuje programovému vybavení snadno nalézt, rozpoznat a získat konkrétní informace včetně jednotlivých údajů a jejich vnitřní struktury (§ 3a odst. 1), otevřený formát není závislý na konkrétním technickém a programovém vybavení a je zpřístupněn veřejnosti bez omezení znemožňujícího využití informací (§ 3a odst. 2). Odpovídají jim pojmy „machine-readable format“ a „open format“ v čl. 2 bodech 13 a 14 směrnice (EU) 2019/1024 o otevřených datech a opakovaném použití informací veřejného sektoru, jejíž anglické znění je v místní sbírce předpisů EU. Naskenovaný dokument nebo tabulka v proprietárním formátu tyto požadavky nesplňují. Lhůta pro splnění u stávajících údajů činila 1 rok ode dne nabytí účinnosti vyhlášky (§ 31 odst. 3).

#### Otevřená formální norma pro katalogy otevřených dat (odst. 2)

Údaje se poskytují podle otevřené formální normy pro rozhraní katalogů otevřených dat, kterou zveřejňuje Agentura způsobem umožňujícím dálkový přístup. Otevřenou formální normou je podle zákona č. 106/1999 Sb. písemně vydané pravidlo se specifikacemi požadavků na schopnost různých programových vybavení vzájemně si poskytovat služby a spolupracovat (§ 3a odst. 3; srov. „formal open standard“ v čl. 2 bodu 15 směrnice (EU) 2019/1024). Agentura je zároveň správcem národního katalogu otevřených dat, v němž povinné subjekty evidují informace zveřejňované jako otevřená data (§ 4c zákona č. 106/1999 Sb.). Obsah normy zveřejněné Agenturou není v místních zdrojích k dispozici a komentář jej nerozvádí. Zda se odst. 2 vztahuje na všechny údaje, nebo jen na údaje zpřístupňované prostřednictvím katalogů otevřených dat, je výkladovou otázkou; jeho předmět (rozhraní katalogů) svědčí pro užší výklad.

#### Sdílení mimo referenční rozhraní (odst. 3)

Vazby na systémy jiného správce se uskutečňují prostřednictvím referenčního rozhraní (§ 2 odst. 1 písm. i) a § 5 odst. 2 písm. d) zákona). Pro sdílení **mimo** referenční rozhraní musí technické a programové prostředky umožňovat sdílení mezi systémy jednoho správce prostřednictvím integračního rozhraní (písm. a)) a sdílení jako službu, jejíž technické a technologické specifikace jsou veřejně dostupné a využitelné bez dalších omezení a zvýšených nákladů (písm. b)). Druhá podmínka míří proti uzavřeným rozhraním, k jejichž využití je nutná licence nebo úplata původnímu dodavateli; přímo tak podporuje dekompozici a výměnu komponent (§ 22).

#### Vztah k unijnímu právu

Zákon č. 106/1999 Sb. ukládá povinným subjektům zveřejňovat jako otevřená data některé kategorie informací, například informace z veřejných registrů (§ 5a odst. 2), dynamická data (§ 5a odst. 3) a datové soubory s vysokou hodnotou podle prováděcího předpisu vydaného podle čl. 14 odst. 1 směrnice (EU) 2019/1024 (§ 5b). Směrnice požaduje zpřístupňovat dokumenty, kde je to možné a vhodné, v otevřených a strojově čitelných formátech (čl. 5 odst. 1) a dynamická data prostřednictvím vhodných rozhraní (čl. 5 odst. 5). § 24 vyhlášky vytváří technické předpoklady pro plnění těchto povinností; sám je nerozšiřuje.

#### F. Kazuistika

**1. Modelová situace.** Hypotetická obec s rozšířenou působností vede systém pasportu místních komunikací a dopravního značení. Údaje zveřejňuje jen jako naskenované mapy v PDF a na žádost poskytuje výpisy ve formátu, který lze otevřít pouze licencovaným programem dodavatele. Integraci na nový systém pro správu zimní údržby dodavatel podmiňuje zakoupením „licence rozhraní“. Je prosinec 2026.

**2. Právní otázka.** Splňuje obec požadavky § 24 a uplynula již lhůta podle § 31 odst. 3?

**3. Použitelné právo.**
- *Komentované ustanovení:* § 24 odst. 1 až 3 vyhlášky.
- *Související ustanovení vyhlášky:* § 22, § 23 odst. 2, § 31 odst. 3.
- *Související předpisy:* § 3a, § 4c a § 5a zákona č. 106/1999 Sb.; čl. 2 body 13 až 15 a čl. 5 směrnice (EU) 2019/1024; § 5 odst. 2 písm. d) zákona.

**4. Subsumpce.** Naskenované mapy ani proprietární výpisy nejsou otevřeným a strojově čitelným formátem (odst. 1). Lhůta 1 roku ode dne nabytí účinnosti vyhlášky (1. července 2024) již uplynula. Podmínění integrace licencí rozhraní odporuje odst. 3 písm. b), neboť specifikace sdílení nejsou využitelné bez dalších omezení a zvýšených nákladů; jde o sdílení mezi systémy téhož správce, na něž dopadá i písm. a).

**5. Řešení.** Obec zajistí export údajů ve strojově čitelném otevřeném formátu (například strukturovaný textový nebo geografický datový formát s veřejnou specifikací) a jejich zpřístupnění jako datové sady nebo přes rozhraní; má-li povinnost je zveřejňovat jako otevřená data, zaeviduje je v národním katalogu otevřených dat. Integrační rozhraní s veřejnou specifikací vyžádá jako součást plnění nebo smluvně dojedná. Osobní údaje, pokud se v datech vyskytují, z veřejně přístupné části vyloučí (§ 23).

**6. Varianty.** (a) Údaje nejsou podle žádného zákona veřejné – § 24 nezakládá povinnost je zveřejnit, při jejich poskytování nebo sdílení však musí být použit otevřený a strojově čitelný formát. (b) Jde o dynamická data (například stav sjízdnosti) – zákon č. 106/1999 Sb. vyžaduje jejich zveřejnění bezprostředně po shromáždění, zejména prostřednictvím rozhraní pro programování aplikací (§ 5a odst. 3).

#### G. Protiargumenty a rizika

- *„PDF je otevřený formát.“* Neutralizace: požadavek je kumulativní – formát musí být i strojově čitelný, což naskenovaný obraz nesplňuje.
- *„Licence rozhraní je běžná obchodní praxe.“* Neutralizace: odst. 3 písm. b) vyžaduje specifikace využitelné bez dalších omezení a zvýšených nákladů; orgán si to musí smluvně zajistit.
- *Riziko:* obsah normy Agentury podle odst. 2 a rozsah její závaznosti nejsou v místních zdrojích ověřitelné; hranice mezi technickým požadavkem a povinností zpřístupnit údaje vyžaduje opatrný výklad (meze zmocnění).

#### H. Praktický závěr

Údaje se zpřístupňují a sdílejí v otevřeném a strojově čitelném formátu (datové soubory nebo rozhraní), podle normy Agentury pro katalogy otevřených dat a přes rozhraní s veřejně dostupnou specifikací bez dalších omezení. Komu se údaje zpřístupní, určují zvláštní zákony.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Jsou údaje zpřístupňovány v otevřeném a strojově čitelném formátu?
- [ ] Byla dodržena lhůta podle § 31 odst. 3?
- [ ] Odpovídá poskytování normě Agentury pro rozhraní katalogů otevřených dat?
- [ ] Mají rozhraní pro sdílení veřejnou specifikaci bez licenčních omezení a příplatků?
- [ ] Je právní titul ke zveřejnění nebo poskytnutí údajů dán zvláštním zákonem?

**Typicky rozhodné podklady:** přehled zpřístupňovaných datových sad a rozhraní, záznam v národním katalogu otevřených dat, specifikace rozhraní, licenční ujednání s dodavatelem.

### § 25 — Technické požadavky související s provozem různých prostředí

> **§ 25 — Technické požadavky související s provozem různých prostředí**
>
> (1) Během provozu různých prostředí informačního systému zařazených do různých bezpečnostních úrovní jsou tato prostředí rozlišována a produkční údaje odděleny od údajů ostatních.
>
> (2) Propojované informační systémy provozované v různých prostředích a zařazené do různých bezpečnostních úrovní
>
> - a) zajišťují rozlišení jednotlivých prostředí pro použitá rozhraní, poskytnuté služby a přístupová oprávnění,
>
> - b) zamezují uživatelům informačního systému používat shodné autentizační údaje současně v prostředí s produkčními údaji a v prostředí s ostatními údaji,
>
> - c) zamezují uživatelům zajišťujícím provoz, užívání a konfiguraci informačních systémů používat stejné pracovní stanice pro více prostředí s produkčními údaji,
>
> - d) oddělují údaje při přístupu k údajům do prostředí s vyšší bezpečnostní úrovní z prostředí s nižší bezpečnostní úrovní jejich pseudonymizací nebo anonymizací,
>
> - e) zajišťují důvěrnost údajů a stabilitu prostředí při přístupu k údajům do prostředí s vyšší bezpečnostní úrovní z prostředí s nižší bezpečnostní úrovní a
>
> - f) zaznamenávají informace o bezpečnostních a provozních událostech.

**Výklad:**

#### Účel a předpoklad použití

§ 25 rozvíjí pravidlo § 22 odst. 4 (produkční údaje nelze měnit z neprodukčního prostředí) pro situaci, kdy jsou prostředí systému nebo propojované systémy **zařazeny do různých bezpečnostních úrovní**. Bezpečnostní úroveň zákon vymezuje jako úroveň vyjadřující možné dopady kybernetického bezpečnostního incidentu na systém, k jehož provozu má být využíván cloud computing (§ 2 odst. 2 písm. a) zákona); úrovně (nízká, střední, vysoká, kritická) a postup zařazení stanoví vyhláška č. 411/2025 Sb. (§ 3 a 4). Z textu tedy plyne, že § 25 se uplatní především tam, kde orgán bezpečnostní úrovně stanovil – vždy u cloudových řešení (§ 6l odst. 3 zákona), jinak tam, kde je stanovil v charakteristice systému (§ 12 odst. 2 písm. c)). U prostředí, která do úrovní zařazena nejsou, platí přinejmenším § 22 odst. 4; přiměřené použití § 25 je výkladovou otázkou.

#### Rozlišení prostředí a oddělení produkčních údajů (odst. 1)

Během provozu různých prostředí zařazených do různých bezpečnostních úrovní musí být tato prostředí rozlišována a produkční údaje (§ 2 písm. k)) odděleny od ostatních. Požadavek se váže k povaze údajů, nikoli k názvu prostředí: kopie produkčních údajů v testovacím prostředí zůstává produkčním údajem.

#### Požadavky na propojované systémy (odst. 2)

Propojované systémy provozované v různých prostředích a v různých bezpečnostních úrovních:

- **rozlišují prostředí** pro rozhraní, služby a přístupová oprávnění (písm. a)) – každé rozhraní a oprávnění musí být jednoznačně přiřazeno k prostředí;
- **zamezují uživatelům používat shodné autentizační údaje** současně v prostředí s produkčními údaji a v prostředí s ostatními údaji (písm. b)) – oddělené účty a hesla, resp. prostředky autentizace;
- **zamezují uživatelům zajišťujícím provoz, užívání a konfiguraci používat stejné pracovní stanice pro více prostředí s produkčními údaji** (písm. c)). Text dopadá na více prostředí, která **všechna** obsahují produkční údaje; zda zakazuje i sdílenou stanici pro produkční a testovací prostředí, je výkladovou otázkou (doslovný výklad svědčí pro užší pojetí, účel ustanovení pro širší);
- **oddělují údaje pseudonymizací nebo anonymizací** při přístupu k údajům prostředí s vyšší bezpečnostní úrovní z prostředí s nižší úrovní (písm. d)). K pojmu pseudonymizace srov. čl. 4 bod 5 nařízení (EU) 2016/679; anonymizaci nařízení nedefinuje, z jeho bodu 26 odůvodnění však plyne, že anonymní informace se nevztahují k identifikované nebo identifikovatelné osobě. Požadavek navazuje na oddělení identifikačních údajů (§ 23 odst. 4);
- **zajišťují důvěrnost údajů a stabilitu prostředí** při takovém přístupu (písm. e)) – přístup z nižší úrovně nesmí ohrozit výkon ani dostupnost prostředí vyšší úrovně;
- **zaznamenávají informace o bezpečnostních a provozních událostech** (písm. f)).

#### Zmocnění a meze

Jde o technické požadavky na informační systémy (§ 12 odst. 1 písm. b) zákona). Vyhláška neobsahuje přechodné ustanovení, povinnosti proto dopadají i na systémy provozované před 1. červencem 2024. Nejde o zpětnou účinnost, neboť se upravuje provoz ode dne účinnosti; u stávajících systémů je však nutné počítat s potřebou technických úprav (výkladová otázka přiměřenosti). Bezpečnostní opatření podle zákona č. 264/2025 Sb. nebo podle § 5b zákona se uplatní vedle § 25.

#### F. Kazuistika

**1. Modelová situace.** Hypotetický krajský úřad provozuje agendový systém zařazený do střední bezpečnostní úrovně a vedle něj analytické prostředí v cloudové službě zařazené do nízké úrovně, které pro statistiky odebírá data z produkční databáze včetně rodných čísel. Analytici se do obou prostředí přihlašují stejným účtem a administrátor dodavatele spravuje produkční prostředí i jiný produkční systém kraje z jednoho notebooku, který používá i k běžné kancelářské práci.

**2. Právní otázka.** Splňuje uspořádání požadavky § 25?

**3. Použitelné právo.**
- *Komentované ustanovení:* § 25 odst. 1 a odst. 2 písm. a) až f) vyhlášky.
- *Související ustanovení vyhlášky:* § 2 písm. k), § 22 odst. 4, § 23 odst. 4.
- *Související předpisy:* § 2 odst. 2 písm. a), § 6l odst. 3 a § 6n písm. d) zákona; vyhláška č. 411/2025 Sb.; čl. 4 bod 5 nařízení (EU) 2016/679.

**4. Subsumpce.** Prostředí jsou v různých bezpečnostních úrovních, § 25 se uplatní. Přenos produkčních údajů včetně rodných čísel do prostředí nižší úrovně bez pseudonymizace nebo anonymizace odporuje odst. 2 písm. d). Shodný účet pro produkční a analytické prostředí porušuje písm. b). Užití jedné pracovní stanice pro dvě prostředí s produkčními údaji porušuje písm. c).

**5. Řešení.** Kraj zavede pseudonymizaci (nebo agregaci a anonymizaci) údajů před jejich předáním do analytického prostředí, oddělené účty a prostředky autentizace pro každé prostředí, vyhrazené administrátorské stanice pro produkční prostředí a záznam bezpečnostních a provozních událostí na rozhraní mezi prostředími. Změny promítne do provozní dokumentace a do smlouvy s dodavatelem.

**6. Varianty.** (a) Obě prostředí jsou ve stejné bezpečnostní úrovni – § 25 odst. 2 se v plném rozsahu neuplatní, oddělení produkčních údajů podle § 22 odst. 4 a ochrana osobních údajů však trvají. (b) Analytika potřebuje údaje o konkrétních osobách – je třeba zvážit, zda patří do prostředí vyšší úrovně; cloudová služba musí mít bezpečnostní úroveň stejnou nebo vyšší než systém, jehož provoz zajišťuje (§ 6n písm. d) zákona).

#### G. Protiargumenty a rizika

- *„Analytici jsou naši zaměstnanci, pseudonymizace je zbytečná.“* Neutralizace: písm. d) se neváže na osobu uživatele, ale na směr přístupu mezi úrovněmi.
- *„Jeden notebook je bezpečnější než dva.“* Neutralizace: písm. c) výslovně zakazuje stejné stanice pro více prostředí s produkčními údaji.
- *Riziko:* předpoklad „různých bezpečnostních úrovní“ u systémů bez cloud computingu a rozsah zákazu sdílených stanic jsou výkladovými otázkami; vhodné je volit přísnější výklad.

#### H. Praktický závěr

Prostředí v různých bezpečnostních úrovních musí být rozlišena, produkční údaje odděleny, autentizační údaje a pracovní stanice nesdíleny, údaje při přístupu z nižší úrovně pseudonymizovány nebo anonymizovány a události zaznamenávány.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Jsou prostředí zařazena do bezpečnostních úrovní a rozlišena?
- [ ] Jsou produkční údaje odděleny od ostatních?
- [ ] Jsou autentizační údaje pro produkční a ostatní prostředí odlišné?
- [ ] Nepoužívají správci stejnou stanici pro více prostředí s produkčními údaji?
- [ ] Jsou údaje při přístupu z nižší úrovně pseudonymizovány nebo anonymizovány?
- [ ] Zaznamenávají se bezpečnostní a provozní události?

**Typicky rozhodné podklady:** záznam o zařazení do bezpečnostní úrovně (§ 4 odst. 5 vyhlášky č. 411/2025 Sb.), schéma prostředí a rozhraní, správa identit a přístupů, inventář pracovních stanic, logy, popis pseudonymizace.

### § 26 — Technické požadavky na užití centrálních sdílených služeb informačním systémem

> **§ 26 — Technické požadavky na užití centrálních sdílených služeb informačním systémem**
>
> Informační systém využívá centrální sdílené služby pro
>
> - a) zajištění identifikace a autentizace uživatelů služeb,
>
> - b) zajištění autorizace uživatelů uvnitř orgánu veřejné správy, kteří nejsou jeho zaměstnanci, a
>
> - c) publikování poskytovaných služeb informačního systému v portálu veřejné správy, pokud je služba informačního systému vedena v katalogu služeb podle zákona upravujícího právo na digitální služby.

**Výklad:**

#### Povinné užití centrálních sdílených služeb

§ 26 stanoví, že informační systém **využívá** centrální sdílené služby pro tři účely. Na rozdíl od § 8 odst. 1 písm. f), který orgánu ukládá jen vyhodnocovat možnost využití centrálních sdílených služeb, jde o povinnost výsledku: pro uvedené účely nesmí systém používat vlastní, paralelní řešení. Centrální sdílenou službou je služba informačního systému spravovaného ústředním správním úřadem, určeného k poskytování služeb systémům jiných správců (§ 2 písm. e)). Ustanovení je technickým požadavkem podle § 12 odst. 1 písm. b) zákona.

**Identifikace a autentizace uživatelů služeb (písm. a)).** Základním nástrojem je národní bod pro identifikaci a autentizaci, informační systém veřejné správy podporující elektronickou identifikaci a autentizaci prostřednictvím kvalifikovaného systému, jehož správcem je Agentura (§ 20 odst. 1 a 2 zákona č. 250/2017 Sb., o elektronické identifikaci, v místní konsolidaci účinné od 1. dubna 2023). Vyhláška nerozlišuje, zda jde o uživatele z řad veřejnosti, nebo o úředníky; výraz „uživatelů služeb“ však naznačuje především osoby, jimž systém služby poskytuje (výkladová otázka). Pro veřejnost navazuje i právo uživatele služby provést identifikaci a autentizaci prostředkem pro elektronickou identifikaci podle své volby nejméně v úrovni značná, není-li v katalogu služeb stanoveno jinak (§ 12 odst. 1 zákona č. 12/2020 Sb., o právu na digitální služby a o změně některých zákonů).

**Autorizace externích uživatelů uvnitř orgánu (písm. b)).** Pro uživatele „uvnitř orgánu veřejné správy, kteří nejsou jeho zaměstnanci“ (například zaměstnance jiných orgánů nebo smluvních subjektů, kteří pracují v systému orgánu), musí systém pro autorizaci využít centrální sdílenou službu. Smyslem je, aby oprávnění osob, za jejichž identitu a zařazení orgán sám neodpovídá, byla řízena centrálně a mohla být včas odebrána. Kterou konkrétní službu má orgán použít, vyhláška neurčuje; neexistuje-li pro daný účel centrální sdílená služba, nelze povinnost splnit (výkladová otázka; vhodné je doložit dotaz u Agentury).

**Publikování služeb v portálu veřejné správy (písm. c)).** Je-li služba informačního systému vedena v katalogu služeb podle zákona o právu na digitální služby, systém využívá centrální sdílenou službu pro její publikování v portálu veřejné správy. Katalogem služeb je část údajů registru práv a povinností týkající se úkonů vykonávaných v rámci agendy (§ 2 odst. 4 zákona č. 12/2020 Sb.); portálem veřejné správy je informační systém zajišťující přístup k informacím veřejných orgánů a komunikaci s nimi, jehož správcem je Agentura (§ 6g odst. 1 zákona). Podmínka vedení v katalogu služeb omezuje povinnost na služby, které jsou úkony podle zákona o právu na digitální služby.

**Meze zmocnění a časová působnost.** Technický požadavek může stanovit, že systém má pro určitý účel využívat existující centrální infrastrukturu, nemůže však založit povinnost využít službu, která neexistuje, nebo ukládat povinnosti jejímu správci. Přechodné ustanovení vyhláška pro § 26 nemá; povinnost dopadá i na stávající systémy ode dne účinnosti (u stávajících systémů výkladová otázka přiměřenosti lhůty k úpravě).

#### F. Kazuistika

**1. Modelová situace.** Hypotetická obec s rozšířenou působností provozuje elektronický formulářový systém pro podání žádostí, do něhož se občané přihlašují vlastním uživatelským jménem a heslem zřízeným v systému obce. Pracovníci smluvní agentury, která pro obec zpracovává část agendy, mají v systému místní účty spravované dodavatelem. Úkon „žádost o vydání povolení“ je veden v katalogu služeb, na portálu veřejné správy však publikován není.

**2. Právní otázka.** Odpovídá systém požadavkům § 26?

**3. Použitelné právo.**
- *Komentované ustanovení:* § 26 písm. a) až c) vyhlášky.
- *Související ustanovení vyhlášky:* § 2 písm. e), § 8 odst. 1 písm. f).
- *Související předpisy:* § 6g zákona; § 20 zákona č. 250/2017 Sb.; § 2 odst. 4 a § 12 odst. 1 zákona č. 12/2020 Sb.

**4. Subsumpce.** Vlastní přihlašování občanů odporuje písm. a), neboť identifikace a autentizace mají být zajištěny centrální sdílenou službou (národní bod). Místní účty pracovníků smluvní agentury, kteří nejsou zaměstnanci obce, neodpovídají písm. b). Služba vedená v katalogu služeb není publikována v portálu veřejné správy, což odporuje písm. c).

**5. Řešení.** Obec napojí systém na národní bod pro identifikaci a autentizaci, pro externí pracovníky použije centrální sdílenou autorizační službu (existuje-li pro daný účel), jinak si o tom vyžádá stanovisko Agentury, a zajistí publikování služby v portálu veřejné správy. Změny promítne do provozní dokumentace (popis programových rozhraní a vazeb, § 12 odst. 4 písm. c) a e)).

**6. Varianty.** (a) Formulář je jen informativní a není úkonem vedeným v katalogu služeb – písm. c) se neuplatní. (b) Externí pracovníci jsou zaměstnanci jiného orgánu veřejné správy – jde rovněž o uživatele, kteří nejsou zaměstnanci obce, písm. b) se uplatní.

#### G. Protiargumenty a rizika

- *„Vlastní přihlašování je pro občany jednodušší.“* Neutralizace: § 26 písm. a) je povinností výsledku a navazuje na právo uživatele služby zvolit si prostředek pro elektronickou identifikaci.
- *„Centrální autorizační služba pro náš případ neexistuje.“* Neutralizace: povinnost nelze splnit, pokud služba neexistuje; tvrzení je však třeba doložit, nejlépe stanoviskem Agentury.
- *Riziko:* okruh „uživatelů služeb“ a dostupnost centrální autorizační služby nejsou vyhláškou vymezeny – výkladová otázka.

#### H. Praktický závěr

Systém musí pro identifikaci a autentizaci uživatelů, autorizaci externích uživatelů a publikování služeb z katalogu služeb na portálu veřejné správy využívat centrální sdílené služby, nikoli vlastní řešení.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Je identifikace a autentizace uživatelů zajištěna centrální sdílenou službou (národní bod)?
- [ ] Je autorizace uživatelů, kteří nejsou zaměstnanci orgánu, řízena centrální sdílenou službou?
- [ ] Je služba vedena v katalogu služeb a pokud ano, je publikována v portálu veřejné správy?
- [ ] Je případná nedostupnost centrální služby doložena?

**Typicky rozhodné podklady:** technická specifikace přihlašování, doklad o napojení na národní bod, seznam externích uživatelů a jejich oprávnění, výpis z katalogu služeb, snímek publikace služby v portálu.

### § 27 — Technické požadavky na technologické platformy informačního systému

> **§ 27 — Technické požadavky na technologické platformy informačního systému**
>
> (1) Je-li to při tvorbě technických požadavků na nový informační systém nebo rozvoj stávajícího informačního systému možné, využívají se
>
> - a) technické a programové prostředky a návrhové vzory, které umožňují vytvořit informační systém pro cloud computing nebo pro provoz bez odstávek, a
>
> - b) prvky infrastruktury umožňující své sdílení.
>
> (2) Dálkový přístup ke službám informačních systémů je umožněn rovnocenným použitím informačního protokolu IPv4 a IPv6.
>
> (3) Informační systém, který poskytuje služby překladu jmen, poskytuje tyto služby způsobem zaručujícím integritu.

**Výklad:**

§ 27 stanoví technické požadavky na technologické platformy (§ 12 odst. 1 písm. b) zákona). Obsahuje jednu podmíněnou a dvě bezpodmínečné povinnosti.

**Platformy pro cloud computing a sdílenou infrastrukturu (odst. 1).** „Je-li to … možné“, využívají se při tvorbě technických požadavků na nový nebo rozvíjený systém technické a programové prostředky a návrhové vzory, které umožňují vytvořit systém pro cloud computing nebo pro provoz bez odstávek (písm. a)), a prvky infrastruktury umožňující své sdílení (písm. b); srov. § 2 písm. l)). Povinnost se uplatní při tvorbě technických požadavků, typicky v zadávací dokumentaci, a dopadá jen na nové systémy a rozvoj. Výhrada možnosti je neurčitá: nemožností bude zejména technická neproveditelnost nebo nepřiměřenost v hodnocení ekonomické výhodnosti. Důvody je vhodné zdokumentovat ve variantách řešení (§ 17 odst. 2 písm. a)). Odst. 1 neukládá cloud computing využít; jde o požadavek, aby systém nebyl technologicky uzavřen budoucímu přechodu do cloudu. Volbu provozu cloud computingem upravuje § 30 a zákon (§ 6l a násl. zákona).

**IPv4 a IPv6 (odst. 2).** Dálkový přístup ke službám informačních systémů (§ 2 odst. 1 písm. n) zákona) musí být umožněn „rovnocenným použitím“ protokolu IPv4 a IPv6. Rovnocennost znamená, že služby musí být přes IPv6 dostupné ve stejném rozsahu a kvalitě jako přes IPv4, nikoli jen formálně. Povinnost platí bez výhrady a bez přechodného období, tedy i pro stávající systémy od 1. července 2024.

**Integrita překladu jmen (odst. 3).** Systém, který poskytuje služby překladu jmen (doménových jmen na adresy), musí je poskytovat způsobem zaručujícím integritu. Vyhláška konkrétní technologii ani technickou normu nejmenuje; volba prostředku (například kryptografické zabezpečení záznamů) je na orgánu. Komentář obsah technických norem nerozvádí. Povinnost se týká orgánů, které službu překladu jmen samy poskytují (vlastní servery); využívá-li orgán službu třetí osoby, musí si integritu zajistit smluvně (výkladová otázka rozsahu „poskytování“).

**Meze zmocnění.** Odst. 2 a 3 jsou typickými technickými požadavky na informační systémy a v mezích zmocnění jsou. U odst. 1 drží povinnost v mezích zmocnění výhrada možnosti, která vylučuje nepřiměřené požadavky.

#### F. Kazuistika

**1. Modelová situace.** Hypotetický kraj provozuje portál pro objednávání služeb krajských organizací dostupný pouze přes IPv4; dodavatel tvrdí, že IPv6 „nikdo nepoužívá“. Kraj provozuje vlastní servery pro překlad doménových jmen bez ochrany integrity záznamů. Pro nový systém pro správu majetku připravuje zadávací dokumentaci, která vyžaduje konkrétní fyzický server a vylučuje virtualizaci.

**2. Právní otázka.** Splňuje kraj požadavky § 27?

**3. Použitelné právo.** § 27 odst. 1 až 3 vyhlášky; § 2 písm. l), § 17 odst. 2 písm. a), § 30 vyhlášky; § 2 odst. 1 písm. n) a § 2 odst. 2 písm. b) zákona.

**4. Subsumpce.** Dostupnost jen přes IPv4 odporuje odst. 2, který výjimku nepřipouští. Vlastní překlad jmen bez zaručení integrity odporuje odst. 3. Zadávací dokumentace vylučující virtualizaci a sdílení infrastruktury je v rozporu s odst. 1, ledaže kraj zdokumentuje, že jiné řešení není možné.

**5. Řešení.** Kraj zajistí dostupnost portálu přes IPv6 ve stejném rozsahu jako přes IPv4, zavede ochranu integrity překladu jmen a upraví technické požadavky nového systému tak, aby umožňovaly provoz v cloudu nebo bez odstávek a sdílení infrastruktury, případně písemně odůvodní, proč to není možné.

**6. Varianty.** (a) Kraj využívá překlad jmen poskytovatele připojení – integritu zajistí smluvně. (b) Systém je jen vnitřní a není dostupný dálkovým přístupem – odst. 2 se neuplatní.

#### G. Protiargumenty a rizika

- *„IPv6 nikdo nepoužívá.“* Neutralizace: odst. 2 vyžaduje rovnocenné použití obou protokolů bez ohledu na podíl uživatelů.
- *„Cloud nechceme, odst. 1 nás nezavazuje.“* Neutralizace: odst. 1 neukládá cloud využít, ale navrhnout systém, který to umožní; výjimku je nutné odůvodnit.
- *Riziko:* výhrada „je-li to možné“ a způsob „zaručení integrity“ jsou neurčité – výkladová otázka; vhodné je odkázat na metodiku Agentury a zdokumentovat volbu.

#### H. Praktický závěr

Nové systémy se navrhují pro cloud, provoz bez odstávek a sdílenou infrastrukturu, je-li to možné; služby dostupné dálkovým přístupem musí fungovat rovnocenně přes IPv4 i IPv6 a překlad jmen musí zaručovat integritu.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Umožňují technické požadavky nového systému cloud, provoz bez odstávek a sdílení infrastruktury, případně je doložena nemožnost?
- [ ] Jsou služby dostupné přes IPv4 i IPv6 rovnocenně?
- [ ] Zaručuje poskytovaný překlad jmen integritu?

**Typicky rozhodné podklady:** zadávací dokumentace a technická specifikace, výsledky testů dostupnosti přes IPv6, konfigurace služeb překladu jmen, smlouvy s poskytovateli připojení.

**HLAVA VIII**

**HODNOCENÍ EKONOMICKÉ VÝHODNOSTI PROVOZU A ZPŮSOBU PROVOZU INFORMAČNÍCH SYSTÉMŮ**

### § 28 — Struktura hodnocení

> **§ 28 — Struktura hodnocení**
>
> (1) Hodnocení ekonomické výhodnosti provozu a způsobu provozu informačního systému tvoří
>
> - a) výsledky pravidelných hodnocení za použití metody celkových nákladů na vlastnictví informačního systému; popis metody celkových nákladů na vlastnictví informačního systému je uveden v příloze k této vyhlášce a
>
> - b) hodnocení ukazatelů hospodárnosti, efektivnosti a účelnosti provozu a způsobu provozu informačního systému za minulá účetní období a jejich cílové hodnoty pro příští účetní období s uvedením nezbytných předpokladů pro jejich dosažení.
>
> (2) Orgán veřejné správy porovnává aktualizované hodnocení za použití metody celkových nákladů na vlastnictví informačního systému provozovaného ve správě majetku orgánu veřejné správy s provozováním informačního systému způsobem odlišným od provozu informačního systému ve správě majetku orgánu veřejné správy a uvede jej do hodnocení ekonomické výhodnosti provozu a způsobu provozu informačního systému. Orgán veřejné správy porovnává způsoby provozu informačního systému ve vyžadovaných bezpečnostních úrovních informačního systému a jeho jednotlivých komponent, pokud pro ně byly stanoveny bezpečnostní úrovně samostatně.

**Výklad:**

#### Zákonný rámec a zmocnění

Hlava VIII provádí dvě zákonné povinnosti orgánů veřejné správy: provádět hodnocení ekonomické výhodnosti způsobu provozu spravovaných systémů (§ 5 odst. 2 písm. j) zákona) a před pořízením systému nebo v rámci architektonických změn anebo rozvoje provádět hodnocení ekonomické výhodnosti jeho provozu (§ 5 odst. 2 písm. k) zákona); třetím hodnocením je hodnocení ekonomické výhodnosti využití poptávaného cloud computingu, které orgán připojuje k požadavku na zápis poptávky do katalogu cloud computingu (§ 6o odst. 4 zákona). Zmocnění v § 12 odst. 1 písm. a) zákona zahrnuje „požadavky na strukturu a náležitosti“ těchto hodnocení „a postup při jejich provádění“. § 28 upravuje strukturu, § 29 postup a načasování, § 30 předběžné posouzení cloud computingu.

#### Dvě složky hodnocení (odst. 1)

Hodnocení ekonomické výhodnosti provozu a způsobu provozu tvoří:

- **výsledky pravidelných hodnocení metodou celkových nákladů na vlastnictví** (písm. a)), jejíž popis obsahuje příloha (kategorie nákladů A až I, X a Z; viz kapitola [03-priloha.md](03-priloha.md)). Metoda sčítá náklady celého životního cyklu – od přípravy a nákupu přes vývoj, provoz, údržbu a rozvoj až po útlum a ukončení – a umožňuje srovnávat varianty s odlišným rozložením nákladů v čase (například vysoká pořizovací cena oproti vysokému předplatnému);
- **hodnocení ukazatelů hospodárnosti, efektivnosti a účelnosti** provozu a způsobu provozu za minulá účetní období a jejich cílové hodnoty pro příští účetní období s uvedením nezbytných předpokladů pro jejich dosažení (písm. b)).

Vyhláška ukazatele hospodárnosti, efektivnosti a účelnosti nedefinuje ani nestanoví jejich konkrétní podobu. Výkladovým vodítkem mohou být vymezení v zákoně č. 320/2001 Sb., o finanční kontrole ve veřejné správě a o změně některých zákonů (§ 2 písm. m) až o)): hospodárnost jako zajištění úkolů s co nejnižším vynaložením prostředků při dodržení odpovídající kvality, efektivnost jako dosažení nejvýše možného rozsahu, kvality a přínosu ve srovnání s vynaloženými prostředky a účelnost jako optimální míra dosažení cílů. Místní sbírka obsahuje tento zákon jen v původním znění; aktuální znění je třeba ověřit. Volba konkrétních ukazatelů (například náklady na jednu transakci, dostupnost, podíl elektronických podání) je na orgánu; metodické pokyny Agentury (§ 4 odst. 1 písm. c) zákona) mohou být vodítkem, právním předpisem však nejsou.

#### Srovnání způsobů provozu (odst. 2)

Orgán porovnává aktualizované hodnocení metodou celkových nákladů na vlastnictví pro systém provozovaný „ve správě majetku orgánu veřejné správy“ (vlastní infrastruktura a provoz) s provozováním jiným způsobem (například outsourcingem provozu nebo cloud computingem) a srovnání uvede do hodnocení. Způsoby provozu se porovnávají ve vyžadovaných bezpečnostních úrovních systému a jeho komponent, pokud pro ně byly bezpečnostní úrovně stanoveny samostatně. Srovnání tedy nelze provést s levnější variantou, která požadovanou bezpečnostní úroveň nesplňuje (srov. § 6n písm. d) zákona); u komponent s rozdílnou úrovní se porovnává po komponentách, což předpokládá dekompozici (§ 22).

Výsledky hodnocení jsou obsahem sady dokumentace hodnocení (§ 11 odst. 1 písm. f)) a přehledu ukazatelů v charakteristice systému (§ 12 odst. 2 písm. d)); věcný správce je využívá při vyhodnocení ekonomické výhodnosti služeb (§ 20 odst. 1 písm. c)).

#### F. Kazuistika

**1. Modelová situace.** Hypotetická obec s rozšířenou působností provozuje agendový systém ve vlastní serverovně. „Hodnocení ekonomické výhodnosti“ tvoří jednostránková tabulka s ročními platbami za licence a podporu. Nezahrnuje náklady na vlastní pracovníky, energie, zálohování, obnovu hardwaru ani budoucí ukončení, neobsahuje žádné ukazatele ani cílové hodnoty a nesrovnává provoz s jiným způsobem. Systém je zařazen do střední bezpečnostní úrovně.

**2. Právní otázka.** Odpovídá hodnocení struktuře podle § 28?

**3. Použitelné právo.**
- *Komentované ustanovení:* § 28 odst. 1 písm. a) a b) a odst. 2 vyhlášky; příloha.
- *Související ustanovení vyhlášky:* § 11 odst. 1 písm. f), § 12 odst. 2 písm. d), § 20 odst. 1 písm. c), § 29.
- *Související předpisy:* § 5 odst. 2 písm. j) a § 6n písm. d) zákona; § 2 písm. m) až o) zákona č. 320/2001 Sb. (výkladové vodítko).

**4. Subsumpce.** Tabulka licencí není hodnocením metodou celkových nákladů na vlastnictví – chybějí kategorie přílohy (zejména D – provoz a podpora, E – údržba, I – útlum a ukončení, Z – režie). Chybí i složka podle odst. 1 písm. b): ukazatele hospodárnosti, efektivnosti a účelnosti za minulá období a cílové hodnoty s předpoklady. Neprovedeno je srovnání s jiným způsobem provozu ve vyžadované bezpečnostní úrovni (odst. 2).

**5. Řešení.** Obec sestaví hodnocení podle kategorií přílohy za celý zbývající životní cyklus, stanoví ukazatele (například náklady na jedno podání, dostupnost, dobu vyřízení) s hodnotami za minulá období a cíli na příští období a porovná vlastní provoz s provozem v cloudu nebo u externího provozovatele, a to v nabídkách splňujících střední bezpečnostní úroveň. Výsledky uloží do sady dokumentace hodnocení.

**6. Varianty.** (a) Komponenty systému mají různé bezpečnostní úrovně – srovnání se provede po komponentách (odst. 2 věta druhá). (b) Systém je poskytován jako SaaS – v hodnocení se uplatní kategorie X místo B, D a E, srovnání s vlastním provozem však zůstává povinné.

#### G. Protiargumenty a rizika

- *„Licence jsou jediný skutečný výdaj.“* Neutralizace: metoda celkových nákladů na vlastnictví zahrnuje podle přílohy i provoz, podporu, údržbu, režie a ukončení; vynechání vlastních nákladů zkresluje srovnání.
- *„Ukazatele nejsou předepsány, nemusíme je mít.“* Neutralizace: odst. 1 písm. b) ukazatele vyžaduje, volba jejich podoby je však na orgánu.
- *Riziko:* chybí definice ukazatelů a metodika diskontování a časového horizontu – výkladová otázka; vhodné je zvolený postup zdokumentovat a používat konzistentně.

#### H. Praktický závěr

Hodnocení ekonomické výhodnosti tvoří pravidelné hodnocení metodou celkových nákladů na vlastnictví podle přílohy a ukazatele hospodárnosti, efektivnosti a účelnosti s cílovými hodnotami; vlastní provoz se srovnává s jinými způsoby provozu ve vyžadované bezpečnostní úrovni.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Pokrývá hodnocení všechny relevantní kategorie přílohy za celý životní cyklus?
- [ ] Jsou stanoveny ukazatele hospodárnosti, efektivnosti a účelnosti za minulá období a cíle s předpoklady?
- [ ] Bylo provedeno srovnání s jiným způsobem provozu?
- [ ] Respektuje srovnání vyžadovanou bezpečnostní úroveň systému a komponent?
- [ ] Je hodnocení založeno v sadě dokumentace hodnocení a promítnuto do charakteristiky systému?

**Typicky rozhodné podklady:** výpočet metodou celkových nákladů na vlastnictví, účetní a rozpočtové podklady, výkazy ukazatelů, nabídky alternativních způsobů provozu, záznam o zařazení do bezpečnostní úrovně.

### § 29 — Provádění hodnocení

> **§ 29 — Provádění hodnocení**
>
> (1) Orgán veřejné správy provádí hodnocení ekonomické výhodnosti provozu a způsobu provozu informačních systémů a využití cloud computingu ve fázích životního cyklu informačního systému
>
> - a) podle § 15 písm. a) až c) před změnou informačního systému mající povahu architektonické změny a
>
> - b) podle § 15 písm. d) před změnou smluvního vztahu s provozovatelem informačního systému.
>
> (2) Orgán veřejné správy zohledňuje při hodnocení ekonomické výhodnosti provozu, způsobu provozu informačních systémů a využití cloud computingu dostupnost vlastních personálních kapacit a možnost jejich využití za účelem snížení závislosti na dodavatelích.
>
> (3) Orgán veřejné správy využívá při řízení životního cyklu informačního systému rovněž ukazatele ekonomické výhodnosti provozu a způsobu provozu srovnatelných informačních systémů, sdílených prvků technologické a komunikační infrastruktury a služeb.
>
> (4) Orgán veřejné správy porovnává při provádění hodnocení ekonomické výhodnosti způsobu provozu informačních systémů variantu provozu informačního systému s použitím vlastní nebo zprostředkované infrastruktury. Orgán veřejné správy využívá pro variantu odpovídající současnému způsobu provozu hodnocení ukazatelů hospodárnosti, efektivnosti a účelnosti jím spravovaných informačních systémů a pro jiné varianty kvalifikovaný odhad hodnocení ukazatelů hospodárnosti, efektivnosti a účelnosti jím spravovaných informačních systémů na základě použití metody hodnocení celkových nákladů na vlastnictví informačního systému.
>
> (5) Orgán veřejné správy provádí vyhodnocení za použití metody celkových nákladů na vlastnictví po zahájení poskytování služeb informačního systému a po obdržení podkladů umožňujících toto vyhodnocení.

**Výklad:**

§ 29 upravuje „postup při … provádění“ hodnocení ekonomické výhodnosti (§ 12 odst. 1 písm. a) zákona): kdy se hodnotí, co se zohledňuje a s čím se srovnává.

#### Načasování (odst. 1)

Hodnocení ekonomické výhodnosti provozu a způsobu provozu a využití cloud computingu se provádí:

- **ve fázích strategického plánování, plánování a přípravy a realizace** (§ 15 písm. a) až c)) **před změnou systému mající povahu architektonické změny** (písm. a)). Architektonickou změnou je technické zhodnocení systému spočívající ve změně jeho vnitřní struktury, části nebo jejích vlastností, vazby na jiný systém nebo vazby mezi částmi téhož systému (§ 2 odst. 2 písm. f) zákona);
- **ve fázi produkčního provozu** (§ 15 písm. d)) **před změnou smluvního vztahu s provozovatelem** (písm. b)), tedy typicky před novou soutěží, prodloužením nebo podstatnou změnou smlouvy o provozu. Zda každý dodatek smlouvy zakládá „změnu smluvního vztahu“, vyhláška neurčuje; účelu odpovídá vztáhnout povinnost ke změnám, které ovlivňují způsob nebo cenu provozu (výkladová otázka).

Zákon ukládá hodnotit ekonomickou výhodnost provozu „před pořízením … nebo v rámci architektonických změn anebo rozvoje“ (§ 5 odst. 2 písm. k) zákona). Vyhláška v odst. 1 písm. a) zmiňuje jen architektonickou změnu; zákonnou povinnost při pořízení a rozvoji však zúžit nemůže, a orgán proto hodnotí i v těchto případech (pro fázi plánování a přípravy srov. též § 30). Pravidelné hodnocení způsobu provozu (§ 5 odst. 2 písm. j) zákona, § 28 odst. 1 písm. a)) probíhá nezávisle na odst. 1.

#### Vlastní kapacity a srovnatelné systémy (odst. 2 a 3)

Orgán zohledňuje dostupnost vlastních personálních kapacit a možnost jejich využití za účelem snížení závislosti na dodavatelích (odst. 2). Hodnocení tedy není jen srovnáním cen dodavatelů; zahrnuje i možnost převzít část činností vlastními pracovníky (například správu, rozvoj nebo vedení projektu). Orgán dále využívá ukazatele ekonomické výhodnosti srovnatelných informačních systémů, sdílených prvků technologické a komunikační infrastruktury a služeb (odst. 3). Vyhláška neurčuje zdroj srovnávacích údajů; mohou jimi být údaje jiných orgánů, údaje z katalogu cloud computingu (o finančním objemu nákladů využívaného cloud computingu srov. § 6k odst. 2 písm. d) bod 4 zákona) nebo vlastní systémy orgánu.

#### Varianty vlastní a zprostředkované infrastruktury (odst. 4)

Při hodnocení způsobu provozu orgán porovnává variantu provozu s použitím vlastní nebo zprostředkované infrastruktury. Pro variantu odpovídající současnému stavu použije skutečné hodnoty ukazatelů hospodárnosti, efektivnosti a účelnosti, pro jiné varianty kvalifikovaný odhad těchto ukazatelů založený na metodě celkových nákladů na vlastnictví. Pojem „zprostředkovaná infrastruktura“ vyhláška nedefinuje; z kontextu jde o infrastrukturu poskytovanou třetí osobou (cloud computing, sdílené prvky jiného orgánu, externí datové centrum). „Kvalifikovaný odhad“ musí být podložen (nabídky, katalog cloud computingu, srovnatelné systémy podle odst. 3).

#### Následné vyhodnocení (odst. 5)

Po zahájení poskytování služeb systému a po obdržení podkladů orgán provede vyhodnocení metodou celkových nákladů na vlastnictví. Jde o ověření, zda předpoklady z předběžných hodnocení odpovídají skutečnosti; lhůtu vyhláška neurčuje a váže ji na obdržení podkladů (například vyúčtování dodavatele, účetní uzávěrku).

#### F. Kazuistika

**1. Modelová situace.** Hypotetickému kraji končí za rok smlouva s externím provozovatelem ekonomického systému provozovaného v datovém centru provozovatele. Odbor informatiky navrhuje smlouvu dodatkem prodloužit o čtyři roky za stejných podmínek. Kraj má dva vlastní správce, kteří dnes jen předávají požadavky dodavateli. V katalogu cloud computingu jsou zapsány nabídky srovnatelných služeb.

**2. Právní otázka.** Musí kraj před prodloužením provést hodnocení ekonomické výhodnosti a co musí zahrnovat?

**3. Použitelné právo.**
- *Komentované ustanovení:* § 29 odst. 1 písm. b), odst. 2 až 4 vyhlášky.
- *Související ustanovení vyhlášky:* § 15 písm. d), § 28, příloha.
- *Související předpisy:* § 5 odst. 2 písm. j) a k), § 6k a § 6l zákona; zákon č. 134/2016 Sb. (pravidla pro změnu smlouvy, komentář je nerozvádí).

**4. Subsumpce.** Systém je ve fázi produkčního provozu a prodloužení smlouvy je změnou smluvního vztahu s provozovatelem; hodnocení musí předcházet (odst. 1 písm. b)). Kraj musí zohlednit vlastní správce a možnost snížit závislost na dodavateli (odst. 2), použít ukazatele srovnatelných systémů (odst. 3) a porovnat současnou variantu podle skutečných ukazatelů s variantami jiné, například cloudové infrastruktury podle kvalifikovaného odhadu (odst. 4).

**5. Řešení.** Kraj zpracuje hodnocení metodou celkových nákladů na vlastnictví pro současný stav a alternativy (nová soutěž na provozovatele, cloudová služba z katalogu, částečné převzetí správy vlastními pracovníky), výsledek uvede do hodnocení podle § 28 a teprve podle něj rozhodne o dalším postupu. Zda je prodloužení dodatkem vůbec přípustné, se posoudí podle zákona o zadávání veřejných zakázek.

**6. Varianty.** (a) Kraj plánuje přechod na novou verzi s jinou databázovou platformou – jde o architektonickou změnu a hodnocení se provede podle odst. 1 písm. a). (b) Systém je nový a služby se poskytují od loňska – po obdržení podkladů je třeba provést následné vyhodnocení (odst. 5).

#### G. Protiargumenty a rizika

- *„Prodlužujeme za stejných podmínek, nic se nemění.“* Neutralizace: prodloužení je změnou smluvního vztahu; vyhláška hodnocení váže na změnu, nikoli na změnu ceny.
- *„Vlastní pracovníci na to nemají kapacitu.“* Neutralizace: odst. 2 vyžaduje kapacity zohlednit; závěr o jejich nedostatečnosti je přípustný, musí však vyplynout z hodnocení.
- *Riziko:* „zprostředkovaná infrastruktura“, „kvalifikovaný odhad“ a rozsah pojmu „změna smluvního vztahu“ nejsou definovány – výkladová otázka; zákonná povinnost hodnotit i při pořízení a rozvoji (§ 5 odst. 2 písm. k) zákona) trvá bez ohledu na užší text odst. 1.

#### H. Praktický závěr

Hodnocení se provádí před architektonickou změnou (a podle zákona i před pořízením a rozvojem) a před změnou smlouvy s provozovatelem; zohledňuje vlastní kapacity, srovnatelné systémy a porovnává vlastní a zprostředkovanou infrastrukturu. Po zahájení služeb se výsledky ověřují.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Předchází hodnocení architektonické změně, pořízení, rozvoji nebo změně smlouvy s provozovatelem?
- [ ] Jsou zohledněny vlastní personální kapacity a snížení závislosti na dodavatelích?
- [ ] Byly použity ukazatele srovnatelných systémů a služeb?
- [ ] Je porovnána vlastní a zprostředkovaná infrastruktura (skutečnost a kvalifikovaný odhad)?
- [ ] Bylo po zahájení služeb provedeno následné vyhodnocení?

**Typicky rozhodné podklady:** smlouva s provozovatelem a návrh dodatku, výpočty metodou celkových nákladů na vlastnictví pro varianty, nabídky z katalogu cloud computingu, personální analýza, následné vyhodnocení.

### § 30 — Předběžné posouzení využití poptávaného cloud computingu

> **§ 30 — Předběžné posouzení využití poptávaného cloud computingu**
>
> Orgán veřejné správy provádí předběžné posouzení plánovaných nákladů za použití metody celkových nákladů na vlastnictví ve fázi plánování a přípravy vytvoření a rozvoje informačního systému s využitím relevantních nabídek cloud computingu uvedených v katalogu cloud computingu. Je-li varianta s využitím nabídek cloud computingu vybraná s odbornou péčí výhodnější, využije orgán veřejné správy tuto variantu.

**Výklad:**

#### Obsah povinnosti

§ 30 ukládá orgánu ve fázi plánování a přípravy vytvoření a rozvoje systému (§ 15 písm. b)) provést **předběžné posouzení plánovaných nákladů** metodou celkových nákladů na vlastnictví (příloha) s využitím relevantních nabídek cloud computingu uvedených v katalogu cloud computingu. Je-li varianta s využitím nabídek cloud computingu, „vybraná s odbornou péčí“, výhodnější, orgán „využije tuto variantu“.

Ustanovení má tedy dvě části: **procesní** (posoudit náklady s využitím nabídek z katalogu) a **hmotnou** (zvolit výhodnější cloudovou variantu). Katalog cloud computingu vede Agentura a obsahuje mimo jiné údaje o nabídkách cloud computingu včetně jejich základních parametrů a bezpečnostní úrovně (§ 6i odst. 2 písm. g) a § 6k odst. 1 a 2 písm. c) zákona). Požadavky pro zápis poskytovatele a nabídky do katalogu stanoví od 1. ledna 2026 vyhláška č. 505/2025 Sb., o některých požadavcích pro zápis do katalogu cloud computingu; dřívější vyhláška č. 316/2021 Sb. byla zrušena § 11 vyhlášky č. 505/2025 Sb. „Relevantní“ jsou nabídky, které odpovídají požadavkům na služby a bezpečnostní úroveň systému; cloud computing musí mít bezpečnostní úroveň stejnou nebo vyšší než systém, k jehož provozu je využíván (§ 6n písm. d) zákona).

#### Výhodnost, odborná péče a vztah k zákonu

Výhodnost se posuzuje metodou celkových nákladů na vlastnictví; vyhláška tím nevylučuje zohlednit i ukazatele hospodárnosti, efektivnosti a účelnosti (§ 28 odst. 1 písm. b)) a vlastní kapacity (§ 29 odst. 2). „Odborná péče“ se vztahuje k výběru cloudové varianty: orgán musí srovnávat s nabídkou, která skutečně odpovídá požadavkům, nikoli s nejlevnější nabídkou bez ohledu na parametry, a výběr musí být doložitelný.

Využití cloud computingu se dále řídí zákonem: orgán smí využít jen cloud computing splňující požadavky § 6n zákona a poskytovaný poskytovatelem státního cloud computingu nebo poskytovatelem zapsaným v katalogu na základě nabídky zapsané v okamžiku jejího přijetí, případně v rámci vertikální nebo horizontální spolupráce nebo obecné výjimky podle zákona o zadávání veřejných zakázek (§ 6l odst. 1 zákona); před uzavřením smlouvy musí systém zařadit do bezpečnostní úrovně (§ 6l odst. 3 zákona). Poptává-li orgán cloud computing zápisem poptávky do katalogu, připojí k požadavku hodnocení ekonomické výhodnosti využití poptávaného cloud computingu (§ 6o odst. 4 zákona); předběžné posouzení podle § 30 je jeho přirozeným podkladem. Výběr konkrétního poskytovatele se řídí zákonem o zadávání veřejných zakázek.

#### Meze zmocnění

Zmocnění v § 12 odst. 1 písm. a) zákona zahrnuje strukturu, náležitosti a postup hodnocení. Povinnost „využít“ výhodnější variantu však není postupem hodnocení, nýbrž hmotněprávním pravidlem pro volbu způsobu provozu. Pro jeho souladnost se zákonem svědčí, že zákon ukládá hodnocení ekonomické výhodnosti právě proto, aby se jím orgán řídil, a že orgány mají při nakládání s veřejnými prostředky postupovat hospodárně. Proti svědčí, že zákon sám povinnost zvolit cloudovou variantu nestanoví a v § 5 odst. 1 ponechává výběr prostředků pro provoz orgánům (s výhradou informační koncepce České republiky). Zda tedy druhá věta § 30 nepřekračuje meze zmocnění, je výkladovou otázkou. Soud by ji posoudil sám, neboť prováděcím předpisem vázán není a může jej při rozporu se zákonem nepoužít (čl. 95 odst. 1 Ústavy). V praxi je bezpečnější výsledek posouzení respektovat a případné odchýlení odůvodnit nevýhodností cloudové varianty, ne odmítnutím povinnosti.

#### F. Kazuistika

**1. Modelová situace.** Hypotetická obec s rozšířenou působností připravuje nový systém elektronické evidence smluv a objednávek. Odbor informatiky preferuje provoz ve vlastní serverovně a předběžné posouzení zpracuje jen pro tuto variantu. V katalogu cloud computingu jsou přitom zapsány nabídky srovnatelných služeb, jejichž bezpečnostní úroveň odpovídá úrovni, do níž by systém byl zařazen. Kontrolní výbor zastupitelstva se ptá, zda obec postupuje v souladu s vyhláškou.

**2. Právní otázka.** Splnila obec povinnost podle § 30 a je povinna zvolit cloudovou variantu, ukáže-li se výhodnější?

**3. Použitelné právo.**
- *Komentované ustanovení:* § 30 vyhlášky.
- *Související ustanovení vyhlášky:* § 15 písm. b), § 17 odst. 2 písm. a), § 28, § 29 odst. 2 a 4, příloha.
- *Související předpisy:* § 5 odst. 1 a odst. 2 písm. k), § 6k, § 6l odst. 1 a 3, § 6n písm. d), § 6o odst. 4 a § 12 odst. 1 písm. a) zákona; vyhláška č. 411/2025 Sb.; čl. 79 odst. 3 a čl. 95 odst. 1 Ústavy.

**4. Subsumpce.** Předběžné posouzení bez relevantních nabídek z katalogu nesplňuje procesní část § 30. Pokud by posouzení ukázalo, že cloudová varianta vybraná s odbornou péčí je výhodnější, druhá věta § 30 ukládá ji využít; souladnost této povinnosti se zmocněním je výkladovou otázkou.

**5. Řešení.** Obec doplní posouzení metodou celkových nákladů na vlastnictví o relevantní nabídky z katalogu odpovídající požadavkům a bezpečnostní úrovni a výsledek zdokumentuje. Vyjde-li cloudová varianta výhodněji, je bezpečnější ji zvolit nebo podrobně odůvodnit, proč výhodnější není (například náklady integrace, migrace nebo ukončení podle kategorií C7, C8 a I2 přílohy). Před uzavřením smlouvy zařadí systém do bezpečnostní úrovně (§ 6l odst. 3 zákona).

**6. Varianty.** (a) V katalogu není žádná relevantní nabídka – posouzení se provede bez cloudové varianty a absence nabídek se zdokumentuje; obec může zvážit zápis poptávky do katalogu s připojeným hodnocením (§ 6o odst. 1 a 4 zákona). (b) Cloudová varianta je levnější, ale nesplňuje požadovanou bezpečnostní úroveň – není relevantní a nelze ji využít (§ 6n písm. d) zákona).

#### G. Protiargumenty a rizika

- *„Vyhláška nás nemůže nutit do cloudu.“* Neutralizace: § 30 nařizuje cloudovou variantu jen tehdy, je-li výhodnější; meze zmocnění jsou výkladovou otázkou, kterou s konečnou platností řeší soud, nikoli orgán.
- *„Cloudovou nabídku jsme nehodnotili, protože je cizí.“* Neutralizace: povinnost posoudit relevantní nabídky z katalogu je jednoznačná.
- *Riziko:* pojmy „relevantní nabídka“ a „odborná péče“ nejsou definovány; srovnání bez započtení všech kategorií přílohy (zejména integrace, migrace a ukončení) může vést k nesprávnému závěru o výhodnosti.

#### H. Praktický závěr

Ve fázi plánování a přípravy orgán předběžně posoudí náklady metodou celkových nákladů na vlastnictví i s relevantními nabídkami z katalogu cloud computingu; je-li odborně vybraná cloudová varianta výhodnější, má ji využít.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Bylo provedeno předběžné posouzení ve fázi plánování a přípravy?
- [ ] Zahrnuje relevantní nabídky z katalogu cloud computingu odpovídající požadavkům a bezpečnostní úrovni?
- [ ] Je výběr cloudové varianty proveden s odbornou péčí a doložen?
- [ ] Odpovídá rozhodnutí o způsobu provozu výsledku posouzení, případně je odchylka odůvodněna?
- [ ] Jsou splněny zákonné podmínky využití cloud computingu (§ 6l a 6n zákona)?

**Typicky rozhodné podklady:** předběžné posouzení s výpočty pro varianty, výpis relevantních nabídek z katalogu cloud computingu, záznam o zařazení do bezpečnostní úrovně, rozhodnutí o způsobu provozu a jeho odůvodnění.

**ČÁST TŘETÍ**

**ZÁVĚREČNÁ USTANOVENÍ**

### § 31 — Přechodná ustanovení

> **§ 31 — Přechodná ustanovení**
>
> (1) Orgán veřejné správy zpracuje informační koncepci orgánu veřejné správy a provozní dokumentaci k informačním systémům, jejichž je správcem, ve struktuře a s náležitostmi podle této vyhlášky do 4 let ode dne nabytí účinnosti této vyhlášky.
>
> (2) Do doby splnění povinností podle odstavce 1 je orgán veřejné správy povinen mít zpracovanou informační koncepci orgánu veřejné správy a provozní dokumentaci k informačním systémům, jejichž je správcem, ve struktuře a s náležitostmi podle vyhlášky č. 529/2006 Sb., o požadavcích na strukturu a obsah informační koncepce a provozní dokumentace a o požadavcích na řízení bezpečnosti a kvality informačních systémů veřejné správy (vyhláška o dlouhodobém řízení informačních systémů veřejné správy), ve znění účinném přede dnem nabytí účinnosti této vyhlášky.
>
> (3) Orgán veřejné správy zpřístupní údaje v otevřeném a strojově čitelném formátu podle § 24 odst. 1, a to ve formě datových souborů nebo prostřednictvím programovacího aplikačního rozhraní do 1 roku ode dne nabytí účinnosti této vyhlášky.
>
> (4) Orgán veřejné správy splní povinnost u stávajících informačních systémů podle § 8 odst. 2 do 6 měsíců ode dne nabytí účinnosti této vyhlášky. V důvodných a ojedinělých případech a v souladu se zásadou hospodárnosti může tento orgán veřejné správy požádat Digitální a informační agenturu o odklad termínu migrace pod jednotnou státní doménu .gov.cz některých svých dosavadních informačních systémů, u kterých by migrace do 6 měsíců ode dne nabytí účinnosti této vyhlášky byla ekonomicky i technicky vysoce náročná, na pozdější datum.

**Výklad:**

#### Přehled

§ 31 obsahuje čtyři přechodná ustanovení. Všechny lhůty se počítají ode dne nabytí účinnosti vyhlášky, tj. od 1. července 2024 (§ 33). Přechodné období se vztahuje jen na povinnosti, které § 31 výslovně uvádí; ostatní povinnosti (například určení správců podle § 14, dekomponování podle § 22, technické požadavky podle § 25 až 27) platí ode dne účinnosti i pro stávající systémy.

#### Informační koncepce a provozní dokumentace (odst. 1 a 2)

Orgán zpracuje informační koncepci a provozní dokumentaci k systémům, jejichž je správcem, ve struktuře a s náležitostmi podle vyhlášky č. 360/2023 Sb. do 4 let ode dne nabytí účinnosti, tedy přibližně do poloviny roku 2028 (odst. 1). Do splnění této povinnosti musí mít obě dokumentace zpracovány ve struktuře a s náležitostmi podle vyhlášky č. 529/2006 Sb., o požadavcích na strukturu a obsah informační koncepce a provozní dokumentace a o požadavcích na řízení bezpečnosti a kvality informačních systémů veřejné správy (vyhláška o dlouhodobém řízení informačních systémů veřejné správy), ve znění účinném přede dnem nabytí účinnosti vyhlášky č. 360/2023 Sb. (odst. 2). Vyhláška č. 529/2006 Sb. byla zrušena § 32 vyhlášky č. 360/2023 Sb., pro přechodné období se však její úprava struktury a náležitostí dokumentace dále uplatní. Místní sbírka obsahuje text vyhlášky č. 529/2006 Sb. bez vyznačení případných novel; znění účinné ke dni 30. června 2024 je třeba ověřit v úředním znění.

Odst. 1 a 2 nemění zákonné povinnosti: informační koncepci je nutné vydat, uplatňovat a předkládat Agentuře do 3 měsíců od vydání nebo aktualizace (§ 5a odst. 2 zákona), provozní dokumentaci vytvářet a vydávat (§ 5a odst. 3 zákona) a atestaci zajistit (§ 5a odst. 4 zákona). Přechodné ustanovení se týká jen toho, podle které vyhlášky se posuzuje struktura a náležitosti. Orgán může přejít na novou strukturu i dříve; jakmile tak učiní, posuzuje se dokumentace podle nové vyhlášky.

#### Otevřená a strojově čitelná data (odst. 3)

Zpřístupnění údajů v otevřeném a strojově čitelném formátu ve formě datových souborů nebo rozhraní podle § 24 odst. 1 mělo být splněno do 1 roku ode dne nabytí účinnosti, tedy přibližně do poloviny roku 2025. Lhůta se týká jen odst. 1 § 24; odst. 2 a 3 přechodné období nemají. Ke dni zpracování komentáře lhůta již uplynula.

#### Doména .gov.cz a odklad (odst. 4)

Povinnost státních orgánů užívat doménu .gov.cz (§ 8 odst. 2) měly orgány u stávajících informačních systémů splnit do 6 měsíců ode dne nabytí účinnosti, tedy přibližně do přelomu let 2024 a 2025. V „důvodných a ojedinělých případech“ a v souladu se zásadou hospodárnosti mohl orgán požádat Agenturu o odklad termínu migrace některých dosavadních systémů, u nichž by migrace do 6 měsíců „byla ekonomicky i technicky vysoce náročná“ – podmínky ekonomické a technické náročnosti jsou kumulativní („i“). Vyhláška neupravuje formu žádosti, lhůtu pro její podání ani formu a náležitosti rozhodnutí Agentury; z textu („do 6 měsíců“) lze dovodit, že žádost měla být podána před uplynutím šestiměsíční lhůty (výkladová otázka). Pozdější datum určené v odkladu je pro orgán závazným termínem.

#### Počítání lhůt

Vyhláška způsob počítání lhůt neupravuje. Obvyklému pojetí odpovídá, že lhůta určená podle měsíců nebo let končí dnem, který se svým označením shoduje se dnem, od něhož se lhůta počítá; zda posledním dnem je 1. červenec, nebo předcházející 30. červen (resp. 1. leden, nebo 31. prosinec), je proto výkladovou otázkou. U lhůt podle odst. 3 a 4, které již uplynuly, nemá rozdíl praktický význam; u čtyřleté lhůty podle odst. 1 je vhodné počítat s dřívějším z obou dnů.

#### F. Kazuistika

**1. Modelová situace.** Hypotetická obec s rozšířenou působností má informační koncepci z roku 2022 zpracovanou podle vyhlášky č. 529/2006 Sb. a provozní dokumentace ke svým systémům v téže struktuře. Údaje z evidence obecního majetku a z evidence místních komunikací zveřejňuje jen jako tabulky v PDF. Při kontrole Agentury v prosinci 2026 obec argumentuje, že má „na vše čtyři roky“.

**2. Právní otázka.** Které povinnosti obec ke dni kontroly porušuje a na které se vztahuje přechodné období?

**3. Použitelné právo.**
- *Komentované ustanovení:* § 31 odst. 1 až 3 vyhlášky.
- *Související ustanovení vyhlášky:* § 3, § 11, § 12, § 24 odst. 1, § 32.
- *Související předpisy:* vyhláška č. 529/2006 Sb. ve znění účinném do 30. června 2024; § 5a odst. 2 až 4 a § 5c zákona.

**4. Subsumpce.** Struktura informační koncepce a provozní dokumentace podle vyhlášky č. 529/2006 Sb. je do uplynutí čtyřleté lhůty přípustná (odst. 1 a 2); v tom obec povinnost neporušuje, pokud dokumentace odpovídá dřívější úpravě a je aktuální. Čtyřletá lhůta se však nevztahuje na zpřístupnění údajů v otevřeném a strojově čitelném formátu: roční lhůta podle odst. 3 uplynula a zveřejnění v PDF požadavek § 24 odst. 1 nesplňuje.

**5. Řešení.** Agentura může uložit opatření k nápravě nedostatku podle § 24 odst. 1 s lhůtou nejvýše 6 měsíců (§ 5c odst. 2 zákona). Obec by měla bezodkladně zpřístupnit údaje ve strojově čitelném otevřeném formátu a současně naplánovat převod informační koncepce a provozní dokumentace do nové struktury tak, aby byl dokončen před uplynutím čtyřleté lhůty. Převod je vhodné spojit s nejbližší aktualizací koncepce.

**6. Varianty.** (a) Obec je státním orgánem s webem mimo doménu .gov.cz bez přesměrování a bez odkladu – porušuje § 8 odst. 2, šestiměsíční lhůta uplynula (odst. 4). (b) Obec již vydala novou koncepci podle vyhlášky č. 360/2023 Sb. – posuzuje se podle nové úpravy, návrat ke staré struktuře přechodné ustanovení neumožňuje (výkladová otázka).

#### G. Protiargumenty a rizika

- *„Přechodné období je čtyřleté pro celou vyhlášku.“* Neutralizace: § 31 stanoví pro jednotlivé povinnosti odlišné lhůty; ostatní povinnosti platí od 1. července 2024 bez přechodného období.
- *„Odklad .gov.cz lze žádat kdykoli.“* Neutralizace: odklad se týká termínu migrace „do 6 měsíců“; pozdní žádost je výkladově sporná.
- *Riziko:* poslední den lhůt a znění vyhlášky č. 529/2006 Sb. ke dni 30. června 2024 je nutné ověřit; u čtyřleté lhůty volit opatrnější výpočet.

#### H. Praktický závěr

Pro strukturu informační koncepce a provozní dokumentace platí čtyřleté přechodné období s užitím vyhlášky č. 529/2006 Sb.; lhůty pro otevřená data (1 rok) a doménu .gov.cz (6 měsíců, s možností odkladu) již uplynuly; ostatní povinnosti platí od 1. července 2024.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Odpovídá dokumentace alespoň vyhlášce č. 529/2006 Sb. a je plánován převod do nové struktury před uplynutím čtyř let?
- [ ] Jsou údaje zpřístupněny v otevřeném a strojově čitelném formátu (lhůta uplynula)?
- [ ] Užívá státní orgán u stávajících systémů doménu .gov.cz, nebo má odklad?
- [ ] Nespoléhá orgán na přechodné období u povinností, na které se nevztahuje?

**Typicky rozhodné podklady:** informační koncepce a provozní dokumentace s datem a strukturou, přehled zpřístupňovaných datových sad, žádost o odklad a rozhodnutí Agentury, protokol z kontroly.

### § 32 — Zrušovací ustanovení

> **§ 32 — Zrušovací ustanovení**
>
> Vyhláška č. 529/2006 Sb., o požadavcích na strukturu a obsah informační koncepce a provozní dokumentace a o požadavcích na řízení bezpečnosti a kvality informačních systémů veřejné správy (vyhláška o dlouhodobém řízení informačních systémů veřejné správy), se zrušuje.

**Výklad:**

§ 32 je zrušovacím ustanovením: vyhláška č. 529/2006 Sb., o požadavcích na strukturu a obsah informační koncepce a provozní dokumentace a o požadavcích na řízení bezpečnosti a kvality informačních systémů veřejné správy (vyhláška o dlouhodobém řízení informačních systémů veřejné správy), se zrušuje. Vyhláška č. 529/2006 Sb. byla zrušena § 32 vyhlášky č. 360/2023 Sb. s účinností ke dni nabytí účinnosti této vyhlášky, tj. k 1. červenci 2024 (§ 33).

**Zrušený předpis a nástupnická úprava.** Vyhláška č. 529/2006 Sb. byla vydána Ministerstvem informatiky podle tehdejšího znění zákona a upravovala strukturu a obsah informační koncepce, dlouhodobé cíle v oblasti řízení kvality a bezpečnosti, zásady pořizování a provozování systémů, strukturu a obsah provozní dokumentace, role správce systému a bezpečnostního správce systému a rozsah provozní dokumentace předkládané při atestaci. Nová vyhláška upravuje tytéž okruhy jinak a v rozšířeném rozsahu (řízení informatiky, životní cyklus, dekomponování, strukturování dat, technické požadavky, hodnocení ekonomické výhodnosti). Požadavky na řízení bezpečnosti nově vyplývají především ze zákona o kybernetické bezpečnosti, z § 5b zákona a z § 12 odst. 5 vyhlášky č. 360/2023 Sb. Úplné srovnání obou předpisů komentář neprovádí.

**Doznívání zrušeného předpisu.** Zrušení neznamená, že se vyhláška č. 529/2006 Sb. přestala zcela uplatňovat: podle § 31 odst. 2 musí orgán do zpracování dokumentace podle nové vyhlášky (nejdéle po dobu čtyř let) mít informační koncepci a provozní dokumentaci ve struktuře a s náležitostmi podle zrušené vyhlášky ve znění účinném přede dnem nabytí účinnosti nové vyhlášky. Odkazy jiných předpisů nebo dokumentů na vyhlášku č. 529/2006 Sb. (například v atestačních podmínkách) je od 1. července 2024 třeba číst ve vazbě na vyhlášku č. 360/2023 Sb., s výhradou přechodného období. Vyhláška č. 530/2006 Sb. o postupech atestačních středisek zůstala zachována a na novou vyhlášku odkazuje (viz kapitola [01-informacni-koncepce-rizeni-provozni-dokumentace.md](01-informacni-koncepce-rizeni-provozni-dokumentace.md)).

#### F. Kazuistika

**1. Modelová situace.** Hypotetická atestační zpráva z roku 2025 posuzuje provozní dokumentaci obce výhradně podle vyhlášky č. 529/2006 Sb. Obec mezitím vydala novou informační koncepci podle vyhlášky č. 360/2023 Sb., provozní dokumentaci však dosud nepřevedla.

**2. Právní otázka.** Podle kterého předpisu se mají jednotlivé dokumenty posuzovat?

**3. Použitelné právo.** § 31 odst. 1 a 2 a § 32 vyhlášky; § 5a odst. 4 zákona; vyhláška č. 530/2006 Sb.

**4. Subsumpce.** Vyhláška č. 529/2006 Sb. byla zrušena, ale pro provozní dokumentaci, která dosud nebyla převedena, se v přechodném období uplatní (§ 31 odst. 2). Informační koncepce zpracovaná podle nové vyhlášky se posuzuje podle ní.

**5. Řešení.** Atestační posouzení má rozlišit: informační koncepci posoudit podle vyhlášky č. 360/2023 Sb., provozní dokumentaci podle vyhlášky č. 529/2006 Sb. ve znění účinném do 30. června 2024 a upozornit na povinnost převodu do uplynutí čtyřleté lhůty.

**6. Varianty.** (a) Po uplynutí čtyřleté lhůty se dokumentace posuzuje výhradně podle nové vyhlášky. (b) Smlouva s dodavatelem odkazuje na vyhlášku č. 529/2006 Sb. – smluvní odkaz je třeba vyložit podle vůle stran; veřejnoprávní povinnosti orgánu se řídí novou úpravou.

#### G. Protiargumenty a rizika

- *„Zrušená vyhláška se už nepoužije.“* Neutralizace: § 31 odst. 2 výslovně zachovává její použití pro strukturu a náležitosti dokumentace v přechodném období.
- *Riziko:* znění vyhlášky č. 529/2006 Sb. ke dni 30. června 2024 nelze z místní sbírky s jistotou ověřit; je třeba vycházet z úředního znění.

#### H. Praktický závěr

Vyhláška č. 529/2006 Sb. byla zrušena k 1. červenci 2024 § 32 vyhlášky č. 360/2023 Sb.; po dobu přechodného období se však podle ní posuzuje dosud nepřevedená informační koncepce a provozní dokumentace.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Byla dokumentace již převedena do struktury nové vyhlášky?
- [ ] Pokud ne, odpovídá vyhlášce č. 529/2006 Sb. ve znění účinném do 30. června 2024?
- [ ] Odkazují smlouvy a vnitřní předpisy na zrušenou vyhlášku a je třeba je aktualizovat?

**Typicky rozhodné podklady:** úřední znění vyhlášky č. 529/2006 Sb., atestační zpráva, informační koncepce a provozní dokumentace s uvedením předpisu, podle něhož byly zpracovány.

### § 33 — Účinnost

> **§ 33 — Účinnost**
>
> Tato vyhláška nabývá účinnosti dnem 1. července 2024.

**Výklad:**

Vyhláška nabyla účinnosti dnem **1. července 2024**. Od tohoto dne se odvíjejí lhůty přechodných ustanovení (§ 31) a k tomuto dni byla zrušena vyhláška č. 529/2006 Sb. (§ 32). Den vyhlášení citované znění neuvádí; z čísla předpisu plyne jen, že vyhláška byla vyhlášena v roce 2023, takže legisvakance činila nejméně šest měsíců a měla orgánům umožnit přípravu.

**Časová působnost a trvání.** Místní konsolidace je účinná od 1. července 2024 a neuvádí konec účinnosti; novela vyhlášky v místní sbírce nalezena nebyla, pozdější změny proto nelze ani tvrdit, ani vyloučit. Vyhláška se od 1. července 2024 vztahuje i na informační systémy pořízené dříve, s výjimkou povinností, pro něž § 31 stanoví přechodné období. Jde o tzv. nepravou retroaktivitu, která je obecně přípustná: upravuje se řízení a provoz systémů od účinnosti do budoucna.

**Trvání zmocnění.** Vyhláška byla vydána podle § 12 odst. 1 písm. a) až c) zákona ve znění zákonů č. 261/2021 Sb. a č. 471/2022 Sb. V místní konsolidaci zákona účinné od 1. listopadu 2026 tato zmocnění dosud platí a obsahově pokrývají předmět vyhlášky. Změna nebo zrušení zmocnění by samo o sobě vyhlášku nezrušilo. Rozhodující by byl obsahový soulad jednotlivých ustanovení s platným zákonem; ustanovení, které by se zákonem bylo v rozporu, by soud nepoužil (čl. 95 odst. 1 Ústavy).

#### F. Kazuistika

**1. Modelová situace.** Hypotetický ústřední správní úřad pořídil v roce 2023 nový agendový systém s vlastním přihlašováním uživatelů a dostupností jen přes IPv4. Tvrdí, že vyhláška se na systém nevztahuje, protože byl pořízen před její účinností.

**2. Právní otázka.** Vztahují se na systém pořízený před 1. červencem 2024 požadavky vyhlášky?

**3. Použitelné právo.** § 33, § 31, § 26 písm. a) a § 27 odst. 2 vyhlášky.

**4. Subsumpce.** Vyhláška nestanoví, že by se vztahovala jen na systémy pořízené po účinnosti; přechodné období poskytuje jen pro povinnosti uvedené v § 31. Požadavky § 26 a § 27 odst. 2 se týkají provozu systému a platí od 1. července 2024.

**5. Řešení.** Úřad musí systém uvést do souladu s § 26 a § 27 odst. 2. Pro strukturu dokumentace může využít přechodné období podle § 31 odst. 1 a 2.

**6. Varianty.** (a) Systém byl v roce 2024 ukončen a je v útlumovém režimu – uplatní se především § 21 odst. 3; požadavky na produkční provoz se na něj nevztahují. (b) Systém je teprve ve fázi realizace – povinnosti podle § 18 dopadají na zbývající část realizace.

#### G. Protiargumenty a rizika

- *„Na staré systémy se vyhláška nevztahuje.“* Neutralizace: vyhláška platí pro provoz všech systémů od účinnosti; ochranu stávajícím systémům poskytuje jen § 31.
- *Riziko:* bez přechodného období mohou být některé technické úpravy u stávajících systémů nákladné; přiměřenost lhůty k nápravě je třeba zohlednit při ukládání opatření (§ 5c odst. 2 zákona).

#### H. Praktický závěr

Vyhláška je účinná od 1. července 2024, dopadá i na dříve pořízené systémy a přechodné období se uplatní jen v rozsahu § 31.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Spadá posuzovaná povinnost pod přechodné ustanovení § 31?
- [ ] Pokud ne, plní ji orgán od 1. července 2024 i u starších systémů?
- [ ] Nebyla vyhláška po 1. červenci 2024 novelizována (ověřit v úředním znění)?

**Typicky rozhodné podklady:** úřední znění vyhlášky a údaje o jejím vyhlášení, datum pořízení systému, provozní dokumentace.
