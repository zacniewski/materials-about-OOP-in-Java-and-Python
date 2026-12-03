# 11. Referencje do obiektów i niemutowalność

## Teoria

### Zmienne referencyjne
W Javie zmienne typów obiektowych nie przechowują samego obiektu, lecz **referencję** (odniesienie) do obiektu znajdującego się na stercie (heap). Referencja to w uproszczeniu „adres" obiektu w pamięci.

```java
String tekst = new String("Hello");
// tekst — zmienna referencyjna przechowująca referencję do obiektu String
```

### Typy prymitywne vs referencyjne
| Cecha              | Typ prymitywny          | Typ referencyjny            |
|--------------------|-------------------------|-----------------------------|
| Przechowuje        | Wartość bezpośrednio    | Referencję do obiektu       |
| Pamięć             | Stos (stack)            | Referencja na stosie, obiekt na stercie |
| Wartość domyślna   | `0`, `false`, `'\0'`    | `null`                      |
| Porównanie `==`    | Porównuje wartości      | Porównuje referencje (adresy)|
| Przykłady          | `int`, `double`, `boolean` | `String`, `Integer`, własne klasy |

### Wartość `null`
`null` oznacza, że zmienna referencyjna **nie wskazuje na żaden obiekt**. Próba wywołania metody na `null` powoduje `NullPointerException`.

### Przypisanie referencji
Przypisanie zmiennej referencyjnej do innej zmiennej **kopiuje referencję**, nie obiekt. Obie zmienne wskazują na ten sam obiekt:
```java
Punkt a = new Punkt(1, 2);
Punkt b = a;  // b wskazuje na TEN SAM obiekt co a
```

### Przekazywanie do metod
Java stosuje **przekazywanie przez wartość** (pass by value):
- Dla typów prymitywnych — kopiowana jest wartość.
- Dla typów referencyjnych — kopiowana jest referencja (nie obiekt). Metoda może modyfikować obiekt przez referencję, ale nie może zmienić, na co wskazuje oryginalna zmienna.

### Porównywanie obiektów
- `==` — porównuje **referencje** (czy wskazują na ten sam obiekt).
- `equals()` — porównuje **zawartość** obiektów (jeśli metoda jest prawidłowo nadpisana).

### Garbage Collector (GC)
Gdy żadna zmienna referencyjna nie wskazuje na obiekt, staje się on kandydatem do usunięcia przez Garbage Collector. GC automatycznie zwalnia pamięć — programista nie musi ręcznie dealokować obiektów.

### Stos i sterta — diagram
```java
int wiek = 20;
Punkt a = new Punkt(1, 2);
Punkt b = a;
```

```mermaid
flowchart LR
    subgraph STOS["STOS — ramka main"]
        wiek["wiek = 20"]
        a["a = ref"]
        b["b = ref"]
    end
    subgraph STERTA["STERTA"]
        P["Punkt<br/>x = 1, y = 2"]
    end
    a --> P
    b --> P
```

Zmienne lokalne (także referencje) leżą w ramce metody na stosie, obiekty — na stercie. Pola obiektu (nawet typu `int`) są częścią obiektu, więc też leżą na stercie.

### `final` a niemutowalność
`final` przy zmiennej referencyjnej oznacza tylko, że **nie można jej przypisać innego obiektu**. Sam obiekt nadal może się zmieniać:
```java
final List<String> lista = new ArrayList<>();
lista.add("A");            // OK — zmieniamy obiekt
// lista = new ArrayList<>(); // błąd kompilacji — zmiana referencji
```

### Obiekty niemutowalne (immutable)
Obiekt niemutowalny nie zmienia stanu po utworzeniu (np. `String`, `Integer`, `LocalDate`). Przepis na klasę niemutowalną:
1. klasa `final` (brak podklas, które mogłyby dodać zmienność),
2. wszystkie pola `private final`,
3. brak setterów — metody „modyfikujące” zwracają **nowy obiekt** (np. `withX(...)`, `plus(...)`),
4. mutowalne argumenty konstruktora są **kopiowane** (kopia defensywna na wejściu),
5. gettery nie zwracają referencji do mutowalnych pól (kopia lub widok tylko do odczytu na wyjściu).

Obiekty niemutowalne można bezpiecznie współdzielić między obiektami i wątkami oraz używać jako kluczy w `HashMap`/`HashSet`.

### Kopia płytka a głęboka
- **Kopia płytka** — nowy obiekt zewnętrzny, ale pola referencyjne wskazują na **te same** obiekty zagnieżdżone.
- **Kopia głęboka** — kopiowane są również (mutowalne) obiekty zagnieżdżone.

```mermaid
flowchart LR
    subgraph Płytka
        O1["oryginał"] --> A1["Adres"]
        K1["kopia"] --> A1
    end
    subgraph Głęboka
        O2["oryginał"] --> A2["Adres"]
        K2["kopia"] --> A3["Adres (nowy)"]
    end
```

`clone()` tablicy, `Arrays.copyOf`, `new ArrayList<>(lista)` i `List.copyOf` tworzą kopie **płytkie**. W praktyce zamiast `clone()` zaleca się **konstruktor kopiujący**.

### `equals` i `hashCode`
Jeśli nadpisujesz `equals`, **zawsze** nadpisuj też `hashCode` — obiekty równe według `equals` muszą mieć ten sam `hashCode`. Inaczej `HashSet`/`HashMap` nie znajdą „równego” obiektu.

### Operator `instanceof`
Sprawdza, czy obiekt jest instancją danej klasy lub implementuje dany interfejs:
```java
if (obiekt instanceof MojaKlasa) { ... }
```

---

## Przykłady

### Przykład 1 — Referencje i przypisanie
```java
public class ReferencjePrzyklad {
    public static void main(String[] args) {
        // Tworzenie obiektu — referencja wskazuje na obiekt na stercie
        int[] tablica1 = {1, 2, 3, 4, 5};

        // Kopiowanie referencji — OBA wskazują na TĘ SAMĄ tablicę
        int[] tablica2 = tablica1;

        System.out.println("tablica1[0] = " + tablica1[0]); // 1
        System.out.println("tablica2[0] = " + tablica2[0]); // 1

        // Zmiana przez tablica2 wpływa na tablica1!
        tablica2[0] = 99;
        System.out.println("\nPo zmianie tablica2[0] = 99:");
        System.out.println("tablica1[0] = " + tablica1[0]); // 99!
        System.out.println("tablica2[0] = " + tablica2[0]); // 99

        // Czy to ten sam obiekt?
        System.out.println("tablica1 == tablica2: " + (tablica1 == tablica2)); // true

        // Nowa tablica — inna referencja
        int[] tablica3 = {1, 2, 3, 4, 5};
        System.out.println("tablica1 == tablica3: " + (tablica1 == tablica3)); // false
    }
}
```

### Przykład 2 — Referencje do obiektów własnych klas
```java
class Osoba {
    String imie;
    int wiek;

    Osoba(String imie, int wiek) {
        this.imie = imie;
        this.wiek = wiek;
    }

    @Override
    public String toString() {
        return imie + " (" + wiek + ")";
    }
}

public class ReferencjeObiektow {
    public static void main(String[] args) {
        Osoba a = new Osoba("Anna", 25);
        Osoba b = a; // b wskazuje na TEN SAM obiekt

        System.out.println("a: " + a);
        System.out.println("b: " + b);
        System.out.println("a == b: " + (a == b)); // true — ta sama referencja

        // Zmiana przez b wpływa na a
        b.wiek = 30;
        System.out.println("\nPo b.wiek = 30:");
        System.out.println("a: " + a); // Anna (30)!
        System.out.println("b: " + b); // Anna (30)

        // Przypisanie nowego obiektu do b
        b = new Osoba("Jan", 40);
        System.out.println("\nPo b = new Osoba(\"Jan\", 40):");
        System.out.println("a: " + a); // Anna (30) — bez zmian
        System.out.println("b: " + b); // Jan (40)
        System.out.println("a == b: " + (a == b)); // false — różne obiekty
    }
}
```

### Przykład 3 — Wartość null i NullPointerException
```java
public class NullPrzyklad {
    public static void main(String[] args) {
        String tekst = null; // zmienna nie wskazuje na żaden obiekt

        System.out.println("tekst == null: " + (tekst == null)); // true

        // Bezpieczne sprawdzenie przed użyciem
        if (tekst != null) {
            System.out.println("Długość: " + tekst.length());
        } else {
            System.out.println("tekst jest null — nie można wywołać metody!");
        }

        // NullPointerException
        try {
            int dlugosc = tekst.length(); // NPE!
        } catch (NullPointerException e) {
            System.out.println("Złapano NullPointerException: " + e.getMessage());
        }

        // Przypisanie wartości
        tekst = "Hello";
        System.out.println("Po przypisaniu: " + tekst.length()); // 5

        // Utrata referencji — obiekt staje się kandydatem do GC
        tekst = null;
        // Obiekt "Hello" nie jest już osiągalny
    }
}
```

### Przykład 4 — Przekazywanie przez wartość (pass by value)
```java
class Pudełko {
    int zawartosc;

    Pudełko(int zawartosc) {
        this.zawartosc = zawartosc;
    }

    @Override
    public String toString() {
        return "Pudełko(" + zawartosc + ")";
    }
}

public class PassByValue {

    // Typ prymitywny — kopia wartości
    static void zmienLiczbe(int x) {
        x = 999;
        System.out.println("  Wewnątrz metody: x = " + x);
    }

    // Typ referencyjny — kopia referencji (ale obiekt jest współdzielony)
    static void zmienZawartosc(Pudełko p) {
        p.zawartosc = 999;
        System.out.println("  Wewnątrz metody: " + p);
    }

    // Próba zmiany referencji — nie wpływa na oryginalną zmienną
    static void zmienReferencje(Pudełko p) {
        p = new Pudełko(777);
        System.out.println("  Wewnątrz metody (nowa ref): " + p);
    }

    public static void main(String[] args) {
        // Test 1: typ prymitywny
        int liczba = 42;
        System.out.println("Przed: liczba = " + liczba);
        zmienLiczbe(liczba);
        System.out.println("Po: liczba = " + liczba); // 42 — bez zmian!

        System.out.println();

        // Test 2: zmiana zawartości obiektu
        Pudełko box = new Pudełko(10);
        System.out.println("Przed: " + box);
        zmienZawartosc(box);
        System.out.println("Po: " + box); // Pudełko(999) — zmienione!

        System.out.println();

        // Test 3: zmiana referencji w metodzie
        Pudełko box2 = new Pudełko(10);
        System.out.println("Przed: " + box2);
        zmienReferencje(box2);
        System.out.println("Po: " + box2); // Pudełko(10) — bez zmian!
    }
}
```

### Przykład 5 — Porównywanie: == vs equals()
```java
public class PorownywanieObiektow {
    public static void main(String[] args) {
        // String — specjalny przypadek (String pool)
        String s1 = "Java";
        String s2 = "Java";
        String s3 = new String("Java");

        System.out.println("=== String ===");
        System.out.println("s1 == s2: " + (s1 == s2));           // true (String pool)
        System.out.println("s1 == s3: " + (s1 == s3));           // false (new tworzy nowy obiekt)
        System.out.println("s1.equals(s3): " + s1.equals(s3));   // true (porównanie zawartości)

        // Integer — cache dla wartości -128 do 127
        Integer i1 = 100;
        Integer i2 = 100;
        Integer i3 = 200;
        Integer i4 = 200;

        System.out.println("\n=== Integer ===");
        System.out.println("i1 == i2 (100): " + (i1 == i2));     // true (cache)
        System.out.println("i3 == i4 (200): " + (i3 == i4));     // false (poza cache)
        System.out.println("i3.equals(i4): " + i3.equals(i4));   // true

        // Własna klasa
        class Punkt {
            int x, y;
            Punkt(int x, int y) { this.x = x; this.y = y; }

            @Override
            public boolean equals(Object obj) {
                if (this == obj) return true;
                if (!(obj instanceof Punkt)) return false;
                Punkt p = (Punkt) obj;
                return x == p.x && y == p.y;
            }

            @Override
            public int hashCode() { // equals ZAWSZE razem z hashCode
                return java.util.Objects.hash(x, y);
            }
        }

        Punkt p1 = new Punkt(3, 4);
        Punkt p2 = new Punkt(3, 4);

        System.out.println("\n=== Punkt ===");
        System.out.println("p1 == p2: " + (p1 == p2));           // false
        System.out.println("p1.equals(p2): " + p1.equals(p2));   // true
    }
}
```

### Przykład 6 — Tablica obiektów i referencje
```java
class Konto {
    private String nazwa;
    private double saldo;

    Konto(String nazwa, double saldo) {
        this.nazwa = nazwa;
        this.saldo = saldo;
    }

    void wplac(double kwota) { saldo += kwota; }

    @Override
    public String toString() {
        return nazwa + ": " + saldo + " zł";
    }
}

public class TablicaReferencji {
    public static void main(String[] args) {
        // Tablica referencji — początkowo wszystkie null
        Konto[] konta = new Konto[3];
        System.out.println("konta[0] == null: " + (konta[0] == null)); // true

        // Inicjalizacja
        konta[0] = new Konto("Anna", 1000);
        konta[1] = new Konto("Jan", 2000);
        konta[2] = konta[0]; // konta[2] wskazuje na TEN SAM obiekt co konta[0]

        System.out.println("\nPrzed wpłatą:");
        for (Konto k : konta) {
            System.out.println("  " + k);
        }

        // Wpłata przez konta[2] wpływa na konta[0]
        konta[2].wplac(500);

        System.out.println("\nPo wpłacie 500 przez konta[2]:");
        for (Konto k : konta) {
            System.out.println("  " + k);
        }

        System.out.println("\nkonta[0] == konta[2]: " + (konta[0] == konta[2])); // true
        System.out.println("konta[0] == konta[1]: " + (konta[0] == konta[1])); // false
    }
}
```

### Przykład 7 — Operator instanceof
```java
class Zwierze {
    String nazwa;
    Zwierze(String nazwa) { this.nazwa = nazwa; }
    void jedz() { System.out.println(nazwa + " je."); }
}

class Pies extends Zwierze {
    Pies(String nazwa) { super(nazwa); }
    void szczekaj() { System.out.println(nazwa + ": Hau hau!"); }
}

class Kot extends Zwierze {
    Kot(String nazwa) { super(nazwa); }
    void mruczaj() { System.out.println(nazwa + ": Mrrr..."); }
}

public class InstanceofPrzyklad {
    static void identyfikuj(Zwierze z) {
        System.out.print(z.nazwa + " jest ");
        if (z instanceof Pies) {
            System.out.println("psem.");
            ((Pies) z).szczekaj(); // rzutowanie w dół (downcasting)
        } else if (z instanceof Kot) {
            System.out.println("kotem.");
            ((Kot) z).mruczaj();
        } else {
            System.out.println("zwierzęciem.");
        }
    }

    public static void main(String[] args) {
        Zwierze[] zwierzeta = {
            new Pies("Burek"),
            new Kot("Mruczek"),
            new Zwierze("Rybka"),
            new Pies("Rex")
        };

        for (Zwierze z : zwierzeta) {
            identyfikuj(z);
            System.out.println();
        }

        // Pattern matching for instanceof (Java 16+)
        Zwierze z = new Pies("Azor");
        if (z instanceof Pies pies) { // automatyczne rzutowanie
            pies.szczekaj();
        }
    }
}
```

### Przykład 8 — Garbage Collection i utrata referencji
```java
public class GarbageCollectionDemo {
    private String nazwa;

    GarbageCollectionDemo(String nazwa) {
        this.nazwa = nazwa;
        System.out.println("Utworzono: " + nazwa);
    }

    @Override
    public String toString() {
        return "Obiekt(" + nazwa + ")";
    }

    public static void main(String[] args) {
        // Obiekt 1 — referencja w zmiennej
        GarbageCollectionDemo obj1 = new GarbageCollectionDemo("Alfa");

        // Obiekt 2 — referencja w zmiennej
        GarbageCollectionDemo obj2 = new GarbageCollectionDemo("Beta");

        // Obiekt 3 — brak referencji → kandydat do GC
        new GarbageCollectionDemo("Gamma"); // natychmiast nieosiągalny

        System.out.println("\nobj1 = " + obj1);
        System.out.println("obj2 = " + obj2);

        // Utrata referencji do "Alfa"
        obj1 = obj2; // "Alfa" staje się nieosiągalny → kandydat do GC
        System.out.println("\nPo obj1 = obj2:");
        System.out.println("obj1 = " + obj1); // Beta
        System.out.println("obj2 = " + obj2); // Beta

        // Utrata obu referencji do "Beta"
        obj1 = null;
        obj2 = null;
        // "Beta" staje się nieosiągalny → kandydat do GC

        // Sugestia dla GC (nie gwarantuje natychmiastowego działania)
        System.gc();
        System.out.println("\nPo utracie wszystkich referencji i System.gc()");
    }
}
```

### Przykład 9 — Referencja typu bazowego do obiektu podklasy
```java
class Figura {
    String nazwa;

    Figura(String nazwa) {
        this.nazwa = nazwa;
    }

    double pole() {
        return 0;
    }

    @Override
    public String toString() {
        return String.format("%s, pole=%.2f", nazwa, pole());
    }
}

class Kolo extends Figura {
    double promien;

    Kolo(double promien) {
        super("Koło");
        this.promien = promien;
    }

    @Override
    double pole() {
        return Math.PI * promien * promien;
    }
}

class Kwadrat extends Figura {
    double bok;

    Kwadrat(double bok) {
        super("Kwadrat");
        this.bok = bok;
    }

    @Override
    double pole() {
        return bok * bok;
    }
}

public class ReferencjaTypuBazowego {
    public static void main(String[] args) {
        // Referencja typu bazowego wskazuje na obiekt podklasy
        Figura f1 = new Kolo(5);      // Figura ← Kolo
        Figura f2 = new Kwadrat(4);   // Figura ← Kwadrat

        System.out.println(f1); // Koło, pole=78.54
        System.out.println(f2); // Kwadrat, pole=16.00

        // Polimorfizm — metoda pole() wywoływana z podklasy
        Figura[] figury = {new Kolo(3), new Kwadrat(5), new Kolo(7)};
        double sumaPol = 0;
        for (Figura f : figury) {
            sumaPol += f.pole();
            System.out.println("  " + f);
        }
        System.out.printf("Suma pól: %.2f%n", sumaPol);

        // Rzutowanie w dół (downcasting)
        if (f1 instanceof Kolo) {
            Kolo kolo = (Kolo) f1;
            System.out.println("Promień koła: " + kolo.promien);
        }
    }
}
```

### Przykład 10 — Współdzielenie i niezależność obiektów
```java
import java.util.ArrayList;
import java.util.List;

class ListaZakupow {
    private String nazwa;
    private List<String> produkty;

    ListaZakupow(String nazwa) {
        this.nazwa = nazwa;
        this.produkty = new ArrayList<>();
    }

    // Konstruktor kopiujący — nowa lista (kopia płytka listy; wystarcza, bo String jest niemutowalny)
    ListaZakupow(ListaZakupow inna) {
        this.nazwa = inna.nazwa + " (kopia)";
        this.produkty = new ArrayList<>(inna.produkty); // nowa lista z tymi samymi elementami
    }

    void dodaj(String produkt) {
        produkty.add(produkt);
    }

    @Override
    public String toString() {
        return nazwa + ": " + produkty;
    }
}

public class WspoldzieleniePrzyklad {
    public static void main(String[] args) {
        ListaZakupow lista1 = new ListaZakupow("Lista tygodniowa");
        lista1.dodaj("Chleb");
        lista1.dodaj("Mleko");

        // Współdzielenie referencji — TEN SAM obiekt
        ListaZakupow lista2 = lista1;
        lista2.dodaj("Masło");

        System.out.println("Współdzielenie (lista1 == lista2):");
        System.out.println("  " + lista1); // zawiera Masło!
        System.out.println("  " + lista2);
        System.out.println("  Czy ten sam obiekt? " + (lista1 == lista2)); // true

        // Niezależna kopia
        ListaZakupow lista3 = new ListaZakupow(lista1); // konstruktor kopiujący
        lista3.dodaj("Jajka");

        System.out.println("\nNiezależna kopia:");
        System.out.println("  " + lista1); // BEZ Jajek
        System.out.println("  " + lista3); // Z Jajkami
        System.out.println("  Czy ten sam obiekt? " + (lista1 == lista3)); // false
    }
}
```

### Przykład 11 — Klasa niemutowalna i metody „wither”
```java
public final class Pieniadze {
    private final long grosze;
    private final String waluta;

    public Pieniadze(long grosze, String waluta) {
        if (waluta == null || waluta.isBlank()) {
            throw new IllegalArgumentException("Waluta jest wymagana");
        }
        this.grosze = grosze;
        this.waluta = waluta;
    }

    public long getGrosze() { return grosze; }
    public String getWaluta() { return waluta; }

    // Zamiast settera — zwracamy NOWY obiekt
    public Pieniadze dodaj(Pieniadze inne) {
        if (!waluta.equals(inne.waluta)) {
            throw new IllegalArgumentException("Różne waluty");
        }
        return new Pieniadze(grosze + inne.grosze, waluta);
    }

    @Override
    public String toString() {
        return String.format("%d.%02d %s", grosze / 100, grosze % 100, waluta);
    }

    public static void main(String[] args) {
        Pieniadze a = new Pieniadze(1050, "PLN");
        Pieniadze b = new Pieniadze(250, "PLN");
        Pieniadze suma = a.dodaj(b);

        System.out.println(a);     // 10.50 PLN — oryginał bez zmian
        System.out.println(suma);  // 13.00 PLN — nowy obiekt
        System.out.println(a == suma); // false
    }
}
```

### Przykład 12 — Kopia płytka vs głęboka
```java
class Adres {
    private String miasto;

    Adres(String miasto) { this.miasto = miasto; }
    Adres(Adres inny) { this.miasto = inny.miasto; } // konstruktor kopiujący

    void setMiasto(String miasto) { this.miasto = miasto; }

    @Override
    public String toString() { return miasto; }
}

class Osoba {
    private final String imie;
    private final Adres adres;

    Osoba(String imie, Adres adres) {
        this.imie = imie;
        this.adres = adres;
    }

    Adres getAdres() { return adres; }

    Osoba kopiaPlytka() {
        return new Osoba(imie, adres);              // ten sam obiekt Adres
    }

    Osoba kopiaGleboka() {
        return new Osoba(imie, new Adres(adres));   // nowy obiekt Adres
    }

    @Override
    public String toString() { return imie + " z " + adres; }
}

public class KopiePrzyklad {
    public static void main(String[] args) {
        Osoba oryginal = new Osoba("Ola", new Adres("Gdańsk"));
        Osoba plytka = oryginal.kopiaPlytka();
        Osoba gleboka = oryginal.kopiaGleboka();

        plytka.getAdres().setMiasto("Sopot");

        System.out.println(oryginal); // Ola z Sopot   — zmieniony przez kopię płytką!
        System.out.println(plytka);   // Ola z Sopot
        System.out.println(gleboka);  // Ola z Gdańsk  — niezależny
        System.out.println(oryginal.getAdres() == plytka.getAdres());  // true
        System.out.println(oryginal.getAdres() == gleboka.getAdres()); // false
    }
}
```

### Przykład 13 — Kopia defensywna na wejściu i na wyjściu
```java
import java.util.ArrayList;
import java.util.List;

final class Kurs {
    private final String nazwa;
    private final List<String> uczestnicy;

    Kurs(String nazwa, List<String> uczestnicy) {
        this.nazwa = nazwa;
        this.uczestnicy = List.copyOf(uczestnicy);   // kopia na wejściu (niemodyfikowalna)
    }

    List<String> getUczestnicy() {
        return uczestnicy;                           // bezpieczne — listy nie da się zmienić
    }

    @Override
    public String toString() { return nazwa + " " + uczestnicy; }
}

public class KopiaDefensywna {
    public static void main(String[] args) {
        List<String> lista = new ArrayList<>(List.of("Ala", "Bartek"));
        Kurs kurs = new Kurs("Java", lista);

        lista.add("Celina");                 // zmiana listy źródłowej
        System.out.println(kurs);            // Java [Ala, Bartek] — bez zmian

        try {
            kurs.getUczestnicy().add("Darek");
        } catch (UnsupportedOperationException e) {
            System.out.println("Nie można modyfikować listy uczestników");
        }
    }
}
```

### Przykład 14 — Kopiowanie tablic jest płytkie
```java
import java.util.Arrays;

public class KopiowanieTablic {
    public static void main(String[] args) {
        int[][] macierz = { {1, 2}, {3, 4} };

        int[][] plytka = macierz.clone();       // kopiuje tylko referencje do wierszy
        plytka[0][0] = -1;
        System.out.println(Arrays.deepToString(macierz)); // [[-1, 2], [3, 4]]

        int[][] gleboka = new int[macierz.length][];
        for (int i = 0; i < macierz.length; i++) {
            gleboka[i] = macierz[i].clone();    // kopiujemy każdy wiersz
        }
        gleboka[1][1] = 100;
        System.out.println(Arrays.deepToString(macierz)); // [[-1, 2], [3, 4]] — bez zmian
        System.out.println(Arrays.deepToString(gleboka)); // [[-1, 2], [3, 100]]
    }
}
```

### Przykład 15 — Pułapka: mutowalny klucz w `HashSet`
```java
import java.util.HashSet;
import java.util.Objects;
import java.util.Set;

class MutowalnyPunkt {
    int x, y;

    MutowalnyPunkt(int x, int y) { this.x = x; this.y = y; }

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof MutowalnyPunkt)) return false;
        MutowalnyPunkt p = (MutowalnyPunkt) o;
        return x == p.x && y == p.y;
    }

    @Override
    public int hashCode() { return Objects.hash(x, y); }
}

public class MutowalnyKlucz {
    public static void main(String[] args) {
        Set<MutowalnyPunkt> zbior = new HashSet<>();
        MutowalnyPunkt p = new MutowalnyPunkt(1, 1);
        zbior.add(p);

        p.x = 5; // zmieniamy obiekt, który JUŻ jest w zbiorze → zmienia się hashCode

        System.out.println(zbior.contains(p));   // false — obiekt „zgubiony”!
        System.out.println(zbior.size());        // 1 — ale nadal w środku
        // Wniosek: klucze HashMap/elementy HashSet powinny być niemutowalne.
    }
}
```

### Przykład 16 — Rekord jako typ niemutowalny
```java
import java.util.ArrayList;
import java.util.List;

record Zamowienie(String klient, List<String> pozycje) {
    Zamowienie {
        pozycje = List.copyOf(pozycje); // bez tego rekord byłby „płytko” niemutowalny
    }
}

public class RekordPrzyklad {
    public static void main(String[] args) {
        List<String> pozycje = new ArrayList<>(List.of("Kawa"));
        Zamowienie z = new Zamowienie("Jan", pozycje);
        pozycje.add("Ciastko");

        System.out.println(z);                                        // Zamowienie[klient=Jan, pozycje=[Kawa]]
        System.out.println(z.equals(new Zamowienie("Jan", List.of("Kawa")))); // true — equals generowany
    }
}
```


## Zadania laboratoryjne

1. Przygotuj przykład, w którym dwie zmienne referencyjne wskazują ten sam obiekt i pokaż skutki modyfikacji przez jedną z nich.
2. Napisz klasę `Person` i zaimplementuj metodę kopiującą obiekt na dwa sposoby: kopia płytka oraz kopia głęboka.
3. Zbuduj klasę `ShoppingCart` z listą produktów i pokaż różnicę między przekazaniem referencji a utworzeniem niezależnej kopii koszyka.
4. Dodaj do jednej klasy metodę/fabrykę zwracającą kopię defensywną kolekcji i wyjaśnij, po co to robimy.
5. Użyj metody `clone()` albo konstruktora kopiującego w klasie z obiektem zagnieżdżonym i sprawdź, czy zmiany w kopii wpływają na oryginał.
6. Narysuj prosty schemat (tekstowy lub Mermaid) ilustrujący relacje referencji między obiektami przed i po kopiowaniu.
7. Zaprojektuj niemutowalną klasę `Money` (lub `Temperature`) zgodnie z przepisem z teorii: klasa `final`, pola `private final`, metody zwracające nowe obiekty zamiast setterów, poprawne `equals`/`hashCode`/`toString`.
8. Napisz metodę `swap(Point a, Point b)` przestawiającą referencje i pokaż, że nie zamienia punktów w `main`. Następnie napisz wersję, która zamienia **współrzędne** obiektów. Wyjaśnij różnicę w komentarzu (przekazywanie przez wartość).
9. Znajdź i napraw wycieki referencji w klasie poniżej (wskazówka: są dwa — w konstruktorze i w getterze). Napisz `main`, który przed poprawką pokazuje, że stan obiektu da się zmienić z zewnątrz, a po poprawce — że się nie da.
10. Porównaj działanie `==` i `equals` dla: literałów `String`, `new String(...)`, `Integer` w zakresie `-128..127` i poza nim oraz własnej klasy z nadpisanym `equals`/`hashCode` i bez. Wyniki zestaw w tabeli w `README.md`.

```java
import java.util.Date;
import java.util.List;

public final class Wydarzenie {
    private final String nazwa;
    private final Date data;
    private final List<String> goscie;

    public Wydarzenie(String nazwa, Date data, List<String> goscie) {
        this.nazwa = nazwa;
        this.data = data;
        this.goscie = goscie;
    }

    public Date getData() { return data; }
    public List<String> getGoscie() { return goscie; }
}
```

### Szczegółowa lista kontrolna (checklist)

Poniższa lista kontrolna pomaga zweryfikować, czy każde zadanie zostało wykonane poprawnie i kompletnie.

#### Zadanie 1 — Dwie referencje do jednego obiektu
- [ ] Dwie zmienne wskazują ten sam obiekt (np. `b = a`).
- [ ] Modyfikacja przez jedną zmienną jest widoczna przez drugą.
- [ ] Pokazano wynik porównania `a == b`.

#### Zadanie 2 — Kopia płytka i głęboka w `Person`
- [ ] Klasa `Person` zawiera pole będące obiektem (np. `Address`).
- [ ] Kopia płytka współdzieli zagnieżdżony obiekt.
- [ ] Kopia głęboka tworzy nowy zagnieżdżony obiekt.
- [ ] Różnica jest zademonstrowana zmianą pola zagnieżdżonego obiektu.

#### Zadanie 3 — `ShoppingCart` — referencja vs kopia
- [ ] Przekazanie referencji powoduje, że zmiany są widoczne w obu miejscach.
- [ ] Niezależna kopia ma własną listę (np. `new ArrayList<>(...)`).

#### Zadanie 4 — Kopia defensywna
- [ ] Getter lub fabryka zwraca kopię (lub `List.copyOf` / `Collections.unmodifiableList`).
- [ ] Pokazano, że modyfikacja zwróconej kolekcji nie zmienia stanu obiektu.
- [ ] Wyjaśniono cel kopii defensywnej.

#### Zadanie 5 — `clone()` lub konstruktor kopiujący
- [ ] Klasa zawiera obiekt zagnieżdżony.
- [ ] Sprawdzono, czy zmiany w kopii wpływają na oryginał.
- [ ] Jeśli użyto `clone()`, klasa implementuje `Cloneable`.

#### Zadanie 6 — Schemat referencji
- [ ] Schemat (tekstowy lub Mermaid) pokazuje stan przed i po kopiowaniu.
- [ ] Widać, które obiekty są współdzielone, a które skopiowane.

#### Zadanie 7 — Klasa niemutowalna
- [ ] Klasa jest `final`, wszystkie pola `private final`, brak setterów.
- [ ] Operacje „modyfikujące” zwracają nowy obiekt; oryginał pozostaje bez zmian.
- [ ] Nadpisano `equals`, `hashCode` i `toString`.
- [ ] Konstruktor waliduje argumenty (np. brak `null`).

#### Zadanie 8 — `swap` i przekazywanie przez wartość
- [ ] Wersja zamieniająca referencje nie zmienia zmiennych w `main` (pokazane wydrukiem).
- [ ] Wersja zamieniająca współrzędne zmienia obiekty.
- [ ] Komentarz wyjaśnia, że do metody trafia kopia referencji.

#### Zadanie 9 — Naprawa wycieków referencji
- [ ] Przed poprawką pokazano modyfikację stanu przez `Date#setTime` lub `List#add` z zewnątrz.
- [ ] Konstruktor tworzy kopie (`new Date(data.getTime())`, `List.copyOf(goscie)`) lub użyto `LocalDate`.
- [ ] Getter nie zwraca referencji do mutowalnego pola.

#### Zadanie 10 — `==` vs `equals`
- [ ] Przetestowano wszystkie wymienione przypadki.
- [ ] Tabela wyników z krótkim wyjaśnieniem (pula `String`, cache `Integer`, domyślne `Object.equals`).

#### Ogólna weryfikacja końcowa
- [ ] Cały kod kompiluje się bez błędów i ostrzeżeń.
- [ ] Program został uruchomiony, a wyniki są zgodne z oczekiwaniami.
- [ ] Nazwy klas, metod i zmiennych są zgodne z konwencjami Javy.
- [ ] Odpowiedzi opisowe są zapisane w repozytorium (np. w pliku `README.md` lub komentarzach).
