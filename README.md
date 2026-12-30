# Traffic Sign Recognition – rozpoznawanie znaków drogowych

Celem projektu jest zaprojektowanie, implementacja i przetestowanie potoku wykrywania oraz klasyfikacji znaków drogowych z wykorzystaniem klasycznych metod przetwarzania obrazu i uczenia maszynowego.

Projekt opiera się na autorskim zbiorze danych, który przygotowałem samodzielnie, fotografując znaki drogowe w naturalnych warunkach. Obejmuje cały proces eksperymentalny – od akwizycji danych i przetwarzania obrazu, przez ekstrakcję cech, aż po uczenie klasyfikatora oraz analizę wyników.

**Status projektu:** zaimplementowana wersja bazowa (etap 2); rozpoczęta analiza błędów i przygotowanie optymalizacji (etap 3).



## Zbiór danych

Podczas zbierania danych uwzględniłem zróżnicowane oświetlenie, cienie, odległości od obiektów, kąty obserwacji oraz elementy tła, które mogą utrudniać segmentację.

**[Zbiór danych – Dysk Google](https://drive.google.com/drive/folders/1qgMNpPgJHUDNbFQr3L3fJr9prOsZ97U5?usp=drive_link)**

Zdjęcia są uporządkowane w trzech katalogach: `zakazu`, `nakazu` i `ostrzegawcze`. W aktualnej wersji klasyfikator rozróżnia trzy konkretne znaki oraz dodatkową klasę innych znaków:

| Etykieta | Znaczenie |
| --- | --- |
| B-20 | STOP |
| C-12 | Ruch okrężny |
| A-5 | Skrzyżowanie dróg |
| Inny znak | Pozostałe oznakowane znaki |


![Przykładowe zdjęcia z autorskiego zbioru danych](assets/dane.png)


## Wykorzystane technologie

| Technologia | Zastosowanie |
| --- | --- |
| Python | Implementacja potoku przetwarzania i klasyfikacji |
| OpenCV | Przetwarzanie obrazu, segmentacja, morfologia i analiza konturów |
| NumPy, pandas | Obliczenia numeryczne i przygotowanie danych |
| scikit-learn | Standaryzacja cech, klasyfikacja SVM i ocena modelu |
| Matplotlib | Wizualizacja wyników |
| Jupyter Notebook / Google Colab | Środowisko realizacji eksperymentów |

## Potok przetwarzania obrazu

```mermaid
flowchart TD
    A[Obraz wejściowy] --> B[Przetwarzanie wstępne]
    B --> C[Segmentacja kolorów HSV]
    C --> D[Operacje morfologiczne]
    D --> E[Detekcja konturów i wyznaczenie ROI]
    E --> F[Ręczny wybór i etykietowanie ROI]
    F --> G[Ponowna segmentacja ROI i ekstrakcja cech]
    G --> H[Podział danych i standaryzacja cech]
    H --> I[Klasyfikacja SVM]
    I --> J[Ocena wyników i analiza błędów]
```

### 1. Przetwarzanie wstępne

- Proporcjonalne skalowanie obrazów do maksymalnego wymiaru 800 pikseli.
- Redukcja szumów za pomocą filtru Gaussa.
- Warunkowa korekcja kontrastu metodą CLAHE w kanale jasności przestrzeni Lab.

### 2. Segmentacja i detekcja ROI

Po konwersji obrazu do przestrzeni HSV tworzone są maski kolorów czerwonego, niebieskiego i żółtego. Maski są oczyszczane za pomocą otwarcia i zamknięcia morfologicznego. Następnie wykrywane są kontury zewnętrzne, filtrowane według pola powierzchni, i wyznaczane prostokątne obszary zainteresowania (ROI).

W aktualnej wersji wybór poprawnych ROI i przypisanie im etykiet odbywa się ręcznie. Wybrane fragmenty poddawane są ponownej segmentacji oraz analizie konturów zewnętrznych i wewnętrznych.


![Porównanie masek przed i po operacjach morfologicznych](assets/segmentacja.png)

Kolorem zielonym zaznaczono główny kontur zewnętrzny,
natomiast kolorem czerwonym kontury wewnętrzne.

Uwzględnienie konturów wewnętrznych umożliwia
rozróżnianie znaków o podobnym kształcie zewnętrznym
i kolorystyce, lecz różniących się symbolem wewnętrznym.

![Wizualizacja konturów roi](assets/kontury.png)

### 3. Ekstrakcja cech

Każdy poprawnie przetworzony ROI opisuje wektor **30 cech** obejmujący:

| Grupa cech | Przykłady |
| --- | --- |
| Geometryczne | Pola i obwody konturów, ich proporcje, zwartość, prostokątność, smukłość, współczynnik Malinowskiej |
| Momentowe | Niezmienniki momentowe Hu konturu zewnętrznego i największego konturu wewnętrznego po transformacji logarytmicznej |
| Topologiczne | Liczba Eulera i liczba konturów wewnętrznych |
| Barwne | Średnie i wariancje kanałów H i S przestrzeni HSV |

### 4. Klasyfikacja

Dane dzielone są na zbiór treningowy i testowy w proporcji 80:20 z zachowaniem proporcji klas. Cechy są standaryzowane za pomocą `StandardScaler` dopasowanego wyłącznie do zbioru treningowego. Następnie uczony jest klasyfikator SVM z jądrem RBF.

## Wyniki wersji bazowej

W notebooku zaraportowano następujące wyniki klasyfikacji:

| Metryka | Wynik |
| --- | ---: |
| Accuracy – zbiór treningowy | 97,79% |
| Accuracy – zbiór testowy | 100% |
| Precision (macro) | 1,00 |
| Recall (macro) | 1,00 |
| F1-score (macro) | 1,00 |
| Liczba próbek testowych | 35 ROI |


![Macierz pomyłek klasyfikatora SVM](assets/macierz_pomyłek.png)


Wyniki są wstępne i dotyczą klasyfikacji ręcznie wybranych ROI, a nie skuteczności całego procesu wykrywania znaków na zdjęciach. Przypadki nieudanej segmentacji były odrzucane. Niewielka liczebność zbioru testowego ogranicza możliwość oceny generalizacji modelu. 

## Analiza błędów i ograniczenia

Podczas testowania wersji bazowej zidentyfikowałem następujące problemy:

- Trudności w segmentacji znaków na tle o zbliżonej barwie.
- Łączenie znaków z tłem podczas zamknięcia morfologicznego, szczególnie w przypadku znaków ostrzegawczych.
- Pomijanie niewielkich znaków lub wykrywanie jedynie fragmentów obiektu.
- Wpływ elementów tła w ROI na wyznaczane cechy, m.in. liczbę Eulera.


![Przykład połączenia znaku z tłem podczas zamknięcia morfologicznego](assets/trudny_przypadek.png)


## Optymalizacja potoku – etap 3

Na podstawie problemów zidentyfikowanych podczas testowania wersji bazowej przeprowadziłem szereg eksperymentów mających na celu poprawę jakości segmentacji, optymalizację wektora cech oraz dobór hiperparametrów klasyfikatora SVM.

### 1. Optymalizacja segmentacji

Zmniejszyłem rozmiar jądra zamknięcia morfologicznego z 5×5 do 3×3 oraz obniżyłem próg minimalnej powierzchni wykrywanych konturów z 0,1% do 0,05% powierzchni obrazu. Wprowadzone zmiany pozwoliły na wyodrębnienie 10 dodatkowych ROI z wcześniej odrzuconych zdjęć.

W celu oceny wpływu rozmiaru jądra na jakość segmentacji przygotowałem ręcznie maski wzorcowe (Ground Truth) dla 11 zdjęć oraz porównałem uzyskane wyniki za pomocą współczynnika IoU (Intersection over Union).

| Zamknięcie morfologiczne | Średnie IoU | Mediana IoU |
|---|---:|---:|
| 5×5 | 0,8500 | 0,9372 |
| 3×3 | 0,7791 | 0,9372 |

Zmniejszenie rozmiaru jądra pozwoliło w niektórych przypadkach ograniczyć problem łączenia znaków z tłem, jednak pogorszyło segmentację części niewielkich znaków. Wyniki wskazują na zasadność dalszych badań nad adaptacyjnym doborem parametrów operacji morfologicznych.

### 2. Optymalizacja wektora cech

W celu ograniczenia wpływu tła na wartości wyznaczanych cech oraz redukcji wymiarowości wektora przeprowadziłem:

- Modyfikację sposobu wyznaczania liczby Eulera poprzez ograniczenie analizowanego obszaru do wnętrza głównego konturu znaku.
- Analizę korelacji pomiędzy cechami z wykorzystaniem współczynnika korelacji Pearsona.
- Analizę istotności cech metodami Mutual Information oraz Permutation Importance.
- Porównanie skuteczności klasyfikacji dla różnych liczebności wektora cech.
- Analizę stabilności wyboru cech w kolejnych podziałach danych.

Ostatecznie wybrałem **12 spośród 30 cech**, uzyskując redukcję wymiarowości wektora o **60%**.

### 3. Strojenie klasyfikatora SVM

Przeprowadziłem strojenie hiperparametrów klasyfikatora z wykorzystaniem metod Grid Search oraz Randomized Search.

Analizie poddałem:

- Rodzaj jądra klasyfikatora (liniowe, wielomianowe, RBF).
- Parametr regularyzacji C.
- Parametr gamma.
- Wpływ wag klas (class_weight).

W ramach Grid Search przetestowałem 55 konfiguracji hiperparametrów. Dodatkowo zastosowałem zagnieżdżoną walidację krzyżową w celu oceny skuteczności strojenia metodą Randomized Search.

Strojenie nie przyniosło dalszej poprawy skuteczności klasyfikacji, dlatego pozostawiłem parametry bazowe klasyfikatora SVM (kernel='rbf', C=1, gamma='scale').

### 4. Walidacja i porównanie wyników

Do oceny skuteczności poszczególnych optymalizacji wykorzystałem powtarzaną pięciokrotną walidację krzyżową (20 powtórzeń).

Ze względu na możliwość występowania kilku różnych znaków drogowych na jednym zdjęciu zastosowałem StratifiedGroupKFold z grupowaniem próbek według identyfikatora zdjęcia. Pozwala to zapobiec jednoczesnemu występowaniu ROI pochodzących z tego samego obrazu w zbiorze treningowym i walidacyjnym.

| Wariant | Liczba cech | Średnie accuracy |
|---|---:|---:|
| Wersja bazowa | 30 | 86,10% |
| Poprawiony sposób wyznaczania liczby Eulera | 30 | 87,85% |
| Selekcja cech | 12 | **92,07%** |
| Strojenie SVM | 12 | 91,88% |

### Podsumowanie optymalizacji

- Redukcja liczby cech z 30 do 12 (60%).
- Wzrost średniej dokładności klasyfikacji w walidacji krzyżowej o 5,97 p.p.
- Zmniejszenie odchylenia standardowego dokładności z 5,70 do 5,10 p.p.
- Ograniczenie wpływu elementów tła na wyznaczanie liczby Eulera.

Na wydzielonym zbiorze testowym klasyfikator wykorzystujący 12 cech uzyskał accuracy **88,24%** oraz F1-score macro **85,04%**.

## Dalszy rozwój

W kolejnych etapach projektu planuję skupić się na dalszej optymalizacji segmentacji oraz automatyzacji procesu wykrywania i rozpoznawania znaków drogowych.

Ze względu na skalowanie obrazów do maksymalnego wymiaru 800 pikseli zastosowanie filtra Gaussa o rozmiarze 5×5 może prowadzić do utraty istotnych szczegółów, szczególnie w przypadku niewielkich znaków drogowych. Potencjalnym rozwiązaniem jest zmniejszenie rozmiaru jądra filtra do 3×3, co może pozwolić na zachowanie większej liczby szczegółów oraz ograniczenie rozmywania krawędzi znaków.

Dalsze kierunki rozwoju projektu obejmują:

- [ ] Analizę wpływu rozmiaru jądra filtra Gaussa na jakość segmentacji.
- [ ] Adaptacyjny dobór parametrów operacji morfologicznych.
- [ ] Rozszerzenie zbioru danych o dodatkowe zdjęcia oraz nowe klasy znaków drogowych.
- [ ] Automatyzację wyboru ROI oraz odrzucania obiektów tła.
- [ ] Zmiana sposobu etykietowania znaków poprzez zapisywanie ich współrzędnych na oryginalnych zdjęciach zamiast indeksów wykrytych ROI.
- [ ] Ocenę skuteczności całego potoku wykrywania i klasyfikacji znaków na niezależnym zbiorze zdjęć.
## Uruchomienie projektu

Notebooki znajdują się w katalogu [`notebooks/`](notebooks/). Aktualna implementacja jest przygotowana do pracy w Google Colab.

1. Pobierz oryginalny zbiór zdjęć z [Dysku Google](https://drive.google.com/drive/folders/1qgMNpPgJHUDNbFQr3L3fJr9prOsZ97U5?usp=drive_link) i umieść go na swoim Dysku Google, zachowując nazwy plików oraz podkatalogi `zakazu`, `nakazu`, `ostrzegawcze`.
2. Otwórz aktualny notebook (`etap_3.ipynb`) w Google Colab i zamontuj Dysk Google.
3. Dostosuj zmienną `DATA_DIR` do lokalizacji folderu ze zdjęciami.
4. Uruchamiaj komórki kolejno od początku notebooka.

Jeśli wymagane biblioteki nie są dostępne w środowisku, zainstaluj je poleceniem:

```bash
pip install opencv-python numpy pandas matplotlib scikit-learn
```

**Uwaga:** etykiety w obecnej implementacji odwołują się do indeksów zdjęć i ROI, dlatego odtworzenie eksperymentu wymaga zachowania oryginalnego zbioru danych i kolejności wczytywania plików. Projekt nie jest jeszcze w pełni automatycznym narzędziem do rozpoznawania znaków na dowolnym zdjęciu.
