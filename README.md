# powerbi_budzet_plac_i_inflacja
# Analiza wynagrodzeń, inflacji i symulacja budżetu płac w Polsce (2015–2025) – Power BI
Interaktywny raport kontrolingowo-ekonomiczny zbudowany w **Power BI Desktop**, łączący oficjalne dane miesięczne **GUS** oraz **NBP** z okresu 11 lat (styczeń 2015 – grudzień 2025). Projekt prezentuje pełny proces analityczny: od oczyszczenia surowych arkuszy źródłowych w Power Query, przez budowę relacyjnego modelu gwiazdy (Star Schema), aż po symulację budżetową *What-If* w języku DAX.

---

## 1. Cel biznesowy raportu
Celem projektu jest dostarczenie narzędzia wspierającego planowanie i kontrolę kosztów wynagrodzeń w przedsiębiorstwie poprzez odpowiedź na trzy pytania biznesowe:
1. **Siła nabywcza płac:** W których okresach nominalny wzrost wynagrodzeń wyprzedzał inflację, a kiedy następował realny spadek wartości płac (szczególnie w szczycie inflacyjnym 2022–2023)?
2. **Zróżnicowanie sektorowe i sezonowość:** Jak kształtują się wynagrodzenia oraz koszty pracy w kluczowych sekcjach PKD (*Przetwórstwo przemysłowe*, *Budownictwo*, *Handel*) na tle całego sektora przedsiębiorstw oraz w których miesiącach występują piki premiowe?
3. **Symulacja budżetowa (What-If):** Jak planowana procentowa podwyżka wynagrodzeń wpłynie na łączny roczny fundusz płac oraz o jaką kwotę obciąży budżet w podziale na miesiące i branże?

---

## 2. Źródła danych i proces ETL (Power Query)
Raport bazuje na czterech publicznych zbiorach danych miesięcznych za lata **2015–2025**:
* **GUS (Bank Danych Lokalnych):** Przeciętne miesięczne wynagrodzenie brutto w sektorze przedsiębiorstw wg wybranych sekcji PKD.
* **GUS (Bank Danych Lokalnych):** Przeciętne zatrudnienie w sektorze przedsiębiorstw wg wybranych sekcji PKD.
* **GUS:** Miesięczne wskaźniki cen towarów i usług konsumpcyjnych (inflacja CPI r/r oraz m/m).
* **NBP:** Miesięczne wskaźniki inflacji bazowej po wyłączeniu cen żywności i energii (r/r oraz m/m).

### Przekształcenia wykonane w Power Query:
* **Restrukturyzacja tabel BDL GUS:** Transpozycja surowych arkuszy (zamiana osi czasu z kolumn na wiersze), usunięcie pustych wierszy nagłówkowych oraz uzupełnienie scalonych komórek w dół (*Fill Down*).
* **Filtrowanie granularności czasowej:** Odfiltrowanie okresów kwartalnych i narastających, aby zachować wyłącznie 12 pojedynczych miesięcy w każdym roku (132 okresy miesięczne).
* **Standaryzacja kluczy:** Zamiana polskich nazw miesięcy na ujednoliconą datę pierwszego dnia miesiąca (`RRRR-MM-01`) oraz wydzielenie tabel wymiarów (`Dim_Kalendarz`, `Dim_PKD`).

---

## 3. Model danych (Star Schema) i miary DAX
Dane zorganizowano w **model gwiazdy** z dwoma tabelami wymiarów (`Dim_Kalendarz` oraz `Dim_PKD`) filtrującymi cztery tabele faktów (`Fact_Wynagrodzenia`, `Fact_Zatrudnienie`, `Fact_CPI`, `Fact_Inflacja_Bazowa`) w relacjach `1:*` (oraz `1:1` dla `Fact_CPI`).

Wszystkie obliczenia zgrupowano w dedykowanej tabeli `_Miary`:
* **Miary bazowe z kontrolą agregacji:** `Płaca Nominalna (PLN)` oraz `Zatrudnienie (Etaty)` wykorzystują funkcję `HASONEVALUE`, aby przy braku filtra branży prezentować oficjalną wartość dla kategorii `"ogółem"`, zamiast uśredniać ją z wybranymi sekcjami PKD.
* **Koszt całkowity (strumień):** `Fundusz Płac (mln PLN)` obliczany za pomocą iteratora `SUMX` miesiąc po miesiącu (`[Płaca Nominalna] * [Zatrudnienie]`), co pozwala precyzyjnie uchwycić sezonowość wypłat premiowych.
* **Dynamika i urealnienie:** Przeliczenie indeksów GUS/NBP (`104,5` $\rightarrow$ `4,5%`), dynamika wynagrodzeń r/r (`DATEADD`) oraz realna zmiana płac w punktach procentowych (`[Dynamika płac r/r] - [Inflacja CPI r/r]`).
* **Symulacja What-If:** Parametr zakresu liczbowego `Podwyżka (%)` (0–15%) połączony z miarami `Symulacja: Fundusz Płac (mln PLN)` oraz `Symulacja: Koszt podwyżek (mln PLN)`.
<img width="1123" height="640" alt="image" src="https://github.com/user-attachments/assets/70723c8b-890e-489d-9fcc-a9845a584794" />

---

## 4. Struktura raportu Power BI
### Strona 1: `1. Płace i Inflacja` (Analiza makroekonomiczna i siła nabywcza)
* **Górny pasek:** Filtry zakresu lat (`Rok`) i branży (`Sekcja_PKD`) oraz 4 karty KPI (*Płaca Nominalna*, *Dynamika płac r/r*, *Realna zmiana płac*, *Inflacja CPI r/r*).
* **Wykres liniowy:** Zestawienie dynamiki płac nominalnych r/r z inflacją CPI oraz inflacją bazową NBP w ujęciu miesięcznym.
* **Wykres słupkowy:** Porównanie poziomu przeciętnego wynagrodzenia brutto pomiędzy badanymi sekcjami PKD.
* **Wykres kolumnowy:** Roczne saldo realnej zmiany wynagrodzeń (w p.p.), wyraźnie rozdzielające lata wzrostu i spadku siły nabywczej.
<img width="1163" height="648" alt="image" src="https://github.com/user-attachments/assets/43a87405-0d97-4bbc-bb3c-1464b3c0ba84" />


### Strona 2: `2. Budżet i Symulacja` (Kontroling kosztów pracy)
* **Górny pasek:** Interaktywny suwak `Podwyżka (%)`, filtry roku i branży oraz 4 karty KPI (*Zatrudnienie*, *Fundusz Płac*, *Symulacja: Fundusz Płac*, *Symulacja: Koszt podwyżek*).
* **Wykres kolumnowy grupowany:** Rozkład miesięczny funduszu płac (od stycznia do grudnia) porównujący bazowy budżet ze scenariuszem po podwyżce — widoczne szczyty kosztowe w marcu i grudniu (premie roczne i świąteczne).
* **Tabela budżetowa wg PKD:** Szczegółowe zestawienie etatów, średniej płacy, bazowego funduszu płac oraz kwotowego przyrostu kosztów dla każdej sekcji.
<img width="1162" height="647" alt="image" src="https://github.com/user-attachments/assets/cc62e658-e9f7-41ff-b2cd-9313741a7717" />

---

## 5. Wyzwania analityczne i rozwiązane problemy
* **Ryzyko zawyżenia sum przez dane narastające GUS:** W surowych plikach BDL wiersze miesięczne sąsiadowały z danymi kwartalnymi i narastającymi od początku roku. *Rozwiązanie:* zbudowano regułę filtrowania w Power Query opartą wyłącznie na słowniku 12 miesięcy, eliminując duplikację wartości.
* **Błędna agregacja zmiennych zasobowych i strumieniowych:** Zsumowanie miesięcznych etatów w ujęciu rocznym zawyżyłoby zatrudnienie dwunastokrotnie, natomiast przemnożenie rocznej średniej płacy przez roczne etaty zatarłoby efekt premii grudniowych i marcowych. *Rozwiązanie:* zastosowano `AVERAGE` dla stanu zatrudnienia oraz iterację `SUMX` po miesiącach dla funduszu płac.
* **Chronologia osi czasu na wykresie sezonowości:** Domyślnie Power BI sortował miesiące według wysokości funduszu płac zamiast kalendarzowo. *Rozwiązanie:* powiązano kolumnę tekstową `Nazwa miesiąca` z numeryczną kolumną `Miesiąc` w modelu danych, wymuszając układ od stycznia do grudnia.

## 6. Kierunki dalszego rozwoju (Roadmap)
Obecna wersja raportu (`v1_Core`) stanowi kompletne narzędzie kontrolingowe oparte w 100% na natywnych funkcjach Power Query i DAX. W kolejnych iteracjach projekt można rozbudować o następujące moduły analityczne:


- **Prognozowanie szeregów czasowych w Pythonie (integracja z Power BI):** Wykorzystanie skryptu w Pythonie (`pandas`, `statsmodels`) do estymacji sezonowego modelu **SARIMA** na danych historycznych (2015–2024) z uwzględnieniem logarytmowania zmiennych oraz 12-miesięcznego cyklu premiowego. Wygenerowana prognoza z przedziałami ufności zasiliłaby dodatkową tabelę faktów w modelu gwiazdy, umożliwiając analizę odchyleń *Wykonanie vs. Prognoza modelu* na wykresach kaskadowych.
- **Wieloczynnikowa dekompozycja odchyleń funduszu płac (Price-Volume Variance):** Rozbudowa miar DAX o rozbicie rocznej zmiany całkowitych kosztów wynagrodzeń na dwa niezależne komponenty: **efekt zmiany stawki** (wpływ podwyżek płac przy stałym zatrudnieniu) oraz **efekt zmiany wolumenu** (wpływ wzrostu lub spadku liczby etatów).
- **Analiza produktywności pracy (Unit Labor Costs):** Dołączenie danych GUS o produkcji sprzedanej przemysłu lub przychodach w poszczególnych sekcjach PKD w celu monitorowania relacji kosztów wynagrodzeń do generowanego przychodu oraz dynamiki jednostkowych kosztów pracy.
