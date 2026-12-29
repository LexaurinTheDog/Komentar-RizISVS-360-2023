# Právní zásady — Komentář k vyhlášce č. 360/2023 Sb., o dlouhodobém řízení informačních systémů veřejné správy

> Tento soubor je aditivní přehled právních zásad vytěžených výhradně z místních pramenů tohoto repozitáře. Nezasahuje do existujících citací v komentáři a nic z nich nenahrazuje ani nemaže.

## Metoda

Obsahovým zdrojem jsou pouze lokální soubory tohoto repozitáře — znění vyhlášky a výklad citované v kapitolách [01-informacni-koncepce-rizeni-provozni-dokumentace.md](01-informacni-koncepce-rizeni-provozni-dokumentace.md) (§ 1–13), [02-zivotni-cyklus-data-technika-ekonomika-zaverecna.md](02-zivotni-cyklus-data-technika-ekonomika-zaverecna.md) (§ 14–33) a [03-priloha.md](03-priloha.md) (příloha), doplněné úvodem v [00-uvod.md](00-uvod.md). Každá zásada je doložena doslovnými citacemi z kapitol s uvedením kapitoly a paragrafu; citace ze znění vyhlášky jsou převzaty z citačních bloků, citace výkladu z oddílů `**Výklad:**`. **K vyhlášce č. 360/2023 Sb. neexistuje v místních zdrojích žádná rozhodovací praxe soudů ani správních orgánů** a repozitář neobsahuje místní judikaturu. Zásady níže jsou proto dovozeny výhradně z textu vyhlášky, zmocňovacích a prováděných ustanovení zákona č. 365/2000 Sb., systematiky a explicitně vyjádřeného účelu — nikoli z judikatorních tezí. Tam, kde by u zavedeného předpisu stála judikatorní citace, je u této vyhlášky namístě poctivě uvést, že opora dosud chybí a bude ji třeba doplnit, jakmile rozhodovací praxe vznikne.

Nadpis skupiny je orientační. Citace může vyjadřovat obecnou právní zásadu, ale také užší interpretační nebo aplikační pravidlo; její dosah proto nelze rozšiřovat nad rámec citovaného textu a systematického kontextu ustanovení.

**Oficiální znění komentovaného předpisu:** [360/2023 Sb.](https://e-sbirka.gov.cz/sb/2023/360)

## Přehled zásad

1. [Zákonnost a meze zmocnění prováděcího předpisu](#1-zákonnost-a-meze-zmocnění-prováděcího-předpisu)
2. [Strategické řízení a koncepční provázanost](#2-strategické-řízení-a-koncepční-provázanost)
3. [Aktuálnost a dohledatelnost dokumentace](#3-aktuálnost-a-dohledatelnost-dokumentace)
4. [Transparentnost a zveřejňování](#4-transparentnost-a-zveřejňování)
5. [Rozdělení rolí a vzájemná kontrola při řízení systému](#5-rozdělení-rolí-a-vzájemná-kontrola-při-řízení-systému)
6. [Řízení celého životního cyklu včetně plánovaného ukončení](#6-řízení-celého-životního-cyklu-včetně-plánovaného-ukončení)
7. [Snižování závislosti na dodavateli a modularita](#7-snižování-závislosti-na-dodavateli-a-modularita)
8. [Hospodárnost, efektivnost a účelnost provozu](#8-hospodárnost-efektivnost-a-účelnost-provozu)
9. [Bezpečnost, oddělení prostředí a ochrana údajů](#9-bezpečnost-oddělení-prostředí-a-ochrana-údajů)
10. [Otevřenost, interoperabilita a sdílení](#10-otevřenost-interoperabilita-a-sdílení)
11. [Časová působnost a přiměřenost](#11-časová-působnost-a-přiměřenost)

---

## 1. Zákonnost a meze zmocnění prováděcího předpisu

**Zakotvení:** § 1; čl. 79 odst. 3 a čl. 95 odst. 1 Ústavy; § 12 odst. 1 písm. a) až c) zákona

Vyhláška je prováděcím předpisem Digitální a informační agentury a smí zákon jen provádět. Úvodní poznámka kapitoly 01 ([01](01-informacni-koncepce-rizeni-provozni-dokumentace.md), k § 1) vymezuje její funkci takto:

> „vyhláška konkretizuje povinnosti, které zákon orgánům veřejné správy již ukládá (vytvářet a vydávat informační koncepci, provozní dokumentaci, hodnotit ekonomickou výhodnost a zajistit si atestaci), nové povinnosti nad rámec zákona však zakládat nemůže.“

Z toho výklad k § 1 ([01](01-informacni-koncepce-rizeni-provozni-dokumentace.md)) dovozuje i hranici osobní a věcné působnosti:

> „Prováděcí předpis nemůže dopadat šířeji než zákon, a proto se vyhláška neuplatní na informační systémy, na které se zákon nevztahuje“

Sankcí za překročení zmocnění není neplatnost vyslovená zvláštním řízením, ale nepoužití ustanovení soudem. Výklad k § 1 ([01](01-informacni-koncepce-rizeni-provozni-dokumentace.md)) uvádí:

> „Soud je podle čl. 95 odst. 1 Ústavy vázán zákonem a je oprávněn posoudit soulad jiného právního předpisu se zákonem; ustanovení vyhlášky, které by meze zmocnění překročilo, by soud při přezkumu například opatření Agentury nepoužil.“

Zásada se v komentáři uplatňuje jako výkladové pravidlo u konkrétních ustanovení. U technických požadavků na sdílení údajů výklad k § 24 ([02](02-zivotni-cyklus-data-technika-ekonomika-zaverecna.md)) zdůrazňuje, že

> „technický požadavek nemůže založit novou povinnost zveřejnit údaje, které zákon za veřejné nepovažuje.“

a u povinnosti zvolit výhodnější cloudovou variantu výklad k § 30 ([02](02-zivotni-cyklus-data-technika-ekonomika-zaverecna.md)) otevřeně konstatuje:

> „Zda tedy druhá věta § 30 nepřekračuje meze zmocnění, je výkladovou otázkou.“

Praktickým důsledkem zásady je, že každý požadavek vyhlášky je nutné přiřadit k titulu zmocnění a k prováděnému ustanovení zákona (§ 5 odst. 2 písm. j) a k), § 5a odst. 2 až 4, § 6o odst. 4 zákona) a vykládat jej tak, aby nezakládal povinnost, kterou zákon nezná; v pochybnostech je bezpečnější povinnost splnit a případné odchýlení odůvodnit věcně, nikoli odmítnutím platnosti vyhlášky.

## 2. Strategické řízení a koncepční provázanost

**Zakotvení:** § 3, § 4, § 6 písm. a) a b), § 16; § 5a odst. 1 a 2 zákona

Informační koncepce orgánu veřejné správy není formálním dokumentem, ale měřítkem pro posuzování jednotlivých systémů. Výklad k § 3 ([01](01-informacni-koncepce-rizeni-provozni-dokumentace.md)) uzavírá:

> „informační koncepce je tedy měřítkem, podle něhož se hodnotí konkrétní systémy.“

Strategické řízení musí být skutečně uplatňováno. Výklad k § 6 písm. a) ([01](01-informacni-koncepce-rizeni-provozni-dokumentace.md)) to vyjadřuje stručně:

> „nestačí tedy dokument vytvořit, musí se podle něj rozhodovat.“

Koncepční provázanost se promítá až na úroveň jednotlivého systému: věcný správce provádí strategické naplánování systému prostřednictvím aktualizace informační koncepce. Výklad k § 16 ([02](02-zivotni-cyklus-data-technika-ekonomika-zaverecna.md)) z toho vyvozuje:

> „Vyhláška tím váže každý nový nebo rozvíjený systém na plán realizace změn informačních systémů (§ 3 odst. 2 písm. d))“

Cíle stanovené při strategickém plánování se mají za provozu ověřovat; výklad k § 16 písm. c) ([02](02-zivotni-cyklus-data-technika-ekonomika-zaverecna.md)) proto požaduje:

> „Cíle nejsou formalitou: věcný správce ve fázi produkčního provozu vyhodnocuje jejich plnění (§ 20 odst. 1 písm. d)), a měly by proto být formulovány ověřitelně.“

Praktickým důsledkem zásady je, že pořízení nebo rozvoj systému, který informační koncepce nepředpokládá, vyžaduje nejprve její aktualizaci (změnovým listem nebo novou koncepcí) a předložení Agentuře; rozhodování o informatice mimo koncepci je nedostatkem, který může Agentura postihnout opatřením k nápravě (§ 5c zákona).

## 3. Aktuálnost a dohledatelnost dokumentace

**Zakotvení:** § 3 odst. 4, § 4 odst. 2 a 3, § 11, § 12 odst. 4, § 14 odst. 3 písm. b), § 18 odst. 6 písm. c)

Informační koncepce i provozní dokumentace musí odpovídat skutečnému stavu. Pro informační koncepci to stanoví přímo § 4 odst. 2 ([01](01-informacni-koncepce-rizeni-provozni-dokumentace.md)):

> „Orgán veřejné správy uvádí informační koncepci orgánu veřejné správy do souladu se skutečným stavem, a to nejpozději do 6 měsíců ode dne, kdy informační koncepce orgánu veřejné správy přestala odpovídat skutečnému stavu.“

Lhůta přitom neběží od okamžiku, kdy orgán nesoulad zjistí. Výklad k § 4 ([01](01-informacni-koncepce-rizeni-provozni-dokumentace.md)) uvádí, že počátek lhůty

> „je vázán na objektivní okamžik, nikoli na zjištění nesouladu orgánem; typicky jde o uvedení nového systému do provozu, ukončení systému, změnu organizace řízení informatiky nebo změnu dodavatelského modelu.“

Dohledatelnost změn zajišťují změnové listy, které jsou součástí samotné koncepce. Výklad k § 3 odst. 4 ([01](01-informacni-koncepce-rizeni-provozni-dokumentace.md)) shrnuje:

> „Změnové listy jsou tak součástí informační koncepce a tvoří její auditní stopu.“

Na úrovni jednotlivého systému nese odpovědnost za aktuálnost technický správce; podle § 14 odst. 3 ([02](02-zivotni-cyklus-data-technika-ekonomika-zaverecna.md)) zajišťuje

> „zpracování provozní dokumentace a její aktuálnost.“

a při dokončení fáze vytvoření a rozvoje podle § 18 odst. 6 písm. c) ([02](02-zivotni-cyklus-data-technika-ekonomika-zaverecna.md))

> „zodpovídá za úplnost a aktuálnost provozní dokumentace informačního systému při jejím převzetí.“

Podrobný popis systému je podle výkladu k § 12 odst. 4 ([01](01-informacni-koncepce-rizeni-provozni-dokumentace.md)) průběžně doplňovanou složkou dokumentace:

> „změny, závady a opravy se do něj průběžně doplňují.“

Praktickým důsledkem zásady je, že orgán má evidovat rozhodné události (uvedení systému do provozu, ukončení, změna dodavatele) v dokumentaci o správě koncepce a převzetí dokumentace od dodavatele podmínit akceptací jejího obsahu; neaktuální koncepce nebo dokumentace vede při atestaci k výsledku „nesplňuje“ (§ 6 odst. 4 vyhlášky č. 530/2006 Sb.).

## 4. Transparentnost a zveřejňování

**Zakotvení:** § 4 odst. 4, § 9 odst. 2, § 11 odst. 3, § 18 odst. 2 písm. c)

Vyhláška opakovaně ukládá zveřejňovat řídicí dokumenty a parametry služeb způsobem umožňujícím dálkový přístup. Nejpropracovanější podobu má tato povinnost u provozní dokumentace, kde ji § 11 odst. 3 ([01](01-informacni-koncepce-rizeni-provozni-dokumentace.md)) zároveň ohraničuje výlukou:

> „Orgán veřejné správy zveřejňuje sady dokumentací podle odstavce 1 způsobem umožňujícím dálkový přístup; to neplatí, jestliže zveřejnění vylučuje jiný právní předpis1) nebo úkon anebo právní jednání vyžadované nebo umožněné takovým právním předpisem.“

Smysl zveřejnění závazných parametrů služeb a jejich plnění vysvětluje výklad k § 9 odst. 2 ([01](01-informacni-koncepce-rizeni-provozni-dokumentace.md)):

> „Uživatel tak může ověřit, jakou úroveň služby může očekávat a zda orgán sliby plní.“

Stejný princip pravidla a výjimky se uplatní u zdrojového kódu vytvořeného během projektu; výklad k § 18 odst. 2 písm. c) ([02](02-zivotni-cyklus-data-technika-ekonomika-zaverecna.md)) uvádí:

> „Pravidlem je zveřejnění, výjimkou bezpečnostně citlivé části (například konfigurace, kryptografické klíče, popis obranných mechanismů).“

Transparentnost však nemůže prolomit zákonné ochrany. U informační koncepce, kde § 4 odst. 4 výslovnou výluku neobsahuje, výklad k § 4 ([01](01-informacni-koncepce-rizeni-provozni-dokumentace.md)) připomíná, že

> „prováděcí předpis nemůže prolomit zákonnou povinnost mlčenlivosti či ochranu utajovaných informací“

Praktickým důsledkem zásady je, že zveřejnění je pravidlem a výluka se uplatní jen v rozsahu, v němž ji vyžaduje jiný předpis (typicky bezpečnostní dokumentace, popis zranitelných rozhraní nebo obchodní tajemství); zbytek dokumentu se zveřejní a důvod omezení se zdokumentuje.

## 5. Rozdělení rolí a vzájemná kontrola při řízení systému

**Zakotvení:** § 14, § 17, § 18 odst. 1 písm. c), § 19, § 20

Hlava IV staví řízení každého systému na dvou rolích. Podle § 14 odst. 1 ([02](02-zivotni-cyklus-data-technika-ekonomika-zaverecna.md)):

> „Orgán veřejné správy určuje pro řízení každého informačního systému věcného správce a technického správce.“

Rozdělení rolí je vnitřní a nemění odpovědnost orgánu navenek. Výklad k § 14 ([02](02-zivotni-cyklus-data-technika-ekonomika-zaverecna.md)) to vyjadřuje takto:

> „Navenek – vůči Agentuře, atestačnímu středisku i uživatelům – odpovídá nadále orgán.“

Účelem rozdělení je vzájemná kontrola mezi tím, kdo požadavky stanoví, a tím, kdo je realizuje. Výklad k § 14 ([02](02-zivotni-cyklus-data-technika-ekonomika-zaverecna.md)) uvádí, že

> „Rozdělení působnosti – věcný správce stanoví požadavky, technický správce je realizuje a sám vyhodnocuje jejich plnění (§ 20 odst. 2 písm. a)) – svědčí o záměru vytvořit vzájemnou kontrolu“

a výklad k § 17 ([02](02-zivotni-cyklus-data-technika-ekonomika-zaverecna.md)) popisuje dělbu práce ve fázi přípravy:

> „Rozdělení rolí je zřetelné: technický správce zpracovává a předkládá (varianty, architekturu, plány), věcný správce vyhodnocuje a schvaluje.“

Věcná rozhodnutí patří orgánu, nikoli dodavateli. K uživatelským rolím a přístupovým oprávněním výklad k § 18 odst. 1 písm. c) ([02](02-zivotni-cyklus-data-technika-ekonomika-zaverecna.md)) dodává:

> „Návrh rolí a oprávnění je tedy věcným rozhodnutím vlastníka agendy, nikoli dodavatele; jejich technické nastavení zajišťuje technický správce.“

Praktickým důsledkem zásady je, že orgán má oba správce určit pro každý systém (i pro systémy pořízené před 1. 7. 2024) vnitřním předpisem nebo rozhodnutím vedoucího a promítnout určení do provozní dokumentace; technickým správcem by neměl být externí dodavatel, který je provozovatelem řízeným technickým správcem (§ 19 odst. 2 písm. n)).

## 6. Řízení celého životního cyklu včetně plánovaného ukončení

**Zakotvení:** § 2 písm. m) a n), § 10, § 15, § 17 odst. 1 písm. e), § 20, § 21

Vyhláška chápe informační systém jako předmět řízení od strategického záměru až po ukončení, přičemž se fáze v každé etapě opakují. Výklad k § 15 ([02](02-zivotni-cyklus-data-technika-ekonomika-zaverecna.md)) uvádí:

> „Fáze se tedy v rámci každé etapy opakují; rozvoj systému otevírá novou etapu se stejnými fázemi, nikoli nový systém.“

Řídicí cyklus se uzavírá vyhodnocením za provozu. Výklad k § 20 ([02](02-zivotni-cyklus-data-technika-ekonomika-zaverecna.md)) to formuluje takto:

> „Uzavírá řídicí cyklus: požadavky a cíle stanovené ve strategickém plánování a přípravě (§ 16 odst. 1 písm. c), § 17 odst. 1 písm. a)) se za provozu vyhodnocují.“

Ukončení systému se plánuje předem — na úrovni orgánu strategií ukončování provozu (§ 10), na úrovni systému plánem ukončení, který věcný správce podle § 17 odst. 1 ([02](02-zivotni-cyklus-data-technika-ekonomika-zaverecna.md)) již ve fázi přípravy

> „schvaluje plán ukončení provozu informačního systému a“

Vztah obou úrovní vysvětluje výklad k § 10 ([01](01-informacni-koncepce-rizeni-provozni-dokumentace.md)):

> „Strategie je obecným rámcem, z něhož plány jednotlivých systémů vycházejí.“

Při samotném ukončení musí být data zachována v úplnosti a ověřitelně; § 21 odst. 2 ([02](02-zivotni-cyklus-data-technika-ekonomika-zaverecna.md)) stanoví:

> „Technický správce provádí export dat podle odstavce 1 písm. a) v rozsahu údajů, které informační systém zpracovával k okamžiku ukončení jeho produkčního provozu s ověřením integrity dat.“

Praktickým důsledkem zásady je, že plán ukončení, požadavky na datový výstup k dlouhodobému uchovávání a smluvní zajištění součinnosti dodavatele při ukončení patří do přípravy každého systému, nikoli až do okamžiku, kdy se ukončení stane aktuálním; absence strategie ukončování je neúplností řízení informatiky bez ohledu na to, zda orgán nějaký systém ukončovat plánuje.

## 7. Snižování závislosti na dodavateli a modularita

**Zakotvení:** § 10, § 18 odst. 3, § 19 odst. 2 písm. e), § 22, § 24 odst. 3 písm. b), § 29 odst. 2

Řada ustanovení vyhlášky sleduje společný cíl — zachovat orgánu možnost systém po částech obnovit, změnit dodavatele nebo projekt zastavit. Dekomponování k tomu podle výkladu k § 22 ([02](02-zivotni-cyklus-data-technika-ekonomika-zaverecna.md)) slouží takto:

> „Smyslem je snížit závislost na jediném dodavateli a umožnit postupnou obnovu systému po částech“

Na dekompozici navazuje povinnost dělit projekty na dílčí plnění po komponentách; § 18 odst. 3 ([02](02-zivotni-cyklus-data-technika-ekonomika-zaverecna.md)) stanoví, že technický správce

> „Činí tak způsobem, aby bylo možné po dodávce každé komponenty projekt ukončit, pokud ztratil své původní opodstatnění.“

Výslovně vyjadřuje tento cíl i postup hodnocení ekonomické výhodnosti; podle § 29 odst. 2 ([02](02-zivotni-cyklus-data-technika-ekonomika-zaverecna.md)):

> „Orgán veřejné správy zohledňuje při hodnocení ekonomické výhodnosti provozu, způsobu provozu informačních systémů a využití cloud computingu dostupnost vlastních personálních kapacit a možnost jejich využití za účelem snížení závislosti na dodavatelích.“

Stejným směrem míří technické požadavky na sdílení údajů mimo referenční rozhraní. Výklad k § 24 odst. 3 ([02](02-zivotni-cyklus-data-technika-ekonomika-zaverecna.md)) uvádí:

> „Druhá podmínka míří proti uzavřeným rozhraním, k jejichž využití je nutná licence nebo úplata původnímu dodavateli“

i pravidelné testy obnovy do nového prostředí, které podle výkladu k § 19 ([02](02-zivotni-cyklus-data-technika-ekonomika-zaverecna.md)) znamenají

> „Prakticky jde o pravidelně ověřovanou schopnost systém znovu sestavit mimo stávající infrastrukturu, což zároveň snižuje závislost na provozovateli.“

Výklad k § 10 ([01](01-informacni-koncepce-rizeni-provozni-dokumentace.md)) spojuje se stejným cílem i strategii ukončování provozu:

> „Strategie ukončování tak zároveň slouží jako nástroj proti závislosti na dodavateli, k jejímuž snižování vyhláška směřuje i v § 29 odst. 2.“

Praktickým důsledkem zásady je, že orgán musí již v zadávacích podmínkách a smlouvách zajistit dělitelnost plnění s právem projekt ukončit, práva ke zdrojovému kódu, popis rozhraní a součinnost dodavatele při migraci; povinnosti podle vyhlášky dopadají na orgán, nikoli přímo na dodavatele, a chybějící smluvní oprávnění vyhláška nenahradí.

## 8. Hospodárnost, efektivnost a účelnost provozu

**Zakotvení:** § 20 odst. 1 písm. c), § 28, § 29, § 30, příloha; § 5 odst. 2 písm. j) a k) zákona

Hodnocení ekonomické výhodnosti stojí na triádě hospodárnosti, efektivnosti a účelnosti a na metodě celkových nákladů na vlastnictví. Druhou složku hodnocení vymezuje § 28 odst. 1 písm. b) ([02](02-zivotni-cyklus-data-technika-ekonomika-zaverecna.md)):

> „hodnocení ukazatelů hospodárnosti, efektivnosti a účelnosti provozu a způsobu provozu informačního systému za minulá účetní období a jejich cílové hodnoty pro příští účetní období s uvedením nezbytných předpokladů pro jejich dosažení.“

Smysl metody celkových nákladů na vlastnictví vysvětluje výklad k § 28 ([02](02-zivotni-cyklus-data-technika-ekonomika-zaverecna.md)):

> „Metoda sčítá náklady celého životního cyklu – od přípravy a nákupu přes vývoj, provoz, údržbu a rozvoj až po útlum a ukončení – a umožňuje srovnávat varianty s odlišným rozložením nákladů v čase“

Hospodárnost přitom nesmí jít na úkor požadované bezpečnosti; výklad k § 28 odst. 2 ([02](02-zivotni-cyklus-data-technika-ekonomika-zaverecna.md)) uvádí:

> „Srovnání tedy nelze provést s levnější variantou, která požadovanou bezpečnostní úroveň nesplňuje“

a výklad k příloze ([03](03-priloha.md)) brání zjednodušenému srovnání s cloudem:

> „Pro srovnání vlastního provozu s cloudovou variantou (§ 28 odst. 2, § 30) to znamená, že cloudová varianta nesmí být hodnocena jen výší předplatného.“

Výsledek hodnocení má rozhodování orgánu skutečně řídit. Nejdále jde § 30 věta druhá ([02](02-zivotni-cyklus-data-technika-ekonomika-zaverecna.md)):

> „Je-li varianta s využitím nabídek cloud computingu vybraná s odbornou péčí výhodnější, využije orgán veřejné správy tuto variantu.“

Výklad k § 30 ([02](02-zivotni-cyklus-data-technika-ekonomika-zaverecna.md)) přitom uvádí jako argument pro souladnost této povinnosti se zákonem, že

> „zákon ukládá hodnocení ekonomické výhodnosti právě proto, aby se jím orgán řídil, a že orgány mají při nakládání s veřejnými prostředky postupovat hospodárně.“

Praktickým důsledkem zásady je, že orgán musí zvolit a zdokumentovat parametry hodnocení, které příloha nestanoví (časový horizont, ocenění vlastní práce, rozvrhování režií), používat je konzistentně u všech variant a odchýlení od výhodnější varianty odůvodnit její skutečnou nevýhodností, nikoli odmítnutím povinnosti.

## 9. Bezpečnost, oddělení prostředí a ochrana údajů

**Zakotvení:** § 2 písm. k), § 12 odst. 5, § 20 odst. 2 písm. b), § 22 odst. 4, § 23 odst. 4 a 5, § 25

Jádrem bezpečnostních pravidel vyhlášky je ochrana produkčních údajů před zásahem z neprodukčních prostředí. Podle § 22 odst. 4 ([02](02-zivotni-cyklus-data-technika-ekonomika-zaverecna.md)):

> „Údaje v produkčním prostředí nelze změnit prostřednictvím neprodukčního prostředí.“

Výklad k témuž ustanovení ([02](02-zivotni-cyklus-data-technika-ekonomika-zaverecna.md)) z toho činí absolutní pravidlo:

> „Jde o absolutní technický požadavek: z vývojového ani testovacího prostředí nesmí vést cesta (rozhraní, sdílené účty, sdílená databáze), kterou by bylo možné měnit produkční data.“

Ochrana se váže k povaze údaje, nikoli k jeho umístění. Výklad k § 25 odst. 1 ([02](02-zivotni-cyklus-data-technika-ekonomika-zaverecna.md)) uvádí:

> „Požadavek se váže k povaze údajů, nikoli k názvu prostředí: kopie produkčních údajů v testovacím prostředí zůstává produkčním údajem.“

Na bezpečnost navazuje ochrana osobních údajů již na úrovni datového modelu; § 23 odst. 4 ([02](02-zivotni-cyklus-data-technika-ekonomika-zaverecna.md)) stanoví:

> „Orgán veřejné správy odděluje údaje vedoucí k jednoznačné identifikaci fyzické osoby od evidenčních údajů.“

a výklad k § 23 odst. 5 ([02](02-zivotni-cyklus-data-technika-ekonomika-zaverecna.md)) charakterizuje povinnost strukturovat data v souladu s ochranou osobních údajů takto:

> „Ustanovení samo nové povinnosti nezakládá; je pravidlem návrhu datových struktur, které má umožnit například výmaz, omezení zpracování nebo výdej údajů subjektu údajů.“

Bezpečnost není jen předmětem vyhodnocení, ale bezodkladného jednání; k § 20 odst. 2 písm. b) výklad ([02](02-zivotni-cyklus-data-technika-ekonomika-zaverecna.md)) uvádí:

> „Druhá část písm. b) není hodnoticí, ale výkonnou povinností: zjištěný bezpečnostní nedostatek se musí bezodkladně řešit, nikoli jen zaznamenat.“

Praktickým důsledkem zásady je, že testování s kopiemi produkčních dat vyžaduje anonymizaci nebo pseudonymizaci a oddělené přístupové údaje; požadavky vyhlášky se přitom uplatní vedle bezpečnostních opatření podle zákona č. 264/2025 Sb. a § 5b zákona, nikoli místo nich.

## 10. Otevřenost, interoperabilita a sdílení

**Zakotvení:** § 8 odst. 1 písm. f), § 21 odst. 2, § 24, § 26, § 27 odst. 2

Vyhláška požaduje, aby údaje a služby informačních systémů byly dostupné v otevřené, strojově zpracovatelné a sdílitelné podobě. Základní pravidlo obsahuje § 24 odst. 1 ([02](02-zivotni-cyklus-data-technika-ekonomika-zaverecna.md)):

> „Údaje vedené v informačním systému jsou zpřístupněny v otevřeném a strojově čitelném formátu, a to ve formě datových souborů nebo prostřednictvím programovacího aplikačního rozhraní.“

Výklad k § 24 odst. 1 ([02](02-zivotni-cyklus-data-technika-ekonomika-zaverecna.md)) vylučuje formální splnění:

> „Naskenovaný dokument nebo tabulka v proprietárním formátu tyto požadavky nesplňují.“

Otevřený formát je preferován i při exportu dat při ukončení systému; podle § 21 odst. 2 ([02](02-zivotni-cyklus-data-technika-ekonomika-zaverecna.md)):

> „Správce provádí export dat přednostně v otevřeném formátu.“

Interoperabilitu zajišťuje povinné užití centrálních sdílených služeb, které výklad k § 26 ([02](02-zivotni-cyklus-data-technika-ekonomika-zaverecna.md)) odlišuje od pouhé povinnosti vyhodnotit jejich využití podle § 8 odst. 1 písm. f):

> „jde o povinnost výsledku: pro uvedené účely nesmí systém používat vlastní, paralelní řešení.“

K rovnocennému přístupu přes IPv4 a IPv6 (§ 27 odst. 2) výklad ([02](02-zivotni-cyklus-data-technika-ekonomika-zaverecna.md)) upřesňuje:

> „Rovnocennost znamená, že služby musí být přes IPv6 dostupné ve stejném rozsahu a kvalitě jako přes IPv4, nikoli jen formálně.“

Praktickým důsledkem zásady je, že technické řešení systému musí být od počátku navrženo pro sdílení (datové soubory nebo rozhraní, veřejně dostupné specifikace, napojení na centrální sdílené služby); zásada však neurčuje, komu a které údaje se zpřístupní — to vyplývá ze zákonů upravujících jednotlivé údaje a z klasifikace podle § 23 odst. 2.

## 11. Časová působnost a přiměřenost

**Zakotvení:** § 27 odst. 1, § 31, § 33

Vyhláška se od 1. července 2024 vztahuje i na dříve pořízené systémy; přechodné období mají jen povinnosti výslovně uvedené v § 31. Výklad k § 31 ([02](02-zivotni-cyklus-data-technika-ekonomika-zaverecna.md)) to vyjadřuje takto:

> „Přechodné období se vztahuje jen na povinnosti, které § 31 výslovně uvádí; ostatní povinnosti (například určení správců podle § 14, dekomponování podle § 22, technické požadavky podle § 25 až 27) platí ode dne účinnosti i pro stávající systémy.“

Takové působení není zakázanou zpětnou účinností; výklad k § 33 ([02](02-zivotni-cyklus-data-technika-ekonomika-zaverecna.md)) uvádí:

> „Jde o tzv. nepravou retroaktivitu, která je obecně přípustná: upravuje se řízení a provoz systémů od účinnosti do budoucna.“

Přiměřenost požadavků vyhláška zajišťuje i výhradami možnosti; k § 27 odst. 1 výklad ([02](02-zivotni-cyklus-data-technika-ekonomika-zaverecna.md)) konstatuje:

> „U odst. 1 drží povinnost v mezích zmocnění výhrada možnosti, která vylučuje nepřiměřené požadavky.“

Praktickým důsledkem zásady je, že u stávajících systémů je třeba počítat s technickými úpravami bez přechodného období (oddělení prostředí, centrální sdílené služby, IPv6) a důvody případného odkladu nebo nemožnosti dokumentovat; u čtyřleté lhůty podle § 31 odst. 1 je vhodné počítat s dřívějším z obou možných konečných dnů.

---

### Vztah zásad a právních modalit

Zásady působí jako interpretační a aplikační vodítka napříč předpisem — samy neukládají, kdo co musí, nesmí či smí; to činí jednotlivé normy prostřednictvím právních modalit (příkazů, zákazů, dovolení a zmocnění). Systematický rozbor modalit podává doprovodný dokument [PRAVNI-MODALITY.md](PRAVNI-MODALITY.md); vztah je obousměrný — modality zásady provádějí a zásady jsou měřítkem jejich výkladu.
