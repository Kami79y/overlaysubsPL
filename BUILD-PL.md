# Polska wersja OverlaySubs — kompilacja instalatora Windows

Ten fork dodaje polski język interfejsu do aplikacji OverlaySubs. Tłumaczenie obejmuje okno główne, ustawienia, konfigurację modeli, historię, nakładkę napisów, komunikaty, menu zasobnika (po zapisaniu języka i ponownym uruchomieniu) oraz polską wersję tekstu warunków korzystania.

## 1. Wymagania

Kompilację wykonaj na Windows 10/11 x64.

Zainstaluj:

1. **Node.js 22.22.2 lub nowszy z gałęzi 22.x** (wymagany przez aktualne zależności UI).
2. **Rust stable** z targetem `x86_64-pc-windows-msvc`.
3. **Visual Studio 2022 Build Tools** — workload „Desktop development with C++”, MSVC x64/x86 build tools oraz Windows 10/11 SDK.
4. **CMake**.
5. **LLVM/Clang** (wraz z `libclang.dll`; instalator LLVM powinien dodać `bin` do PATH).
6. **WebView2 Runtime** (zwykle jest już w Windows 10/11).
7. **Vulkan SDK 1.4.313.1 lub nowszy** — tylko dla kompilacji GPU z `--features vulkan`. Podczas instalacji zaznacz runtime/loader.

Po instalacji zamknij i ponownie otwórz PowerShell. Sprawdź:

```powershell
node --version
npm --version
rustc --version
cargo --version
cmake --version
clang --version
```

## 2. Rozpakuj projekt

Rozpakuj ZIP z kodem, np. do:

```text
C:\dev\overlaysubs
```

Otwórz PowerShell w tym folderze — tam, gdzie znajdują się `Cargo.toml`, `package.json` i katalog `ui`.

## 3. Zainstaluj zależności interfejsu i sprawdź tłumaczenie

```powershell
npm ci --prefix ui
npm run typecheck
npm test
npm run build
```

`npm run build` buduje interfejs React/TypeScript do `ui/dist`. Jeśli testy przejdą, można przejść do kompilacji Rust/Tauri.

## 4. Zbuduj backend Vulkan (NVIDIA / GPU)

Dla karty NVIDIA wybierz kompilację Vulkan:

```powershell
cargo build --release -p overlaysubs --features vulkan
```

Pierwsza kompilacja może trwać długo — Cargo pobiera i buduje zależności Rust oraz biblioteki natywne.

### Przygotuj biblioteki DLL do instalatora

Projekt pakuje biblioteki DLL z `src-tauri\libs`. Folder ten jest ignorowany przez Git i trzeba go przygotować lokalnie przed utworzeniem instalatora.

W PowerShell:

```powershell
New-Item -ItemType Directory -Force .\src-tauri\libs | Out-Null

Get-ChildItem .\target\release\build\llama-cpp-sys-2-*\out\bin\*.dll |
  Copy-Item -Destination .\src-tauri\libs -Force
```

Skopiuj także loader Vulkan zainstalowany przez Vulkan SDK:

```powershell
Copy-Item "$env:SystemRoot\System32\vulkan-1.dll" .\src-tauri\libs\ -Force
```

Jeśli tego pliku nie ma, sprawdź instalację Vulkan SDK i jego Vulkan Runtime. Wersja z Vulkanem może nie uruchomić się na komputerze bez `vulkan-1.dll`.

Następnie dołącz biblioteki środowiska uruchomieniowego Visual C++. W typowej instalacji Visual Studio ścieżka jest wskazywana przez `VCToolsRedistDir`:

```powershell
$redist = $env:VCToolsRedistDir
if (-not $redist) {
  throw "Brak VCToolsRedistDir. Uruchom Developer PowerShell for VS 2022."
}
Get-ChildItem "$redist\x64\Microsoft.VC*.CRT\*.dll",
              "$redist\x64\Microsoft.VC*.OpenMP\*.dll" |
  Copy-Item -Destination .\src-tauri\libs -Force
```

Sprawdź, czy folder zawiera DLL-e:

```powershell
Get-ChildItem .\src-tauri\libs
```

Nie pobieraj pojedynczych DLL-i z przypadkowych stron. Używaj plików pochodzących z własnej instalacji Vulkan SDK i Visual Studio oraz z katalogu kompilacji Cargo.

## 5. Zbuduj instalator

Po przygotowaniu `src-tauri\libs` uruchom:

```powershell
npx --yes @tauri-apps/cli@2.12.4 build --features vulkan
```

Tauri ponownie zbuduje UI i aplikację, a następnie utworzy pakiety instalacyjne. Szukaj wyników w:

```text
target\release\bundle\nsis\
target\release\bundle\msi\
```

W zależności od konfiguracji i wersji Tauri powinien pojawić się instalator NSIS `.exe` oraz/lub pakiet `.msi`. Wybierz instalator `.exe` do zwykłej instalacji Windows.

## 6. Wariant CPU-only

Jeśli nie chcesz używać Vulkan lub nie masz skonfigurowanego SDK, możesz zbudować wersję CPU-only. Pomijaj kopiowanie `vulkan-1.dll` i użyj:

```powershell
cargo build --release -p overlaysubs
npx --yes @tauri-apps/cli@2.12.4 build
```

Wersja CPU-only nie korzysta z GPU, więc rozpoznawanie i tłumaczenie mogą działać znacznie wolniej.

## 7. Jak włączyć polski interfejs

- Jeśli Windows ma ustawiony język polski, pierwsze uruchomienie powinno automatycznie wybrać **Polski**.
- Język można zmienić w ustawieniach aplikacji w polu **Język interfejsu**.
- Nakładka napisów korzysta z tego samego języka interfejsu.
- W sekcji warunków korzystania można wybrać polskie tłumaczenie. To tłumaczenie informacyjne; w razie rozbieżności z tekstem źródłowym należy kierować się wersją oryginalną i oficjalnymi licencjami.

## 8. Ważne informacje

- Spolszczenie nie zmienia modeli ani listy obsługiwanych języków rozpoznawania i tłumaczenia. Nadal można ustawić np. francuski lub rosyjski jako język mówiony i polski jako język docelowy.
- Własnoręcznie zbudowany instalator nie będzie podpisany certyfikatem wydawcy, chyba że samodzielnie skonfigurujesz podpisywanie kodu. Windows SmartScreen może wyświetlić ostrzeżenie.
- Nie publikuj instalatora jako oficjalnego wydania OverlaySubs. To nieoficjalna, zmodyfikowana kompilacja.
- Przed dystrybucją sprawdź licencje modeli, zależności i warunki korzystania z aplikacji.

## 9. Co zostało zmienione

- `ui/shared/i18n.js` — dodany kompletny słownik polski (300 kluczy), używany wspólnie przez okno aplikacji i nakładkę.
- `ui/src/lib/i18n.ts` — dodany typ języka i pozycja „Polski” w selektorze.
- `ui/src/main.tsx` korzysta z `detectUiLang`; detekcja polskiego locale jest dodana w `ui/shared/i18n.js`.
- `ui/src/components/terms-gate.tsx` i `ui/src/pages/about.tsx` — dodana możliwość wyświetlania polskich warunków.
- `licenses/overlaysubs-terms.pl.txt` — polskie tłumaczenie warunków korzystania.
- `src-tauri/src/main.rs` — obsługa polskiej wersji warunków i polskie etykiety menu zasobnika, jeśli zapisany język interfejsu to `pl`.
- `ui/src/lib/i18n.test.ts` — test kompletności słownika i wykrywania polskiego języka.
