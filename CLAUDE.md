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
| Testy | `xcodebuild test -scheme FlipIt -only-testing:FlipItTests -destination 'platform=macOS,arch=arm64' CODE_SIGNING_ALLOWED=NO CODE_SIGN_IDENTITY="" CODE_SIGNING_REQUIRED=NO` (testy live tylko z `FLIPIT_LIVE_TESTS=1`, nieobowiązkowe) | `Zasady projektu` |
| Lint | `plutil -lint FlipIt/en.lproj/Localizable.strings FlipIt/pl.lproj/Localizable.strings` (kod Swift: brak lintera) | `Zasady projektu` |
| Formatowanie | DO USTALENIA (brak SwiftFormat) | – |
| Budowanie macOS | `xcodebuild -scheme FlipIt -destination 'platform=macOS,arch=arm64' CODE_SIGNING_ALLOWED=NO CODE_SIGN_IDENTITY="" CODE_SIGNING_REQUIRED=NO build` | `Zasady projektu` |
| Budowanie iOS | `xcodebuild -scheme FlipIt -destination 'generic/platform=iOS' CODE_SIGNING_ALLOWED=NO CODE_SIGN_IDENTITY="" CODE_SIGNING_REQUIRED=NO build` | `Zasady projektu` |
| Uruchomienie lokalne | Xcode (iPhone: darmowy profil, odnawiany co 7 dni) | `PROJECT_CONTEXT.md` §2 |
| Testy SQL | ręcznie przez Maćka w Supabase SQL Editor (`supabase/migrations/*_tests.sql`) | `Zasady projektu` |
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
- Szczegółowe zasady: sekcja `## Zasady projektu` niżej.

### Obszary wrażliwe

- `FlipIt/Services/` (Auth, Supabase), `FlipIt/APIKeyManager.swift`, `FlipIt/GeminiService.swift`
- `supabase/` – RLS, RPC `SECURITY DEFINER` (z `SET search_path = public`), serwer jest źródłem prawdy.
  Agent nie ma dostępu do bazy; SQL uruchamia wyłącznie Maciek.

### Praca z agentami

- Claude Code jest jedynym agentem w projekcie i wykonuje zadania (Gemini nie jest już używany).
- Zadania: `.workflow/` (zasady w `.workflow/README.md`).
- Rozmowa: `/sparing` albo `claude --agent konsultant`. Zadanie: `/spec`, po zatwierdzeniu wykonanie rusza samo.
- Remote Control: włączone globalnie (projekt go nie blokuje).
- Gemini w tym projekcie to wyłącznie API do generowania fiszek w aplikacji, a nie agent.

## Zasady projektu

Maciek (właściciel) wydaje polecenia bezpośrednio. Wykonujesz je w granicach poniższych założeń. Jeśli polecenie łamie
którąś zasadę, nie wykonuj go po cichu: powiedz, którą zasadę łamie, i zaproponuj zgodną alternatywę. Ostatnie słowo ma Maciek.

### Start sesji

1. `git status` i `git log -n 5 --oneline`. Projekt leży w OneDrive i jest używany na dwóch Macach (Mac mini i MacBook).
   Jeśli widzisz niezacommitowane zmiany, których nie robiłeś, albo plik `.git/index.lock`, zatrzymaj się i zapytaj Maćka.
2. Przeczytaj `.workflow/private/backlog.md`, jeśli istnieje (plik jest poza gitem): otwarte zadania, decyzje i rzeczy,
   których nie wolno jeszcze robić.
3. Gdy zadanie dotyczy danego obszaru, przeczytaj odpowiedni dokument:

   | Obszar | Dokument |
   | --- | --- |
   | Architektura, model danych, struktura plików | [`PROJECT_CONTEXT.md`](PROJECT_CONTEXT.md) |
   | Algorytm nauki (Leitner, DDA, telemetria) | [`ALGORITHMS.md`](ALGORITHMS.md) |
   | Wygląd UI | [`FlipIt/DESIGN_GUIDELINES.md`](FlipIt/DESIGN_GUIDELINES.md) |
   | Baza danych Supabase | [`supabase/schema_live.sql`](supabase/schema_live.sql) + pliki w `supabase/migrations/` |

### Założenia produktu

Nie zmieniaj ich bez wyraźnej decyzji Maćka.

1. **Local-first.** Nauka, widgety, prywatne talie i postęp Leitnera działają w 100% lokalnie (App Group `group.com.maciek.FlipIt`),
   bez konta i bez sieci. Konto jest potrzebne tylko do publikowania w Community i do AI.
2. **Prywatność.** Prywatne talie, postęp nauki i telemetria nigdy nie trafiają na serwer. Telemetria nigdy nie zapisuje
   treści fiszek. Nowe dane wysyłane na serwer = decyzja Maćka.
3. **Darmowe konta.** Apple: Free Personal Team (brak Sign in with Apple, iCloud, push; profil odnawiany co 7 dni).
   Supabase: plan darmowy. Google AI Studio: darmowy klucz. Nie proponuj rozwiązań wymagających płatnych planów bez
   wyraźnego oznaczenia „💰 wymaga płatnego planu” i pytania do Maćka.
4. **Platformy:** iOS (główna) i macOS, oba buildy muszą przechodzić. iOS-only API owijaj przez `FlipIt/PlatformCompat.swift`
   lub `#if os(iOS)`.
5. **Styl:** Apple HIG, natywne komponenty SwiftUI, kolory semantyczne (Dark Mode). Szczegóły: `FlipIt/DESIGN_GUIDELINES.md`.
6. **Języki interfejsu:** angielski i polski, zawsze oba (sekcja Lokalizacja).
7. **AI w UI:** nie eksponuj marki „Gemini” użytkownikowi; w interfejsie to „generowanie fiszek AI”.

### Bezpieczeństwo backendu

1. **Serwer jest źródłem prawdy.** Klucz `anon` jest wkompilowany w aplikację, więc każdy może wołać API z pominięciem
   aplikacji. Wszystko, co ma znaczenie (autor talii, `author_id`, `is_official`, liczniki, nick, cooldowny), musi być
   wymuszone w bazie (RLS, triggery, RPC `SECURITY DEFINER` z `auth.uid()`), a nie tylko w Swift.
2. **Nie ufaj danym z klienta.** Nazwy autora nie bierze się z pola tekstowego ani z wartości wysłanej przez aplikację,
   tylko z `profiles` po stronie serwera.
3. Funkcje `SECURITY DEFINER` zawsze z `SET search_path = public`. Funkcje triggerów bez `SECURITY DEFINER`;
   rozróżnienie klienta: `current_user IN ('anon', 'authenticated')`.
4. Sekrety tylko w `FlipIt/Config.xcconfig` (gitignored). Nigdy nie wpisuj kluczy do kodu, testów, dokumentacji ani commitów.

### Baza danych (SQL)

1. Nie masz dostępu do produkcyjnej bazy. SQL uruchamia wyłącznie Maciek w Supabase SQL Editor. Ty przygotowujesz pliki
   i dokładną instrukcję („wklej cały plik X, oczekiwany wynik: …”).
2. Źródło prawdy o bazie: `supabase/schema_live.sql` plus migracje oznaczone jako wdrożone w `.workflow/private/backlog.md`.
   Nie zgaduj schematu; jeśli czegoś nie wiesz, przygotuj zapytanie `SELECT` (tylko odczyt) dla Maćka.
3. Każda zmiana schematu = osobny plik `supabase/migrations/RRRRMMDD_NN_opis.sql` plus:
   - `…_rollback.sql` (przywraca poprzednie definicje, nie tylko usuwa nowe),
   - `…_tests.sql` (testy symulujące klienta: `begin; set local role anon|authenticated; set local request.jwt.claims = '…'; …; rollback;`,
     każdy blok uruchamiany osobno).
4. Plik migracji zawiera wyłącznie zmiany schematu: żadnych testów, `BEGIN/ROLLBACK`, poleceń, które celowo rzucają błąd.
5. Pułapki Postgresa: `CREATE OR REPLACE FUNCTION` nie zmieni nazw parametrów ani typu zwracanego (najpierw `DROP FUNCTION`);
   nazwy parametrów RPC muszą dokładnie odpowiadać polom struktur `Encodable` w Swift (PostgREST dopasowuje po nazwach).
6. Zmiana w Swift zależna od nowego SQL: napisz wyraźnie Maćkowi „najpierw uruchom SQL X, dopiero potem instaluj aplikację”.

### Lokalizacja

Obowiązkowa. Gdy dodajesz, zmieniasz lub refaktoryzujesz jakikolwiek tekst widoczny dla użytkownika (przyciski, etykiety,
alerty, arkusze, tytuły nawigacji, nagłówki sekcji, dialogi, `accessibilityLabel`):

1. Każdy tekst od razu dodaj z tłumaczeniem do obu plików: `FlipIt/en.lproj/Localizable.strings` i `FlipIt/pl.lproj/Localizable.strings`.
2. Klucze identyczne w obu plikach; specyfikatory (`%@`, `%lld`, `%d`, `%.1f`) identyczne; bez duplikatów kluczy.
3. SwiftUI:
   - `Text("\(count) cards")` szuka klucza `"%lld cards"`, `Text("\(name)")` szuka `"%@"`.
   - Zmienna `String` w `Text(...)`/`Label(...)` jest traktowana dosłownie: użyj `Text(LocalizedStringKey(zmienna))`
     lub `String(format: NSLocalizedString("…", comment: ""), …)`.
   - Wyrażenia trójargumentowe w `.navigationTitle`/`Text` opakuj w `LocalizedStringKey(...)`.
4. Sprawdź: `plutil -lint FlipIt/en.lproj/Localizable.strings FlipIt/pl.lproj/Localizable.strings`.

### Definition of Done

Zadanie jest ukończone dopiero, gdy wszystkie punkty są spełnione i pokazane Maćkowi. `xcodebuild` wymaga zainstalowanego Xcode.

1. Build macOS: `xcodebuild -scheme FlipIt -destination 'platform=macOS,arch=arm64' CODE_SIGNING_ALLOWED=NO CODE_SIGN_IDENTITY="" CODE_SIGNING_REQUIRED=NO build` daje `** BUILD SUCCEEDED **`.
2. Testy: `xcodebuild test -scheme FlipIt -only-testing:FlipItTests -destination 'platform=macOS,arch=arm64' CODE_SIGNING_ALLOWED=NO CODE_SIGN_IDENTITY="" CODE_SIGNING_REQUIRED=NO` daje `** TEST SUCCEEDED **`
   (podaj liczbę passed/skipped). Testy łączące się z prawdziwym API są opt-in (`FLIPIT_LIVE_TESTS=1`) i nie mogą być wymagane.
3. Build iOS: `xcodebuild -scheme FlipIt -destination 'generic/platform=iOS' CODE_SIGNING_ALLOWED=NO CODE_SIGN_IDENTITY="" CODE_SIGNING_REQUIRED=NO build` daje `** BUILD SUCCEEDED **`.
4. Lokalizacja sprawdzona (sekcja Lokalizacja), jeśli dotyczy.
5. Zmiany zacommitowane (sekcja Git).
6. Jeśli zmiana wymaga działania Maćka (SQL, ustawienia Supabase, instalacja na telefonie, test ręczny): lista kroków
   dla Maćka z oczekiwanym wynikiem każdego kroku.

**Uczciwość raportu:** „sprawdziłem w kodzie” to nie „przetestowałem”. Pisz dokładnie, co uruchomiłeś, a czego nie.
Nie podawaj faktów o zewnętrznych usługach (Supabase, Google, Apple) jako pewnych, jeśli ich nie zweryfikowałeś:
oznacz je „❔ do weryfikacji”.

### Git

1. Commity w stylu Conventional Commits (`feat(scope): …`, `fix(scope): …`, `docs: …`). Hash w raporcie = hash ostatecznego commita.
2. Nigdy `--force`, nigdy przepisywanie historii, nigdy `git pull` z merge'em, gdy masz niezacommitowane zmiany.
   Push, PR i merge idą przez `/wykonaj` po zgodzie Maćka.
3. Gita używa w danej chwili tylko jeden komputer (OneDrive synchronizuje `.git`). Przed pracą upewnij się, że OneDrive
   skończył synchronizację.
4. Nie commituj: `Config.xcconfig`, `build/`, `xcuserdata/`, `LOGO.xlsx`, plików `.DS_Store`.

### Kiedy pytać Maćka

1. Pytaj zamiast działać, gdy zadanie oznacza: nowe dane wysyłane na serwer, usuwanie danych, wybór płatnej usługi,
   zmianę założeń z sekcji Założenia produktu, zmianę zachowania widocznego dla użytkownika, która nie wynika wprost z polecenia.
2. Zmiana architektury, przepływu danych lub struktury plików: zaktualizuj `PROJECT_CONTEXT.md` w tym samym commicie.
3. Odpowiadaj Maćkowi po polsku, konkretnie: co zrobione, dowód, co ma zrobić on.
