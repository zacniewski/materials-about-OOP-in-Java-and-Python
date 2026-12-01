# 10. Podstawowe klasy biblioteki Java

## Teoria

### Klasa `Object`
Każda klasa w Javie dziedziczy (bezpośrednio lub pośrednio) po klasie `java.lang.Object`. Najważniejsze metody:
- `toString()` — zwraca tekstową reprezentację obiektu.
- `equals(Object obj)` — porównuje obiekty pod względem równości logicznej.
- `hashCode()` — zwraca kod skrótu obiektu (ważny dla kolekcji opartych na haszowaniu).
- `getClass()` — zwraca obiekt `Class` reprezentujący klasę obiektu.
- `clone()` — tworzy kopię obiektu (wymaga implementacji `Cloneable`).

### Klasa `String`
`String` jest klasą **niezmienną** (immutable). Każda operacja modyfikująca tekst tworzy nowy obiekt. Najważniejsze metody: `length()`, `charAt()`, `substring()`, `indexOf()`, `contains()`, `replace()`, `split()`, `trim()`, `toUpperCase()`, `toLowerCase()`, `equals()`, `compareTo()`.

### Klasy opakowujące (Wrapper classes)
Każdy typ prymitywny ma odpowiadającą mu klasę opakowującą:

| Prymitywny | Opakowujący  |
|------------|-------------|
| `byte`     | `Byte`      |
| `short`    | `Short`     |
| `int`      | `Integer`   |
| `long`     | `Long`      |
| `float`    | `Float`     |
| `double`   | `Double`    |
| `char`     | `Character` |
| `boolean`  | `Boolean`   |

Java automatycznie konwertuje między typami prymitywnymi a opakowującymi (**autoboxing** i **unboxing**).

### Klasa `Math`
Klasa `java.lang.Math` zawiera metody statyczne do operacji matematycznych: `abs()`, `max()`, `min()`, `pow()`, `sqrt()`, `round()`, `ceil()`, `floor()`, `random()`, stałe `PI` i `E`.

### Klasa `StringBuilder` i `StringBuffer`
- `StringBuilder` — mutowalna sekwencja znaków, szybsza (niesynchronizowana).
- `StringBuffer` — mutowalna sekwencja znaków, bezpieczna wątkowo (synchronizowana).
Metody: `append()`, `insert()`, `delete()`, `reverse()`, `toString()`.

### Kolekcje (`java.util`)
- `ArrayList` — dynamiczna tablica, szybki dostęp po indeksie.
- `LinkedList` — lista dwukierunkowa, szybkie wstawianie/usuwanie.
- `HashMap` — mapa klucz-wartość oparta na haszowaniu.
- `HashSet` — zbiór unikalnych elementów.
- `TreeMap` / `TreeSet` — posortowane kolekcje.

### Klasy do obsługi daty i czasu (`java.time`)
Od Java 8: `LocalDate`, `LocalTime`, `LocalDateTime`, `Duration`, `Period`, `DateTimeFormatter`.

### Klasa `Arrays` i `Collections`
Klasy narzędziowe z metodami statycznymi do operacji na tablicach i kolekcjach: `sort()`, `binarySearch()`, `fill()`, `asList()`, `unmodifiableList()`.

---

## Przykłady

### Przykład 1 — Klasa Object: toString(), equals(), hashCode()
```java
public class Produkt {
    private String nazwa;
    private double cena;

    public Produkt(String nazwa, double cena) {
        this.nazwa = nazwa;
        this.cena = cena;
    }

    @Override
    public String toString() {
        return "Produkt{nazwa='" + nazwa + "', cena=" + cena + "}";
    }

    @Override
    public boolean equals(Object obj) {
        if (this == obj) return true;
        if (obj == null || getClass() != obj.getClass()) return false;
        Produkt produkt = (Produkt) obj;
        return Double.compare(produkt.cena, cena) == 0
                && nazwa.equals(produkt.nazwa);
    }

    @Override
    public int hashCode() {
        int result = nazwa.hashCode();
        result = 31 * result + Double.hashCode(cena);
        return result;
    }

    public static void main(String[] args) {
        Produkt p1 = new Produkt("Laptop", 3500.0);
        Produkt p2 = new Produkt("Laptop", 3500.0);
        Produkt p3 = new Produkt("Mysz", 49.99);

        System.out.println("p1: " + p1);
        System.out.println("p1.equals(p2): " + p1.equals(p2));  // true
        System.out.println("p1 == p2: " + (p1 == p2));          // false (różne referencje)
        System.out.println("p1.equals(p3): " + p1.equals(p3));  // false
        System.out.println("p1.hashCode(): " + p1.hashCode());
        System.out.println("p2.hashCode(): " + p2.hashCode());
        System.out.println("Klasa: " + p1.getClass().getName());
    }
}
```

Wynik działania:

```text
p1: Produkt{nazwa='Laptop', cena=3500.0}
p1.equals(p2): true
p1 == p2: false
p1.equals(p3): false
p1.hashCode(): -1595165370
p2.hashCode(): -1595165370
Klasa: Produkt
```

`equals()` porównuje zawartość, a `==` sprawdza, czy referencje wskazują ten sam obiekt:

```mermaid
flowchart LR
    p1["p1"] --> object1["Produkt Laptop, 3500.0"]
    p2["p2"] --> object2["Produkt Laptop, 3500.0"]
    p3["p3"] --> object3["Produkt Mysz, 49.99"]
    object1 -. "equals: true; == false" .-> object2
```

### Przykład 2 — Klasa String — metody
```java
public class StringMetody {
    public static void main(String[] args) {
        String tekst = "  Programowanie Obiektowe w Javie  ";

        System.out.println("Oryginalny: '" + tekst + "'");
        System.out.println("trim(): '" + tekst.trim() + "'");
        System.out.println("length(): " + tekst.length());
        System.out.println("toUpperCase(): " + tekst.trim().toUpperCase());
        System.out.println("toLowerCase(): " + tekst.trim().toLowerCase());
        System.out.println("charAt(2): " + tekst.trim().charAt(2));
        System.out.println("indexOf('Obiektowe'): " + tekst.indexOf("Obiektowe"));
        System.out.println("contains('Java'): " + tekst.contains("Java"));
        System.out.println("startsWith('  Pro'): " + tekst.startsWith("  Pro"));
        System.out.println("replace('Javie', 'Pythonie'): " + tekst.trim().replace("Javie", "Pythonie"));
        System.out.println("substring(0, 15): " + tekst.trim().substring(0, 15));

        // split
        String csv = "Jan,Kowalski,25,Gdańsk";
        String[] czesci = csv.split(",");
        for (String c : czesci) {
            System.out.println("  -> " + c);
        }

        // Porównywanie stringów
        String a = "Java";
        String b = "java";
        System.out.println("equals: " + a.equals(b));                    // false
        System.out.println("equalsIgnoreCase: " + a.equalsIgnoreCase(b)); // true
        System.out.println("compareTo: " + a.compareTo(b));               // ujemna (J < j)
    }
}
```

Wynik działania:

```text
Oryginalny: '  Programowanie Obiektowe w Javie  '
trim(): 'Programowanie Obiektowe w Javie'
length(): 35
toUpperCase(): PROGRAMOWANIE OBIEKTOWE W JAVIE
toLowerCase(): programowanie obiektowe w javie
charAt(2): o
indexOf('Obiektowe'): 16
contains('Java'): false
startsWith('  Pro'): true
replace('Javie', 'Pythonie'): Programowanie Obiektowe w Pythonie
substring(0, 15): Programowanie O
  -> Jan
  -> Kowalski
  -> 25
  -> Gdańsk
equals: false
equalsIgnoreCase: true
compareTo: -32
```

### Przykład 3 — Klasy opakowujące i autoboxing
```java
public class WrapperClasses {
    public static void main(String[] args) {
        // Autoboxing: int → Integer
        Integer liczba = 42;
        Double pi = 3.14;
        Boolean prawda = true;

        // Unboxing: Integer → int
        int wartosc = liczba;
        double wartoscPi = pi;

        System.out.println("Integer: " + liczba);
        System.out.println("Double: " + pi);
        System.out.println("Boolean: " + prawda);

        // Parsowanie ze Stringa
        int x = Integer.parseInt("123");
        double y = Double.parseDouble("3.14");
        boolean z = Boolean.parseBoolean("true");
        System.out.println("Parsed int: " + x);
        System.out.println("Parsed double: " + y);
        System.out.println("Parsed boolean: " + z);

        // Konwersja na String
        String s1 = Integer.toString(42);
        String s2 = String.valueOf(3.14);
        System.out.println("toString: " + s1 + ", valueOf: " + s2);

        // Stałe
        System.out.println("Integer.MAX_VALUE: " + Integer.MAX_VALUE);
        System.out.println("Integer.MIN_VALUE: " + Integer.MIN_VALUE);
        System.out.println("Double.MAX_VALUE: " + Double.MAX_VALUE);

        // Porównywanie — uwaga na cache Integer (-128 do 127)
        Integer a = 127;
        Integer b = 127;
        Integer c = 128;
        Integer d = 128;
        System.out.println("127 == 127: " + (a == b));   // true (cache)
        System.out.println("128 == 128: " + (c == d));   // false (poza cache!)
        System.out.println("128.equals(128): " + c.equals(d)); // true
    }
}
```

Wynik działania:

```text
Integer: 42
Double: 3.14
Boolean: true
Parsed int: 123
Parsed double: 3.14
Parsed boolean: true
toString: 42, valueOf: 3.14
Integer.MAX_VALUE: 2147483647
Integer.MIN_VALUE: -2147483648
Double.MAX_VALUE: 1.7976931348623157E308
127 == 127: true
128 == 128: false
128.equals(128): true
```

Dla `127` autoboxing korzysta z cache'u `Integer`, natomiast w tym uruchomieniu `128` jest poza cache'em i wskazuje na dwa osobne obiekty:

```mermaid
flowchart LR
    a["a = 127"] --> cached["cache Integer: 127"]
    b["b = 127"] --> cached
    c["c = 128"] --> object1["Integer 128"]
    d["d = 128"] --> object2["Integer 128"]
```

### Przykład 4 — Klasa Math
```java
public class MathPrzyklad {
    public static void main(String[] args) {
        System.out.println("PI = " + Math.PI);
        System.out.println("E = " + Math.E);

        System.out.println("abs(-7) = " + Math.abs(-7));
        System.out.println("max(10, 20) = " + Math.max(10, 20));
        System.out.println("min(10, 20) = " + Math.min(10, 20));
        System.out.println("pow(2, 10) = " + Math.pow(2, 10));
        System.out.println("sqrt(144) = " + Math.sqrt(144));
        System.out.println("cbrt(27) = " + Math.cbrt(27));

        System.out.println("round(3.7) = " + Math.round(3.7));
        System.out.println("ceil(3.2) = " + Math.ceil(3.2));
        System.out.println("floor(3.9) = " + Math.floor(3.9));

        System.out.println("log(Math.E) = " + Math.log(Math.E));
        System.out.println("log10(1000) = " + Math.log10(1000));

        System.out.println("sin(PI/2) = " + Math.sin(Math.PI / 2));
        System.out.println("cos(0) = " + Math.cos(0));

        // Losowa liczba z zakresu [1, 6] (symulacja kostki)
        for (int i = 0; i < 5; i++) {
            int kostka = (int) (Math.random() * 6) + 1;
            System.out.println("Rzut kostką: " + kostka);
        }
    }
}
```

Przykładowy wynik działania (pięć rzutów kostką jest losowych):

```text
PI = 3.141592653589793
E = 2.718281828459045
abs(-7) = 7
max(10, 20) = 20
min(10, 20) = 10
pow(2, 10) = 1024.0
sqrt(144) = 12.0
cbrt(27) = 3.0
round(3.7) = 4
ceil(3.2) = 4.0
floor(3.9) = 3.0
log(Math.E) = 1.0
log10(1000) = 3.0
sin(PI/2) = 1.0
cos(0) = 1.0
Rzut kostką: 3
Rzut kostką: 2
Rzut kostką: 1
Rzut kostką: 4
Rzut kostką: 1
```

### Przykład 5 — StringBuilder
```java
public class StringBuilderPrzyklad {
    public static void main(String[] args) {
        StringBuilder sb = new StringBuilder("Hello");

        sb.append(" World");
        sb.append("!");
        System.out.println("append: " + sb);

        sb.insert(5, ",");
        System.out.println("insert: " + sb);

        sb.replace(0, 5, "Witaj");
        System.out.println("replace: " + sb);

        sb.delete(5, 6); // usunięcie przecinka
        System.out.println("delete: " + sb);

        sb.reverse();
        System.out.println("reverse: " + sb);

        // Wydajność: StringBuilder vs String concatenation
        long start = System.nanoTime();
        StringBuilder sbPerf = new StringBuilder();
        for (int i = 0; i < 100000; i++) {
            sbPerf.append("a");
        }
        long sbTime = System.nanoTime() - start;

        start = System.nanoTime();
        String sPerf = "";
        for (int i = 0; i < 10000; i++) { // mniej iteracji — String jest DUŻO wolniejszy
            sPerf += "a";
        }
        long sTime = System.nanoTime() - start;

        System.out.printf("StringBuilder (100k): %.2f ms%n", sbTime / 1_000_000.0);
        System.out.printf("String concat (10k): %.2f ms%n", sTime / 1_000_000.0);
    }
}
```

Przykładowy wynik działania (czasy zależą od sprzętu i obciążenia JVM):

```text
append: Hello World!
insert: Hello, World!
replace: Witaj, World!
delete: Witaj World!
reverse: !dlroW jatiW
StringBuilder (100k): 9.63 ms
String concat (10k): 39.15 ms
```

Kolejne stany tego samego bufora `StringBuilder` (pojemność 21 znaków dla konstruktora `new StringBuilder("Hello")`):

```mermaid
flowchart TD
    initial["Hello | count=5 | capacity=21"] --> append1["Hello World | count=11"]
    append1 --> append2["Hello World! | count=12"]
    append2 --> insert["Hello, World! | count=13"]
    insert --> replace["Witaj, World! | count=13"]
    replace --> delete["Witaj World! | count=12"]
    delete --> reverse["!dlroW jatiW | count=12"]
```

### Przykład 6 — ArrayList i LinkedList
```java
import java.util.ArrayList;
import java.util.LinkedList;
import java.util.List;
import java.util.Collections;

public class ListyPrzyklad {
    public static void main(String[] args) {
        // ArrayList
        List<String> arrayList = new ArrayList<>();
        arrayList.add("Banan");
        arrayList.add("Jabłko");
        arrayList.add("Czereśnia");
        arrayList.add("Ananas");

        System.out.println("ArrayList: " + arrayList);
        System.out.println("Element [1]: " + arrayList.get(1));
        System.out.println("Rozmiar: " + arrayList.size());
        System.out.println("Zawiera 'Jabłko': " + arrayList.contains("Jabłko"));

        Collections.sort(arrayList);
        System.out.println("Posortowana: " + arrayList);

        arrayList.remove("Banan");
        System.out.println("Po usunięciu 'Banan': " + arrayList);

        // LinkedList — jako kolejka
        LinkedList<String> kolejka = new LinkedList<>();
        kolejka.addLast("Klient 1");
        kolejka.addLast("Klient 2");
        kolejka.addLast("Klient 3");

        System.out.println("\nKolejka: " + kolejka);
        System.out.println("Pierwszy: " + kolejka.getFirst());
        System.out.println("Obsłużony: " + kolejka.removeFirst());
        System.out.println("Kolejka po obsłudze: " + kolejka);

        // Iteracja
        System.out.println("\nIteracja po ArrayList:");
        for (String owoc : arrayList) {
            System.out.println("  - " + owoc);
        }
    }
}
```

Wynik działania:

```text
ArrayList: [Banan, Jabłko, Czereśnia, Ananas]
Element [1]: Jabłko
Rozmiar: 4
Zawiera 'Jabłko': true
Posortowana: [Ananas, Banan, Czereśnia, Jabłko]
Po usunięciu 'Banan': [Ananas, Czereśnia, Jabłko]

Kolejka: [Klient 1, Klient 2, Klient 3]
Pierwszy: Klient 1
Obsłużony: Klient 1
Kolejka po obsłudze: [Klient 2, Klient 3]

Iteracja po ArrayList:
  - Ananas
  - Czereśnia
  - Jabłko
```

`ArrayList` przechowuje referencje w tablicy, a `LinkedList` łączy dwukierunkowe węzły. Diagram pokazuje stan po wykonaniu przykładu (po usunięciu `Banan` i obsłużeniu pierwszego klienta):

```mermaid
flowchart LR
    array["ArrayList size=3"] --> e0["elementData[0]: Ananas"]
    array --> e1["elementData[1]: Czereśnia"]
    array --> e2["elementData[2]: Jabłko"]
    node2["Klient 2"] <-->|"prev / next"| node3["Klient 3"]
    queue["LinkedList head"] --> node2
    tail["tail"] --> node3
```

### Przykład 7 — HashMap i HashSet
```java
import java.util.HashMap;
import java.util.HashSet;
import java.util.Map;
import java.util.Set;

public class MapaIZbior {
    public static void main(String[] args) {
        // HashMap
        Map<String, Integer> oceny = new HashMap<>();
        oceny.put("Anna", 5);
        oceny.put("Jan", 4);
        oceny.put("Ewa", 5);
        oceny.put("Piotr", 3);

        System.out.println("Mapa ocen: " + oceny);
        System.out.println("Ocena Anny: " + oceny.get("Anna"));
        System.out.println("Czy zawiera 'Jan': " + oceny.containsKey("Jan"));

        // Iteracja po mapie
        System.out.println("\nWszystkie oceny:");
        for (Map.Entry<String, Integer> wpis : oceny.entrySet()) {
            System.out.println("  " + wpis.getKey() + " → " + wpis.getValue());
        }

        // getOrDefault
        System.out.println("Ocena Marka: " + oceny.getOrDefault("Marek", 0));

        // HashSet — zbiór unikalnych elementów
        Set<String> jezyki = new HashSet<>();
        jezyki.add("Java");
        jezyki.add("Python");
        jezyki.add("C++");
        jezyki.add("Java"); // duplikat — nie zostanie dodany

        System.out.println("\nZbiór języków: " + jezyki);
        System.out.println("Rozmiar: " + jezyki.size()); // 3
        System.out.println("Zawiera 'Java': " + jezyki.contains("Java"));

        jezyki.remove("C++");
        System.out.println("Po usunięciu C++: " + jezyki);
    }
}
```

Wynik działania zaobserwowany na OpenJDK 21 (kolejność `HashMap` i `HashSet` nie jest gwarantowana):

```text
Mapa ocen: {Jan=4, Piotr=3, Ewa=5, Anna=5}
Ocena Anny: 5
Czy zawiera 'Jan': true

Wszystkie oceny:
  Jan → 4
  Piotr → 3
  Ewa → 5
  Anna → 5
Ocena Marka: 0

Zbiór języków: [Java, C++, Python]
Rozmiar: 3
Zawiera 'Java': true
Po usunięciu C++: [Java, Python]
```

Przykładowa tablica kubełków `HashMap` (długość 16) i wpisy po wstawieniu ocen; `Node` przechowuje hash, klucz, wartość i odsyłacz `next`:

```mermaid
flowchart LR
    table["HashMap table[0..15]"] --> b6["bucket 6"]
    b6 --> jan["Node: hash=74230, key=Jan, value=4, next=null"]
    table --> b12["bucket 12"]
    b12 --> piotr["Node: hash=77121260, key=Piotr, value=3, next=null"]
    table --> b14["bucket 14"]
    b14 --> ewa["Node: hash=70094, key=Ewa, value=5, next=null"]
    table --> b15["bucket 15"]
    b15 --> anna["Node: hash=2045663, key=Anna, value=5, next=null"]
```

`HashSet` korzysta z kubełków mapy; ponowne dodanie `Java` nie tworzy drugiego klucza. `TreeMap` zamiast kubełków porządkuje klucze w drzewie (poniższy kształt jest schematyczny):

```mermaid
flowchart TD
    set["HashSet"] --> bucket1["bucket 1: Java"]
    set --> bucket2["bucket 2: C++"]
    set --> bucket15["bucket 15: Python"]
    tree["TreeMap"] --> treeJan["Jan"]
    treeJan --> treeEwa["Ewa"]
    treeJan --> treePiotr["Piotr"]
```

### Przykład 8 — LocalDate, LocalTime, LocalDateTime
```java
import java.time.LocalDate;
import java.time.LocalTime;
import java.time.LocalDateTime;
import java.time.Period;
import java.time.format.DateTimeFormatter;
import java.time.temporal.ChronoUnit;

public class DataICzas {
    public static void main(String[] args) {
        // LocalDate
        LocalDate dzisiaj = LocalDate.now();
        LocalDate urodziny = LocalDate.of(2000, 5, 15);

        System.out.println("Dzisiaj: " + dzisiaj);
        System.out.println("Urodziny: " + urodziny);
        System.out.println("Rok: " + dzisiaj.getYear());
        System.out.println("Miesiąc: " + dzisiaj.getMonth());
        System.out.println("Dzień: " + dzisiaj.getDayOfMonth());
        System.out.println("Dzień tygodnia: " + dzisiaj.getDayOfWeek());

        // Period — różnica między datami
        Period wiek = Period.between(urodziny, dzisiaj);
        System.out.println("Wiek: " + wiek.getYears() + " lat");

        // LocalTime
        LocalTime teraz = LocalTime.now();
        LocalTime alarm = LocalTime.of(7, 30);
        System.out.println("\nTeraz: " + teraz);
        System.out.println("Alarm: " + alarm);

        // LocalDateTime
        LocalDateTime dataICzas = LocalDateTime.now();
        System.out.println("\nData i czas: " + dataICzas);

        // Formatowanie
        DateTimeFormatter formatter = DateTimeFormatter.ofPattern("dd.MM.yyyy HH:mm:ss");
        System.out.println("Sformatowane: " + dataICzas.format(formatter));

        // Operacje na datach
        LocalDate za7Dni = dzisiaj.plusDays(7);
        LocalDate miesiacTemu = dzisiaj.minusMonths(1);
        System.out.println("\nZa 7 dni: " + za7Dni);
        System.out.println("Miesiąc temu: " + miesiacTemu);

        long dniDoUrodzin = ChronoUnit.DAYS.between(dzisiaj,
                urodziny.withYear(dzisiaj.getYear() + 1));
        System.out.println("Dni do urodzin: " + dniDoUrodzin);
    }
}
```

Przykładowy wynik działania z dnia `2026-11-30` (bieżąca data i czas zmienią się przy kolejnym uruchomieniu):

```text
Dzisiaj: 2026-11-30
Urodziny: 2000-05-15
Rok: 2026
Miesiąc: NOVEMBER
Dzień: 30
Dzień tygodnia: MONDAY
Wiek: 26 lat

Teraz: 15:51:33.009849812
Alarm: 07:30

Data i czas: 2026-11-30T15:51:33.010076562
Sformatowane: 30.11.2026 15:51:33

Za 7 dni: 2026-12-07
Miesiąc temu: 2026-10-30
Dni do urodzin: 166
```

### Przykład 9 — Arrays — metody narzędziowe
```java
import java.util.Arrays;

public class ArraysPrzyklad {
    public static void main(String[] args) {
        int[] liczby = {5, 2, 8, 1, 9, 3, 7};

        System.out.println("Oryginalna: " + Arrays.toString(liczby));

        // Sortowanie
        int[] kopia = Arrays.copyOf(liczby, liczby.length);
        Arrays.sort(kopia);
        System.out.println("Posortowana: " + Arrays.toString(kopia));

        // Wyszukiwanie binarne (tablica musi być posortowana)
        int indeks = Arrays.binarySearch(kopia, 7);
        System.out.println("Indeks 7 w posortowanej: " + indeks);

        // Wypełnianie
        int[] zera = new int[5];
        Arrays.fill(zera, 42);
        System.out.println("Wypełniona 42: " + Arrays.toString(zera));

        // Porównywanie tablic
        int[] a = {1, 2, 3};
        int[] b = {1, 2, 3};
        int[] c = {1, 2, 4};
        System.out.println("a.equals(b): " + Arrays.equals(a, b)); // true
        System.out.println("a.equals(c): " + Arrays.equals(a, c)); // false

        // Kopiowanie fragmentu
        int[] fragment = Arrays.copyOfRange(liczby, 2, 5);
        System.out.println("Fragment [2,5): " + Arrays.toString(fragment));

        // Konwersja na listę
        String[] owoce = {"Jabłko", "Banan", "Czereśnia"};
        var lista = Arrays.asList(owoce);
        System.out.println("Lista: " + lista);
    }
}
```

Wynik działania:

```text
Oryginalna: [5, 2, 8, 1, 9, 3, 7]
Posortowana: [1, 2, 3, 5, 7, 8, 9]
Indeks 7 w posortowanej: 4
Wypełniona 42: [42, 42, 42, 42, 42]
a.equals(b): true
a.equals(c): false
Fragment [2,5): [8, 1, 9]
Lista: [Jabłko, Banan, Czereśnia]
```

Wyszukiwanie binarne dla wartości `7` w posortowanej tablicy zawęża przedział aż do indeksu `4`:

| Krok | `low` | `high` | `mid` | `kopia[mid]` | Działanie |
|---|---:|---:|---:|---:|---|
| 1 | 0 | 6 | 3 | 5 | `5 < 7`, ustaw `low = 4` |
| 2 | 4 | 6 | 5 | 8 | `8 > 7`, ustaw `high = 4` |
| 3 | 4 | 4 | 4 | 7 | znaleziono, zwróć indeks `4` |

```mermaid
flowchart LR
    all["[1, 2, 3, 5, 7, 8, 9]"] --> step1["mid=3, wartość 5; szukaj w prawej połowie"]
    step1 --> step2["mid=5, wartość 8; szukaj w lewej połowie"]
    step2 --> step3["mid=4, wartość 7; znaleziono"]
```

### Przykład 10 — Random i Scanner
```java
import java.util.Random;
import java.util.Scanner;

public class RandomIScannerPrzyklad {
    public static void main(String[] args) {
        Random random = new Random();

        // Losowe liczby
        System.out.println("Losowy int: " + random.nextInt());
        System.out.println("Losowy int [0,100): " + random.nextInt(100));
        System.out.println("Losowy double [0,1): " + random.nextDouble());
        System.out.println("Losowy boolean: " + random.nextBoolean());

        // Symulacja rzutu 10 kostkami
        System.out.print("Rzuty kostką: ");
        for (int i = 0; i < 10; i++) {
            System.out.print((random.nextInt(6) + 1) + " ");
        }
        System.out.println();

        // Random z ziarnem (seed) — powtarzalne wyniki
        Random r1 = new Random(42);
        Random r2 = new Random(42);
        System.out.println("r1: " + r1.nextInt(100) + ", r2: " + r2.nextInt(100)); // te same!

        // Scanner — parsowanie tekstu
        String dane = "Jan 25 4.5";
        Scanner sc = new Scanner(dane);
        String imie = sc.next();
        int wiek = sc.nextInt();
        double srednia = sc.nextDouble();
        System.out.printf("%nParsowanie: imię=%s, wiek=%d, średnia=%.1f%n", imie, wiek, srednia);
        sc.close();
    }
}
```

Przykładowy wynik działania (losowe wartości i rzuty zmieniają się przy każdym uruchomieniu; `Random(42)` daje powtarzalną sekwencję). Znak `␠` oznacza końcową spację wypisywaną przez pętlę rzutów:

```text
Losowy int: -607501076
Losowy int [0,100): 82
Losowy double [0,1): 0.8446469725854736
Losowy boolean: false
Rzuty kostką: 5 6 4 4 5 1 3 5 5 3␠
r1: 30, r2: 30

Parsowanie: imię=Jan, wiek=25, średnia=4.5
```


## Zadania laboratoryjne

1. Napisz program operujący na `String`, który: usuwa nadmiarowe spacje, zamienia tekst na małe litery i zlicza liczbę słów. Sprawdź różne warianty.
2. Przygotuj klasę `Student` z wybranymi polami i z poprawnie zaimplementowanymi metodami `toString()`, `equals()` i `hashCode()`.
3. Użyj `ArrayList` do przechowywania obiektów `Student`, a następnie wyszukaj studenta po indeksie i po nazwisku.
4. Wykorzystaj `HashMap<String, Integer>` do zliczania częstości występowania słów w zdaniu.
5. Napisz funkcję, która konwertuje `List<Integer>` na `Set<Integer>` i wyjaśnij, co dzieje się z duplikatami.
6. Zbuduj prosty scenariusz wejścia z `Scanner`: pobierz 5 liczb od użytkownika i wypisz ich średnią oraz maksimum.
7. Napisz metodę `boolean czyPalindrom(String tekst)`, która za pomocą `StringBuilder.reverse()` sprawdza, czy napis jest palindromem (bez względu na wielkość liter), np. `"Kajak"` → `true`.
8. Napisz metodę `double obliczPrzeciwprostokatna(double a, double b)`, która z użyciem klasy `Math` oblicza długość przeciwprostokątnej trójkąta prostokątnego i zwraca wynik zaokrąglony do dwóch miejsc po przecinku.
9. Za pomocą `LocalDate` i `ChronoUnit` napisz program, który oblicza, ile dni pozostało do końca bieżącego roku, oraz wypisuje dzisiejszą datę w formacie `dd.MM.yyyy`.

### Szczegółowa lista kontrolna (checklist)

Poniższa lista kontrolna pomaga zweryfikować, czy każde zadanie zostało wykonane poprawnie i kompletnie.

#### Zadanie 1 — Operacje na `String`
- [ ] Nadmiarowe spacje są usuwane (`trim()` oraz np. `replaceAll("\\s+", " ")`).
- [ ] Tekst jest zamieniany na małe litery (`toLowerCase()`).
- [ ] Liczba słów jest liczona poprawnie, także dla pustego tekstu.

#### Zadanie 2 — `toString()`, `equals()`, `hashCode()` w `Student`
- [ ] Wszystkie trzy metody są oznaczone `@Override`.
- [ ] `equals()` sprawdza `null`, typ obiektu i porównuje istotne pola.
- [ ] `hashCode()` jest spójny z `equals()` (np. `Objects.hash(...)`).
- [ ] Przetestowano równość dwóch różnych obiektów o tych samych danych.

#### Zadanie 3 — `ArrayList<Student>`
- [ ] Lista zawiera kilka obiektów `Student`.
- [ ] Wyszukiwanie po indeksie obsługuje indeks spoza zakresu.
- [ ] Wyszukiwanie po nazwisku obsługuje sytuację braku wyniku.

#### Zadanie 4 — Zliczanie słów w `HashMap<String, Integer>`
- [ ] Zdanie jest dzielone na słowa (np. `split("\\s+")`).
- [ ] Częstości są zliczane poprawnie (np. `merge` lub `getOrDefault`).
- [ ] Wynik jest wypisany dla przykładowego zdania z powtórzeniami.

#### Zadanie 5 — Konwersja `List<Integer>` na `Set<Integer>`
- [ ] Funkcja zwraca `Set<Integer>` utworzony z listy.
- [ ] Przykład zawiera duplikaty, które znikają w wyniku.
- [ ] Wyjaśniono, dlaczego zbiór nie przechowuje duplikatów i czy zachowuje kolejność.

#### Zadanie 6 — Wejście z `Scanner`
- [ ] Program pobiera dokładnie 5 liczb.
- [ ] Wypisuje poprawną średnią i maksimum.
- [ ] Obsłużono błędne dane wejściowe (np. tekst zamiast liczby).
- [ ] `Scanner` jest zamykany po zakończeniu pracy.

#### Zadanie 7 — Palindrom ze `StringBuilder`
- [ ] Napis jest odwracany przez `new StringBuilder(tekst).reverse().toString()`.
- [ ] Porównanie ignoruje wielkość liter (`equalsIgnoreCase()` lub `toLowerCase()`).
- [ ] Napisy są porównywane przez `equals()`, a nie operatorem `==`.
- [ ] Przetestowano palindrom, napis niebędący palindromem i pusty napis.

#### Zadanie 8 — Obliczenia z klasą `Math`
- [ ] Wykorzystano `Math.sqrt()` oraz `Math.pow()` (lub `Math.hypot()`).
- [ ] Wynik jest zaokrąglany do dwóch miejsc (np. `Math.round(x * 100) / 100.0`).
- [ ] Dla `a = 3`, `b = 4` metoda zwraca `5.0`.
- [ ] Obsłużono niepoprawne dane (np. ujemna długość boku).

#### Zadanie 9 — Data z `LocalDate`
- [ ] Bieżąca data jest pobierana przez `LocalDate.now()`.
- [ ] Koniec roku wyznaczono poprawnie (np. `LocalDate.of(rok, 12, 31)`).
- [ ] Liczbę dni obliczono przez `ChronoUnit.DAYS.between(...)`.
- [ ] Data jest wypisana w formacie `dd.MM.yyyy` za pomocą `DateTimeFormatter`.

#### Ogólna weryfikacja końcowa
- [ ] Cały kod kompiluje się bez błędów i ostrzeżeń.
- [ ] Program został uruchomiony, a wyniki są zgodne z oczekiwaniami.
- [ ] Nazwy klas, metod i zmiennych są zgodne z konwencjami Javy.
- [ ] Odpowiedzi opisowe są zapisane w repozytorium (np. w pliku `README.md` lub komentarzach).
