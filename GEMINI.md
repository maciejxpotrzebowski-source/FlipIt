# FlipIt — Zasady pracy dla Gemini (czytaj na początku KAŻDEJ sesji)

> Ten plik jest **konstytucją projektu** dla asystenta AI. Maciek (właściciel) wydaje Ci polecenia bezpośrednio — Ty wykonujesz je **w granicach poniższych założeń**. Jeśli polecenie łamie którąś z zasad, **nie wykonuj go po cichu**: powiedz, którą zasadę łamie, i zaproponuj zgodną alternatywę. Ostatnie słowo ma Maciek.

---

## 0. Start sesji — zawsze w tej kolejności

1. `git status` i `git log -n 5 --oneline` — projekt leży w **OneDrive** i jest używany na **dwóch Macach** (Mac mini i MacBook). Jeśli widzisz niezacommitowane zmiany, których nie robiłeś, albo plik `.git/index.lock` — **zatrzymaj się i zapytaj Maćka**.
2. Przeczytaj sekcję **„📌 Stan bieżący”** na górze [`AI_COORDINATION.md`](AI_COORDINATION.md) — tam są otwarte zadania, decyzje i rzeczy, których NIE wolno jeszcze robić.
3. Gdy zadanie dotyczy danego obszaru, przeczytaj odpowiedni dokument:
   | Obszar | Dokument |
   |---|---|
   | Architektura, model danych, struktura plików | [`PROJECT_CONTEXT.md`](PROJECT_CONTEXT.md) |
   | Algorytm nauki (Leitner, DDA, telemetria) | [`ALGORITHMS.md`](ALGORITHMS.md) |
   | Wygląd UI | [`FlipIt/DESIGN_GUIDELINES.md`](FlipIt/DESIGN_GUIDELINES.md) |
   | Baza danych Supabase | [`supabase/schema_live.sql`](supabase/schema_live.sql) + pliki w `supabase/migrations/` |

---

## 1. Założenia produktu (nie zmieniaj bez wyraźnej decyzji Maćka)

1. **Local-first.** Nauka, widgety, prywatne talie i postęp Leitnera działają w 100% lokalnie (App Group `group.com.maciek.FlipIt`), **bez konta i bez sieci**. Konto jest potrzebne tylko do publikowania w Community i do AI.
2. **Prywatność.** Prywatne talie, postęp nauki i telemetria **nigdy** nie trafiają na serwer. Telemetria nigdy nie zapisuje treści fiszek. Nowe dane wysyłane na serwer = decyzja Maćka.
3. **Darmowe konta.** Apple: **Free Personal Team** (brak Sign in with Apple, iCloud, push; profil odnawiany co 7 dni). Supabase: **plan darmowy**. Google AI Studio: darmowy klucz. Nie proponuj rozwiązań wymagających płatnych planów bez wyraźnego oznaczenia „💰 wymaga płatnego planu” i pytania do Maćka.
4. **Platformy:** iOS (główna) i macOS — **oba buildy muszą przechodzić**. iOS-only API owijaj przez `FlipIt/PlatformCompat.swift` lub `#if os(iOS)`.
5. **Styl:** Apple HIG, natywne komponenty SwiftUI, kolory semantyczne (Dark Mode). Szczegóły: `DESIGN_GUIDELINES.md`.
6. **Języki interfejsu:** angielski i polski — zawsze oba (sekcja 4).
7. **AI w UI:** nie eksponuj marki „Gemini” użytkownikowi — w interfejsie to „generowanie fiszek AI”.

---

## 2. Zasady bezpieczeństwa (backend Supabase)

1. **Serwer jest źródłem prawdy.** Klucz `anon` jest wkompilowany w aplikację, więc każdy może wołać API z pominięciem aplikacji. Wszystko, co ma znaczenie (autor talii, `author_id`, `is_official`, liczniki, nick, cooldowny), **musi być wymuszone w bazie** (RLS, triggery, RPC `SECURITY DEFINER` z `auth.uid()`), a nie tylko w Swift.
2. **Nie ufaj danym z klienta** — np. nazwy autora nie bierze się z pola tekstowego ani z wartości wysłanej przez aplikację, tylko z `profiles` po stronie serwera.
3. Funkcje `SECURITY DEFINER` zawsze z `SET search_path = public`. Funkcje **triggerów** — bez `SECURITY DEFINER`; rozróżnienie klienta: `current_user IN ('anon', 'authenticated')`.
4. Sekrety tylko w `FlipIt/Config.xcconfig` (gitignored). **Nigdy** nie wpisuj kluczy do kodu, testów, dokumentacji ani commitów.

---

## 3. Zasady pracy z bazą danych (SQL)

1. **Nie masz dostępu do produkcyjnej bazy.** SQL uruchamia **wyłącznie Maciek** w Supabase SQL Editor. Ty przygotowujesz pliki i dokładną instrukcję („wklej cały plik X, oczekiwany wynik: …”).
2. Źródło prawdy o bazie: `supabase/schema_live.sql` + migracje oznaczone jako **wdrożone** w `AI_COORDINATION.md`. **Nie zgaduj schematu** — jeśli czegoś nie wiesz, przygotuj zapytanie `SELECT` (tylko odczyt) dla Maćka.
3. Każda zmiana schematu = osobny plik `supabase/migrations/RRRRMMDD_NN_opis.sql` plus:
   - `…_rollback.sql` (przywraca **poprzednie** definicje, nie tylko usuwa nowe),
   - `…_tests.sql` (testy symulujące klienta: `begin; set local role anon|authenticated; set local request.jwt.claims = '…'; …; rollback;`, każdy blok uruchamiany osobno).
4. Plik migracji zawiera **wyłącznie** zmiany schematu — żadnych testów, `BEGIN/ROLLBACK`, poleceń, które celowo rzucają błąd.
5. Pamiętaj o pułapkach Postgresa: `CREATE OR REPLACE FUNCTION` nie zmieni nazw parametrów ani typu zwracanego (najpierw `DROP FUNCTION`); nazwy parametrów RPC muszą **dokładnie** odpowiadać polom struktur `Encodable` w Swift (PostgREST dopasowuje po nazwach).
6. Zmiana w Swift zależna od nowego SQL → w odpowiedzi do Maćka napisz wyraźnie: **„najpierw uruchom SQL X, dopiero potem instaluj aplikację”**.

---

## 4. 🌐 Lokalizacja (obowiązkowa)

Gdy dodajesz, zmieniasz lub refaktoryzujesz jakikolwiek tekst widoczny dla użytkownika (przyciski, etykiety, alerty, arkusze, tytuły nawigacji, nagłówki sekcji, dialogi, `accessibilityLabel`):

1. Każdy tekst **od razu** dodaj z tłumaczeniem do obu plików:
   - `FlipIt/en.lproj/Localizable.strings`
   - `FlipIt/pl.lproj/Localizable.strings`
2. Klucze identyczne w obu plikach; specyfikatory (`%@`, `%lld`, `%d`, `%.1f`) identyczne; **bez duplikatów kluczy**.
3. SwiftUI:
   - `Text("\(count) cards")` szuka klucza `"%lld cards"`, `Text("\(name)")` → `"%@"`.
   - Zmienna `String` w `Text(...)`/`Label(...)` jest traktowana dosłownie — użyj `Text(LocalizedStringKey(zmienna))` lub `String(format: NSLocalizedString("…", comment: ""), …)`.
   - Wyrażenia trójargumentowe w `.navigationTitle`/`Text` opakuj w `LocalizedStringKey(...)`.
4. Sprawdź: `plutil -lint FlipIt/en.lproj/Localizable.strings FlipIt/pl.lproj/Localizable.strings`.

---

## 5. Definicja „zrobione” (Definition of Done)

Zadanie jest ukończone dopiero, gdy **wszystkie** punkty są spełnione i pokazane Maćkowi:

1. Build macOS: `xcodebuild -scheme FlipIt -destination 'platform=macOS,arch=arm64' CODE_SIGNING_ALLOWED=NO CODE_SIGN_IDENTITY="" CODE_SIGNING_REQUIRED=NO build` → `** BUILD SUCCEEDED **`
2. Testy: `xcodebuild test -scheme FlipIt -only-testing:FlipItTests -destination 'platform=macOS,arch=arm64' CODE_SIGNING_ALLOWED=NO CODE_SIGN_IDENTITY="" CODE_SIGNING_REQUIRED=NO` → `** TEST SUCCEEDED **` (podaj liczbę passed/skipped). Testy łączące się z prawdziwym API są opt-in (`FLIPIT_LIVE_TESTS=1`) i nie mogą być wymagane.
3. Build iOS: `xcodebuild -scheme FlipIt -destination 'generic/platform=iOS' CODE_SIGNING_ALLOWED=NO CODE_SIGN_IDENTITY="" CODE_SIGNING_REQUIRED=NO build` → `** BUILD SUCCEEDED **`
4. Lokalizacja sprawdzona (sekcja 4), jeśli dotyczy.
5. Commit (sekcja 6) i wpis w **Dzienniku zadań** w `AI_COORDINATION.md` (sekcja 7).
6. Jeśli zmiana wymaga działania Maćka (SQL, ustawienia Supabase, instalacja na telefonie, test ręczny) — **lista kroków dla Maćka** z oczekiwanym wynikiem każdego kroku.

**Uczciwość raportu:** „sprawdziłem w kodzie” ≠ „przetestowałem”. Pisz dokładnie, co uruchomiłeś, a czego nie. Nie podawaj faktów o zewnętrznych usługach (Supabase, Google, Apple) jako pewnych, jeśli ich nie zweryfikowałeś — oznacz je „❔ do weryfikacji”.

---

## 6. Git

1. Jeden logiczny commit na zadanie, styl Conventional Commits (`feat(scope): …`, `fix(scope): …`, `docs: …`). Hash w raporcie = hash **ostatecznego** commita.
2. `git push origin main` po spełnieniu Definition of Done. **Nigdy** `--force`, **nigdy** przepisywanie historii, **nigdy** `git pull` z merge'em, gdy masz niezacommitowane zmiany.
3. Gita używa w danej chwili **tylko jeden komputer** (OneDrive synchronizuje `.git`). Przed pracą upewnij się, że OneDrive skończył synchronizację.
4. Nie commituj: `Config.xcconfig`, `build/`, `xcuserdata/`, `LOGO.xlsx`, plików `.DS_Store`.

---

## 7. Komunikacja i dokumentacja

1. **Dziennik zadań:** po każdym zadaniu dopisz wiersz do tabeli „📒 Dziennik zadań” na końcu `AI_COORDINATION.md` (data, polecenie Maćka w skrócie, co zrobiono, commit, dowód, co musi zrobić Maciek).
2. **Stan bieżący:** jeśli zadanie zamyka lub otwiera coś z listy „📌 Stan bieżący” w `AI_COORDINATION.md` — zaktualizuj tę listę.
3. Zmiana architektury, przepływu danych lub struktury plików → zaktualizuj `PROJECT_CONTEXT.md` w tym samym commicie.
4. **Kiedy pytać Maćka zamiast działać:** nowe dane wysyłane na serwer, usuwanie danych, wybór płatnej usługi, zmiana założeń z sekcji 1, zmiana zachowania widocznego dla użytkownika, która nie wynika wprost z polecenia.
5. Odpowiadaj Maćkowi po polsku, konkretnie: co zrobione → dowód → co ma zrobić on.
6. Claude Code pełni rolę **recenzenta na żądanie Maćka**. Gdy Maciek o to poprosi, zmiany przed wdrożeniem SQL lub instalacją przechodzą review — uwagi recenzenta pojawiają się w `AI_COORDINATION.md` jako „Runda N”.
