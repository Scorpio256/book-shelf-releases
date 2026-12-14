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

Obvykle se spouští ze soukromého repozitáře: **book-shelf → Actions → Dispatch release → Run workflow**.
Ten spustí tady workflow **Release APK**, které stáhne větev `master` ze soukromého repozitáře, spustí testy,
sestaví a podepíše APK a zveřejní ho tady. Po úspěchu spustí v `book-shelf` workflow **Publish release**,
které označí sestavený commit tagem verze a uloží tam kopii vydání. Jde ho spustit i ručně přímo tady.

Potřebuje secrets `SOURCE_TOKEN` (fine-grained token, jen `book-shelf`, Contents: Read-only),
`CALLBACK_TOKEN` (fine-grained token, jen `book-shelf`, Actions: Read and write, k kódu nemá přístup),
`ANDROID_KEYSTORE_BASE64`, `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS` a `ANDROID_KEY_PASSWORD`.

Repozitář je veřejný včetně výpisů z běhů. Výstup Gradlu se proto nevypisuje a neukládají se žádné artefakty ani cache.
