## Tim

Ilija Jordanovski, SV 73/2022

## Asistent

Teodor Sakal Francišković

## Definicija problema

Digitalizacija fizičkih tabela za praćenje navika na osnovu fotografije. Program prima sliku tabele(na papiru, tabli, itd...), prepoznaje njenu strukturu i sadržaj(nazive aktivnosti i dnevne oznake) i na osnovu tih podataka generiše digitalnu reprezentaciju u mašinski čitljivom formatu.

### Primer:

Ulaz: 

![Image](https://github.com/user-attachments/assets/e59ce387-1ee9-42af-a374-755c461483d5)

Izlaz:

```json
{
  "month": "Фебруар",
  "habits": [
    {
      "name": "тренинг",
      "days": [1,0,1,1,0, ...]
    },
    {
      "name": "читање",
      "days": [1,1,0,1,1, ...]
    },
    {
      "name": "програмирање",
      "days": [1,0,0,1,1, ...]
    },
    ...
  ],
}
```
## Motivacija problema

Digitalizacija tabela omogućava lakšu vizualizaciju i analizu podataka, koji se mogu iskoristiti za dalju obradu, kao što je praćenje napretka. 

## Skup podataka

Skup podataka sadrži veliki broj fotografija rukom pisanih ćiriličnih i latiničnih slova, i podeljen je na skupove za treniranje, testiranje i evaluaciju. Može se pronaći na sledećoj adresi:

https://www.kaggle.com/datasets/nenadlukic/openwrite-dataset/

## Metodologija

Sistem se sastoji od 3 glavna koraka:

### 1. Detekcija strukture tabele

- Obuhvata identifikaciju granica tabele i njenih ćelija kako bi se mogla rekonstruisati matrica redova i kolona. Zadatak se svodi na detekciju pravih linija, za šta se koristi Hough metoda.

### 2. Prepoznavanje naziva navika

- Sistem izdvaja tekstualne oznake u redovima koji predstavljaju nazive navika. Za ovo se koristi neuronska mreža trenirana nad skupom podataka fotografija rukom pisanih slova. Sistem prepoznaje i ćirilicu i latinicu.
 
### 3. Prepoznavanje popunjenih polja

- Slika ćelije se binarizuje tako što se razdvaja sadržaj od pozadine, popunjena ćelija je ona u kojoj veličina sadržaja čini određeni udeo veličine fotografije polja.

## Evaluacija

Celokupni sistem biće evaluiran na osnovu rezultata evaluacije svakog pojedinačnog koraka:

#### Detekcija strukture tabele - F1 na osnovu preciznosti i odziva
$$
Precision = \frac{\text{broj ispravno detektovanih linija}}{\text{ukupan broj linija koje je sistem detektovao}}
$$
$$
Recall = \frac{\text{broj ispravno detektovanih linija}}{\text{ukupan broj stvarnih linija}}
$$
$$
F1 = 2 \cdot \frac{Precision \cdot Recall}{Precision + Recall}
$$

#### Prepoznavanje naziva navika - Levenštajnovo rastojanje i tačnost po karakteru

Neuronska mreža biće evaluirana metrikom character-level accuracy, a prepoznavanje reči će biti evaluirano prosečnom Levenštajnovom distancom po reči

#### Prepoznavanje popunjenih polja - preciznost

$$
Accuracy = \frac{\text{broj pravilno klasifikovanih ćelija}}{\text{ukupan broj ćelija}}
$$
