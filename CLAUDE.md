# FlipIt

## Profil projektu

Sekcja dla agentów (konsultant, implementer, verifier). Aktualizuj ją przy zmianie stosu lub komend.
Repozytorium jest publiczne: nie wpisuj tu sekretów ani opisów podatności.

### Cel projektu

FlipIt to aplikacja do nauki z fiszek (iOS i macOS, z widgetem): talie, nauka metodą Leitnera,
rynek talii współdzielonych przez Supabase i generowanie fiszek przez AI. Działa na darmowych kontach.

### Stos

| Element | Wartość | Źródło |
| --- | --- | --- |
| Język | Swift 5.0, SwiftUI | `FlipIt.xcodeproj/project.pbxproj` |
| Platformy | iOS (główna), macOS 15.6; widget iOS z App Intents | `project.pbxproj` |
| Menedżer pakietów | SPM (supabase-swift 2.55.3, generative-ai-swift 0.5.6 – deprecated) | `Package.resolved`, `PROJECT_CONTEXT.md` §8 |
| Baza danych / usługi | Supabase (Postgres, RLS, RPC, Auth: magic link/OTP, Google OAuth); Google Gemini API do generowania fiszek | `FlipIt/Services/`, `FlipIt/GeminiService.swift` |

### Komendy

| Cel | Komenda | Źródło |
| --- | --- | --- |
| Instalacja zależności | Xcode rozwiązuje SPM przy buildzie | `Package.resolved` |
| Testy | `xcodebuild test -scheme FlipIt -only-testing:FlipItTests -destination 'platform=macOS,arch=arm64' CODE_SIGNING_ALLOWED=NO CODE_SIGN_IDENTITY="" CODE_SIGNING_REQUIRED=NO` (testy live tylko z `FLIPIT_LIVE_TESTS=1`, nieobowiązkowe) | `GEMINI.md` §5 |
| Lint | `plutil -lint FlipIt/en.lproj/Localizable.strings FlipIt/pl.lproj/Localizable.strings` (kod Swift: brak lintera) | `GEMINI.md` §4 |
| Formatowanie | DO USTALENIA (brak SwiftFormat) | – |
| Budowanie macOS | `xcodebuild -scheme FlipIt -destination 'platform=macOS,arch=arm64' CODE_SIGNING_ALLOWED=NO CODE_SIGN_IDENTITY="" CODE_SIGNING_REQUIRED=NO build` | `GEMINI.md` §5 |
| Budowanie iOS | `xcodebuild -scheme FlipIt -destination 'generic/platform=iOS' CODE_SIGNING_ALLOWED=NO CODE_SIGN_IDENTITY="" CODE_SIGNING_REQUIRED=NO build` | `GEMINI.md` §5 |
| Uruchomienie lokalne | Xcode (iPhone: darmowy profil, odnawiany co 7 dni) | `PROJECT_CONTEXT.md` §2 |
| Testy SQL | ręcznie przez Maćka w Supabase SQL Editor (`supabase/migrations/*_tests.sql`) | `GEMINI.md` §3 |
| Skaner sekretów | brak | – |

`xcodebuild` wymaga aktywnego Xcode (`xcode-select`); jeśli aktywne są tylko Command Line Tools, komendy nie zadziałają.

### Struktura

- `FlipIt/` – aplikacja: `FlipItApp.swift`, modele, `Services/` (Auth, Supabase), `Views/` (Auth, Decks, Cards, Study, Market, AI, Import, Settings, Components)
- `FlipItWidget/` – widget
- `supabase/` – `schema_live.sql` i `migrations/` (każda zmiana: migracja + `_rollback.sql` + `_tests.sql`)
- Dokumentacja: `PROJECT_CONTEXT.md` (architektura), `ALGORITHMS.md`, `FlipIt/DESIGN_GUIDELINES.md`
- Testy: `FlipItTests/FlipItTests.swift` (XCTest), `FlipItUITests/`

### Konwencje

- Commity: Conventional Commits po angielsku (`feat(scope):`, `fix(scope):`, `docs:`)
- Gałąź bazowa: `main`
- Dokumentacja i komentarze po polsku; UI po angielsku i polsku (klucze identyczne w `en` i `pl`), bez marki „Gemini” w UI
- Zasady produktu: local-first, nic prywatnego na serwer, tylko darmowe konta, buildy iOS i macOS muszą przechodzić
- Sekrety tylko w `FlipIt/Config.xcconfig` (ignorowany); nigdy go nie commituj
- Projekt leży w OneDrive i jest używany na dwóch Macach: jeden komputer naraz, uważaj na `.git/index.lock`
- Szczegółowe zasady (produkt, SQL, lokalizacja, Definition of Done) są w `GEMINI.md`. Plik powstał dla Gemini,
  którego projekt już nie używa; jego zasady merytoryczne obowiązują, a role i proces z tego pliku nie.

### Obszary wrażliwe

- `FlipIt/Services/` (Auth, Supabase), `FlipIt/APIKeyManager.swift`, `FlipIt/GeminiService.swift`
- `supabase/` – RLS, RPC `SECURITY DEFINER` (z `SET search_path = public`), serwer jest źródłem prawdy.
  Agent nie ma dostępu do bazy; SQL uruchamia wyłącznie Maciek.

### Praca z agentami

- Claude Code jest jedynym agentem w projekcie i wykonuje zadania (Gemini nie jest już używany).
- Zadania: `.workflow/` (zasady w `.workflow/README.md`).
- Rozmowa: `/sparing` albo `claude --agent konsultant`. Zadanie: `/spec`, po zatwierdzeniu wykonanie rusza samo.
- Remote Control: włączone globalnie (projekt go nie blokuje).
