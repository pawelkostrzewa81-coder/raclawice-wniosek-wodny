---
title: "Raport Otwarcia i Mapa Luk"
subtitle: "Analiza zagrożeń i diagnoza potrzeb systemów wodnych – Gmina Racławice (wersja v6)"
date: "29 grudnia 2026 r."
lang: pl
---

# 1. Wnioski najważniejsze

Dokument v6 ma dobry szkielet: obejmuje prawie wszystkie elementy wymagane w naborze i opiera się na rzeczywistych danych z gminy. **W obecnym kształcie nie powinien jednak trafić do oceny**, ponieważ zawiera sprzeczności liczbowe, które podważają jego główną tezę, a część zadań nie wynika z opisanych zagrożeń.

Pięć spraw do rozstrzygnięcia w pierwszej kolejności:

1. **Status naboru.** Według § 5 regulaminu nabór trwał do 17 grudnia 2026 r., godz. 15:00. W plikach nie ma informacji o przedłużeniu ani o złożeniu wniosku.
2. **Bilans wody się nie zgadza.** Produkcja wyliczona ze strat (ok. 459 m³/d) jest 2,8 razy mniejsza od podanego poboru z ujęć (ok. 1 287 m³/d).
3. **Dwie informacje przypisano operatorowi bez pokrycia w źródłach:** populację 2 500 osób oraz korektę poboru w Górach Miechowskich.
4. **Zakres inwestycji nie odpowiada diagnozie:** pomija 2 km rur ocynkowanych i przyczyny skażeń, a straty wody ogranicza tylko pośrednio.
5. **Punktacja jest niższa, niż zakładała wersja z listopada:** ostrożnie 21–24 pkt na 46, a nie 34 (rozdział 6).

## Terminy

| Termin | Czego dotyczy | Co zrobić |
|---|---|---|
| 17.12.2026 | Koniec naboru 13.1 typ A | Ustalić, czy wniosek złożono. Jeśli tak, dokument można poprawiać na wezwanie, jednokrotnie na każdym etapie oceny (§ 22 regulaminu). Jeśli nie, przygotować go pod kolejny nabór. |
| **31.12.2026** | Pierwsza ocena ryzyka obszaru zasilania ujęć, obowiązek dostawcy wody (nowelizacja z 13.03.2026, Dz.U. 2026 poz. 605) | **Pilnie zapytać ZWiK w Miechowie**, czy ocena powstała. v6 o tym obowiązku nie wspomina. |
| 30.06.2028 | Ocena ryzyka systemu zaopatrzenia w wodę | Uwzględnić w planie działań gminy. |

Terminy z ustawy podano za opracowaniami z `dane_zrodlowe/`. Samego tekstu nowelizacji w repozytorium nie ma, więc wymagają potwierdzenia.

## Podstawa raportu

Raport łączy ocenę własną i niezależny audyt subagenta `audytor-grantu`. Podstawą są: analiza v6, kwestionariusz gminy i ZWiK, decyzja taryfowa oraz regulamin z załącznikami 1, 2 i 6. Literaturę techniczną wykorzystano wybiórczo.

Wagi luk: **K** – krytyczna (grozi negatywną oceną lub utratą wiarygodności), **W** – wysoka (utrata punktów lub wezwanie do wyjaśnień), **Ś** – średnia (jakość dokumentu).

# 2. Mocne strony v6

| Element | Rozdział v6 | Dlaczego warto zachować |
|---|---|---|
| Konkretne dane o systemie | 2.2–2.3 | 3 ujęcia, daty pozwoleń, 700 m³ zbiorników, 85,2 km sieci, sprzedaż 91 146 m³/rok. Zgodne z kwestionariuszem, z wyjątkiem Gór Miechowskich. |
| Rzeczywiste zdarzenia | 3.2 | Przerwa w zasilaniu 2–3 dni (2025), 4–5 dni bez wody w Kościejowie, trzy decyzje sanepidu. To najsilniejszy argument całego dokumentu. |
| Obiekty priorytetowe z liczbą osób | 2.5 | Element wymagany wprost; suma 1 064 osób jest poprawna. |
| Pełne spektrum zagrożeń | 3.1–3.4 | Obejmuje także konflikt zbrojny, wskazany w Załączniku 2. |
| Jawna macierz ryzyka P × C × W | 4 | Wszystkie iloczyny i klasy ryzyka policzono poprawnie. |
| Zapotrzebowanie kryzysowe | 5.2 | Trzy progi (2,5 / 7,5 / 15 dm³) zgodne z regulaminem. Dla 2 361 osób: 5,90 / 17,71 / 35,42 m³/d. |
| Układ luka – moduł – funkcja | 6–7 | Pięć modułów zgodnych z deklaracją gminy. |
| Uczciwość co do dokumentacji | 7 | Wprost podano brak PFU, projektów i pozwoleń. |

Dwa atuty są w v6 niewykorzystane. Gmina poniżej 10 tys. mieszkańców otrzymuje 3 pkt z wagą 3, a brak wycinki drzew daje kolejny punkt.

# 3. Mapa Luk

## 3.1. Sprzeczności i błędy w liczbach

### Bilans wody (K)

| Wielkość | Obliczenie | Wynik |
|---|---|---|
| Sprzedaż | 91 146 ÷ 365 | 249,7 m³/d |
| Produkcja wynikająca ze strat 45,63% | 91 146 ÷ (1 − 0,4563) = 167 640 m³/rok | 459,3 m³/d |
| Straty | 167 640 − 91 146 = 76 494 m³/rok | 209,6 m³/d |
| Średni pobór z ujęć podany w v6 | 774 + 502,98 + 10 | **1 286,98 m³/d** |
| Straty wynikające z poboru | (1 286,98 − 249,7) ÷ 1 286,98 | **80,6%** |

Rozdział 5.1 podaje obie wielkości w jednym zdaniu, bez wyjaśnienia. Możliwe, że pobory to wartości z pozwoleń wodnoprawnych, a nie pomiary, albo że część wody trafia poza gminę. To hipotezy, które musi rozstrzygnąć ZWiK. Do tego czasu nie należy opierać argumentacji na wskaźniku 45,63%.

### Pozostałe liczby

| Waga | Miejsce w v6 | Problem | Zalecenie |
|---|---|---|---|
| K | 2.2, ramka o korekcie | Kwestionariusz podaje dla Gór Miechowskich pobór średni 10 m³/**h**, maksymalny 3,3 m³/h i zasoby 6,5 m³/h. Dane są błędne, ale zmiana na 10 m³/**d** jest domysłem autora podanym jako fakt. | Uzyskać pisemne sprostowanie ZWiK; ramkę usunąć. |
| K | 2.3 i 5.1 | „Populacja ok. 2 500 osób przyjęta przez ZWiK”. Tej liczby nie ma w kwestionariuszu; ZWiK podał 2 364 mieszkańców. Wartość 2 500 wynika z odwrócenia wskaźnika 99,89 l. | Usunąć. Zapytać ZWiK o sposób obliczenia 99,89 l. |
| K | 5.3 | Zapas 700 m³ „na 13,6 / 27,2 / 81,8 doby” zakłada natychmiastowe racjonowanie i szczelną sieć. Przy zwykłym poborze ze stratami (459 m³/d) wystarcza na **ok. 1,5 doby**, czyli krócej, niż trwała przerwa z 2025 r. | Pokazać oba warianty. Wariant 1,5 doby uzasadnia agregaty, a 81,8 doby je podważa. |
| K | 3.2 | 14 awarii w latach 2023–2026 na 85,2 km daje 0,04 uszk./km/rok. Według klasyfikacji Kwietniewskiego do 0,1 to **niska** awaryjność. | Nie argumentować ogólną awaryjnością. Oprzeć się na skutkach i czasie przerw oraz na stanie rur ocynkowanych. |
| W | 5.2 | Wariant 3 425 osób dolicza uczniów, DPS i ewakuowanych, którzy w dużej części są mieszkańcami. Przypis opisuje ich jako „napływowych”. | Zastąpić uzasadnioną liczbą osób spoza gminy. |
| W | 2.3 | 105,8 l/os./d liczone na wszystkich mieszkańców. Dla przyłączonych (84%, ok. 1 983 osoby) wychodzi 125,9 l. | Podać obie wartości z opisem, że sprzedaż obejmuje też odbiorców innych niż gospodarstwa. |
| Ś | 2.3 | Straty 76 430 m³/rok zamiast 76 494. | Poprawić po uzyskaniu danych pomiarowych. |

## 3.2. Zagrożenia bez odpowiedzi w zakresie inwestycji

| Waga | Zagrożenie w diagnozie | Co jest w planie | Czego brakuje |
|---|---|---|---|
| K | 2 km „wyeksploatowanych” rur ocynkowanych w Górach Miechowskich | Nowy odcinek 1,6 km do Dosłońca | Wymiany tych rur, w projekcie albo w planie gminy poza projektem |
| K | Skażenia mikrobiologiczne (2025, 2026) i chloraminy (2026) | Paczkowarka, która łagodzi skutek, a nie przyczynę | Dezynfekcji (np. UV), monitoringu jakości, analizy przyczyn |
| K | Straty wody 45,63% | SCADA, czujniki ciśnienia, szafy | Przepływomierzy strefowych, stref DMA, wykrywania wycieków, wartości docelowej |
| W | Rury wznoszące w studniach (R = 48) | Przekazane do bieżącej eksploatacji | Wymiany lub uzasadnienia jej pominięcia |
| W | Sabotaż i skażenie celowe | Tabela 4.2 obiecuje „ochronę obiektów” | Ogrodzeń, włazów, alarmów, monitoringu wizyjnego |
| W | Cyberzagrożenia po wdrożeniu SCADA | Praca offline | Zabezpieczeń teleinformatycznych i pozycji w macierzy ryzyka |
| W | Susza | Ograniczenie strat, spięcie sieci | Danych o zwierciadle wody i rezerwowego źródła |
| W | Brak punktów szybkiego napełniania cystern (rozdz. 6) | Nic | **Zadania, choć luka jest nazwana, a wydatek kwalifikowalny** |

## 3.3. Zadania ze słabym uzasadnieniem

| Waga | Zadanie | Zarzut | Co uzupełnić |
|---|---|---|---|
| K | Spięcie 1,6 km | Gmina podała „budowę wodociągu Góry Miechowskie – Dosłońce”. „Spięcie pierścieniowe” to interpretacja: jedno połączenie dwóch układów daje drugostronne zasilanie, ale nie musi tworzyć pierścienia. Ujęcie Góry (6,5 m³/h) nie zastąpi Racławic (81 m³/h). | Obliczenia hydrauliczne, kierunek zasilania, liczba odbiorców, trasa, skutki mieszania wód |
| K | Spięcie jako odpowiedź na Kościejów | Przyczyną było zapowietrzenie sieci przy montażu zasuwy w Dosłońcu, a nie brak połączenia. | Usunąć ten argument albo dowieść związku |
| K | Modernizacja 3 zbiorników | W inwentaryzacji są **4** (2 × 300 i 2 × 50 m³). Nie podano ich stanu ani zakresu prac. | Które zbiorniki, stan techniczny, zakres |
| W | 4 agregaty | Brak mocy, przypisania i zapasu paliwa. SZR „przy 3 obiektach” nie wynika z kwestionariusza. | Bilans mocy, autonomia w godzinach, m³/d przy zasilaniu awaryjnym |
| W | SCADA w 3 obiektach | Nie wiadomo, w których; systemów jest 5. | Lista obiektów i mierzonych parametrów |
| W | Paczkowarka | ZWiK ma już taką. Jej niedostępność w kryzysie to założenie autora. | Wydajność, źródło czystej wody, obsługa, stanowisko ZWiK |
| Ś | Hydranty i zasuwy | Brak liczby i lokalizacji. | Zestawienie |

## 3.4. Zgodność z wymaganiami Załącznika 2

| Wymagany element | Stan | Waga | Co dopisać |
|---|---|---|---|
| Opis systemu całej gminy | częściowo | W | Schemat 5 systemów. Nie wiadomo, skąd wodę mają Kalina Lisiniec i Kalina Rędziny (ujęć jest 3). |
| Stan techniczny, wiek, awaryjność | częściowo | **K** | Wiek sieci, stan ujęć, pomp i zbiorników, awarie z lokalizacją |
| Ludność i zapotrzebowanie | spełniony | – | – |
| Obiekty priorytetowe | częściowo | W | Nazwy, adresy, system zasilający |
| Przerwy w zasilaniu | spełniony | – | Zasięg i data zdarzenia z 2025 r. |
| Susza i spadek wydajności ujęć | częściowo | W | Dane hydrogeologiczne |
| Skażenie i awarie technologiczne | częściowo | W | Analiza trzech decyzji sanepidu |
| Konflikt zbrojny | spełniony | – | Skrócić, usunąć ogólniki |
| Działania gminy, także poza projektem | częściowo | W | Lista z terminami i źródłami finansowania |
| Wykazanie wkładu w 2,5 dm³/os./d | częściowo | **K** | Wyliczenie dla każdego zadania: ile osób, ile m³/d |

Ponadto:

- **(K)** Brak kosztów zadań i mierzalnych wskaźników z wartością bazową i docelową.
- **(W)** Dokument nazywa się „uniwersalnym” i ani razu nie wymienia programu FEM ani Działania 13.1.
- **(W)** Zakres analizy z § 5 rozporządzenia MSWiA (Dz.U. 2025 poz. 1201) jest niepełny: brak m.in. gęstości zaludnienia, map powodziowych, planów zarządzania kryzysowego, epidemii i pożarów.
- **(W)** Zgodność z DNSH i odporność klimatyczna są tylko deklarowane. Brak odniesienia do ekspertyzy DNSH dla FEM (uchwała ZWM nr 33/26).
- **(Ś)** Brak odniesienia do „Programu inwestycyjnego w zakresie poprawy jakości i ograniczenia strat wody”, wymaganego dla projektu.
- **(Ś)** Brak ryzyka po inwestycji, czyli efektu projektu w macierzy.

## 3.5. Twierdzenia wymagające dowodu

| Waga | Twierdzenie w v6 | Stan źródeł |
|---|---|---|
| W | W 2025 r. „cała gmina została pozbawiona wody” | Kwestionariusz potwierdza przerwę 2–3 dni i brak agregatów, nie zasięg braku wody. |
| W | Rury ocynkowane mają „podwyższoną awaryjność” | Kwestionariusz podaje tylko materiał i długość. |
| W | Obiekty w strefie wody stuletniej | Brak map w plikach; v6 pisze też o braku dużych rzek i zadań w PZRP. |
| W | Prognozy klimatyczne RCP 8.5 (+160%, +3,5°C) | Źródłowej analizy klimatycznej nie ma w repozytorium ani w bibliografii v6. |
| W | Dane ze Strategii Rozwoju 2022–2030 | Dokumentu nie ma w repozytorium. |
| W | Wiatr 12–14 m/s jako przyczyna wielodobowych przerw | To silny, ale nie niszczący wiatr. Lepiej oprzeć się na zdarzeniu z 2025 r. |
| Ś | Awaryjny dowóz wody do Kościejowa | Podaje to tylko listopadowa wersja analizy. |

## 3.6. Redakcja

- Tytuły rozdziałów nie mają stylów nagłówków, a dokument nie ma spisu treści, numeracji tabel, wykresów ani map.
- Te same fakty (45,63%, brak SZR, 2 361 osób) powtarzają się w kilku rozdziałach. Wystarczy podać je raz i odsyłać do tabel.
- Szczegóły taryfy i uwaga o omyłce w znaku decyzji są w diagnozie zbędne.
- Zwroty „realnie wzmacnia”, „przybliża system”, „usprawnia” trzeba zastąpić liczbami.
- Publikator ustawy o zbiorowym zaopatrzeniu w wodę: v6 podaje Dz.U. 2024 poz. 757 (jak regulamin), a materiały źródłowe Dz.U. 2026 poz. 126. Należy sprawdzić aktualny tekst jednolity.

# 4. Dane do pozyskania

| Nr | Waga | Dane | Od kogo |
|---|---|---|---|
| 1 | K | Zmierzona produkcja z każdego ujęcia (2023–2026), straty w m³, ewentualna sprzedaż poza gminę | ZWiK |
| 2 | K | Pisemne sprostowanie poboru dla Gór Miechowskich i sposobu obliczenia 99,89 l/os./d | ZWiK |
| 3 | K | Schemat 5 systemów, źródło wody dla obu Kalin, liczba mieszkańców w każdym systemie | ZWiK |
| 4 | K | Trasa i obliczenia hydrauliczne odcinka 1,6 km | ZWiK / projektant |
| 5 | K | Które 3 zbiorniki, ich stan i zakres prac; czy woda z nich spływa grawitacyjnie | ZWiK |
| 6 | K | Moc pomp, dobór i lokalizacja agregatów, zapas paliwa | ZWiK / projektant |
| 7 | K | Szacunkowy koszt każdego zadania | Gmina |
| 8 | W | Wiek sieci, rejestr awarii z lokalizacją, osobno dla rur ocynkowanych | ZWiK |
| 9 | W | Decyzje sanepidu: parametry, daty, czas trwania, działania naprawcze | ZWiK / PPIS |
| 10 | W | Przerwa z 2025 r. i Kościejów: daty, zasięg, liczba osób, dowóz wody | Gmina / ZWiK |
| 11 | W | Strefy ochronne ujęć i ocena ryzyka obszaru zasilania | ZWiK / Wody Polskie |
| 12 | W | Obiekty SCADA, liczba hydrantów i zasuw, wydajność paczkowarki | Gmina / ZWiK |
| 13 | W | Nazwy i adresy obiektów priorytetowych | Gmina |
| 14 | W | Strategia Rozwoju, plan zarządzania kryzysowego, analiza klimatyczna, mapy powodziowe | Gmina |
| 15 | W | PFU, prawo do nieruchomości, zgodność z planem miejscowym | Gmina |
| 16 | Ś | Pogłowie zwierząt (próg 7,5 dm³ obejmuje ich potrzeby) i głębokość zwierciadła wody | Gmina / ZWiK |

# 5. Proponowany spis treści

Układ odpowiada kolejności wymagań Załącznika 2, dzięki czemu oceniający szybko odnajdzie każdy element. Tytuł powinien wskazywać program i Działanie 13.1.

**Streszczenie** (1 strona: problem, dowody, zakres, efekty w liczbach)

**1. Podstawa i zakres opracowania**

- 1.1. Cel, program i Działanie 13.1
- 1.2. Podstawy prawne
- 1.3. Źródła danych i ich ograniczenia
- 1.4. Tabela zgodności z wymaganiami naboru

**2. System zaopatrzenia w wodę Gminy Racławice**

- 2.1. Ludność, zabudowa, własność i operator
- 2.2. Układ pięciu systemów wodociągowych (schemat i mapa)
- 2.3. Ujęcia, uzdatnianie i zbiorniki
- 2.4. Sieć: długość, materiał, wiek

**3. Stan techniczny i zdolność operacyjna**

- 3.1. Bilans wody i straty
- 3.2. Awarie i przerwy w dostawach 2022–2026
- 3.3. Jakość wody i decyzje sanepidu
- 3.4. Zasilanie, sterowanie i łączność
- 3.5. Środki dystrybucji awaryjnej

**4. Zapotrzebowanie na wodę w sytuacji kryzysowej**

- 4.1. Ludność i trzy progi dostaw
- 4.2. Obiekty priorytetowe i punkty ewakuacji
- 4.3. Zdolność dostaw dziś: scenariusze przerwy w zasilaniu, skażenia i awarii sieci

**5. Analiza zagrożeń**

- 5.1. Naturalne i klimatyczne
- 5.2. Techniczne i jakościowe
- 5.3. Energetyczne
- 5.4. Celowe działania człowieka: konflikt zbrojny, sabotaż, cyberataki
- 5.5. Pozostałe zagrożenia z § 5 rozporządzenia MSWiA

**6. Ocena ryzyka**

- 6.1. Metoda i uzasadnienie ocen
- 6.2. Macierz ryzyka przed inwestycją
- 6.3. Punkty krytyczne systemu

**7. Diagnoza potrzeb**

- 7.1. Luki i ich skutki
- 7.2. Potrzeby całej gminy i ich priorytety

**8. Program działań**

- 8.1. Zadania w projekcie: zakres, parametry, koszt
- 8.2. Działania poza projektem
- 8.3. Powiązanie: zagrożenie – luka – zadanie – wskaźnik

**9. Efekty**

- 9.1. Zdolność dostaw po inwestycji (2,5 / 7,5 / 15 dm³/os./d)
- 9.2. Wskaźniki: wartości bazowe i docelowe
- 9.3. Ryzyko po inwestycji

**10. Zgodność z zasadami i dokumentami**

- 10.1. Odporność na zmiany klimatu i DNSH
- 10.2. Ochrona drzew i dostępność
- 10.3. Dokumenty strategiczne i Program inwestycyjny

**11. Gotowość do realizacji i harmonogram**

**Załączniki:** mapa i schemat systemu, rejestr awarii, obliczenia, dokumenty źródłowe

# 6. Szacunkowa punktacja

Szacunek roboczy na podstawie Załącznika 1, liczony jako punkty × waga. Nie zastępuje oceny komisji.

| Kryterium | Maks. | Ostrożnie | Optymistycznie | Od czego zależy |
|---|---|---|---|---|
| Poziom dostaw kryzysowych | 4 | 2 | 4 | Wykazanie 15 dm³ obliczeniami, a nie deklaracją |
| Kompleksowość | 10 | 6 | 10 | Patrz niżej |
| Zwodociągowanie (84%) | 9 | 3 | 3 | Stałe |
| Obszar (poniżej 10 tys. mieszkańców) | 9 | 9 | 9 | Stałe |
| Ochrona roślin | 2 | 1 | 2 | Drugi punkt za zastosowanie „Standardu ochrony drzew”, którego v6 nie wymienia |
| Stan przygotowania | 12 | 0–3 | 3 | Bez PFU i dokumentacji warunki nawet na 1 pkt nie są spełnione |
| **Razem** | **46** | **21–24 (46–52%)** | **31 (67%)** | Próg pozytywnej oceny: 40%, czyli 18,4 pkt |

**Kompleksowość – 4 z 10 punktów są niepewne:**

- *Dywersyfikacja źródeł (2 pkt).* Kryterium wymienia studnie, ujęcia awaryjne i punkty poboru wody. Spięcia sieci nie wymienia.
- *Jakość i rezerwy (2 pkt).* Kryterium wymaga systemów uzdatniania lub **zwiększenia** pojemności. Sama modernizacja zbiorników może nie wystarczyć.

**Zmiany zakresu, które najbardziej poprawiają wynik i spójność:**

1. Punkty poboru wody z szybkim napełnianiem cystern. Zamykają nazwaną lukę i mogą wesprzeć punkty za dywersyfikację.
2. Dezynfekcja UV lub stały pomiar jakości wody. Odpowiada na trzy decyzje sanepidu i kryterium jakości.
3. PFU z prawem do nieruchomości i zgodnością planistyczną: 2 pkt × 3 = 6, wynik optymistyczny rośnie do 34.
4. Przepływomierze strefowe. Bez nich nie da się wykazać spadku strat.

Punkty 1, 2 i 4 to propozycje do decyzji gminy i ZWiK. Dofinansowanie UE wynosi najwyżej 75% i 3 mln zł, więc zakres trzeba zestawić z kosztami. Jeśli wniosek już złożono, zmiany nie mogą istotnie zmieniać projektu (§ 22 ust. 7).

# 7. Proponowane wykresy i tabele

## Wykresy, schematy i mapy

| Nr | Grafika | Co ma udowodnić | Rozdział | Dane |
|---|---|---|---|---|
| R1 | Zapas 700 m³ w dobach: zwykły pobór ze stratami, sama sprzedaż, progi 15 / 7,5 / 2,5 dm³, z linią przerwy 2–3 dni z 2025 r. | Bez zasilania rezerwowego zapas kończy się przed końcem przerwy | 4.3 | częściowo: produkcja 459 m³/d do potwierdzenia |
| R2 | Oś czasu zdarzeń 2022–2026 | Zagrożenia już się zdarzyły | 3.2 | **są** (daty roczne) |
| R3 | Awarie w latach 2022–2026, z podziałem na sieć i rury wznoszące | Rzeczywista skala i rodzaj awarii | 3.2 | **są** |
| R4 | Mapa ciepła ryzyka przed inwestycją i po niej | Efekt projektu | 6.2, 9.3 | przed: **są**; po: do oceny |
| R5 | Zapotrzebowanie kryzysowe a możliwości cysterny (5 m³ na kurs) | Skala luki w dystrybucji | 4.3 | **są** |
| R6 | Obiekty priorytetowe według liczby osób | Kogo trzeba chronić w pierwszej kolejności | 4.2 | **są** |
| R7 | Bilans wody: produkcja, sprzedaż, straty | Skala strat | 3.1 | **brak**: czeka na dane ZWiK |
| R8 | Pobór a zasoby każdego ujęcia | Rezerwa wydajności | 2.3 | **brak**: pobory do wyjaśnienia |
| R9 | Struktura sieci według materiału i wieku | Gdzie są najsłabsze odcinki | 2.4 | materiał: są; wiek: brak |
| R10 | Schemat 5 systemów ze stanem przed inwestycją i po niej | Sens spięcia sieci | 2.2, 8.1 | **brak** |
| R11 | Mapa gminy: ujęcia, zbiorniki, obiekty priorytetowe, zadania | Zasięg całej gminy | 2.2 | **brak** |
| R12 | Zmiany klimatu: dni upalne i opady ekstremalne | Uzasadnienie adaptacji | 5.1 | są w v6, brak źródła |

## Tabele

| Nr | Tabela | Rozdział | Uwagi |
|---|---|---|---|
| T1 | Zgodność z wymaganiami Załącznika 2 (element, rozdział, strona) | 1.4 | Ułatwia pracę komisji |
| T2 | Paszport systemów: źródło, ludność, zbiorniki, zasilanie, sterowanie | 2.2 | Zastąpi opisy rozproszone po v6 |
| T3 | Rejestr zdarzeń: data, miejsce, przyczyna, czas, liczba osób | 3.2 | Najważniejszy dowód |
| T4 | Bilans mocy: obiekt, pompy, agregat, godziny pracy, m³/d | 8.1 | Dowód dla progu 15 dm³ |
| T5 | Uzasadnienie ocen P, C i W dla każdego zagrożenia | 6.1 | Dziś oceny nie mają uzasadnienia |
| T6 | Zagrożenie – luka – zadanie – koszt – wskaźnik | 8.3 | Serce dokumentu |
| T7 | Wskaźniki z wartością bazową i docelową | 9.2 | Patrz niżej |
| T8 | Działania poza projektem: termin, koszt, źródło | 8.2 | Wymóg pełnego obrazu potrzeb gminy |

**Wskaźniki z Załącznika 6 do rozważenia w T7:** długość wybudowanej sieci (1,6 km), liczba wspartych systemów zasilania awaryjnego (PROG-FEMPP53), ludność zabezpieczona dostawami wody w kryzysie (PROG-FEMPR54), ludność przyłączona do udoskonalonych systemów (RCR041) i straty wody (RCR043, tylko dla sieci objętej projektem). Wskaźnik inteligentnych systemów zarządzania (PLRO234) obejmuje GIS lub model hydrauliczny z monitoringiem, więc sama SCADA może nie wystarczyć.

# 8. Kolejność dalszych prac

1. Ustalić status wniosku i oceny ryzyka obszaru zasilania ujęć.
2. Wysłać do ZWiK i gminy pytania z rozdziału 4, zaczynając od pozycji 1–7.
3. Usunąć z v6 twierdzenia bez pokrycia (rozdziały 3.1 i 3.5).
4. Uzgodnić zakres inwestycji (rozdziały 3.2, 3.3 i 6).
5. Przygotować grafiki R2, R3, R5 i R6, do których dane już są.
6. Przeredagować dokument według nowego spisu treści, a na końcu powtórzyć audyt.
