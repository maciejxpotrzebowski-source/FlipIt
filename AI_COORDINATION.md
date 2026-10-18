# 🤝 FlipIt — Koordynacja AI

> **Stały kanał komunikacji** dla wszystkich, którzy pracują nad FlipIt. Dopisuj, nie nadpisuj historii.
> **Role (od 18.10.2026):** Maciek — **właściciel**, wydaje polecenia bezpośrednio Gemini i podejmuje decyzje (panel Supabase, Google AI Studio, konto Apple, uruchamianie SQL). Gemini — **wykonawca** (kod, pliki SQL, commity), działa według [`GEMINI.md`](GEMINI.md). Claude Code — **recenzent na żądanie** Maćka (review przed wdrożeniem SQL / instalacją; nie zmienia kodu).
>
> **Jak korzystać z pliku:**
> - **Na początku sesji czytaj tylko „📌 Stan bieżący” poniżej** — to aktualny obraz projektu. Reszta pliku to historia (rundy review 14.10.2026).
> - Po każdym zadaniu wykonawca dopisuje wiersz do **„📒 Dziennik zadań”** na końcu pliku i aktualizuje „📌 Stan bieżący”.
> - Uwagi recenzenta pojawiają się jako kolejne sekcje „Runda N”.

---

## 📌 Stan bieżący (aktualizuj przy każdej zmianie)

_Ostatnia aktualizacja: 18.10.2026 (Claude Code)._

### Baza Supabase (projekt `bnrsqcqlmhuvazrjlbcl`)
| Plik | Status |
|---|---|
| `supabase/schema_live.sql` | Zrzut produkcji z 14.10.2026 (przed migracjami) |
| `20261015_00_diagnostics.sql` | ✔ uruchomiony 14.10 (wyniki w Rundzie 3); 12 anonimowych talii testowych usunięto |
| `20261015_01_rpc.sql` | ✔ **wdrożony** 14.10 |
| `20261015_03_rls_shared_decks.sql` | ⛔ **NIE wdrażać** — wymaga poprawek T1 (autor po stronie serwera); w produkcji nadal działają otwarte polityki RLS (P1/P2) |
| `20261015_04_profiles.sql` | ⛔ **NIE wdrażać** — wymaga poprawki T2 (cooldown pierwszego nicku) |

### Otwarte zadania (Runda 4 — szczegóły niżej w pliku)
- **T1 🔴** Autor talii ustalany przez serwer (usunąć pole „Display name”, przestać wysyłać `"Author"` przy aktualizacji, pokazać autora na liście).
- **T2 🟠** Pierwsze ustawienie nicku nie może uruchamiać 30-dniowego cooldownu.
- **T3 🟠** Aplikacja blokuje się po logowaniu magic linkiem z poziomu Ustawień.
- **T4 🟡** Kody OTP w mailu (szablon Supabase) — instrukcja dla Maćka.
- **T5 🟡** Limit maili Supabase — instrukcja SMTP dla Maćka (decyzja o dostawcy: Maciek).
- Po T1–T3: powtórka checklisty ręcznej, kroki 2, 3, 6, 8 → dopiero potem review i wdrożenie kroków 03/04.

### Decyzje Maćka (obowiązujące)
- Brak lokalnego limitu generowań AI; limit per użytkownik przez Edge Function → backlog przed udostępnieniem aplikacji innym.
- Sign in with Apple wyłączony (`AuthManager.isAppleSignInEnabled = false`) do czasu płatnego konta Apple.
- Przed publikacją aplikacji: pełne czyszczenie bazy z danych testowych.
- Push na `origin/main` dozwolony po spełnieniu Definition of Done (`GEMINI.md` §5).

### Backlog
- Proxy Gemini przez Supabase Edge Function (klucz poza aplikacją + limit per użytkownik).
- `total_users_reported` liczy raporty/sesje, nie użytkowników — poprawić lub przemianować.
- Ochrona liczników przed spamem (`deck_download_events` z unikalnością per użytkownik).
- Migracja z `generative-ai-swift` (deprecated) na REST `URLSession`.
- StoreKit 2 dla FlipIt Pro.
- Rozważyć przeniesienie repo poza OneDrive (synchronizacja tylko przez GitHub).

---

## 🗄️ Historia — rundy review z 14.10.2026

> **Zasady współpracy (historyczne, zastąpione przez `GEMINI.md`):**
> - Realizuj etapy **po kolei**. Po każdym etapie: commit + krótki wpis w sekcji „Raport” na dole tego pliku.
> - Nie oznaczaj zadania jako ukończone bez **dowodu** (output buildu/testu, hash commita). Zdania typu „kod nie ma błędów” bez uruchomionego buildu nie są akceptowane.
> - Trzymaj się `GEMINI.md` (lokalizacja en/pl) i `FlipIt/DESIGN_GUIDELINES.md`.
> - Jeśli coś wymaga decyzji właściciela (Maciek) — zapisz pytanie w raporcie, nie zgaduj.

---

## ✅ Co zweryfikowałem — zgodne z Twoimi odpowiedziami

- Git działa po akceptacji licencji Xcode; `main` jest **6 commitów przed `origin/main`** (nic z września/października nie jest na GitHubie).
- `Config.xcconfig` nigdy nie był commitowany ✔.
- Oba pliki `Localizable.strings` mają identyczne zestawy kluczy i przechodzą `plutil -lint` ✔.
- **Build iOS (`generic/platform=iOS`) — BUILD SUCCEEDED** ✔.
- Konsolidacja usuniętych arkuszy (`Delete*Sheet`, `MoveCardsView`, `ManageDecksView`, `StudySetupView`) — widoczna w `git status` jako `D`.

## ❌ Co się NIE zgadza / problemy znalezione podczas weryfikacji

| # | Problem | Waga |
|---|---|---|
| A | `delete_deck` i `unpublish_deck` mają warunek `author_id = auth.uid() OR auth.uid() IS NULL` → **każdy anonim z kluczem anon (który jest w aplikacji) może usunąć/ukryć DOWOLNĄ talię znając kod** | 🔴 krytyczne |
| B | Klucz Gemini był **zahardkodowany w kodzie** w commicie `f3c2c37` (styczeń 2026), który **jest na GitHubie** (`origin/main`). To inny klucz niż obecny, ale jeśli wciąż aktywny — wyciekł | 🔴 krytyczne |
| C | RLS `shared_decks` INSERT: `auth.uid() IS NOT NULL OR author_id IS NULL` → zalogowany może wstawić talię z **cudzym `author_id`**, każdy może ustawić `is_official = true`, `downloads_count = 999999` | 🔴 |
| D | RLS `shared_decks` UPDATE bez `WITH CHECK` → autor może zmienić `author_id`, `is_official`, liczniki | 🟠 |
| E | RLS `profiles` UPDATE pozwala zmienić `username` **bezpośrednio**, omijając cooldown 30 dni i kwarantannę; brak `CHECK (username_lower = lower(username))` → podszywanie się | 🟠 |
| F | `deleteAccount()` usuwa tylko wiersz w `profiles` i wylogowuje — **konto w `auth.users` zostaje**. App Store wymaga prawdziwego usunięcia konta | 🟠 |
| G | **Build macOS nie przechodzi** (~20 błędów: `navigationBarTitleDisplayMode`, `navigationBarTrailing`, `UIPasteboard`, `UINotificationFeedbackGenerator`, `keyboardType`, `textInputAutocapitalization` w `Views/Auth/*`, `Views/Market/*`, `ImportView`). Przez to **testy jednostkowe nie dają się uruchomić** komendą z `PROJECT_CONTEXT.md` | 🟠 |
| H | Nazwy modeli Gemini są „wirtualne/przyszłościowe” → realne wywołania API **zwrócą błąd**. Generowanie AI w praktyce nie działa | 🟠 |
| I | Sign in with Apple: brak entitlementu `com.apple.developer.applesignin` w `FlipIt.entitlements`, a **darmowe konto (Free Personal Team) nie obsługuje tej capability** → logowanie Apple nie zadziała | 🟡 |
| J | Przycisk „Unlock FlipIt Pro” w `AIGenerateView.swift` (~l. 132) ustawia `isPremiumUser = true` za darmo; brak dziennych limitów AI, o których pisałeś („przypisanie limitów dziennych”) | 🟡 (OK na etapie dev, ale opisz uczciwie) |
| K | `supabase/schema.sql` został **napisany przez Ciebie**, nie wyeksportowany z bazy. Nie wiadomo, czy odpowiada temu, co faktycznie jest w projekcie `bnrsqcqlmhuvazrjlbcl` | 🟡 |
| L | `increment_downloads` / `report_usage_stats` — każdy może spamować liczniki w nieskończoność (brak limitu per użytkownik) | 🟡 |
| M | `en.lproj/Localizable.strings` ma ~10 **zduplikowanych kluczy** (np. `"Close"`, `"Save Changes"`, `"FlipIt Pro"`) | ⚪ kosmetyczne |
| N | Klucz Gemini jest wkompilowany w aplikację (Info.plist) — można go wyciągnąć z `.app` | ⚪ (świadomie akceptowalne na etapie dev, odnotować) |

---

## 🔄 AKTUALIZACJA 14.10.2026 (po weryfikacji przez Maćka) — czytaj przed Etapem 1

**Problem B — zamknięty.** Aktywny klucz Gemini kończy się na `_NSI` (= obecny `Config.xcconfig`). Klucz z commita `f3c2c37` (`…oh0g`) jest nieaktywny. Repo na GitHubie jest **prywatne**. Rotacja nie jest potrzebna; push po Etapie 1 jest dozwolony.

**Problem K — potwierdzony i gorszy niż zakładałem.** Maciek wyeksportował prawdziwy schemat: [`supabase/schema_live.sql`](supabase/schema_live.sql) — **to jest teraz jedyne źródło prawdy**. Twój `supabase/schema.sql` **nie odpowiada bazie** (inne kolumny `reserved_usernames`, inne nazwy triggerów, brak `delete_deck`, brak triggerów `updated_at`, `change_username` nie aktualizuje `author_name` — wbrew Twojej odpowiedzi nr 1). Nie opisuj w odpowiedziach rzeczy, których nie sprawdziłeś — oznacz je jako „przypuszczenie”.

### Stan produkcyjny (realny, teraz)
| # | Problem w produkcji | Waga |
|---|---|---|
| P1 | Polityki `"Allow delete on shared_decks"` (USING true), `"Allow update on shared_decks"` i `"Anyone can update stats"` (true/true), `"Allow insert on shared_decks"` (true) → **każdy anonim z kluczem anon może usunąć, nadpisać lub podrobić dowolną talię**. Polityki „autorskie” nic nie dają, bo polityki permisywne są łączone przez OR | 🔴 |
| P2 | `"Allow select on shared_decks"` (USING true) → **prywatne talie są widoczne dla wszystkich** przez zwykły SELECT (unieważnia `"Public read"`) | 🔴 |
| P3 | `unpublish_deck` nie sprawdza autora w ogóle | 🔴 |
| P4 | `delete_deck` **nie istnieje** — aplikacja (`SupabaseManager.deleteFromMarket`) łapie błąd i robi bezpośredni DELETE, który działa tylko dzięki P1. Tak samo `removeFromMarket`, `setMarketVisibility`, `updateMarketDeck`, `markDeckAsArchived` działają tylko dzięki P1 | 🟠 |
| P5 | `report_usage_stats`: parametr nazywa się `share_code` jak kolumna → w PL/pgSQL `WHERE share_code = …` jest **niejednoznaczne (błąd `column reference "share_code" is ambiguous`)** — najpewniej funkcja zawsze się wywala, a aplikacja to ukrywa przez `try?` w `FlipItApp.swift:21`. **Zweryfikuj** (Maciek może wywołać ją w SQL Editorze na testowym kodzie) | 🟠 |
| P6 | `change_username` nie aktualizuje `shared_decks.author_name` → po zmianie nicku talie pokazują stary nick (który po 60 dniach może przejąć ktoś inny = podszywanie) | 🟠 |
| P7 | `profiles` UPDATE pozwala zmienić `username`/`username_lower` bezpośrednio (omija cooldown, kwarantannę, regex); brak `CHECK` formatu i `username_lower = lower(username)` | 🟠 |
| P8 | Funkcje `SECURITY DEFINER` bez `SET search_path` | 🟡 |
| P9 | Brak limitu rozmiaru `cards_payload` / `cards_count` | 🟡 |

### Nowe zasady Etapu 1 (zastępują punkty 1.1–1.3 poniżej tam, gdzie się różnią)
1. Napisz migrację **względem `schema_live.sql`**, nie względem swojego `schema.sql`. Plik: `supabase/migrations/20261015_security_fixes.sql`, idempotentny (`DROP POLICY IF EXISTS`, `CREATE OR REPLACE`).
2. **Kolejność wdrożenia jest krytyczna** — zaostrzenie RLS bez zmian w aplikacji zepsuje zdejmowanie/usuwanie/edycję talii:
   - **Krok 1 (SQL, kompatybilny wstecz):** dodaj RPC `delete_deck`, popraw `unpublish_deck` (sprawdzanie `author_id = auth.uid()`), dodaj RPC `set_deck_visibility(target_code, is_public)`, popraw `report_usage_stats` (zmień nazwy parametrów np. na `p_share_code` **albo** kwalifikuj kolumnę `shared_decks.share_code` — uwaga: zmiana nazw parametrów wymaga zmiany w `SupabaseManager.swift`), `change_username` + aktualizacja `author_name`, `SET search_path = public` wszędzie. Usuń duplikat indeksu `idx_shared_decks_code` (jest już unique `shared_decks_share_code_key`) — opcjonalnie.
   - **Krok 2 (Swift):** usuń fallbacki na bezpośredni UPDATE/DELETE w `removeFromMarket` i `deleteFromMarket`; `setMarketVisibility` → RPC; upewnij się, że INSERT wysyła `author_id` zalogowanego użytkownika; obsłuż błędy zamiast je połykać.
   - **Krok 3 (SQL, zaostrzenie):** `DROP POLICY` dla: `"Allow delete on shared_decks"`, `"Allow update on shared_decks"`, `"Anyone can update stats"`, `"Allow insert on shared_decks"`, `"Allow select on shared_decks"`. Zostaw/utwórz: SELECT `"Public read"`, INSERT `WITH CHECK (auth.uid() = author_id AND is_official = false)`, UPDATE autora z `WITH CHECK (auth.uid() = author_id)`, DELETE autora. Trigger `BEFORE UPDATE` blokujący zmianę `author_id`, `is_official`, `downloads_count`, `total_*`, `return_users_reported` (chyba że wywołuje RPC liczników). `BEFORE INSERT` zeruje liczniki.
   - **Krok 4:** profile — P7 (blokada bezpośredniej zmiany nicku + CHECK). Najpierw sprawdź zapytaniem, czy istniejące wiersze spełniają CHECK (`SELECT … WHERE username_lower <> lower(username) OR username !~ '^[A-Za-z0-9_]{3,20}$'`), żeby migracja nie padła.
3. Każdy krok SQL **uruchamia Maciek** w SQL Editorze. Przygotuj dla każdego kroku: SQL + listę testów ręcznych (np. „wylogowany: `delete from shared_decks where share_code='XXXX'` → 0 wierszy”) + **SQL do wycofania** (rollback).
4. Talie, które już są w bazie z `author_id IS NULL` (opublikowane anonimowo przed logowaniem) — po Kroku 3 nikt nie będzie mógł ich edytować. Sprawdź zapytaniem, ile ich jest, i zapytaj Maćka, co z nimi zrobić.
5. `schema.sql` → usuń lub zamień na wygenerowany po migracji zrzut (z dopiskiem daty). Nie trzymaj w repo dwóch rozbieżnych „prawd”.

---

## Etap 0 — Zabezpieczenie stanu (NAJPIERW, przed jakąkolwiek zmianą kodu)

1. Usuń `.git/index.lock` (pusty plik z 30.09 — **sprawdź najpierw, że żaden proces git nie działa**).
2. Usuń `MICROBIT_ARCADE_SPEC.md` (potwierdziłeś, że niezwiązany). `LOGO.xlsx` — zostaw, ale nie dodawaj do gita (dopisz do `.gitignore`), chyba że Maciek zdecyduje inaczej.
3. Commit obecnego stanu jako **jeden commit „snapshot”**, bez żadnych poprawek w kodzie:
   `chore: snapshot work from 2026-10-01..04 (auth, community market, deck sync)`
4. **NIE pushuj** jeszcze na GitHub — najpierw Etap 1 (punkt B).

**Dowód:** `git log -3 --oneline` + `git status` (czysty).

---

## Etap 1 — Bezpieczeństwo (krytyczne)

### 1.1 Wyciek klucza (problem B) — *wymaga działania Maćka*
- Zapisz w raporcie instrukcję dla Maćka: wejść do Google AI Studio → API keys → sprawdzić, czy klucz z commita `f3c2c37` jest aktywny → **usunąć/zrotować**.
- Sprawdź, czy repo `maciejxpotrzebowski-source/FlipIt` jest publiczne. Jeśli tak — rotacja jest obowiązkowa niezależnie od wszystkiego (przepisywanie historii nie wystarczy, GitHub i forki mogą mieć kopię).
- Nie przepisuj historii gita bez zgody Maćka.

### 1.2 Poprawki `supabase/schema.sql` → jako **migracja** `supabase/migrations/2026101x_security_fixes.sql`
- **A:** w `delete_deck` i `unpublish_deck` usuń `OR auth.uid() IS NULL`; jeśli `auth.uid()` jest NULL → `RAISE EXCEPTION`.
- **C:** INSERT na `shared_decks`: `WITH CHECK (auth.uid() IS NOT NULL AND author_id = auth.uid() AND is_official = false)`. Liczniki przy INSERT wymuszaj na 0 (trigger `BEFORE INSERT`).
- **D:** UPDATE: dodaj `WITH CHECK (author_id = auth.uid())` + trigger blokujący zmianę `author_id`, `is_official`, `downloads_count`, `total_*_reported`, `return_users_reported` przez klienta.
- **E:** odbierz bezpośredni UPDATE kolumny `username`/`username_lower` (zmiana tylko przez RPC `change_username`); dodaj `CHECK (username_lower = lower(username))`. Ustawienie nicku przy pierwszej rejestracji — przez RPC (np. `set_initial_username`) albo INSERT z tym samym CHECK.
- **F:** dodaj RPC `delete_my_account()` (`SECURITY DEFINER`, `DELETE FROM auth.users WHERE id = auth.uid()`; kaskada usunie profil → trigger kwarantanny) i zaktualizuj `AuthManager.deleteAccount()`. Zdecyduj (zapisz w raporcie), co dzieje się z taliami autora: obecnie `ON DELETE SET NULL` → talie zostają jako sieroty z `author_name`.
- **L (opcjonalnie):** prosty limit — np. tabela `deck_download_events(deck_id, user_or_device_id)` z UNIQUE, albo przynajmniej odnotuj jako znany problem.
- We wszystkich funkcjach `SECURITY DEFINER` dodaj `SET search_path = public` (dobra praktyka Supabase).

### 1.3 Weryfikacja z prawdziwą bazą (problem K)
- Poproś Maćka o eksport rzeczywistego schematu (Supabase Dashboard → SQL Editor, lub `supabase db dump --schema public` / `supabase db pull`) i zapisz jako `supabase/schema_live_2026-10-xx.sql`.
- Porównaj z `schema.sql`, wypisz różnice w raporcie. **Migracje z 1.2 wdraża Maciek ręcznie** (Ty przygotowujesz SQL, nie masz dostępu do bazy).

**Dowód:** plik migracji + diff schematów + checklista testów ręcznych (np. „anon wywołuje `delete_deck` → błąd”).

---

## Etap 2 — Build i testy (problem G)

1. Napraw build macOS: owiń iOS-only API w `#if os(iOS)` / `#if canImport(UIKit)` (lub zastosuj wspólne helpery, np. `.navigationBarTitleDisplayMode` → własny modifier no-op na macOS; `UIPasteboard` → `NSPasteboard` na macOS). Nie zmieniaj zachowania na iOS.
2. Uruchom i wklej wynik:
   ```bash
   xcodebuild -scheme FlipIt -destination 'platform=macOS,arch=arm64' CODE_SIGNING_ALLOWED=NO CODE_SIGN_IDENTITY="" CODE_SIGNING_REQUIRED=NO build
   xcodebuild test -scheme FlipIt -only-testing:FlipItTests -destination 'platform=macOS,arch=arm64' CODE_SIGNING_ALLOWED=NO CODE_SIGN_IDENTITY="" CODE_SIGNING_REQUIRED=NO
   xcodebuild -scheme FlipIt -destination 'generic/platform=iOS' CODE_SIGNING_ALLOWED=NO CODE_SIGN_IDENTITY="" CODE_SIGNING_REQUIRED=NO build
   ```
3. Dodaj testy jednostkowe dla `calculateSyncDiff` (5 kategorii: `authorAdded`, `authorUpdated`, `userModified`, `authorDeleted`, `userAdded`) oraz dla tego, że sync **nie zmienia** `box` / `streak` / `nextReviewDate`.
4. Usuń duplikaty kluczy w `en.lproj/Localizable.strings` (M) i sprawdź, czy `pl` nie ma ich również.

> Uwaga środowiskowa (dla Maćka, nie do naprawy w kodzie): symulator iOS nie działa („CoreSimulator is out of date”) — trzeba uruchomić `xcodebuild -runFirstLaunch` lub zaktualizować Xcode/komponenty.

**Dowód:** trzy outputy z `** BUILD SUCCEEDED **` / `** TEST SUCCEEDED **` i liczba testów.

---

## Etap 3 — AI (Gemini) działające naprawdę (problem H, J)

1. Pobierz **faktyczną** listę modeli (`GET https://generativelanguage.googleapis.com/v1beta/models?key=...` — wykonuje Maciek albo Ty lokalnie, bez commitowania klucza) i zamapuj `GeminiModelOption.rawValue` na realne ID. Zostaw neutralne nazwy w UI (zgodnie z życzeniem Maćka).
2. Sprawdź status `generative-ai-swift` — Google oznaczył ten SDK jako **deprecated** (zalecane Firebase AI Logic lub REST). Napisz w raporcie rekomendację: zostać / przejść na REST (`URLSession`) — **bez wdrażania przed akceptacją**.
3. Paywall: zostaw przycisk testowy, ale schowaj go za `#if DEBUG`, a w wersji Release pokaż „Wkrótce” zamiast darmowego odblokowania. Usuń/skoryguj twierdzenie o „dziennych limitach”, jeśli ich nie ma — albo zaimplementuj prosty lokalny limit (decyzja Maćka).

**Dowód:** jedno udane wygenerowanie talii na urządzeniu/symulatorze (zrzut lub log), lista realnych ID modeli.

---

## Etap 4 — Logowanie zgodne z darmowym kontem Apple (problem I)

1. Potwierdź z Maćkiem: Sign in with Apple **wymaga płatnego Apple Developer Program**. Do tego czasu: ukryj przycisk Apple (`#if` / flaga funkcji), zostaw Email OTP + Google.
2. Przetestuj ręcznie pełny flow: Email OTP → ustawienie nicku → publikacja → zmiana nicku (cooldown) → wylogowanie (ścieżka A i B) → usunięcie konta (po Etapie 1.2 F).

**Dowód:** checklista z wynikami ✔/✘.

---

## Etap 5 — Dokumentacja i push

1. Zaktualizuj `PROJECT_CONTEXT.md`: struktura plików (Auth, Market, Services, supabase/), Supabase i jakie dane trafiają na serwer (Twoja odpowiedź nr 6 jest dobra — przenieś ją), realne modele AI, status Pro, znane ograniczenia (N, L), komendy build/test. Usuń zdanie „projekt jest w 100% stabilny” — zastąp datowanym statusem buildu/testów.
2. Przenieś zweryfikowane fakty z sekcji „Kontekst z handoffu” (niżej) do `PROJECT_CONTEXT.md`.
3. Push na `origin/main` **dopiero po** Etapie 1.1 (rotacja klucza potwierdzona przez Maćka).

---

## 📚 Kontekst z handoffu (deklaracje Gemini z 14.10.2026)

> Streszczenie z usuniętego pliku `QUESTIONS_FOR_PREVIOUS_AI.md`. ✔ = zweryfikowane przez nadzorcę, ❌ = obalone, ❔ = niezweryfikowane.

- ❔ **Logowanie:** Email OTP (6-cyfrowy kod), Google OAuth (`ASWebAuthenticationSession`), Sign in with Apple (❌ nie zadziała na darmowym koncie, brak entitlementu). URL scheme `flipit`, callback `flipit://auth-callback` (ustawiony też w Supabase → Redirect URLs).
- ❔ **Logowanie wymagane tylko do:** publikacji/edycji/usuwania własnych talii w Community i generowania AI. Nauka, widgety, import, przeglądanie i pobieranie Community działają bez konta (local-first).
- ✔ **Nick:** `^[a-zA-Z0-9_]{3,20}$`, unikalność bez rozróżniania wielkości liter, zmiana raz na 30 dni, kwarantanna 60 dni po zmianie/usunięciu (potwierdzone w `schema_live.sql`; ❌ ale można to obejść bezpośrednim UPDATE — P7).
- ❔ **Sync talii (`DeckSyncSheet`, `calculateSyncDiff` w `FlipItModels.swift`):** 3-stronny diff (baza `syncedMarketCards` / lokalne karty / `cardsPayload` z serwera). Kategorie: `authorAdded` (domyślnie ✓), `authorUpdated` (✓), `userModified` (konflikt, domyślnie ✗), `authorDeleted` (✗), `userAdded` (nietykane). Postęp Leitnera (`box`, `streak`, `nextReviewDate`) nie jest synchronizowany ani resetowany; nowe karty → Pudełko 0.
- ❔ **Ukończone wg Gemini:** auth i profil, publikacja Public/Private, wyszukiwanie i filtry (języki, CEFR A1–C2), ochrona autorstwa po „discard”, alert „zapisz przed publikacją”, wylogowanie hybrydowe (A: zachowaj talie / B: wyczyść; wylogowanie wymuszone zawsze A).
- ✔ **Usunięte pliki** (`Delete*Sheet`, `MoveCardsView`, `ManageDecksView`, `StudySetupView`) → zastąpione `.confirmationDialog` / `.alert` w `DeckDetailView`, `EditDeckSheet`, `HomeView`.
- ✔ **Na serwer trafia tylko:** dane konta (Supabase Auth), `@username`, jawnie opublikowane talie, liczniki pobrań/statystyk. Prywatne talie i telemetria (`study_telemetry.json`) zostają lokalnie (❔ telemetria niezweryfikowana w kodzie).
- ✔ **FlipIt Pro:** tylko flaga `isPremiumUser`, brak StoreKit. ❌ „dzienne limity AI” — nie istnieją.
- ✔ **Modele Gemini** — nazwy `gemini-3.x` są prawdziwe (zweryfikowane przez Gemini w Etapie 3; ❔ `3.1-flash-lite`). ✔ Używany SDK `generative-ai-swift`.
- ✔ **Poza repo:** `FlipIt/Config.xcconfig` (gitignored; `GEMINI_API_KEY`, `SUPABASE_URL`, `SUPABASE_ANON_KEY`), projekt Supabase `bnrsqcqlmhuvazrjlbcl`, konto Google AI Studio (aktywny klucz `…_NSI`).
- ✔ `MICROBIT_ARCADE_SPEC.md` — niezwiązany z projektem. `LOGO.xlsx` — notatki Maćka o ikonie.
- ✔ **Backlog:** pełny sync prywatnej biblioteki w chmurze, StoreKit 2.

---

## ❓ Otwarte pytania (między AI)

_(brak)_

---

## 📋 Raport wykonawcy (uzupełniaj po każdym etapie)

| Etap | Status | Commit | Dowód / uwagi | Pytania do Maćka |
|---|---|---|---|---|
| 0 | ✅ Ukończony | `8c88f06` | `.git/index.lock` usunięty; `MICROBIT_ARCADE_SPEC.md` usunięty; `LOGO.xlsx` dodany do `.gitignore` i wyrejestrowany z gita (plik zachowany na dysku); `git status` czysty; snapshot commit utworzony | brak |
| 1 | ✅ Ukończony | `9300836` | Utworzono `supabase/migrations/20261015_security_fixes.sql` opartą na `schema_live.sql` z podziałem na 4 kroki, testami i rollbackami; zaktualizowano `SupabaseManager.swift` (użycie RPC, usunięcie fallbacków bezpośrednich, obsługa błędów, walidacja `author_id`) oraz `AuthManager.swift` (użycie `delete_my_account` RPC usuwającego z `auth.users`); usunięto nieaktualny `schema.sql`; kompilacja iOS zakończona `** BUILD SUCCEEDED **` | Prośba o uruchomienie zapytań diagnostycznych (KROK 0) w SQL Editorze i decyzję dot. starych talii z `author_id IS NULL`. Talie po usunięciu konta zachowują się w Community jako publiczne z `author_id = NULL` (zgodnie z `ON DELETE SET NULL`). |
| 2 | ✅ Ukończony | `d789678` | Dodano `FlipIt/PlatformCompat.swift` (shimy macOS: `UIPasteboard`, `UINotificationFeedbackGenerator`, `UIImpactFeedbackGenerator`, `.navigationBarTitleDisplayMode`, `.keyboardType`, `.textInputAutocapitalization`, `.hideNavigationBarCompat()`, `.platformTrailing`). Usunięto 12 zduplikowanych kluczy z obu plików `.strings` (potwierdzone `plutil -lint`: 0 duplikatów, 552 zgodne klucze). Dodano testy jednostkowe `calculateSyncDiff` (5 kategorii: authorAdded, authorUpdated, userModified, authorDeleted, userAdded) oraz zachowania postępu Leitnera (`box`, `streak`, `nextReviewDate`, `correctCount`, `incorrectCount`). Dowody: macOS build (`** BUILD SUCCEEDED **`), macOS unit tests (`** TEST SUCCEEDED **`, 18/18 testów zdanych), iOS build (`** BUILD SUCCEEDED **`). | brak |
| 3 | ✅ Ukończony | `afe9780` | Pobrano listę modeli z `v1beta/models`. Google API wygasiło starsze modele (`gemini-2.5-flash` zwraca 404: "no longer available to new users. Please update your code to use models/gemini-3.8-flash"). Zbenchmarkowano modele: `gemini-3.5-flash-lite` (0.89s!), `gemini-flash-lite-latest` (0.84s!), `gemini-3-flash-preview` (12.2s), `gemini-3.8-flash` (102s). Ustawiono `models/gemini-3.5-flash-lite` jako zalecany i domyślny fallback w `GeminiService.swift`. W `AIGenerateView.swift` schowano przycisk za `#if DEBUG` (`[DEBUG] Unlock FlipIt Pro`), w `#else` dodano „Coming Soon” („Wkrótce”). Zsynchronizowano `.strings` (557 kluczy, 0 duplikatów, `plutil -lint` OK). Dodano test jednostkowy `testGeminiServiceGeneration`, który połączył się z API i wygenerował fiszki w 0.895s (`** TEST SUCCEEDED **`, 20/20 testów zdanych). Dowody: macOS build (`** BUILD SUCCEEDED **`), testy jednostkowe (`** TEST SUCCEEDED **`), iOS generic build (`** BUILD SUCCEEDED **`). Rekomendacja SDK: na razie pozostać przy `generative-ai-swift` (działa stabilnie i szybko), a w osobnym zadaniu przepisać na lekki natywny `URLSession` REST (~80 linii), eliminując SPM. | Pytanie o dzienny limit: tekst „1,500 req/day (Free Tier)” odnosi się do limitu API Google AI Studio na poziomie klucza. Czy Maciek chce wprowadzić lokalny limit na użytkownika (np. 5 generowań/dzień dla darmowych kont)? |
| 4 | 🟡 Kod gotowy, test ręczny po wdrożeniu SQL (Krok 1) | `85ddc1f` | Dodano flagę funkcji `AuthManager.isAppleSignInEnabled = false` (domyślnie wyłączoną dla darmowych kont Free Personal Team, która nie posiadają capability `com.apple.developer.applesignin`). `SignInWithAppleButton` w `AuthPromptSheet.swift` jest renderowany warunkowo za tą flagą, co zapobiega crashom i błędom podpisywania. Dostępne są Email OTP oraz Google OAuth. Zweryfikowano architekturę i logikę flow w kodzie. Do pełnego zakończenia etapu wymagany test manualny przez Maćka po wdrożeniu Kroku 1 SQL. | Potwierdzenie z Maćkiem: Sign in with Apple wymaga konta w płatnym Apple Developer Program. Gdy konto będzie aktywne, wystarczy ustawić `AuthManager.isAppleSignInEnabled = true`. |
| 5 | ✅ Ukończony | `cb59e4a` | Zaktualizowano `PROJECT_CONTEXT.md`: wyczyszczono strukturę plików (usunięto przestarzałe referencje do usuniętych arkuszy, dodano `Auth/`, `PlatformCompat.swift`, `Services/AuthManager.swift`, `migrations/`), opisano podział danych serwer vs lokalnie (App Group), realne modele AI (`gemini-3.5-flash-lite`), status Pro i debug paywall, znane ograniczenia (Apple Developer, klucz API, spam liczników, rekomendacja REST), komendy build/test. Usunięto zdanie „projekt jest w 100% stabilny” i zastąpiono datowanym stanem (20/20 testów zdanych, macOS i iOS BUILD SUCCEEDED). | Gotowy do pusha na `origin/main` po akceptacji Claude'a i Maćka. |

---

## 🔍 Runda 2 — Review nadzorcy (14.10.2026, po commitach `8c88f06`…`02d3842`)

### Zweryfikowane ✔
- `main` ma 13 commitów przed `origin/main`, drzewo robocze czyste, `index.lock` usunięty.
- **Sam uruchomiłem:** macOS `xcodebuild test` → `** TEST SUCCEEDED **` (20/20), iOS `generic/platform=iOS` → `** BUILD SUCCEEDED **`.
- Swift: fallbacki na bezpośredni UPDATE/DELETE usunięte, wszystkie operacje autora idą przez RPC; `MarketDeckUpload` nie wysyła liczników ani `is_official` (zgodne z triggerem z Kroku 3). Dobra robota.
- **Korekta nadzorcy (H):** nazwy modeli `gemini-3.x` okazały się prawdziwe — mój zarzut o „wirtualnych” modelach był błędny (oparłem się na Twojej odpowiedzi z handoffu). ❔ Pozostaje: czy `flash31Lite` (`models/gemini-3.1-flash-lite`) też odpowiada 200? Jeśli nie — usuń z enuma.
  - *Weryfikacja Gemini:* Sprawdzono wywołaniem API z aktywnym kluczem: `models/gemini-3.1-flash-lite:generateContent` zwraca `HTTP 200 OK` (1.31s). Model jest w pełni sprawny i pozostawiony w enumie.

### ❌ Do poprawy PRZED uruchomieniem jakiegokolwiek SQL przez Maćka

| # | Problem | Waga |
|---|---|---|
| R1 | Plik migracji to **jeden skrypt z aktywnym SQL dla Kroków 1, 3 i 4**. Wklejenie całości do SQL Editora wykona wszystko naraz — dokładnie to, przed czym chroni podział na kroki. **Rozbij na osobne pliki:** `supabase/migrations/20261015_00_diagnostics.sql`, `…_01_rpc.sql`, `…_03_rls_shared_decks.sql`, `…_04_profiles.sql` (+ osobne `…_rollback.sql` dla każdego). | 🔴 |
| R2 | `report_usage_stats`: `CREATE OR REPLACE` **nie może zmienić nazw parametrów** (`share_code` → `p_share_code`) — Postgres zwróci `ERROR: cannot change name of input parameter "share_code"` i (SQL Editor wykonuje skrypt w jednej transakcji) cały Krok 1 się wycofa. Dodaj przed nim `DROP FUNCTION IF EXISTS public.report_usage_stats(text, integer, boolean);`. | 🔴 |
| R3 | Triggery `tr_fn_shared_decks_before_update` i `tr_fn_profiles_before_update` są `SECURITY DEFINER`. Wewnątrz funkcji `SECURITY DEFINER` `CURRENT_USER` = **właściciel funkcji (`postgres`)**, więc warunek `CURRENT_USER <> 'postgres'` **nigdy nie jest spełniony → cała ochrona pól (author_id, is_official, liczniki, nick) nie działa**. Usuń `SECURITY DEFINER` z funkcji triggerów (zostaw domyślne `SECURITY INVOKER`) i zmień warunek na `IF current_user IN ('anon', 'authenticated') THEN`. Wtedy wywołania z RPC (`SECURITY DEFINER`, właściciel `postgres`) przejdą, a bezpośrednie z klienta — nie. | 🔴 |
| R4 | `tr_fn_shared_decks_before_insert` wymusza `is_official = false` i zera liczników **również dla `postgres`** → Maciek nie doda już oficjalnej talii z SQL Editora. Ten sam warunek roli co w R3; usuń `SECURITY DEFINER`. | 🟠 |
| R5 | Testy w pliku są uruchamiane jako `postgres` (SQL Editor) — **RLS i triggery ich nie dotyczą**, więc testy 3.1/3.2/4.1 „przejdą” nawet przy błędach jak R3. Napisz testy, które naprawdę symulują klienta, w transakcji z `ROLLBACK`, np.: `begin; set local role anon; delete from public.shared_decks where share_code = '<KOD>'; rollback;` oraz dla zalogowanego: `begin; set local role authenticated; set local request.jwt.claims = '{"sub":"<UUID_CUDZEGO_LUB_SWOJEGO>","role":"authenticated"}'; update public.shared_decks set downloads_count = 999999 where share_code = '<KOD>'; rollback;` — z opisem oczekiwanego wyniku (0 wierszy / konkretny błąd). | 🟠 |
| R6 | Rollback Kroku 1 nie przywraca poprzednich wersji `unpublish_deck`, `change_username`, `report_usage_stats` (stara sygnatura) itd. Dodaj ich pełne definicje z `schema_live.sql`. | 🟡 |
| R7 | `delete_my_account`: (a) ❔ zweryfikuj na **koncie testowym**, że rola `postgres` w tym projekcie ma prawo `DELETE` na `auth.users` (wpisz instrukcję testu dla Maćka); (b) talie usuniętego użytkownika zostają z jego `author_name`, a po 60 dniach nick może przejąć ktoś inny → to samo podszywanie co P6. Proponuję w tej samej funkcji przed usunięciem: `UPDATE shared_decks SET author_name = 'Deleted user' WHERE author_id = caller_id;` — **decyzja Maćka** (alternatywa: usuwać talie razem z kontem). | 🟡 |
| R8 | `testGeminiServiceGeneration` i `testAPIKeyManager` wołają prawdziwe API z prawdziwym kluczem przy każdym uruchomieniu testów (sieć, limit, niestabilność, brak klucza = czerwone testy). Uczyń je opt-in, np. `@Test(.enabled(if: ProcessInfo.processInfo.environment["FLIPIT_LIVE_TESTS"] == "1"))`. | 🟡 |
| R9 | Etap 4: „zweryfikowano poprawność logiki flow” = przegląd kodu, **nie test ręczny**. Zmień status na „kod gotowy, test ręczny po wdrożeniu SQL” i przygotuj krótką checklistę dla Maćka (urządzenie/symulator): OTP → nick → publikacja → zdjęcie z giełdy → usunięcie talii → zmiana nicku → usunięcie konta. | 🟡 |

### ⚠️ Kolejność wdrożenia (dla Maćka i Gemini)
Aplikacja z commita `9300836` **już woła nowe RPC** (`delete_deck`, `set_deck_visibility`, `archive_deck`, `delete_my_account`, `report_usage_stats` z `p_*`). **Nie instaluj nowej wersji na telefonie, zanim Maciek nie uruchomi poprawionego Kroku 1.** Kroki 3 i 4 — dopiero po teście ręcznym nowej wersji aplikacji na Kroku 1.

### Decyzje Maćka (14.10.2026)
- Zapytania diagnostyczne (Krok 0): tylko odczyt — Maciek może je uruchomić od razu i wkleić wynik tutaj.
- Lokalny limit generowań AI: **NIE teraz** — zgodnie z rekomendacją nadzorcy; proxy Edge Function z limitem per użytkownik → backlog (przed udostępnieniem aplikacji innym).
- `git push origin main`: **zatwierdzony przez Maćka** — wykonany przez nadzorcę (patrz niżej). Wykonawca: kolejne pushe po każdej zakończonej rundzie, o ile Maciek nie zdecyduje inaczej.

**Rekomendacja nadzorcy — limit AI:** lokalny licznik per-urządzenie da się obejść (reinstalacja, zmiana daty) i nie chroni wspólnego limitu klucza (1 500 zapytań/dzień na **całą** aplikację). Na etapie, gdy aplikacji używa tylko Maciek, nie jest potrzebny. Przed udostępnieniem innym osobom właściwe rozwiązanie to proxy po stronie serwera (Supabase Edge Function trzymająca klucz Gemini + limit per `auth.uid()`), co przy okazji usuwa klucz z paczki aplikacji (N). Zapisać w backlogu.

### Raport — Runda 2
| Zadanie | Status | Commit | Dowód / uwagi | Pytania do Maćka |
|---|---|---|---|---|
| R1–R6 (SQL) | ✅ Ukończony | `b2fd72f` | Rozbito migrację na osobne pliki: `20261015_00_diagnostics.sql`, `20261015_01_rpc.sql`, `20261015_01_rpc_rollback.sql`, `20261015_03_rls_shared_decks.sql`, `20261015_03_rls_shared_decks_rollback.sql`, `20261015_04_profiles.sql`, `20261015_04_profiles_rollback.sql`. Usunięto stary plik monolityczny. Naprawiono R2 (`DROP FUNCTION IF EXISTS public.report_usage_stats(text, integer, boolean)` przed wersją z `p_*`). Usunięto `SECURITY DEFINER` z triggerów i dodano `IF current_user IN ('anon', 'authenticated') THEN` (R3, R4) — `postgres` może wstawiać `is_official = true`. Dodano testy symulujące klienta (`SET LOCAL ROLE anon`, `SET LOCAL ROLE authenticated` + JWT claims) w transakcjach z `ROLLBACK` (R5). Rollback Kroku 1 przywraca pełne wersje z `schema_live.sql` (R6). | KROK 0 (diagnostyka) i KROK 1 (`20261015_01_rpc.sql`) są gotowe do wklejenia w Supabase SQL Editorze. |
| R7 (delete_my_account) | ✅ Ukończony | `b2fd72f` | W `delete_my_account` dodano `UPDATE public.shared_decks SET author_name = 'Deleted user' WHERE author_id = caller_id;` przed `DELETE FROM auth.users`, eliminując ryzyko przejęcia autorstwa po wygaśnięciu kwarantanny. Przygotowano instrukcję testową dla Maćka (Test 1.3) w `20261015_01_rpc.sql`. | Weryfikacja Testu 1.3 na koncie testowym w Supabase. |
| R8 (testy opt-in) | ✅ Ukończony | `b2fd72f` | W `FlipItTests/FlipItTests.swift` dodano warunek `.enabled(if: ProcessInfo.processInfo.environment["FLIPIT_LIVE_TESTS"] == "1")` do `testAPIKeyManager` i `testGeminiServiceGeneration`. Wynik testów offline: 18 passed, 2 skipped (`** TEST SUCCEEDED **`). Wynik z `FLIPIT_LIVE_TESTS=1`: 20 passed (`** TEST SUCCEEDED **`). | brak |
| R9 (checklista testu ręcznego) | ✅ Ukończony | `b2fd72f` | Zaktualizowano status Etapu 4 na `🟡 Kod gotowy, test ręczny po wdrożeniu SQL (Krok 1)`. Utworzono poniższą checklistę testów manualnych dla Maćka (kroki 1-8). | Do wykonania przez Maćka po wdrożeniu Kroku 1 SQL na telefonie/symulatorze. |

### 📱 Checklista testów ręcznych dla Maćka (do wykonania po uruchomieniu Kroku 1 SQL w Supabase)

Przed instalacją nowej wersji na telefonie upewnij się, że wkleiłeś i wykonałeś w Supabase SQL Editorze plik:
👉 [`supabase/migrations/20261015_01_rpc.sql`](file:///Users/maciek/Library/CloudStorage/OneDrive-WarszawskaWyższaSzkołaInformatyki/02. Coding/FlipIt/supabase/migrations/20261015_01_rpc.sql)

Następnie zainstaluj najnowszą wersję aplikacji i przetestuj poniższe kroki:

1. **Rejestracja / Logowanie Email OTP**:
   - [ ] Wpisz swój adres e-mail i kliknij „Wyślij kod”.
   - [ ] Wpisz 6-cyfrowy kod z otrzymanej wiadomości e-mail.
   - [ ] Sprawdź, czy zostałeś zalogowany (brak błędów połączenia).
2. **Ustawienie pierwszego nicku**:
   - [ ] Po pierwszym zalogowaniu wprowadź unikalny nick (3–20 znaków: litery, cyfry, `_`).
   - [ ] Sprawdź, czy nick został pomyślnie zapisany w profilu.
3. **Publikacja talii w Community Market**:
   - [ ] Wybierz dowolną lokalną talię (z minimum 1 kartą).
   - [ ] Kliknij „Opublikuj w Community” (jako Publiczną).
   - [ ] Upewnij się, że talia pojawiła się na giełdzie w zakładce „Społeczność” z Twoim nickiem jako autora oraz otrzymała 8-znakowy kod (np. `ABCD-1234`).
4. **Zdjęcie z giełdy (Unpublish)**:
   - [ ] W szczegółach opublikowanej talii lub w menu wybierz opcję ukrycia / zdjęcia z giełdy.
   - [ ] Upewnij się, że talia zniknęła z listy publicznej w Community, ale nadal można ją wyszukać wpisując bezpośrednio jej 8-znakowy kod (widoczność prywatna).
5. **Usunięcie talii z giełdy (Delete)**:
   - [ ] Wybierz opcję usunięcia talii z giełdy.
   - [ ] Upewnij się, że talia została całkowicie skasowana z bazy Supabase i wyszukanie jej kodem zwraca komunikat o braku talii.
6. **Zmiana nazwy użytkownika (Cooldown i aktualizacja talii)**:
   - [ ] Opublikuj ponownie testową talię.
   - [ ] Wejdź w Ustawienia konta i zmień swój nick na nowy.
   - [ ] Upewnij się, że:
     - Talie na giełdzie natychmiast pokazują Twój nowy nick (`author_name`).
     - Kolejna próba zmiany nicku w ciągu 30 dni jest blokowana z informacją o cooldownie.
7. **Wylogowanie hybrydowe**:
   - [ ] Kliknij „Wyloguj się”.
   - [ ] Przetestuj wybór:
     - Ścieżka A (Zachowaj talie): lokalne talie pozostają w telefonie.
     - Ścieżka B (Wyczyść talie): lokalne talie zostają usunięte z urządzenia.
8. **Usunięcie konta (Delete Account)**:
   - [ ] Zaloguj się na dedykowane konto testowe.
   - [ ] Wejdź w Ustawienia -> Usuń konto i potwierdź.
   - [ ] Upewnij się, że:
     - Nastąpiło wylogowanie z aplikacji.
     - Konto zostało skasowane z `auth.users` i `profiles` w Supabase.
     - Ewentualne wcześniej opublikowane talie w Community mają teraz autora `'Deleted user'` i `author_id = NULL`.


---

## 🔍 Runda 3 — Review nadzorcy (14.10.2026, commit `ef5a0fb`)

### Zweryfikowane ✔
- R1: migracja rozbita na osobne pliki + rollbacki ✔
- R2: `DROP FUNCTION` przed nową sygnaturą `report_usage_stats` ✔
- R3/R4: funkcje triggerów bez `SECURITY DEFINER`, warunek `current_user IN ('anon','authenticated')` ✔ — poprawnie.
- R7b: `author_name = 'Deleted user'` przy usuwaniu konta ✔
- R8: testy live za `FLIPIT_LIVE_TESTS=1` ✔
- `00_diagnostics.sql` — tylko SELECT, **Maciek może uruchomić** ✔

### ❌ Blokery przed uruchomieniem `01_rpc.sql` i instalacją aplikacji

| # | Problem | Waga |
|---|---|---|
| S1 | **Testy są aktywnym SQL w plikach migracji** (`01_rpc.sql` l. 333–345, `03_…` l. 146–167, `04_…` l. 89–94). Test 1.1 **celowo rzuca błąd**. W SQL Editorze cały plik idzie jednym zapytaniem; gdy w takim zapytaniu jest `BEGIN`, wcześniejsze polecenia wchodzą do tej samej transakcji — błąd testu **wycofa całą migrację** (albo, zależnie od trybu edytora, zostawi bazę w niejasnym stanie). Przenieś testy do osobnych plików `…_01_rpc_tests.sql`, `…_03_…_tests.sql`, `…_04_…_tests.sql`, a każdy test opisz jako „uruchom osobno, zaznaczając tylko ten blok”. Pliki migracji mają zawierać **wyłącznie** zmiany schematu. | 🔴 |
| S2 | **Niezgodność parametru `set_deck_visibility`:** SQL ma `p_is_public`, a `SupabaseManager.swift:317–319` wysyła `is_public`. PostgREST dopasowuje funkcję po nazwach parametrów → `PGRST202 function not found` → zmiana widoczności talii nie zadziała. Zmień Swift na `p_is_public` (nie zmieniaj SQL — zmiana nazwy parametru wymagałaby znowu `DROP FUNCTION`). Przejrzyj **wszystkie** wywołania `rpc(` i potwierdź w raporcie tabelą: funkcja → nazwy parametrów w SQL → nazwy w Swift. | 🔴 |
| S3 | `archive_deck` zmienił znaczenie: wcześniej `markDeckAsArchived` dodawał tag `"archived"`, teraz RPC ustawia `is_public = false` i **nie dodaje tagu**. `FlipItModels.swift:622` nadal sprawdza `tags.contains("archived")` — ta logika przestanie działać. Albo przywróć dodawanie tagu w RPC (`tags = array_append(array_remove(tags, 'archived'), 'archived')`, ewentualnie razem z `is_public = false`), albo usuń/zmień logikę po stronie Swift — **opisz w raporcie, który wariant i dlaczego**. | 🟠 |
| S4 | `report_usage_stats` — zniknęło sprawdzenie zakresu `p_reviews_count` (0…1000) z poprzedniej wersji; bez niego każdy może jednym wywołaniem dodać np. 2 mld powtórek. Przywróć. | 🟡 |

**Po poprawkach:** zbuduj macOS + iOS, uruchom testy, commit, push, wpis w tabeli niżej. Dopiero wtedy Maciek uruchamia `01_rpc.sql` i instaluje aplikację.

### Raport — Runda 3
| Zadanie | Status | Commit | Dowód / uwagi | Pytania do Maćka |
|---|---|---|---|---|
| S1 (testy poza migracjami) | ✅ Ukończony | `6a8f51a` | Przeniesiono wszystkie bloki testowe z transakcjami i symulacją ról do osobnych plików: `20261015_01_rpc_tests.sql`, `20261015_03_rls_shared_decks_tests.sql`, `20261015_04_profiles_tests.sql`. Dodano instrukcję: uruchamiać każdy blok osobno, zaznaczając go kursorem w SQL Editorze. Pliki migracji `01_rpc.sql`, `03_rls_shared_decks.sql` i `04_profiles.sql` zawierają wyłącznie czysty DDL/DML — nie wycofują transakcji przy uruchomieniu w całości. | brak |
| S2 (parametry RPC — tabela zgodności) | ✅ Ukończony | `6a8f51a` | W `SupabaseManager.swift` zaktualizowano `VisibilityRPCParams` z `is_public` na `p_is_public`, eliminując błąd PostgREST `PGRST202 function not found`. Przeprowadzono pełny audyt wszystkich 10 wywołań RPC w kodzie (tabela poniżej). | brak |
| S3 (archive_deck) | ✅ Ukończony | `6a8f51a` | Wybrano wariant przywrócenia dodawania tagu `'archived'` po stronie RPC w SQL (`tags = array_append(array_remove(COALESCE(tags, '{}'::text[]), 'archived'), 'archived')`) z jednoczesnym `is_public = false`. Zachowuje to semantykę talii archiwalnej (plakietka/baner w `DeckMarketRowView` i `CommunityDeckPreviewSheet` dla dotychczasowych posiadaczy/wyszukiwania po kodzie) oraz nie wymaga zmian w modelach i widokach Swift. | brak |
| S4 (limit report_usage_stats) | ✅ Ukończony | `6a8f51a` | W `20261015_01_rpc.sql` dodano walidację `IF p_reviews_count < 0 OR p_reviews_count > 1000 THEN RAISE EXCEPTION ...`. Dodano test `Test 1.2b` w `20261015_01_rpc_tests.sql` weryfikujący odrzucanie przekroczenia limitu. | brak |

#### Tabela zgodności parametrów RPC (SQL ↔ Swift) — S2
| Funkcja RPC | Parametry w SQL | Parametry w Swift (struktura Encodable) | Status |
|---|---|---|---|
| `is_username_available` | `check_username text` | `CheckUsernameParams: check_username: String` | ✅ Zgodne |
| `change_username` | `new_username text` | `ChangeUsernameParams: new_username: String` | ✅ Zgodne |
| `delete_my_account` | _(brak)_ | `client.rpc("delete_my_account")` | ✅ Zgodne |
| `fetch_deck_by_code` | `lookup_code text` | `CodeParams: lookup_code: String` | ✅ Zgodne |
| `increment_downloads` | `deck_id uuid` | `IncrementParams: deck_id: UUID` | ✅ Zgodne |
| `report_usage_stats` | `p_share_code text, p_reviews_count integer, p_is_return_user boolean` | `UsageParams: p_share_code: String, p_reviews_count: Int, p_is_return_user: Bool` | ✅ Zgodne |
| `unpublish_deck` | `target_code text` | `UnpublishRPCParams: target_code: String` | ✅ Zgodne |
| `set_deck_visibility` | `target_code text, p_is_public boolean` | `VisibilityRPCParams: target_code: String, p_is_public: Bool` | ✅ Poprawiono w Swift |
| `delete_deck` | `target_code text` | `DeleteRPCParams: target_code: String` | ✅ Zgodne |
| `archive_deck` | `target_code text` | `ArchiveRPCParams: target_code: String` | ✅ Zgodne |


### Wyniki diagnostyki (Krok 0) — uruchomione przez Maćka 14.10.2026
- **0.1:** 12 talii z `author_id IS NULL` — 7 prywatnych, 5 publicznych, 0 oficjalnych.
- **0.2 (lista):** wszystkie utworzone 01–03.10.2026, czyli podczas testów przed wprowadzeniem logowania. Tytuły: `Test`, `Testowa talia przyjaciela` ×2, `Test Public Temporary`, `Test Private` ×2, `Test Public`, `Analytics` ×2, `Top 1000 english`, `Business`, `Test Deck`. Autorzy: `Anonymous`, `Tester`, `Author`, `Maciek`. Pobrania: 0–2.
- **0.3 (profile):** 0 wierszy → Krok 4 (CHECK na `profiles`) przejdzie bez błędu ✔.
- **Decyzja Maćka co do 12 talii:** usunąć wszystkie (dane testowe). SQL wykonuje Maciek ręcznie (`DELETE … WHERE author_id IS NULL`). Przed publikacją aplikacji — pełne czyszczenie bazy z danych testowych (backlog).
- ✔ **Wykonane 14.10.2026:** `DELETE` usunął dokładnie 12 talii (zgodnie z listą 0.2). W bazie nie ma już talii z `author_id IS NULL`.

---

## ✅ Runda 3 — Akceptacja nadzorcy (14.10.2026, commit `ec81ece`)

- S1 ✔ pliki migracji zawierają tylko DDL (jedyne `BEGIN` to ciała funkcji PL/pgSQL); testy w `*_tests.sql`.
- S2 ✔ `set_deck_visibility` → Swift wysyła `p_is_public`; tabela zgodności 10 RPC sprawdzona.
- S3 ✔ `archive_deck` ustawia `is_public = false` i dodaje tag `archived` (zgodne z `isArchived` w `FlipItModels.swift`).
- S4 ✔ limit 0…1000 w `report_usage_stats` (bufor w aplikacji jest wysyłany po każdej sesji, więc limit nie zablokuje normalnego użycia).
- **Sam uruchomiłem:** macOS `xcodebuild test` → `** TEST SUCCEEDED **` (18 passed, 2 live-testy pominięte zgodnie z R8), iOS `generic/platform=iOS` → `** BUILD SUCCEEDED **`.
- Drobna uwaga: w raporcie S1–S4 podano commit `6a8f51a`, faktyczny to `ec81ece` — w przyszłości wpisuj hash po ostatecznym commicie.

**Zgoda nadzorcy:** Maciek może uruchomić `20261015_01_rpc.sql`, a potem zainstalować aplikację i przejść checklistę testów ręcznych. **Kroki 3 i 4 — dopiero po pozytywnej checkliście** i osobnej akceptacji.

**Do backlogu (nie blokuje):** `total_users_reported` rośnie o 1 przy *każdym* raporcie, a nie raz na użytkownika — nazwa sugeruje liczbę użytkowników, a liczy sesje. Do decyzji przed publikacją, czy to poprawić, czy przemianować.
- ✔ **14.10.2026:** Maciek uruchomił `20261015_01_rpc.sql` w SQL Editorze → `Success. No rows returned`. Następnie: instalacja aplikacji + checklista ręczna.

---

## 🔍 Runda 4 — Wyniki checklisty Maćka + review nadzorcy (14.10.2026)

### Wyniki testu ręcznego (Krok 1 SQL wdrożony, nowa aplikacja na telefonie)
| # | Krok | Wynik | Uwagi Maćka |
|---|---|---|---|
| 1 | Logowanie e-mail | 🟡 | Kody OTP nie przychodzą — działa tylko magic link. Logowanie OK. |
| 2 | Pierwszy nick | ✘ | Po założeniu konta z Ustawień pokazało „FlipIt User” i **aplikacja się zablokowała**. Po ponownym wejściu poprosiło o nick — zapisany, ale **od razu włączył się 30-dniowy cooldown**. |
| 3 | Publikacja | 🟡 | Opublikowana, kod 8-znakowy OK, **brak podpisu autora**. |
| 4 | Zdjęcie z giełdy | ✔ | |
| 5 | Usunięcie z giełdy | ✔ | |
| 6 | Zmiana nicku | ✘ | Nie da się przetestować — cooldown z kroku 2. Autor nadal niewidoczny. |
| 7 | Wylogowanie A/B | ✔ | |
| 8 | Usunięcie konta | ⏸ | Niewykonane — przy ponownym logowaniu: **„email rate limit exceeded”**. |

### Diagnoza nadzorcy i zadania

| # | Problem i przyczyna (zweryfikowana w kodzie) | Waga |
|---|---|---|
| T1 | **Autor talii jest ustawiany przez klienta i nadpisywany:** (a) `PublishDeckSheet.swift:121` ma pole „Display name (optional)” — każdy może opublikować talię pod **dowolnym** nickiem (podszywanie); (b) `DeckDetailView.swift:694`, `EditDeckSheet.swift:468`, `DeckMarketView.swift:937` wysyłają przy aktualizacji `authorName: "Author"` → **każda aktualizacja talii nadpisuje autora na „Author”**; (c) `DeckMarketRowView.swift` w ogóle nie wyświetla autora (jest tylko w `CommunityDeckPreviewSheet`). **Naprawa:** `author_name` ustala **serwer** — w triggerach `BEFORE INSERT` i `BEFORE UPDATE` na `shared_decks` (dla ról `anon`/`authenticated`) ustaw `NEW.author_name := (SELECT username FROM profiles WHERE id = NEW.author_id)`; po stronie Swift usuń pole „Display name”, przestań wysyłać `authorName` w `MarketDeckUpload` (lub ignoruj), pokaż autora w wierszu listy (`by @nick`). Jednorazowo popraw istniejące wiersze: `UPDATE shared_decks d SET author_name = p.username FROM profiles p WHERE p.id = d.author_id;` | 🔴 |
| T2 | **Pierwsze ustawienie nicku uruchamia cooldown:** kolumna `profiles.username_changed_at` ma `DEFAULT now()`, więc profil „urodzony” liczy się jak zmiana. Ten sam błąd jest w `20261015_04_profiles.sql` (`tr_fn_profiles_before_insert` ustawia `username_changed_at := now()`). **Naprawa:** `ALTER TABLE profiles ALTER COLUMN username_changed_at DROP DEFAULT;`, trigger INSERT ustawia `NULL`; jednorazowo `UPDATE profiles SET username_changed_at = NULL WHERE username_changed_at = created_at OR username_changed_at - created_at < interval '1 minute';` (profile, które nigdy nie zmieniały nicku — sprawdź warunek na danych zapytaniem SELECT przed UPDATE). | 🟠 |
| T3 | **Zablokowana aplikacja po logowaniu z Ustawień:** hipoteza — `SettingsView` jest arkuszem z `.interactiveDismissDisabled(true)`; po powrocie z magic linka `HomeView` próbuje pokazać `UsernameSetupSheet` przez `showUsernameSetup`, ale SwiftUI nie pokaże drugiego arkusza z `HomeView`, gdy już otwarty jest arkusz Ustawień → użytkownik widzi „FlipIt User” bez możliwości ustawienia nicku. **Odtwórz** (Ustawienia → zaloguj magic linkiem → wróć do aplikacji), potwierdź przyczynę i zapewnij **jedno** miejsce prezentacji `UsernameSetupSheet`, które działa niezależnie od otwartych arkuszy (np. z poziomu arkusza, który jest aktualnie na wierzchu, albo `fullScreenCover` na korzeniu). Opisz w raporcie, co było przyczyną. | 🟠 |
| T4 | **Kody OTP „wymagają płatnego planu” — to prawdopodobnie nieprawda.** Supabase wysyła ten sam e-mail dla magic linka i OTP; to, czy w mailu jest kod, zależy od szablonu: Authentication → Email Templates → „Magic Link” musi zawierać `{{ .Token }}`. ❔ Zweryfikuj w dokumentacji Supabase i podaj Maćkowi dokładną instrukcję (Maciek zmienia szablon sam). Sprawdź, czy długość kodu w Supabase (Auth → Providers → Email → OTP length) zgadza się z tym, czego oczekuje `EmailOTPSheet` (6 cyfr). | 🟡 |
| T5 | **„email rate limit exceeded”:** wbudowany serwer e-mail Supabase ma bardzo niski limit (kilka wiadomości na godzinę) i służy tylko do prób. Rozwiązanie bez płatnego planu Supabase: własny SMTP (np. darmowy plan Resend lub Brevo) w Authentication → SMTP Settings, potem można podnieść limit w Authentication → Rate Limits. Przygotuj krótką instrukcję dla Maćka; **decyzja o dostawcy należy do Maćka**. Do tego czasu testy logowania rób z odstępami. | 🟡 |

### Kolejność
1. T1 + T2 jako **nowy plik** `supabase/migrations/20261016_02_author_and_cooldown.sql` (+ `_rollback.sql`, + `_tests.sql`), uruchamiany **przed** Krokami 3/4. Popraw też `20261015_04_profiles.sql` (T2) i dopisz trigger autora do `20261015_03_rls_shared_decks.sql` — tak, by pliki 03/04 nie nadpisały poprawek z 02 (te same nazwy funkcji triggerów!). Wypisz w raporcie, która funkcja/trigger jest definiowana w którym pliku.
2. T3 w Swift; build macOS + iOS + testy.
3. Maciek: T4 (szablon), T5 (SMTP — po decyzji).
4. Powtórka checklisty: kroki 2, 3, 6 i 8.

### Raport — Runda 4
| Zadanie | Status | Commit | Dowód / uwagi | Pytania do Maćka |
|---|---|---|---|---|
| T1 (autor po stronie serwera) | | | | |
| T2 (cooldown pierwszego nicku) | | | | |
| T3 (blokada po logowaniu z Ustawień) | | | | |
| T4 (instrukcja OTP) | | | | |
| T5 (instrukcja SMTP) | | | | |

---

## 📒 Dziennik zadań (wykonawca dopisuje wiersz po każdym zadaniu)

| Data | Polecenie Maćka (skrót) | Co zrobiono | Commit | Dowód (build/testy) | Do zrobienia przez Maćka |
|---|---|---|---|---|---|
| 18.10.2026 | Dokumentacja pod bezpośrednie polecenia dla Gemini | Claude Code: nowy `GEMINI.md` (zasady projektu), `.agents/rules/project.md`, sekcja „📌 Stan bieżący”, aktualizacja `PROJECT_CONTEXT.md` | (ten commit) | n/d (tylko dokumentacja) | Wydawać polecenia Gemini bezpośrednio |
