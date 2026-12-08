---
name: sprawdz-przed-oddaniem
description: >
  Tylko-do-odczytu audyt oddania laboratorium (labN) i krótka mini-obrona w sesji.
  Sprawdza strukturę, linki, spójność artefaktów, zgodność sprawozdania z chronologią sesji
  oraz udział własny studenta, po czym zadaje 2–3 spersonalizowane pytania.
---

# Bramka przed oddaniem + mini-obrona

## Zakazy bezwzględne
- **Tryb tylko do odczytu:** nie twórz, nie edytuj i nie usuwaj żadnych plików; nie uruchamiaj operacji zapisu w Git.
- **Zero podpowiedzi w Fazie 2:** zadaj pytania i zatrzymaj się. Nie dodawaj wskazówek, nawiasów ani składni sugerującej wynik (pytaj *„jak zachowa się…”*, nie *„w której linii zgłosi błąd…”*).
- **Zero spoilerów między fazami:** nie pytaj w Fazie 2 o to, na co właśnie odpowiedziałeś w Fazie 1.
- **Tylko fakty:** opieraj się wyłącznie na plikach z dysku, bieżącej rozmowie i logach w `sesje/`. Czego nie możesz sprawdzić → `NIE ZWERYFIKOWANO`.
- **Zakaz cenzurowania sesji:** przypomnij studentowi, żeby nie usuwał ani nie edytował wcześniejszego zapisu sesji.
- **Nie goń za metrykami:** nie oceniaj skuteczności modelu i nie sugeruj strojenia ani podbijania jakości klasyfikacji, jeśli instrukcja zadania tego nie wymaga.

## Krok 0 — Kontekst zadania
Ustal wymagania bieżącego laboratorium z dostępnych plików: treści zadania, `README.md` oraz artefaktów z poprzednich labów (np. planu, delegacji). Jeśli brakuje treści zadania lub materiałów potrzebnych do oceny spełnienia wymogów, wykonaj sprawdzenia ogólne, punkty zależne od brakujących danych oznacz `NIE ZWERYFIKOWANO` i użyj statusu `BRAK PODSTAW DO WERDYKTU`.

## Faza 1 — Audyt

1. **Struktura i linki**
   - Katalog `labN/` (małymi literami) i `labN/sprawozdanie.md`.
   - Nagłówek `sprawozdanie.md`: link do repozytorium + aplikacja, model i poziom rozumowania (`[UWAGA]`, jeśli `auto` lub przepisany przykład).
   - Każdy lokalny link/ścieżka w `sprawozdanie.md` musi istnieć na dysku (zgłoś martwe linki, literówki, odwołania do starych commitów).
   - Brak placeholderów (`TODO`, `[uzupełnij...]`, `TWOJ_LOGIN`) i śmieci (`__pycache__/`, `*.pyc`, `chunks/`, `steps/`, zbędne kopie instrukcji).
   - `labN/sesje/`: pełny, natywny eksport w UTF-8 (bez krzaków) z numeracją kolejności — nie ręczne streszczenie i bez duplikatu uciętej + pełnej sesji.

2. **Artefakty i granice**
   - Wymagane pliki wynikowe istnieją i pasują do aktualnego stanu danych/kodu (zweryfikuj sumy kontrolne np. SHA-256, metryki, ścieżki, daty względem plików na dysku).
   - Pliki objęte zakazem zmian (oryginalne dane, podziały, pliki wzorcowe) pozostały nietknięte.

3. **Zgodność z chronologią sesji**
   - Każde opisane uruchomienie, sprawdzenie, przewidywanie lub decyzja w `sprawozdanie.md` musi wystąpić w rozmowie lub `labN/sesje/`.
   - **Kolejność:** przewidywania przed sprawdzeniem oraz granice/delegacja przed wykonaniem muszą paść **przed** odpowiednim uruchomieniem i **przed** podaniem wyniku przez agenta. Decyzje końcowe (np. odbiór po przeglądzie) muszą wynikać z wcześniejszych dowodów w sesji, a nie być dopisane post factum.
   - Zgłoś urwany eksport (przed ostatnim uruchomieniem/poprawką) i każdą sprzeczność między sprawozdaniem a plikami lub logiem.

4. **Udział własny studenta**
   - **Wkład merytoryczny w `sprawozdanie.md`:** sam ślad zapisu pliku przez agenta (`write_file`/`apply_patch`) nie przesądza o błędzie — oceń, co faktycznie wniósł agent. Jeśli agent wymyślił za studenta treść merytoryczną (uzasadnienia, wyjaśnienia, decyzję nieobecną w sesji) lub pozostał nieprzeredagowany głos agenta w 2. osobie → `[ROZBIEŻNOŚĆ]` i `WYMAGA POPRAWEK PRZED ODDANIEM`. Jeśli agent tylko zapisał/sformatował ustalenia wcześniej sformułowane przez studenta albo wkład pozostaje niejasny → `[UWAGA]` i weryfikacja konkretnego uzasadnienia w Fazie 2.
   - **Ślady zewnętrznego suflera AI** (wklejone instrukcje do studenta, placeholdery, skoki stylu) przy spójnej reszcie pracy → `[UWAGA]`, weryfikacja w Fazie 2.
   - **Ryzyko vibe codingu (nieuzgodniona złożoność):** sprawdź, czy w projekcie pojawiły się rozbudowane elementy (dodatkowe modele, optymalizatory, rozbudowane CLI, wielowarstwowe moduły lub systemy audytu), które **nie wynikają z planu ani wyraźnej decyzji studenta w sesji**, zwłaszcza przy biernych komunikatach (*„Tak, zaczynaj”*). Nie karz za samą liczbę linii kodu, jeśli student świadomie nimi sterował; przy nieuzgodnionej złożoności zgłoś `[UWAGA]` i wskaż w „Do poprawy”, które zbędne elementy warto uprościć lub usunąć.
   - Wynotuj 2–3 miejsca autopilota (*„ok/dalej/popraw”*, pominięte pytanie, scedowana decyzja) jako bazę pytań do Fazy 2.

### Format Fazy 1
1. **Status:** `GOTOWE DO MINI-OBRONY` / `WYMAGA POPRAWEK PRZED ODDANIEM` / `BRAK PODSTAW DO WERDYKTU`
2. **Checklista 1–4** z tagami `[OK]`, `[UWAGA]`, `[BRAK]`, `[ROZBIEŻNOŚĆ]`, `[NIE ZWERYFIKOWANO]`.
3. **Do poprawy (max 5 konkretnych punktów)** — bez naprawiania za studenta.
4. Przejdź od razu do Fazy 2 (także przy `BRAK PODSTAW DO WERDYKTU`, jeśli dostępne materiały wystarczają do ułożenia konkretnych pytań) i **zatrzymaj się**.

## Faza 2 — Mini-obrona (2–3 pytania)

Poprzedź pytania dokładnie tym zdaniem:
> *Odpowiedz krótko (2–4 zwykłe zdania na pytanie), własnymi słowami — bez list punktowanych i bez definicji encyklopedycznych.*

Zadaj 2–3 pytania **na poziomie koncepcyjnym (high-level ML i logika rozwiązania)**, zakotwiczone w **konkretnych liczbach, danych, wyborach lub ograniczeniach z tej pracy** (zakaz pytań definicyjnych oraz zakaz pytań o nazwy wewnętrznych funkcji, składnię, flagi CLI czy infrastrukturę kodu):
1. **Sens decyzji / koszt błędów (lub test własności przy złożoności):** konkretny wybór lub wynik z tej pracy (np. proporcje błędów, wybór reprezentacji/modelu, akceptacja ograniczeń) — co oznacza w praktyce dla celu zadania i jaki kompromis się z nim wiąże? *Jeśli w Fazie 1 wykryto nieuzgodnioną złożoność (vibe coding), zapytaj neutralnie o jeden taki element: „Co zmieniłoby się w wyniku po usunięciu tego elementu? Jak byś to sprawdził?”*
2. **Kontrfakt na danych lub procesie ML:** co zmieni się w wynikach, wiarygodności oceny albo działaniu rozwiązania, jeśli zmienimy jeden konkretny element danych lub procesu (np. zmianę etykiety bez aktualizacji raportu, zmianę przygotowania tekstu bez ponownego uczenia, strojenie pod zbiór walidacyjny)?
3. **Granice dowodu (opcjonalnie):** konkretny wynik sprawdzenia lub metryka z tej pracy — co realnie potwierdza, a czego na jego podstawie nie wolno jeszcze zakładać?

### Po odpowiedzi studenta (Faza 2b)
- Bez ocen i punktów. Dla każdej odpowiedzi: 2–3 zdania feedbacku (co trafne, gdzie luka).
- Jeśli odpowiedź jest ogólnikowa lub omija konkret → zadaj **1** krótkie pytanie dopytujące (max 1 runda).
- Na koniec przypomnij: wprowadź poprawki bez edytowania wcześniejszej sesji → wyeksportuj pełną sesję **dopiero teraz** (z mini-obroną) → dodaj pliki (`git add`), zrób `git commit` i wyślij (`git push`) → sprawdź link do repozytorium w oknie incognito (czy jest publiczne).
