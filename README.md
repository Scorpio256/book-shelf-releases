# Knihovna – vydání

Instalační soubory (APK) aplikace **Knihovna** pro Android. Zdrojový kód je soukromý.

Nejnovější verzi najdeš v [Releases](../../releases/latest). Aplikace sama kontroluje, jestli tu není novější verze
(Nastavení → O aplikaci), a nabídne její stažení. Každé APK má vedle sebe soubor `.sha256` s kontrolním součtem.

## Jak vzniká vydání

Workflow **Release APK** (Actions → Release APK → Run workflow) stáhne soukromý kód, spustí testy, sestaví
a podepíše APK, označí verzi tagem `RRRR.MM.N` v soukromém repozitáři a vytvoří tady vydání.
Spouští se jen ručně. Do repozitáře se neukládají žádné soubory s kódem ani mezivýsledky buildu.

Potřebné secrets (Settings → Secrets and variables → Actions):

| Secret | Obsah |
| --- | --- |
| `SOURCE_TOKEN` | Fine-grained token jen pro `Scorpio256/book-shelf`, Contents: Read and write (čtení kódu a push tagu verze) |
| `ANDROID_KEYSTORE_BASE64` | Podpisový klíč (keystore) v base64 |
| `ANDROID_KEYSTORE_PASSWORD` | Heslo ke keystore |
| `ANDROID_KEY_ALIAS` | Alias klíče |
| `ANDROID_KEY_PASSWORD` | Heslo ke klíči |
