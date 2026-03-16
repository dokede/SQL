# Analiza Sprzedaży – Zapytania SQL

To repozytorium zawiera zestaw zapytań SQL służących do analizy danych sprzedażowych i klientów. Poniżej znajduje się opis każdego zapytania oraz jego funkcjonalność.

![Diagram zależności tabel](diagram.png)

---

## 1. Sprzedaż całkowita w poszczególnych sklepach

```sql
SELECT
    st.STORE_NAME,
    SUM(s.SALES_GROSS_AMOUNT) AS TOTAL_SALES
FROM SALES s
JOIN STORE st ON s.STORE_ID = st.STORE_ID
GROUP BY st.STORE_NAME
ORDER BY TOTAL_SALES DESC;
```

**Opis:**
- Łączy tabelę `SALES` z tabelą `STORE` po identyfikatorze sklepu.
- Oblicza całkowitą wartość sprzedaży (`TOTAL_SALES`) dla każdego sklepu.
- Grupy są tworzone według nazwy sklepu.
- Wyniki są sortowane malejąco według całkowitej sprzedaży, aby zobaczyć najlepiej zarabiające sklepy.

---

## 2. Liczba sprzedaży i przychód według kategorii produktów

```sql
SELECT p.CATEGORY_NAME,
    COUNT(s.SALES_ID) AS NUMBER_OF_SALES,
    SUM(s.SALES_GROSS_AMOUNT) AS TOTAL_REVENUE
FROM SALES s
JOIN PRODUCT p ON s.PRODUCT_ID = p.PRODUCT_ID
GROUP BY p.CATEGORY_NAME
ORDER BY TOTAL_REVENUE DESC;
```

**Opis:**
- Łączy tabelę `SALES` z tabelą `PRODUCT` po identyfikatorze produktu.
- Dla każdej kategorii produktów oblicza:
  - Liczbę dokonanych sprzedaży (`NUMBER_OF_SALES`)
  - Całkowity przychód (`TOTAL_REVENUE`)
- Wyniki są grupowane według nazwy kategorii i sortowane malejąco po przychodzie, aby zidentyfikować najbardziej dochodowe kategorie produktów.

---

## 3. Sprzedaż według kategorii w kwietniu 2021

```sql
SELECT 
    p.CATEGORY_NAME,
    SUM(s.SALES_GROSS_AMOUNT) AS total_sales
FROM SALES s
JOIN PRODUCT p ON s.PRODUCT_ID = p.PRODUCT_ID
WHERE s.SALES_DATE >= '2021-04-01' 
  AND s.SALES_DATE < '2021-05-01'
GROUP BY p.CATEGORY_NAME
ORDER BY total_sales DESC;
```

**Opis:**
- Łączy tabelę `SALES` z tabelą `PRODUCT`.
- Filtruje dane, aby uwzględnić tylko sprzedaż z okresu od 1 kwietnia do 30 kwietnia 2021.
- Oblicza całkowitą sprzedaż dla każdej kategorii produktów w tym miesiącu.
- Wyniki są sortowane malejąco, aby zobaczyć, które kategorie były najpopularniejsze w kwietniu.

---

## 4. Udział aktywnych klientów według roku rejestracji

```sql
SELECT
    EXTRACT(YEAR FROM c.CLIENT_REGISTRATION_DATE) AS registration_year,
    COUNT(DISTINCT CASE WHEN s.SALES_DATE BETWEEN '2020-01-01' AND '2020-12-31' THEN c.CLIENT_ID END) 
        * 100.0 / COUNT(DISTINCT c.CLIENT_ID) AS active_client_share_percent
FROM CLIENT c
LEFT JOIN SALES s ON c.CLIENT_ID = s.CLIENT_ID
GROUP BY EXTRACT(YEAR FROM c.CLIENT_REGISTRATION_DATE)
ORDER BY registration_year;
```

**Opis:**
- Analizuje aktywność klientów w 2020 roku w zależności od roku ich rejestracji.
- Dla każdej grupy klientów z danego roku rejestracji:
  - Oblicza procent klientów, którzy dokonali przynajmniej jednej sprzedaży w 2020 roku (`active_client_share_percent`).
- Używa `LEFT JOIN`, aby uwzględnić również klientów bez żadnej sprzedaży.
- Wyniki pokazują, które roczniki klientów były najbardziej aktywne w analizowanym roku.

---

## 5. Top 10 klientów według wartości zakupów wraz z ich statusem

```sql
SELECT
    c.CLIENT_ID,
    c.CLIENT_FIRST_NAME,
    c.CLINET_LAST_NAME,
    c.CLIENT_STATUS_CODE,
    COUNT(s.SALES_ID)            AS NUMBER_OF_PURCHASES,
    SUM(s.SALES_GROSS_AMOUNT)    AS TOTAL_SPENT,
    AVG(s.SALES_GROSS_AMOUNT)    AS AVG_ORDER_VALUE
FROM CLIENT c
JOIN SALES s ON c.CLIENT_ID = s.CLIENCT_ID
GROUP BY
    c.CLIENT_ID,
    c.CLIENT_FIRST_NAME,
    c.CLINET_LAST_NAME,
    c.CLIENT_STATUS_CODE
ORDER BY TOTAL_SPENT DESC
LIMIT 10;
```

**Opis:**
- Dla każdego klienta oblicza:
    - Liczbę dokonanych zakupów (NUMBER_OF_PURCHASES)
    - Łączną wartość wszystkich zakupów (TOTAL_SPENT)
    - Średnią wartość jednego zamówienia (AVG_ORDER_VALUE)
