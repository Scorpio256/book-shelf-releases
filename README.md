# Knihovna – vydání

Instalační soubory aplikace **Knihovna** (Book Shelf), Android aplikace pro katalogizaci domácí knihovny.
Zdrojový kód tu není, je v soukromém repozitáři.

## Instalace

1. V telefonu otevři [nejnovější vydání](https://github.com/Scorpio256/book-shelf-releases/releases/latest).
2. Stáhni soubor `BookShelf-….apk` a otevři ho.
3. Android se zeptá, jestli smí prohlížeč instalovat aplikace. Povol to a potvrď instalaci.

Další verze nabídne aplikace sama: **Nastavení → O aplikaci → Zkontrolovat aktualizace**.

## Ověření souboru

Vedle každého APK je soubor `.sha256` s kontrolním součtem. Všechna vydání jsou podepsaná stejným klíčem,
SHA-256 otisk certifikátu:

```
479b76f5fe5f8f2060cdb220a0a0da98c928297ab3009b84083b34267d917312
```

## Nové vydání (pro autora)

**Actions → Release APK → Run workflow.** Workflow stáhne větev `master` ze soukromého repozitáře, spustí testy,
sestaví a podepíše APK a zveřejní ho tady. Spouští se jen ručně.

Potřebuje secrets `SOURCE_TOKEN` (fine-grained token, jen `book-shelf`, Contents: Read-only),
`ANDROID_KEYSTORE_BASE64`, `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS` a `ANDROID_KEY_PASSWORD`.

Repozitář je veřejný včetně výpisů z běhů. Výstup Gradlu se proto nevypisuje a neukládají se žádné artefakty ani cache.
