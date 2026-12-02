📂 **Źródło danych:** [Pizza Place Sales Analysis (Kaggle)](https://www.kaggle.com/datasets/ankitrajmishra/pizza-place-sales-analysis)

# 🍕 Analiza Sprzedaży Pizzerii (SQL Portfolio Project)


Kompleksowa analiza danych sprzedażowych pizzerii przeprowadzona w środowisku **SQLite / DBeaver** na relacyjnej bazie danych składającej się z 4 tabel (`orders`, `order_details`, `pizzas`, `pizza_types` – ok. 49 tys. rekordów).

## 🎯 Cel projektu
Celem analizy było zbadanie kondycji finansowej lokalu, identyfikacja szczytów obciążenia kuchni, ocena rentowności poszczególnych kategorii i rozmiarów pizz oraz wskazanie konkretnych rekomendacji biznesowych na podstawie danych.

## 🛠️ Wykorzystane umiejętności SQL
* **Łączenie tabel relacyjnych:** `INNER JOIN` na 4 powiązanych tabelach.
* **Agregacje i filtrowanie:** `GROUP BY`, `COUNT(DISTINCT ...)`, `SUM()`, `ROUND()`, rzutowanie typów `CAST()`.
* **Wyrażenia tablicowe (CTE):** `WITH` do budowania wieloetapowych zapytań.
* **Funkcje okna (Window Functions):**
  * `DENSE_RANK() OVER (PARTITION BY ...)` – wyznaczenie liderów sprzedaży w każdej kategorii osobno.
  * `LAG() OVER (ORDER BY ...)` – obliczenie dynamiki przychodów miesiąc do miesiąca (MoM %).
  * `SUM() OVER ()` – obliczenie procentowego udziału kategorii w całkowitym obrocie.
* **Analiza czasowa:** `strftime()` do grupowania zamówień po godzinach i miesiącach.

---

## 📊 Wyniki zapytań SQL (Podsumowanie i zrzuty ekranu)

### 1. Podstawowe KPI biznesowe

| Liczba zamówień | Sprzedane pizze | Łączny przychód | Średni koszyk (AOV) |
| :--- | :--- | :--- | :--- |
| `21 350` | `49 574` | `817 860,05 $` | `38,31 $` |

![Podstawowe KPI](sql_portfolio1.png)

### 2. Sprzedaż według kategorii pizz
![Sprzedaż według kategorii](sql_portfolio2.png)

### 3. Analiza rozmiarów pizz
![Analiza rozmiarów](sql_portfolio3.png)

### 4. Godziny szczytu w pizzerii
![Godziny szczytu](sql_portfolio4.png)

### 5. Dynamika sprzedaży miesiąc do miesiąca (`LAG`)
![Trend miesięczny MoM](sql_portfolio5.png)

### 6. Ranking Top 3 pizz w każdej kategorii (`DENSE_RANK`)
![Top 3 pizze w kategoriach](sql_portfolio6.png)

### 7. Najgorzej sprzedające się pizze
![Najgorzej sprzedające się pizze](sql_portfolio7.png)

---

## 💡 Główne wnioski i rekomendacje biznesowe

1. **Optymalizacja grafiku pracowników (Godziny szczytu):**
   * Największy ruch przypada na okno lunchowe (**12:00–13:00** – blisko 5 000 zamówień) oraz wieczorne (**17:00–18:00** – ponad 4 700 zamówień).
   * *Rekomendacja:* Zwiększenie obsady kuchni i dostawców w tych dwóch blokach godzinowych oraz wprowadzenie promocji w godzinach popołudniowych (14:00–16:00).

2. **Zarządzanie rozmiarami w menu:**
  *  Rozmiary L i M odpowiadają za główny trzon sprzedaży, natomiast rozmiary XL i XXL generują marginalny udział w skali całego roku.
* *Rekomendacja:* Wycofanie rozmiarów XL i XXL ze stałego menu, aby uprościć zatowarowanie (brak konieczności stałego trzymania nietypowych pudełek i dużych porcji ciasta), a następnie przywracanie ich jako **oferty limitowanej (Limited-Time Offer)** wyłącznie w miesiącach o najwyższej dynamice sprzedaży (widocznej w analizie MoM%). Pozwoli to wykorzystać efekt sezonowości i nowości bez generowania stałych kosztów magazynowych.


3. **Uproszczenie menu (Najsłabsze pozycje):**
   *  Ostatnie 5 pozycji w zestawieniu generuje znikomy przychód, jednocześnie wymagając utrzymywania w magazynie specyficznych składników, które nie występują w innych daniach.
* *Rekomendacja:* Usunięcie 2–3 najsłabszych pozycji ze stałego menu lub zastąpienie ich nowymi wariantami opartymi wyłącznie na składnikach wykorzystywanych już w bestsellerach z grupy TOP 3. Ograniczy to marnowanie żywności (food cost) i przyspieszy pracę na kuchni.
---

## 📂 Struktura repozytorium
* [`sql_portfolio_number3.sql`](sql_portfolio_number3.sql) – pełny skrypt z 7 zapytaniami analitycznymi oraz komentarzami biznesowymi.
* `sql_portfolio1.png` – `sql_portfolio7.png` – zrzuty ekranu z wynikami poszczególnych zapytań w DBeaverze.
