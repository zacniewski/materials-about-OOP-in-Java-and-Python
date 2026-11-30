# Wykład 10: Podstawowe klasy biblioteki Java

## Spis treści

- [1. Po co znać bibliotekę standardową?](#1-po-co-znać-bibliotekę-standardową)
- [2. Klasa `Object` - wspólny przodek wszystkich klas](#2-klasa-object---wspólny-przodek-wszystkich-klas)
- [3. `String` - niemutowalny typ tekstowy](#3-string---niemutowalny-typ-tekstowy)
- [4. `StringBuilder` - wydajne budowanie tekstu](#4-stringbuilder---wydajne-budowanie-tekstu)
- [5. Klasy opakowujące: `Integer`, `Double`, `Boolean`](#5-klasy-opakowujące-integer-double-boolean)
- [6. `Math` - operacje matematyczne](#6-math---operacje-matematyczne)
- [7. Tablice oraz klasa `Arrays`](#7-tablice-oraz-klasa-arrays)
- [8. Kolekcje: `List`, `Set`, `Map`](#8-kolekcje-list-set-map)
- [9. `Collections` i operacje pomocnicze](#9-collections-i-operacje-pomocnicze)
- [10. `Optional<T>`](#10-optionalt)
- [11. API dat i czasu: `java.time`](#11-api-dat-i-czasu-javatime)
- [12. Dobre praktyki](#12-dobre-praktyki)
- [13. Mini-zadania](#13-mini-zadania)
- [14. Podsumowanie](#14-podsumowanie)
- [Uzupełnienia](#uzupełnienia)
- [Podsumowanie](#podsumowanie)
- [Pytania kontrolne](#pytania-kontrolne)
- [Laboratorium](#laboratorium)

Ten moduł porządkuje najważniejsze klasy i interfejsy biblioteki standardowej Javy, z którymi student spotyka się niemal od razu przy pisaniu kodu obiektowego. Celem nie jest omówienie całego API, ale zrozumienie najczęściej używanych narzędzi i ich roli w projektowaniu klas.

## 1. Po co znać bibliotekę standardową?

W programowaniu obiektowym nie tworzymy wszystkiego od zera. Biblioteka standardowa:
- dostarcza sprawdzone abstrakcje,
- zmniejsza liczbę błędów,
- upraszcza kod,
- ujednolica styl pracy w projektach.

Zamiast pisać własną listę, mapę, klasę do daty albo parser liczb, zwykle korzystamy z gotowych elementów Javy.

```mermaid
mindmap
  root((Biblioteka standardowa Javy))
    java.lang
      Object
      String
      Math
      Integer
    java.util
      List
      Set
      Map
      Optional
      Collections
      Arrays
    java.time
      LocalDate
      LocalDateTime
      Duration
```

## 2. Klasa `Object` - wspólny przodek wszystkich klas

Każda klasa w Javie dziedziczy po `Object`, nawet jeśli nie zapisujemy tego jawnie.

Najważniejsze metody:
- `toString()` - tekstowa reprezentacja obiektu,
- `equals(Object other)` - porównywanie obiektów logicznie,
- `hashCode()` - wsparcie dla struktur haszujących,
- `getClass()` - informacja o typie w czasie działania.

Przykład:

```java
public class Book {
    private final String title;
    private final String author;

    public Book(String title, String author) {
        this.title = title;
        this.author = author;
    }

    @Override
    public String toString() {
        return "Book{title='" + title + "', author='" + author + "'}";
    }
}
```

Wynik działania (po utworzeniu obiektu i przekazaniu go do `System.out.println`):

```text
Book{title='Java', author='A. Nowak'}
```

Sama definicja klasy niczego nie wypisuje — tekst powstaje po wywołaniu `toString()` przez `println`.

Wnioski praktyczne:
- własne klasy warto wyposażać w sensowne `toString()`,
- jeśli obiekty mają być porównywane "po zawartości", trzeba przemyśleć `equals()` i `hashCode()`,
- `Object` jest fundamentem polimorfizmu i kolekcji.

## 3. `String` - niemutowalny typ tekstowy

`String` jest jedną z najważniejszych klas w Javie.

Cechy:
- jest niemutowalny (`immutable`),
- bezpieczny do współdzielenia,
- wspiera wiele metod pomocniczych, np. `length()`, `substring()`, `contains()`, `equals()`, `toLowerCase()`.

```java
String firstName = "Anna";
String lastName = "Nowak";
String fullName = firstName + " " + lastName;

System.out.println(fullName.length());
System.out.println(fullName.toUpperCase());
System.out.println(fullName.contains("Now"));
```

Wynik działania:

```text
10
ANNA NOWAK
true
```

Ważna uwaga:
- do porównywania napisów używamy `equals()`, nie `==`.

```java
String a = new String("Java");
String b = new String("Java");

System.out.println(a == b);      // false
System.out.println(a.equals(b)); // true
```

Wynik działania:

```text
false
true
```

`a` i `b` wskazują różne obiekty o tej samej zawartości. Literał `"Java"` jest współdzielony w puli napisów, ale `new String(...)` tworzy osobny obiekt:

```mermaid
flowchart LR
    pool["Pula napisów"] --> literal["literał Java"]
    a["a"] --> objectA["obiekt String A"]
    b["b"] --> objectB["obiekt String B"]
    literal --> value["niemutowalna zawartość: Java"]
    objectA --> value
    objectB --> value
    objectA -. "== false" .-> objectB
```

Obiekty `String` są różne, choć mają tę samą zawartość; implementacja może współdzielić niemutowalną tablicę znaków.

## 4. `StringBuilder` - wydajne budowanie tekstu

Jeśli łączymy napisy w pętli, lepiej użyć `StringBuilder`.

```java
StringBuilder sb = new StringBuilder();

for (int i = 1; i <= 3; i++) {
    sb.append("Linia ");
    sb.append(i);
    sb.append('\n');
}

String result = sb.toString();
System.out.println(result);
```

Wynik działania:

```text
Linia 1
Linia 2
Linia 3

```

Uproszczony obraz bufora w OpenJDK 21. Dla tych znaków używana jest tablica `byte[]`; `count` oznacza liczbę znaków, a pojemność tablicy jest większa lub równa `count`.

```mermaid
flowchart TD
    first["Po iteracji 1: Linia 1\\n | count=8 | capacity=16"]
    second["Po iteracji 2: Linia 1\\nLinia 2\\n | count=16 | capacity=16"]
    grow["Dopisanie Linia 3\\n przekracza capacity 16"]
    third["Po iteracji 3: trzy linie | count=24 | capacity=34"]
    first --> second --> grow --> third
```

Wartości `capacity` opisują implementację OpenJDK, a nie publiczny kontrakt `StringBuilder`.

Kiedy używać:
- raporty tekstowe,
- eksport CSV,
- składanie większych komunikatów,
- wielokrotne dopisywanie fragmentów tekstu.

## 5. Klasy opakowujące: `Integer`, `Double`, `Boolean`

Typy prymitywne (`int`, `double`, `boolean`) nie są obiektami. Ich odpowiedniki obiektowe to:
- `Integer`,
- `Double`,
- `Boolean`,
- `Long`, `Float`, `Character`, `Byte`, `Short`.

Przykład:

```java
Integer x = 10;      // autoboxing
int y = x + 5;       // auto-unboxing

double value = Double.parseDouble("3.14");
int number = Integer.parseInt("42");

System.out.println("x = " + x + ", y = " + y);
System.out.println("value = " + value + ", number = " + number);
```

Wynik działania:

```text
x = 10, y = 15
value = 3.14, number = 42
```

Autoboxing opakowuje `int` w `Integer`, a unboxing pobiera wartość prymitywną. Dla wartości z zakresu cache'u `Integer` porównanie referencji może zwrócić `true`; do porównywania wartości zawsze używamy `equals()`.

```mermaid
flowchart LR
    primitive["int 10"] -->|"autoboxing"| boxed["Integer 10"]
    boxed -->|"unboxing i + 5"| result["int 15"]
    a["Integer a = 127"] --> cached["obiekt cache 127"]
    b["Integer b = 127"] --> cached
    c["Integer c = 128"] --> objectC["obiekt Integer 128"]
    d["Integer d = 128"] --> objectD["inny obiekt Integer 128"]
```

Wartości `-128`–`127` są buforowane przez specyfikację konwersji boxing; zachowanie dla większego zakresu może zależeć od implementacji i konfiguracji JVM.

W praktyce są potrzebne m.in.:
- w kolekcjach (`List<Integer>`),
- w generics,
- przy parsowaniu danych wejściowych.

## 6. `Math` - operacje matematyczne

Klasa `Math` udostępnia statyczne metody pomocnicze.

```java
double radius = 3.0;
double area = Math.PI * Math.pow(radius, 2);

System.out.println(Math.sqrt(25));
System.out.println(Math.max(10, 15));
System.out.println(area);
```

Wynik działania:

```text
5.0
15
28.274333882308138
```

Najczęściej używane metody:
- `abs`,
- `max`, `min`,
- `pow`,
- `sqrt`,
- `round`,
- `random`.

## 7. Tablice oraz klasa `Arrays`

Tablica ma stały rozmiar. Gdy rozmiar danych się zmienia, zwykle lepiej użyć kolekcji.

```java
int[] values = {4, 1, 7, 2};
Arrays.sort(values);
System.out.println(Arrays.toString(values));
```

Stan tablicy przed i po sortowaniu:

```mermaid
flowchart LR
    before["values: [4, 1, 7, 2]"] --> sort["Arrays.sort(values)"] --> after["values: [1, 2, 4, 7]"]
```

Wynik działania:

```text
[1, 2, 4, 7]
```

Przydatne metody:
- `Arrays.sort(...)`,
- `Arrays.toString(...)`,
- `Arrays.copyOf(...)`,
- `Arrays.asList(...)`.

```java
String[] names = {"Jan", "Anna", "Ola"};
String[] copy = Arrays.copyOf(names, names.length);
System.out.println(Arrays.toString(copy));
```

Wynik działania:

```text
[Jan, Anna, Ola]
```

## 8. Kolekcje: `List`, `Set`, `Map`

### `List`
Uporządkowana kolekcja elementów, dopuszcza duplikaty.

```java
List<String> students = new ArrayList<>();
students.add("Anna");
students.add("Piotr");
students.add("Anna");

System.out.println(students.get(0));
System.out.println(students.size());
```

Wynik działania:

```text
Anna
3
```

W `ArrayList` elementy są ułożone w wewnętrznej tablicy `elementData`; poniżej pokazano trzy użyte miejsca oraz przykładową pojemność OpenJDK 21.

```mermaid
flowchart LR
    list["ArrayList: size=3, capacity=10"] --> e0["elementData[0]: Anna"]
    list --> e1["elementData[1]: Piotr"]
    list --> e2["elementData[2]: Anna"]
    list --> empty["elementData[3..9]: puste"]
```

Szczegóły `elementData` i pojemności są wewnętrzną implementacją; API udostępnia między innymi `size()`, ale nie metodę odczytu pojemności.

#### Demonstracja rozrostu `ArrayList`

Poniższy kompletny program dodaje jedenaście elementów. Wewnętrzna pojemność nie jest wypisywana, ponieważ nie należy do publicznego API.

```java
import java.util.ArrayList;
import java.util.List;

public class ArrayListRozrost {
    public static void main(String[] args) {
        List<Integer> liczby = new ArrayList<>();

        for (int i = 1; i <= 11; i++) {
            liczby.add(i);
            if (i == 1 || i == 10 || i == 11) {
                System.out.println("Po dodaniu " + i + " elementu: size="
                        + liczby.size() + ", lista=" + liczby);
            }
        }
    }
}
```

Wynik działania:

```text
Po dodaniu 1 elementu: size=1, lista=[1]
Po dodaniu 10 elementu: size=10, lista=[1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
Po dodaniu 11 elementu: size=11, lista=[1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11]
```

Schemat dla typowego `new ArrayList<>()` w OpenJDK 21: tablica jest tworzona przy pierwszym dodaniu, a po zapełnieniu pojemność rośnie z 10 do 15.

```mermaid
flowchart LR
    empty["Przed dodaniem: size=0, capacity=0"] --> first["Po pierwszym: size=1, capacity=10"]
    first --> full["Po dziesiątym: size=10, capacity=10"]
    full --> grown["Po jedenastym: size=11, capacity=15"]
```

### `Set`
Zbiór unikalnych elementów.

```java
Set<String> tags = new HashSet<>();
tags.add("java");
tags.add("oop");
tags.add("java");

System.out.println(tags.size()); // 2
```

Wynik działania:

```text
2
```

`HashSet` jest oparty na `HashMap`: element jest przechowywany jako klucz, a powtórne dodanie równego klucza nie tworzy drugiego elementu. Dla przykładowych literałów na JVM z tablicą 16 kubełków:

```mermaid
flowchart LR
    bucket1["kubełek 1"] --> oop["oop"]
    bucket3["kubełek 3"] --> java["java"]
    duplicate["dodaj ponownie java"] --> existing["istniejący klucz — bez nowego elementu"]
```

### `Map`
Struktura klucz-wartość.

```java
Map<String, Integer> points = new HashMap<>();
points.put("Anna", 10);
points.put("Piotr", 8);

System.out.println(points.get("Anna"));
System.out.println(points.containsKey("Piotr"));
```

Wynik działania:

```text
10
true
```

Wewnętrzna tablica `HashMap` wskazuje kubełki, a w każdym z nich znajduje się węzeł `Node` z hashem, kluczem, wartością i referencją `next`. Dla przykładowych kluczy w OpenJDK 21 (tablica długości 16):

```mermaid
flowchart LR
    table["table: 16 kubełków"] --> b12["bucket 12"]
    b12 --> piotr["Node: hash=77121260, key=Piotr, value=8, next=null"]
    table --> b15["bucket 15"]
    b15 --> anna["Node: hash=2045663, key=Anna, value=10, next=null"]
```

Numeracja kubełków i układ węzłów zależą od pojemności i implementacji; `HashMap` nie gwarantuje kolejności iteracji.

Porównanie:

| Struktura | Przechowuje | Duplikaty | Typowe użycie |
|---|---|---|---|
| `List` | sekwencję | tak | lista studentów, historia zdarzeń |
| `Set` | zbiór | nie | unikalne tagi, role użytkownika |
| `Map` | pary klucz-wartość | klucze nie | słownik danych, konfiguracja |

## 9. `Collections` i operacje pomocnicze

Klasa `Collections` zawiera metody użytkowe do pracy z kolekcjami.

```java
List<Integer> numbers = new ArrayList<>(Arrays.asList(3, 1, 2));
Collections.sort(numbers);
Collections.reverse(numbers);

System.out.println(numbers);
```

Wynik działania:

```text
[3, 2, 1]
```

Kolejne stany listy:

```mermaid
flowchart LR
    start["[3, 1, 2]"] --> sort["sort()"] --> sorted["[1, 2, 3]"] --> reverse["reverse()"] --> result["[3, 2, 1]"]
```

Warto znać:
- `sort`,
- `reverse`,
- `shuffle`,
- `unmodifiableList`.

## 10. `Optional<T>`

`Optional` pomaga wyrazić, że wynik może istnieć albo nie.

```java
Optional<String> email = Optional.of("anna@example.com");
System.out.println(email.orElse("brak"));

Optional<String> emptyEmail = Optional.empty();
System.out.println(emptyEmail.orElse("brak"));
```

Wynik działania:

```text
anna@example.com
brak
```

`Optional` reprezentuje albo obecną wartość, albo jej brak:

```mermaid
flowchart LR
    full["Optional pełny"] --> email["anna@example.com"]
    empty["Optional.empty()"] --> fallback["orElse: brak"]
```

Przykład użycia:

```java
public Optional<Student> findByIndex(String index) {
    if ("12345".equals(index)) {
        return Optional.of(new Student("Anna"));
    }
    return Optional.empty();
}
```

Zwracana wartość dla wywołań `findByIndex("12345")` i `findByIndex("00000")` (schemat stanu, nie tekst z `Optional.toString()`):

```text
Optional obecny: obiekt Student("Anna")
Optional pusty: Optional.empty
```

`Optional` nie zastępuje wszystkich wyjątków i nie powinien być nadużywany jako pole każdej klasy. Dobrze sprawdza się głównie jako typ zwracany z metod wyszukujących.

## 11. API dat i czasu: `java.time`

Nowoczesne API dat jest dużo bezpieczniejsze niż stare klasy `Date` i `Calendar`.

Najważniejsze typy:
- `LocalDate`,
- `LocalTime`,
- `LocalDateTime`,
- `Duration`,
- `Period`.

```java
LocalDate today = LocalDate.now();
LocalDate examDate = LocalDate.of(2026, 7, 15);

System.out.println(today);
System.out.println(examDate.isAfter(today));
```

Przykładowy wynik działania (data bieżąca zależy od dnia uruchomienia):

```text
2026-11-30
false
```

Przykład z `Duration`:

```java
LocalDateTime start = LocalDateTime.of(2026, 7, 5, 10, 0);
LocalDateTime end = LocalDateTime.of(2026, 7, 5, 12, 30);

Duration duration = Duration.between(start, end);
System.out.println(duration.toMinutes()); // 150
```

Wynik działania:

```text
150
```

```mermaid
flowchart LR
    start["5 lipca, 10:00"] -->|"150 minut"| finish["5 lipca, 12:30"]
```

## 12. Dobre praktyki

- Najpierw szukaj rozwiązania w bibliotece standardowej, dopiero potem pisz własną implementację.
- Używaj właściwej struktury danych do problemu.
- Nie porównuj napisów przez `==`.
- Jeśli klasa ma być używana w kolekcjach haszujących, przemyśl `equals()` i `hashCode()`.
- Nie twórz własnego systemu dat i czasu.
- `Optional` traktuj jako narzędzie do zwracania wyniku opcjonalnego, nie jako modę.

## 13. Mini-zadania

1. Napisz klasę `Book`, która nadpisuje `toString()` i przechowuje tytuł oraz autora.
2. Utwórz `List<Integer>`, posortuj ją i wypisz największy element.
3. Zbuduj `Map<String, Double>` przechowującą ceny produktów i oblicz średnią cenę.
4. Napisz metodę, która przyjmuje `String[]` i zwraca posortowaną kopię tablicy.
5. Użyj `LocalDate` do sprawdzenia, ile dni zostało do egzaminu.

## 14. Podsumowanie

Znajomość podstawowych klas biblioteki Javy jest częścią dojrzałego programowania obiektowego. Student powinien rozumieć:
- które klasy reprezentują stan i dane,
- które służą do organizacji kolekcji,
- które wspierają pracę pomocniczą,
- oraz kiedy lepiej użyć gotowej abstrakcji niż dopisywać własny kod.

---

## Uzupełnienia

### Hierarchia kolekcji

```mermaid
classDiagram
    class Iterable~T~ { <<interface>> }
    class Collection~E~ { <<interface>> }
    class List~E~ { <<interface>> }
    class Set~E~ { <<interface>> }
    class Queue~E~ { <<interface>> }
    class Deque~E~ { <<interface>> }
    class SortedSet~E~ { <<interface>> }
    class Map~K,V~ { <<interface>> }
    class SortedMap~K,V~ { <<interface>> }
    Iterable <|-- Collection
    Collection <|-- List
    Collection <|-- Set
    Collection <|-- Queue
    Queue <|-- Deque
    Set <|-- SortedSet
    List <|.. ArrayList
    List <|.. LinkedList
    Deque <|.. LinkedList
    Deque <|.. ArrayDeque
    Set <|.. HashSet
    HashSet <|-- LinkedHashSet
    SortedSet <|.. TreeSet
    Map <|.. HashMap
    HashMap <|-- LinkedHashMap
    Map <|-- SortedMap
    SortedMap <|.. TreeMap
```

`Map` nie dziedziczy po `Collection`, ale należy do tego samego frameworku kolekcji.

### Porównanie najczęściej używanych kolekcji

| Kolekcja | Kolejność | Duplikaty | `null` | Dostęp / wyszukiwanie | Dodawanie |
|---|---|---|---|---|---|
| `ArrayList` | wstawiania | tak | tak | `get(i)` O(1), `contains` O(n) | O(1) na końcu (amort.) |
| `LinkedList` | wstawiania | tak | tak | `get(i)` O(n) | O(1) na początku/końcu |
| `HashSet` | brak gwarancji | nie | jeden | `contains` O(1) | O(1) |
| `LinkedHashSet` | wstawiania | nie | jeden | O(1) | O(1) |
| `TreeSet` | posortowana | nie | nie | O(log n) | O(log n) |
| `HashMap` | brak gwarancji | klucze unikalne | jeden klucz `null` | `get` O(1) | O(1) |
| `LinkedHashMap` | wstawiania | klucze unikalne | tak | O(1) | O(1) |
| `TreeMap` | posortowana wg kluczy | klucze unikalne | brak klucza `null` | O(log n) | O(log n) |

### Nowoczesne udogodnienia

#### Fabryki `List.of`, `Set.of`, `Map.of` (Java 9+)

```java
List<String> dni = List.of("pon", "wt", "śr");          // niemodyfikowalna
Set<Integer> liczby = Set.of(1, 2, 3);
Map<String, Integer> oceny = Map.of("Ala", 5, "Ola", 4);
// dni.add("czw");   // UnsupportedOperationException
List<String> kopia = new ArrayList<>(dni);               // modyfikowalna kopia
```

#### Wnioskowanie typu `var` (Java 10+)

```java
var lista = new ArrayList<String>();      // typ: ArrayList<String>
var mapa = new HashMap<String, List<Integer>>();
for (var wpis : mapa.entrySet()) { ... }
```

`var` działa tylko dla zmiennych lokalnych z inicjalizatorem; typ jest nadal statyczny.

#### Bloki tekstowe — text blocks (Java 15+)

```java
String json = """
        {
          "imie": "Anna",
          "wiek": 21
        }
        """;
```

### Dodatek: List, ArrayList, Map, StringBuilder

Poniżej krótkie przypomnienie najczęściej używanych typów pomocniczych w Javie, które pojawiają się w zadaniach tego laboratorium, wraz z przykładami bez użycia lambd/Stream API.

#### List<T> i ArrayList<T>
- `List<T>` to interfejs, a `ArrayList<T>` to jedna z jego popularnych implementacji (tablica dynamiczna).
- Najczęstsze operacje: `add`, `get`, `set`, `remove`, `size`, iteracja pętlą `for-each`.

Przykład (Zadanie 1 — lista elementów `Drukowalne`):

```java
import java.util.List;
import java.util.ArrayList;

List<Drukowalne> lista = new ArrayList<Drukowalne>(); // można też: new ArrayList<>()
lista.add(new Raport("Wyniki kwartalne"));
lista.add(new Faktura(1234.56));

for (Drukowalne d : lista) {
    d.drukuj();
}
```

Przykład (Zadanie 3 — sumowanie pól figur):

```java
import java.util.ArrayList;
import java.util.List;

List<Figura> figury = new ArrayList<Figura>();
figury.add(new Kolo(2.0));
figury.add(new Prostokat(3.0, 4.0));

double sumaPol = 0.0;
for (Figura f : figury) {
    sumaPol += f.pole();
}
System.out.println("Suma pól = " + sumaPol);
```

Kilka uwag:
- Operator diamentowy `<>` może być użyty po prawej stronie: `new ArrayList<>()` — typ wynikowy jest wywnioskowany.
- `ArrayList` zachowuje kolejność dodawania elementów i pozwala na szybki dostęp przez indeks (`get`).
- Jeśli potrzebujesz kolejki/dwukierunkowej listy, alternatywą bywa `LinkedList<T>` (nie jest wymagana w tym labie, ale warto wiedzieć).

#### Map<K, V> (np. HashMap)
- `Map<K, V>` przechowuje pary klucz–wartość. Najczęściej używana implementacja to `HashMap<K, V>`.
- Operacje: `put`, `get`, `containsKey`, `remove`, iteracja po `entrySet()`.

Przykład (Zadanie 4 — przechowywanie cen produktów w sklepie):

```java
import java.util.HashMap;
import java.util.Map;

Map<String, Double> ceny = new HashMap<String, Double>();
ceny.put("jabłko", 1.99);
ceny.put("gruszka", 2.49);

if (ceny.containsKey("jabłko")) {
    double cena = ceny.get("jabłko");
    System.out.println("Cena jabłka: " + cena);
}

// Iteracja po parach klucz–wartość
for (Map.Entry<String, Double> e : ceny.entrySet()) {
    String nazwa = e.getKey();
    Double cena = e.getValue();
    System.out.println(nazwa + " -> " + cena);
}
```

Uwagi:
- `HashMap` nie gwarantuje kolejności. Jeśli kolejność ma znaczenie, można użyć `LinkedHashMap` (kolejność wstawiania) lub `TreeMap` (kolejność naturalna kluczy).
- Klucze w `Map` powinny mieć dobrze zdefiniowane `equals` i `hashCode` (dla `HashMap`). Dla typów wbudowanych (`String`, `Integer`) jest już to gotowe.

#### StringBuilder
- Służy do wydajnego budowania łańcuchów znaków w pętli lub przy wielu konkatenacjach.
- Metody: `append`, `toString`. Zazwyczaj szybszy niż wielokrotne użycie operatora `+` w pętli.

Przykład (Zadanie 5 — budowanie treści raportu CSV/JSON):

```java
public class RaportCSV /* extends RaportGenerator */ {
    // ...
    public String zbudujTresc() {
        StringBuilder sb = new StringBuilder();
        sb.append("kol1");
        sb.append(',');
        sb.append("kol2");
        sb.append('\n');
        sb.append("1");
        sb.append(',');
        sb.append("2");
        return sb.toString();
    }
}
```

Prosty przykład łączenia linii:

```java
StringBuilder sb = new StringBuilder();
for (int i = 0; i < 3; i++) {
    sb.append("linia ");
    sb.append(i);
    sb.append('\n');
}
String wynik = sb.toString();
System.out.println(wynik);
```

#### Arrays i Collections — przydatne narzędzia
- `java.util.Arrays` zawiera metody pomocnicze do pracy z tablicami (np. `Arrays.asList`, `Arrays.sort`).
- `java.util.Collections` zawiera metody narzędziowe dla kolekcji (`Collections.sort`, `Collections.shuffle`, `Collections.unmodifiableList`, itp.).

Przykład tworzenia listy startowej i sortowania (bez lambd):

```java
import java.util.*;

List<Integer> liczby = new ArrayList<Integer>(Arrays.asList(3, 1, 2));
Collections.sort(liczby); // naturalny porządek rosnący
System.out.println(liczby); // [1, 2, 3]
```

Jeśli potrzebujesz własnego kryterium sortowania bez lambd, możesz użyć anonimowego `Comparator`:

```java
import java.util.*;

List<String> slowa = new ArrayList<String>();
slowa.add("bbb");
slowa.add("a");
slowa.add("cc");

Collections.sort(slowa, new Comparator<String>() {
    public int compare(String s1, String s2) {
        return s1.length() - s2.length(); // sortuj po długości
    }
});
System.out.println(slowa); // [a, cc, bbb]
```

#### Typy opakowujące (wrappery) i generics
- W kolekcjach używamy typów referencyjnych (np. `Integer`, `Double`) zamiast prymitywów (`int`, `double`). Autoboxing/auto-unboxing dzieje się automatycznie.
- `List<Double>` oznacza listę obiektów `Double`. Zapisy typu „surowego” (`List lista = ...`) unikamy — tracimy wtedy bezpieczeństwo typów.

#### Iteracja: for-each i iterator
- Najprostsza iteracja: pętla `for-each` jak w przykładach powyżej.
- Dostępny jest też jawny `Iterator<T>`:

```java
import java.util.Iterator;

Iterator<Figura> it = figury.iterator();
while (it.hasNext()) {
    Figura f = it.next();
    System.out.println(f.pole());
}
```

---

---

## Podsumowanie

| Pojęcie | Znaczenie |
|---|---|
| `String` / `StringBuilder` | napis niemutowalny / mutowalny |
| `equals` / `hashCode` | równość logiczna i spójny skrót |
| `List` / `Set` / `Map` | lista / zbiór unikalnych / słownik |
| klasy opakowujące | `Integer`, `Double`… i autoboxing |

## Pytania kontrolne

1. Dlaczego `String` jest niemutowalny?
2. Jaki jest kontrakt między `equals` a `hashCode`?
3. Kiedy wybrać `HashMap`, a kiedy `TreeMap`?
4. Czym różni się `List.of` od `new ArrayList<>()`?

## Laboratorium

Zadania praktyczne do tego wykładu: [Laboratorium 10](../labs-OOP-in-Java/10-podstawowe-klasy-biblioteki-java.md)
