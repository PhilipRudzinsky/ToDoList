# Organizer zadan (To-Do List)

Aplikacja mobilna na Androida napisana w jezyku Kotlin, sluzaca do zarzadzania zadaniami z podzialem na kategorie, priorytety i terminy.

## Autor
- Filip Rudziński

## Technologie
- Jezyk: Kotlin
- Platforma: Android
- Build: Gradle
- Testy jednostkowe: JUnit 5

## Wymagania funkcjonalne

### 1. Obsluga zadan
- Dodawanie, edycja, usuwanie oraz zmiana statusu zadania (Do zrobienia, W trakcie, Zakonczone, Anulowane).
- Wsparcie dla trzech rodzajow zadan:
  - zadanie proste (tytul, opis, kategoria, priorytet, opcjonalny termin),
  - zadanie cykliczne (powtarzane codziennie, co tydzien lub co miesiac; po zakonczeniu automatycznie tworzy sie kolejne wystapienie z nowym terminem),
  - zadanie z checklista (posiada liste podzadan i wylicza procentowy postep wykonania).

### 2. Kategorie
- Tworzenie, edycja nazwy/koloru i usuwanie kategorii.
- Przypisywanie zadan do wybranej kategorii oraz przenoszenie ich miedzy kategoriami.
- Obsluga usuwania niepustej kategorii (zablokowanie akcji albo przeniesienie zadan do domyslnej kategorii "Ogolne").

### 3. Priorytety i terminy
- Przypisywanie priorytetu (Niski, Sredni, Wysoki, Krytyczny) oraz jego szybkie podnoszenie/obnizanie.
- Ustawianie terminu wykonania i oznaczanie zadan przeterminowanych.
- Podstawowe widoki czasowe: zadania na dzisiaj, na najblizsze 7 dni oraz zalegle.

### 4. Wyszukiwanie, filtrowanie i sortowanie
- Szukanie zadan po tekscie w tytule lub opisie.
- Filtrowanie listy po kategorii, priorytecie, statusie oraz zaleglych terminach.
- Sortowanie listy po priorytecie, najblizszym terminie, dacie utworzenia i alfabetycznie po tytule.

### 5. Archiwum, statystyki i zapis danych
- Archiwizacja zakonczonych zadan (osobna lista z opcja przywrocenia).
- Proste podsumowanie: liczba zadan aktywnych, ukonczonych, zaleglych oraz ile zadan jest w kazdej kategorii.
- Zapis i odczyt danych lokalnie na urzadzeniu (plik JSON).
- Eksport wybranej/przefiltrowanej listy zadan do czystego tekstu (np. do skopiowania do schowka).

### 6. Walidacja i obsluga bledow
- Sprawdzanie poprawnosci danych przed zapisem (blokada pustego tytulu, terminu z przeszlosci przy nowym zadaniu, dwoch kategorii o tej samej nazwie).
- Wyswietlanie czytelnych komunikatow bledow w aplikacji zamiast zamykania programu.
