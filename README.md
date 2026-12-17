# Knihovna

> [!IMPORTANT]
> **Vydání Knihovny se přesunula.** Nové verze najdeš v repozitáři
> [urbanec-org/book-shelf-rls](https://github.com/urbanec-org/book-shelf-rls/releases/latest),
> zdrojový kód je v [urbanec-org/book-shelf](https://github.com/urbanec-org/book-shelf).
> Tento repozitář se už neaktualizuje.
>
> **Co s tím jako uživatel?** Stáhni si z nového repozitáře [nejnovější verzi](https://github.com/urbanec-org/book-shelf-rls/releases/latest)
> a nainstaluj ji přes stávající aplikaci. Knihy ani nastavení se neztratí. Nejnovější verze už kontroluje
> aktualizace v novém repozitáři, takže se budou nabízet jako dřív. Starší verze se dívají jen sem
> a nové vydání v aplikaci neuvidí, proto je potřeba přejít ručně jen tentokrát.

**Katalog domácí knihovny v telefonu.** Přiložíš knihu ke kameře a Knihovna ji sama vyfotí, přečte název
a autora a doplní zbytek z katalogu Národní knihovny ČR. Bez registrace, bez reklam a bez cloudu:
všechno zůstává v tvém telefonu.

[**⬇ Stáhnout nejnovější verzi**](https://github.com/urbanec-org/book-shelf-rls/releases/latest)

Aplikace je pro Android 12 a novější. Je zdarma a je v češtině.

---

## Co umí

### Rychlé skenování
- **Kniha po knize.** Telefon drží na stojánku, ty přikládáš obálky. Jakmile je kniha v klidu v rámečku,
  aplikace ji vyfotí, pípne a zavibruje a můžeš přiložit další. Poslední knihu jde jedním dotykem smazat.
- **Čárový kód a ISBN.** Když obálka nestačí, aplikace si řekne o čárový kód. U starších knih bez ISBN
  přečte kód publikace nebo vyfotíš titulní list.
- **Celá police najednou** (zkušební funkce). Vyfotíš hřbety a aplikace z jedné fotky pozná víc knih.
  Před uložením všechno zkontroluješ.
- **Z galerie.** Fotku obálky nebo police stačí do aplikace sdílet z galerie.
- **Ručně.** Knihu jde přidat i napsáním názvu a autora.

### Dohledání údajů
- Rok vydání, nakladatel, ISBN, počet stran, žánr a série se doplní z katalogu **Národní knihovny ČR**.
  Když ji nezná, zkusí volitelně katalogy dalších českých knihoven a Open Library.
- U každé knihy si můžeš vybrat jiné vydání, když se trefí jiné, než máš doma.
- Knihy, u kterých si aplikace není jistá, označí **„ke kontrole“**. Označit je můžeš i sám.
- Volitelně se stáhne obálka z Google Books. Vlastní fotku obálky jde oříznout nebo vyměnit.
- Bez internetu se kniha uloží hned a údaje se dohledají, až bude připojení.

### Tvoje knihovna
- Mřížka obálek, hledání podle názvu, autora nebo žánru a filtry (ke kontrole, bez ISBN, půjčené, podle umístění).
- **Umístění:** místnosti, knihovny a police, i vnořené. Knihy jde skenovat rovnou na konkrétní polici.
- **Čtení:** stav (rozečteno, přečteno, odloženo), hodnocení, poznámka, data a statistiky přečtených knih po letech.
- **Půjčené knihy:** komu a do kdy, s připomínkou knih po termínu.
- **Seznam přání:** knihy, které chceš koupit, včetně cen v různých obchodech. V obchodě naskenuješ čárový kód
  a hned vidíš, jestli už knihu doma nemáš. Koupenou knihu přesuneš jedním dotykem do knihovny.
- Hromadné úpravy a mazání více knih najednou.

### Záloha a export
- **Záloha celé aplikace** do jednoho souboru: knihy, nastavení i všechny fotky. Hodí se i pro přechod na nový telefon.
  Uložit ji jde kamkoliv, třeba na Google Disk. Volitelně se zálohuje automaticky jednou týdně do složky v telefonu.
- **Export** do CSV (otevře se v Excelu), JSON a do formátu pro **Goodreads a StoryGraph**. Seznam přání jde vyexportovat zvlášť.

### Vzhled
Moderní vzhled s tmavým režimem. Barvy se volitelně přizpůsobí tapetě telefonu (Material You).

---

## Soukromí

- Žádný účet, žádný server autora, žádné reklamy ani sledování.
- Text z obálek se rozpoznává **přímo v telefonu**. Fotky nikam neodcházejí.
- Aplikace se připojuje jen ke katalogům knihoven (posílá ISBN nebo název a autora), ke Google Books kvůli obálkám
  a jednou denně ke GitHubu kvůli nové verzi. Každé z toho jde v nastavení vypnout.

---

## Instalace

1. V telefonu otevři [nejnovější vydání](https://github.com/urbanec-org/book-shelf-rls/releases/latest).
2. V části **Assets** stáhni soubor `BookShelf-….apk` a otevři ho.
3. Android se zeptá, jestli smí prohlížeč (nebo Soubory) instalovat aplikace. Povol to a potvrď instalaci.
4. Spusť **Knihovnu** a povol přístup ke kameře.

Aplikace zatím není na Google Play, proto se instaluje ze souboru. Při instalaci může Google Play Protect
upozornit na neznámou aplikaci. Stačí zvolit, že ji chceš přesto nainstalovat.

## Aktualizace

Knihovna se jednou denně při spuštění podívá, jestli je nová verze. Když je, nabídne ji. Po potvrzení
soubor sama stáhne, ověří a spustí instalaci. Knihy i nastavení zůstanou.

Ručně to jde v **Nastavení → O aplikaci**, kde také automatickou kontrolu vypneš.
Nové verze se dají stáhnout i ručně ze stránky [Vydání](https://github.com/urbanec-org/book-shelf-rls/releases)
a nainstalovat přes tu stávající.

Čísla verzí mají tvar `rok.měsíc.pořadí`, například `2026.12.1`.

## Ověření souboru

Vedle každého APK je soubor `.sha256` s kontrolním součtem. Všechna vydání jsou podepsaná stejným klíčem,
SHA-256 otisk certifikátu:

```
479b76f5fe5f8f2060cdb220a0a0da98c928297ab3009b84083b34267d917312
```

---

## Podpora

Aplikace je zdarma. Když se ti líbí, můžeš autora podpořit přes [Revolut](https://revolut.me/scorpio256)
(odkaz je i v aplikaci v **Nastavení → O aplikaci**).

Instalační soubory se zveřejňují v [urbanec-org/book-shelf-rls](https://github.com/urbanec-org/book-shelf-rls), zdrojový kód je v [urbanec-org/book-shelf](https://github.com/urbanec-org/book-shelf).
