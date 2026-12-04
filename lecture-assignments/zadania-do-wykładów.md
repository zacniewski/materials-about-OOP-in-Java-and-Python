### Zadania do wykładów (Java OOP)

#### Informacje organizacyjne
- Do każdego zadania należy dodać co najmniej jeden zrzut ekranu, który jednoznacznie potwierdza autora zrzutu (kodu).
- Za wszystkie poprawnie zrealizowane zadania ocena końcowa z wykładu zostanie podniesiona o `0,5` stopnia.

### Spis treści
1. [Zadanie nr 1 (środowisko Javy)](#zadanie-nr-1-środowisko-javy)
2. [Zadanie nr 2 (paradygmaty obiektowości)](#zadanie-nr-2-paradygmaty-obiektowości)
3. [Zadanie nr 3 (klasy i metody `main`)](#zadanie-nr-3-klasy-i-metody-main)
4. [Zadanie nr 4 (modułowość, pakiety i importy)](#zadanie-nr-4-modułowość-pakiety-i-importy)
5. [Zadanie nr 5 (modyfikatory dostępu i enkapsulacja)](#zadanie-nr-5-modyfikatory-dostępu-i-enkapsulacja)
6. [Zadanie nr 6 (pola klas i stan obiektu)](#zadanie-nr-6-pola-klas-i-stan-obiektu)
7. [Zadanie nr 7 (konstruktory i inicjalizacja obiektów)](#zadanie-nr-7-konstruktory-i-inicjalizacja-obiektów)
8. [Zadanie nr 8 (dziedziczenie i polimorfizm)](#zadanie-nr-8-dziedziczenie-i-polimorfizm)
9. [Zadanie nr 9 (interfejsy i klasy abstrakcyjne)](#zadanie-nr-9-interfejsy-i-klasy-abstrakcyjne)
10. [Zadanie nr 10 (podstawowe klasy biblioteki Java)](#zadanie-nr-10-podstawowe-klasy-biblioteki-java)
11. [Zadanie nr 11 (wyrażenia lambda i interfejsy funkcyjne)](#zadanie-nr-11-wyrażenia-lambda-i-interfejsy-funkcyjne)
12. [Zadanie nr 12 (testowanie kodu)](#zadanie-nr-12-testowanie-kodu)
13. [Zadanie nr 13 (SOLID)](#zadanie-nr-13-solid)
14. [Zadanie nr 14 (wyjątki)](#zadanie-nr-14-wyjątki)
15. [Zadanie nr 15 (referencje do obiektów)](#zadanie-nr-15-referencje-do-obiektów)

#### Zadanie nr 1 (środowisko Javy)
1. Sprawdź i zapisz w sprawozdaniu wyniki poleceń `java -version` oraz `javac -version`.
2. Utwórz i uruchom program `HelloWorld` z metodą `main`.
3. W sprawozdaniu opisz krótko różnicę między JDK, JRE i JVM.

#### Zadanie nr 2 (paradygmaty obiektowości)
1. Wyjaśnij 4 filary OOP własnymi słowami.
2. Napisz program, który:
   - wyświetli nazwy czterech filarów OOP w kolejności alfabetycznej,
   - wyświetli nazwy czterech filarów OOP w kolejności losowej.
3. W sprawozdaniu dodaj zrzut ekranu z działania programu.

#### Zadanie nr 3 (klasy i metody `main`)
1. Czym różni się klasa od obiektu?
2. Z czego składa się klasa?
3. Jak utworzyć nowy obiekt klasy?
4. Czy poniższa klasa jest poprawna?

```java
public class Pytanie {
    public static void main(String[] args) {
        System.out.println("Witaj!");
    }
}
```

5. Co zostanie wypisane na ekran?

```java
public class Punkt {
    private int x, y;

    public void ustawX(int wartoscX) {
        x = wartoscX;
    }

    public void ustawY(int wartoscY) {
        y = wartoscY;
    }

    public String toString() {
        return "X, Y: " + x + ", " + y;
    }

    public static void main(String[] args) {
        Punkt a = new Punkt();
        Punkt b = new Punkt();
        a.ustawX(10);
        a.ustawY(20);
        b.ustawX(0);
        b.ustawY(5);
        System.out.println(a);
        System.out.println(b);
    }
}
```

6. Napisz klasę `Osoba` z polami `wiek`, `imie`, `nazwisko`, setterami i metodą `toString()`. W `main` utwórz obiekt i wypisz go na ekran.

#### Zadanie nr 4 (modułowość, pakiety i importy)
1. Utwórz własny pakiet `pl.uczelnia.tekst` (katalogi `pl/uczelnia/tekst`) i umieść w nim publiczną klasę `TextStats` z metodą `public static int countWords(String s)`. W innym pakiecie (np. `pl.uczelnia.app`) utwórz klasę `Main`, która zaimportuje `TextStats` instrukcją `import` i wypisze liczbę słów w przykładowym zdaniu. W sprawozdaniu pokaż strukturę katalogów oraz deklaracje `package`.
2. Utwórz dwa pakiety z klasą `Helper` w każdym i pokaż użycie obu przez pełne nazwy kwalifikowane.
3. Utwórz pakiet `pl.uczelnia.geometria` z klasami `Punkt` i `Odcinek` (z metodą `dlugosc()`). W klasie z innego pakietu pokaż trzy sposoby użycia: import pojedynczej klasy (`import pl.uczelnia.geometria.Punkt;`), import wszystkich klas pakietu (`import pl.uczelnia.geometria.*;`) oraz import statyczny (np. `import static java.lang.Math.sqrt;`). W sprawozdaniu wyjaśnij, czym różnią się te rodzaje importu i dodaj zrzut ekranu z działania programu.

#### Zadanie nr 5 (modyfikatory dostępu i enkapsulacja)
1. Jakie powinny być nazwy getterów i setterów dla pól:

```java
String tytul;
double mianownik;
boolean uzytkownikZalogowany;
```

2. Czym jest i do czego służy `this`?
3. Jaka jest różnica między `private`, `protected`, `public` i dostępem pakietowym?
4. Co zostanie wypisane na ekranie?

```java
public class PytanieZagadka {
    private int liczba;

    public void setLiczba(int liczba) {
        liczba = liczba;
    }

    public int getLiczba() {
        return liczba;
    }

    public static void main(String[] args) {
        PytanieZagadka o = new PytanieZagadka();
        o.setLiczba(100);
        System.out.println("Liczba wynosi: " + o.getLiczba());
    }
}
```

#### Zadanie nr 6 (pola klas i stan obiektu)
1. Jakie są domyślne wartości pól typów prostych i referencyjnych?
2. Kiedy może wystąpić `NullPointerException` i jak ograniczać to ryzyko?
3. Co zostanie wypisane na ekranie?

```java
public class PytanieWartosci {
    private int liczba;
    private boolean wartoscLogiczna;
    private String nazwa;

    public String toString() {
        return liczba + " " + wartoscLogiczna + " " + nazwa;
    }

    public static void main(String[] args) {
        PytanieWartosci o = new PytanieWartosci();
        System.out.println(o);
    }
}
```

4. Co się stanie po uruchomieniu poniższego kodu?

```java
public class UzycieWartosci {
    private int liczba;
    private String nazwa;

    private int getLiczba() {
        return liczba;
    }

    private String getNazwa() {
        return nazwa;
    }

    public static void main(String[] args) {
        UzycieWartosci o = new UzycieWartosci();
        System.out.println(o.getLiczba());
        System.out.println(o.getNazwa().toUpperCase());
    }
}
```

#### Zadanie nr 7 (konstruktory i inicjalizacja obiektów)
1. Do czego służą konstruktory?
2. Czym jest konstruktor domyślny i kiedy jest dodawany przez kompilator?
3. Czy klasa może mieć wiele konstruktorów? Jak działa przeciążanie konstruktorów?
4. Jakie reguły obowiązują przy `this(...)` i `super(...)`?
5. Przeanalizuj i odpowiedz: wynik kompilacji / uruchomienia dla przykładów z wykładu o konstruktorach (poniżej).  
Dla każdego przykładu określ, czy kod się skompiluje; jeśli nie — podaj błąd i jego przyczynę, jeśli tak — co zostanie wypisane. Przykłady:

```java
class Produkt {
    private double cena;
    private String nazwa;

    public Produkt(double cena, String nazwa) {
        this.cena = cena;
        this.nazwa = nazwa;
    }
}

public class Sklep {
    public static void main(String[] args) {
        Produkt p = new Produkt();
        System.out.println(p);
    }
}
```

```java
public class Film {
    private String tytul;

    public Film() {
        System.out.println("Wywolales konstruktor bezargumentowy!");
        this("<nienazwany film>");
    }

    public Film(String tytul) {
        this.tytul = tytul;
    }
}
```

#### Zadanie nr 8 (dziedziczenie i polimorfizm)
1. Wyjaśnij pojęcia: klasa bazowa, klasa pochodna, `extends`.
2. Co zostanie wypisane na ekranie? (dziedziczenie + `toString()`):

```java
class Osoba {
    public String imie;
    public String nazwisko;

    public String toString() {
        return "Osoba " + imie + " " + nazwisko;
    }
}

class Pracownik extends Osoba {
    public int numerId;
}

public class Main {
    public static void main(String[] args) {
        Pracownik pracownik = new Pracownik();
        pracownik.imie = "Jan";
        pracownik.nazwisko = "Kowalski";
        pracownik.numerId = 123;

        Osoba osoba = pracownik;
        System.out.println(pracownik);
        System.out.println(osoba.toString());
    }
}
```

3. Wyjaśnij upcasting, downcasting i użycie `instanceof`.
4. Jaka jest rola `super` przy nadpisywaniu metod?
5. Jak działa kolejność wywołań konstruktorów w hierarchii dziedziczenia?

#### Zadanie nr 9 (interfejsy i klasy abstrakcyjne)

**Część A – pytania teoretyczne** (odpowiedz krótko, 2–4 zdania, najlepiej z mini-przykładem kodu):

1. Kiedy wybrać interfejs, a kiedy klasę abstrakcyjną? Podaj po jednym przykładzie z życia (np. „potrafi latać” vs „jest pojazdem”) i uzasadnij wybór, odwołując się do relacji *can-do* („potrafi”) i *is-a* („jest”).
2. Jakie modyfikatory kompilator dodaje domyślnie:
   - do pól zadeklarowanych w interfejsie (np. `int MAX = 10;`),
   - do metod bez ciała zadeklarowanych w interfejsie (np. `void drukuj();`)?

   Wyjaśnij, dlaczego interfejs nie może przechowywać stanu obiektu.
3. Czym różnią się w interfejsie metody: abstrakcyjna, `default` i `static`? Jak wywołuje się każdą z nich?
4. Czy klasa abstrakcyjna może mieć konstruktor, skoro nie da się utworzyć jej obiektu przez `new`? Do czego taki konstruktor służy?
5. Co się stanie, gdy klasa implementuje dwa interfejsy, które mają metodę `default` o tej samej sygnaturze? Jak rozwiązać ten konflikt?

**Część B – zadania programistyczne**

Każde zadanie umieść w osobnym pakiecie (np. `zad9.raporty`, `zad9.figury`, `zad9.konflikt`) i dołącz klasę z metodą `main`, która demonstruje działanie rozwiązania. Każda metoda nadpisująca lub implementująca powinna mieć adnotację `@Override`.

**Zadanie B1 – interfejsy `Drukowalne`, `Eksportowalne`, `Raportowalne`**

Cel: zobaczyć, że jedna klasa może pełnić kilka „ról” naraz, i poznać metody `default` oraz `static` w interfejsie.

1. Utwórz interfejs `Drukowalne` z jedną metodą abstrakcyjną:
   - `void drukuj()` – wypisuje obiekt na konsolę w czytelnej postaci.
2. Utwórz interfejs `Eksportowalne`, który zawiera:
   - metodę abstrakcyjną `String eksportuj()` – zwraca dane obiektu w formacie CSV, np. `"Faktura;FV/1/2025;250.0"`,
   - metodę statyczną `static boolean walidujSciezke(String sciezka)` – zwraca `true`, gdy ścieżka nie jest `null`, nie jest pusta i kończy się na `.csv`,
   - metodę domyślną `default void zapiszDoPliku(String sciezka)` – najpierw sprawdza ścieżkę metodą `walidujSciezke(...)` (dla niepoprawnej rzuca `IllegalArgumentException`), a potem wypisuje na konsolę komunikat `Zapisano do <sciezka>: <wynik eksportuj()>` (prawdziwy zapis na dysk nie jest wymagany).
3. Utwórz interfejs `Raportowalne`, który **rozszerza** oba poprzednie interfejsy (`extends Drukowalne, Eksportowalne`) i dodaje jedną metodę abstrakcyjną:
   - `String tytulRaportu()`.
4. Utwórz dwie klasy:
   - `Faktura` (pola: `numer` typu `String`, `kwota` typu `double`) implementująca **tylko** `Drukowalne` i `Eksportowalne`,
   - `RaportSprzedazy` (pola: `miesiac` typu `String`, `sumaSprzedazy` typu `double`) implementująca `Raportowalne`.

   Pola mają być `private final` i ustawiane w konstruktorze.
5. W metodzie `main`:
   - utwórz po jednym obiekcie każdej klasy,
   - zapisz oba obiekty w tablicy lub liście typu `Drukowalne` i wywołaj `drukuj()` dla każdego elementu w pętli (polimorfizm przez interfejs),
   - wywołaj `zapiszDoPliku("faktura.csv")` dla faktury,
   - wywołaj `zapiszDoPliku("raport.txt")` dla raportu i obsłuż wyjątek blokiem `try/catch`, wypisując jego komunikat,
   - wywołaj metodę statyczną przez nazwę interfejsu: `Eksportowalne.walidujSciezke("dane.csv")`.

   Przykładowy fragment oczekiwanego wyjścia:

   ```text
   Faktura FV/1/2025, kwota: 250.0 zł
   Raport: Sprzedaż – styczeń, suma: 12000.0 zł
   Zapisano do faktura.csv: Faktura;FV/1/2025;250.0
   Błąd: Niepoprawna ścieżka: raport.txt
   true
   ```

6. Odpowiedz w komentarzu w kodzie: dlaczego wywołanie `faktura.walidujSciezke("x.csv")` przez obiekt się nie skompiluje?

**Zadanie B2 – klasa abstrakcyjna `Figura` + interfejs `Skalowalne`**

Cel: połączyć klasę abstrakcyjną (wspólny stan i kod) z interfejsem (dodatkowa umiejętność).

1. Utwórz klasę abstrakcyjną `Figura`:
   - prywatne pole `nazwa` typu `String`, ustawiane w konstruktorze `protected Figura(String nazwa)`,
   - metodę `public String getNazwa()`,
   - metody abstrakcyjne `public abstract double pole()` oraz `public abstract double obwod()`,
   - zwykłą (nieabstrakcyjną) metodę `public void wypiszOpis()`, która wypisuje nazwę, pole i obwód figury z dokładnością do dwóch miejsc po przecinku (np. `String.format("%.2f", ...)`). Metoda ta korzysta z metod abstrakcyjnych, choć nie zna ich implementacji.
2. Utwórz interfejs `Skalowalne` z metodą:
   - `void skaluj(double wspolczynnik)` – mnoży wymiary figury przez podany współczynnik. Dla współczynnika `<= 0` implementacja powinna rzucić `IllegalArgumentException`.
3. Utwórz klasy dziedziczące po `Figura`:
   - `Kolo` (pole `promien`) – rozszerza `Figura` **i** implementuje `Skalowalne`,
   - `Prostokat` (pola `szerokosc`, `wysokosc`) – rozszerza `Figura` **i** implementuje `Skalowalne`,
   - `Trojkat` (boki `a`, `b`, `c`; pole liczone wzorem Herona) – rozszerza `Figura`, ale **nie** implementuje `Skalowalne`.

   W konstruktorach wywołuj `super("Koło")`, `super("Prostokąt")` itd.
4. W metodzie `main`:
   - spróbuj napisać `new Figura("x")` – zanotuj w komentarzu, jaki błąd zgłasza kompilator, i usuń tę linię,
   - utwórz listę `List<Figura>` zawierającą po jednym obiekcie każdego typu i wywołaj `wypiszOpis()` dla każdej figury,
   - przejdź po liście jeszcze raz i **tylko** te figury, które są `Skalowalne` (użyj `instanceof`), przeskaluj współczynnikiem `2`, a następnie ponownie wypisz ich opis,
   - oblicz i wypisz sumę pól wszystkich figur.
5. Odpowiedz w komentarzu: dlaczego `Skalowalne` jest interfejsem, a nie kolejną klasą abstrakcyjną? (Wskazówka: czy `Kolo` mogłoby dziedziczyć jednocześnie po `Figura` i po klasie `Skalowalne`?)

**Zadanie B3 – konflikt metod domyślnych (`Loggable` i `Auditable`)**

Cel: zrozumieć, kiedy kompilator zgłasza konflikt metod `default` i jak go jawnie rozwiązać.

1. Utwórz interfejs `Loggable` z metodą domyślną:
   - `default String opis()` – zwraca `"[LOG] " + getClass().getSimpleName()`.
2. Utwórz interfejs `Auditable` z metodą domyślną o **tej samej sygnaturze**:
   - `default String opis()` – zwraca `"[AUDIT] " + getClass().getSimpleName()`.
3. Utwórz klasę `Zamowienie implements Loggable, Auditable` **bez** nadpisywania `opis()` i skompiluj kod. Zapisz w komentarzu treść błędu kompilatora i wyjaśnij, dlaczego się pojawia.
4. Rozwiąż konflikt na trzy sposoby (trzy osobne klasy):
   - `ZamowienieLog` – nadpisuje `opis()` i zwraca wynik z `Loggable`: `return Loggable.super.opis();`,
   - `ZamowienieAudit` – nadpisuje `opis()` i zwraca wynik z `Auditable`,
   - `ZamowieniePelne` – nadpisuje `opis()` i łączy oba wyniki, np. `"[LOG] ZamowieniePelne | [AUDIT] ZamowieniePelne"`.
5. Sprawdź regułę „klasa wygrywa”: utwórz klasę `BazowyDokument` ze zwykłą metodą `public String opis()` zwracającą `"[DOKUMENT]"`, a następnie klasę `Umowa extends BazowyDokument implements Loggable`. Bez nadpisywania czegokolwiek w `Umowa` wywołaj `new Umowa().opis()` i wyjaśnij w komentarzu, dlaczego kompilator nie zgłasza tu konfliktu i która wersja zostanie użyta.
6. W metodzie `main` wypisz wynik `opis()` dla obiektów `ZamowienieLog`, `ZamowienieAudit`, `ZamowieniePelne` i `Umowa`.

**Co oddać:** kod źródłowy wszystkich trzech zadań (z metodami `main`), wynik działania programów (zrzut ekranu lub skopiowane wyjście konsoli) oraz odpowiedzi na pytania z części A i z komentarzy w kodzie.

#### Zadanie nr 10 (podstawowe klasy biblioteki Java)
1. Przygotuj krótkie porównanie i przykłady użycia: `String`, `StringBuilder`, `Objects`, `Math`.
2. Pokaż różnicę między `equals()` i `==` na przykładzie typu referencyjnego.
3. Napisz program, który:
   - pobiera listę napisów,
   - usuwa wartości `null`,
   - sortuje alfabetycznie,
   - łączy elementy do jednego napisu z separatorem `, `.

#### Zadanie nr 11 (referencje do obiektów)
1. Co to jest sterta i stos?
2. Czym różnią się typy prymitywne i referencyjne?
3. Co charakteryzuje obiekty niemutowalne?
4. Oceń mutowalność poniższych klas i uzasadnij.

#### Zadanie nr 12 (testowanie kodu)
1. Napisz testy i metodę sprawdzającą, czy liczba jest parzysta.
2. Napisz testy i metodę zwracającą:
   - `-1` dla liczb ujemnych,
   - `0` dla zera,
   - `1` dla liczb dodatnich.
3. Napisz testy i metodę wyszukującą indeks liczby w tablicy (lub `-1`, gdy brak).

#### Zadanie nr 13 (SOLID)
1. Dla każdej zasady SOLID podaj własne, krótkie objaśnienie.
2. Wskaż w prostym przykładzie kodu naruszenie jednej wybranej zasady i zaproponuj refaktoryzację.
3. Napisz krótki przykład (2–4 klasy/interfejsy), który pokazuje `D` z SOLID (odwrócenie zależności).

#### Zadanie nr 14 (wyjątki)
1. Do czego służą wyjątki?
2. W której metodzie rzucono wyjątek na podstawie stack trace?
3. Jak działają `try-catch-finally`, `throw`, `throws` i `try-with-resources`?
4. Napisz klasę `Adres`, której konstruktor waliduje dane i rzuca checked `NieprawidlowyAdresException` z komunikatem zawierającym wszystkie błędy.

#### Zadanie nr 15 (wyrażenia lambda i interfejsy funkcyjne)
1. Wyjaśnij, czym jest interfejs funkcyjny i podaj 3 przykłady z `java.util.function`.
2. Przepisz fragment z klasy anonimowej na lambdę.
3. Użyj `Predicate`, `Function` i `Consumer` w krótkim przykładzie przetwarzania listy napisów.


```java
public class ZagadkaMutowalne {
    public final int x;

    public ZagadkaMutowalne(int x) {
        this.x = x;
    }
}
```

```java
public class ZagadkaMutowalne2 {
    private String komunikat;

    public void setKomunikat(String komunikat) {
        this.komunikat = komunikat;
    }

    public String getKomunikat() {
        return komunikat;
    }
}
```

```java
public class ZagadkaMutowalne3 {
    private final String[] slowa;

    public ZagadkaMutowalne3(String[] slowa) {
        this.slowa = slowa;
    }
}
```