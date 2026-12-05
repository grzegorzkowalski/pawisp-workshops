# Blog podróżniczy — zadania z semantycznego HTML

Wszystkie zadania rozwijają jeden projekt: **osobisty blog podróżniczy**. Zaczynasz od pliku z podstawową strukturą dokumentu oraz pustym `body`.

Przykładowy `index.html` i CSS pokazują kierunek projektu. Na tym etapie ćwiczymy przede wszystkim semantyczny HTML — wygląd strony dopracujemy później. W przykładzie część tytułów zapisano jako akapity, a zdjęcia jako tła; w ćwiczeniach wykorzystamy odpowiednie nagłówki i elementy `img`.

## Zadanie 1. Przygotuj dokument HTML

1. Otwórz swój plik `index.html`.
2. Sprawdź, czy na początku znajduje się deklaracja `<!DOCTYPE html>`.
3. Ustaw język dokumentu na polski za pomocą `lang="pl"`.
4. W `head` ustaw kodowanie UTF-8.
5. Dodaj ustawienie `viewport` dla urządzeń mobilnych.
6. Nadaj stronie tytuł, np. „Moje podróże — blog podróżniczy”.
7. Otwórz stronę w przeglądarce i sprawdź tytuł karty.

**Gotowe, gdy:** przeglądarka pokazuje właściwy tytuł, a dokument ma przygotowane miejsce na treść.

## Zadanie 2. Dodaj główną strukturę strony

1. W `body` dodaj nagłówek całej strony: `header`.
2. Pod nim dodaj `main`, w którym umieścisz główną treść.
3. Za `main` dodaj stopkę strony: `footer`.
4. W nagłówku umieść `h1` z nazwą bloga, np. „Podróże małe i duże”.
5. Pod nazwą dodaj krótki opis bloga w `p`.
6. W stopce wpisz imię autora i informację o prawach autorskich.

**Gotowe, gdy:** strona ma nagłówek, jeden główny obszar treści i stopkę.

## Zadanie 3. Podziel stronę na sekcje

1. W `main` dodaj cztery elementy `section`.
2. Nadaj im identyfikatory: `o-mnie`, `kraje`, `artykuly`, `galeria`.
3. W każdej sekcji umieść nagłówek `h2`: „O mnie”, „Kraje, które odwiedziłem”, „Artykuły z podróży” lub „Galeria”.
4. W każdej sekcji dodaj krótki akapit wprowadzający.
5. Sprawdź w kodzie, czy wszystkie sekcje znajdują się wewnątrz `main`.

**Gotowe, gdy:** każdy obszar strony ma własny temat, nagłówek i unikalne `id`.

## Zadanie 4. Zbuduj menu nawigacyjne

1. W nagłówku strony dodaj `nav`.
2. Wewnątrz utwórz listę `ul`.
3. Dodaj cztery elementy `li`, po jednym dla każdej sekcji.
4. W każdym elemencie listy umieść link `a`.
5. Ustaw adresy linków na odpowiednie identyfikatory, np. `href="#kraje"`.
6. Kliknij każdy link i sprawdź, czy przenosi do właściwego miejsca.

**Gotowe, gdy:** menu pozwala przejść do wszystkich czterech sekcji.

## Zadanie 5. Napisz opis autora

1. W sekcji „O mnie” zastąp tekst wprowadzający własnym opisem.
2. Napisz przynajmniej dwa akapity: kim jesteś oraz jak lubisz podróżować.
3. W jednym z akapitów oznacz ważną informację za pomocą `strong`.
4. Użyj `em`, aby zaakcentować fragment zdania.
5. Dodaj link do strony związanej z Twoimi zainteresowaniami.
6. Nadaj linkowi zrozumiałą nazwę, np. „Informacje o szlakach górskich”.

Możesz opisywać siebie albo wymyśloną postać.

**Gotowe, gdy:** opis składa się z oddzielnych akapitów, zawiera znaczące wyróżnienia i działający link.

## Zadanie 6. Dodaj listę odwiedzonych krajów

1. Przejdź do sekcji „Kraje, które odwiedziłem”.
2. Dodaj listę nieuporządkowaną `ul`.
3. Umieść w niej przynajmniej pięć krajów, każdy w osobnym `li`.
4. Przy każdym kraju dopisz jedno zdanie: co zapamiętałeś lub co warto tam zobaczyć.
5. W jednym z elementów dodaj zagnieżdżoną listę odwiedzonych miast.
6. Pamiętaj, że lista miast powinna znajdować się **wewnątrz `li` właściwego kraju**.

Jeśli potrzebujesz przykładowych danych, wybierz Polskę, Hiszpanię, Włochy, Czechy i Grecję.

**Gotowe, gdy:** lista zawiera kraje z opisami, a pod jednym krajem znajduje się lista miast.

## Zadanie 7. Dodaj plan kolejnej podróży

1. W `main` utwórz nową sekcję z identyfikatorem `plan-podrozy`.
2. Dodaj nagłówek `h2`: „Plan mojej kolejnej podróży”.
3. Napisz, dokąd chcesz pojechać.
4. Dodaj listę uporządkowaną `ol` z przynajmniej pięcioma krokami przygotowań.
5. Uwzględnij np. wybór terminu, transport, nocleg, trasę i pakowanie.
6. Dodaj do menu link prowadzący do tej sekcji.

**Gotowe, gdy:** przygotowania mają automatyczną numerację i są zapisane w kolejności wykonania.

## Zadanie 8. Utwórz pierwszy artykuł

1. W sekcji „Artykuły z podróży” dodaj element `article`.
2. Nadaj mu unikalne `id`, np. `weekend-w-rzymie`.
3. Wewnątrz artykułu dodaj `header`.
4. W nagłówku artykułu umieść tytuł `h3` oraz informację o autorze.
5. Dodaj datę publikacji za pomocą `time`.
6. W atrybucie `datetime` zapisz datę w formacie `YYYY-MM-DD`.
7. Pod nagłówkiem napisz przynajmniej dwa akapity relacji.
8. Dodaj podtytuł `h4`, np. „Co warto zobaczyć?”, i listę polecanych miejsc.

**Gotowe, gdy:** artykuł ma własny tytuł, autora, datę i treść, która jest zrozumiała jako samodzielny wpis.

## Zadanie 9. Rozbuduj listę artykułów

1. Dodaj dwa kolejne elementy `article` w tej samej sekcji.
2. Każdemu nadaj inny tytuł, identyfikator, datę i opis.
3. Zachowaj poziom `h3` dla tytułów wszystkich artykułów.
4. Na początku sekcji, przed artykułami, dodaj listę `ul` z ich tytułami.
5. Każdy tytuł na liście zamień w link prowadzący do odpowiedniego artykułu.
6. Sprawdź wszystkie odnośniki.

**Gotowe, gdy:** sekcja zawiera trzy wpisy oraz listę linków pozwalającą do nich przejść.

## Zadanie 10. Dodaj informacje pomocnicze

1. W wybranym artykule dodaj `aside`.
2. Umieść w nim nagłówek odpowiedniego poziomu, np. `h4` „Warto wiedzieć”.
3. Dodaj krótką poradę związaną z opisywaną podróżą.
4. Możesz podać wskazówki dotyczące transportu, pogody lub wyposażenia.
5. Przeczytaj artykuł z pominięciem tej porady i sprawdź, czy nadal jest kompletny.

**Gotowe, gdy:** `aside` zawiera dodatkową informację powiązaną z artykułem.

## Zadanie 11. Uzupełnij artykuł o cytaty i skróty

1. W jednym z akapitów dodaj krótką przytoczoną wypowiedź za pomocą `q`.
2. Dłuższy cytat umieść w `blockquote`.
3. Pod cytatem podaj autora zwykłym tekstem.
4. Jeżeli cytat pochodzi z książki lub artykułu, oznacz **tytuł źródła** za pomocą `cite`.
5. Jeśli znasz adres źródła internetowego, dodaj go w atrybucie `cite` elementu `blockquote` oraz jako widoczny link.
6. Dodaj skrót, np. UE, za pomocą `abbr` z rozwinięciem w `title`.
7. Przy pierwszym użyciu skrótu podaj rozwinięcie również w widocznym tekście.

Możesz wykorzystać własną wypowiedź, oznaczając ją jako cytat z własnego dziennika podróży.

**Gotowe, gdy:** cytaty, tytuł źródła i skrót mają właściwe znaczniki.

## Zadanie 12. Dodaj zdjęcia do treści

1. W folderze projektu utwórz katalog `img`.
2. Skopiuj do niego wybrane zdjęcia z materiałów.
3. W sekcji „O mnie” dodaj zdjęcie autora za pomocą `img`.
4. W jednym z artykułów dodaj zdjęcie związane z jego treścią.
5. Ustaw poprawne ścieżki w `src`.
6. Każdemu zdjęciu informacyjnemu nadaj `alt` opisujący jego istotną treść.
7. Dodaj atrybuty `width` i `height` zgodne z proporcjami pliku.
8. Otwórz stronę i sprawdź, czy zdjęcia się wyświetlają.

**Gotowe, gdy:** zdjęcia działają, a ich opisy alternatywne przekazują sens również bez oglądania obrazu.

## Zadanie 13. Zbuduj galerię podróżniczą

1. Przejdź do sekcji „Galeria”.
2. Dodaj przynajmniej trzy elementy `figure`.
3. W każdym umieść zdjęcie za pomocą `img`.
4. Każdemu zdjęciu dodaj odpowiedni `alt`.
5. Na końcu każdego `figure` dodaj `figcaption`.
6. W podpisie podaj miejsce i krótki kontekst zdjęcia.
7. W przynajmniej jednym podpisie oznacz datę wykonania zdjęcia za pomocą `time`.
8. Opcjonalnie otocz zdjęcie linkiem prowadzącym do jego pliku, aby można było otworzyć je osobno.

Opisuj to, co rzeczywiście przedstawia wybrane zdjęcie.

**Gotowe, gdy:** galeria zawiera co najmniej trzy zdjęcia, każde z opisem alternatywnym i widocznym podpisem.

## Zadanie 14. Uzupełnij stopkę i sprawdź stronę

1. W stopce dodaj kontaktowy adres e-mail jako link `mailto:`.
2. Dodaj link „Wróć na górę”, prowadzący do identyfikatora nagłówka strony.
3. Sprawdź kolejność nagłówków: `h1` dla bloga, `h2` dla sekcji, `h3` dla artykułów, `h4` dla ich podrozdziałów.
4. Upewnij się, że żaden nagłówek, lista ani sekcja nie znajduje się wewnątrz `p`.
5. Sprawdź, czy każdy punkt listy ma własne `li`.
6. Przejdź przez linki klawiszem **Tab** i uruchom kilka z nich klawiszem **Enter**.
7. W DevTools, w zakładce **Elements**, odszukaj `header`, `nav`, `main`, sekcje, artykuły i stopkę.
8. Sprawdź, czy wszystkie obrazy i linki działają.

**Gotowe, gdy:** strona ma czytelną strukturę, działającą nawigację i komplet wymaganej treści.

## Zadanie dodatkowe. Dodaj relację audio lub wideo

To rozszerzenie wykonaj, jeśli masz odpowiednie nagranie.

1. Dodaj w wybranym artykule `audio` lub `video`.
2. Wskaż istniejący plik nagrania.
3. Dodaj `controls`, aby użytkownik mógł sterować odtwarzaniem.
4. Pozostaw odtwarzanie uruchamiane przez użytkownika.
5. Pod nagraniem audio zamieść transkrypcję.
6. W przypadku filmu z wypowiedziami dodaj napisy i tekstowy opis najważniejszych informacji.

**Gotowe, gdy:** nagranie działa, ma dostępne sterowanie, a jego treść można poznać także bez dźwięku.

## Zadanie 15. Formularz kontaktowy (prezentacja 10)

1. W stopce dodaj nagłówek „Napisz do mnie” i element `form`.
2. Podziel pola na dwie grupy `fieldset`. W każdej jako pierwszy element dodaj `legend` z nazwą grupy.
3. Dodaj pola z tabeli. Każdemu nadaj podane `id` i `name`. Powiąż widoczne etykiety z polami przez `label for`.

| Grupa | Etykieta | Element | `id` i `name` | Dane testowe |
| --- | --- | --- | --- | --- |
| Dane kontaktowe | Imię | `input type="text"` | `imie` | Anna |
| Dane kontaktowe | Adres e-mail | `input type="email"` | `email` | anna@example.com |
| Wiadomość | Temat | `input type="text"` | `temat` | Weekend w Rzymie |
| Wiadomość | Treść wiadomości | `textarea` | `wiadomosc` | Czy tę trasę da się przejść z dziećmi? |

4. Dodaj `required` do adresu e-mail i treści wiadomości. Na końcu dodaj `button type="submit"` z napisem „Wyślij wiadomość”.
5. Kliknij etykietę „Adres e-mail” i sprawdź, czy fokus trafia do pola. Spróbuj wysłać pusty formularz, a następnie wpisz `anna@` i sprawdź reakcję przeglądarki. Po wpisaniu danych z tabeli sprawdź w konsoli wynik `document.querySelector('form').checkValidity()`. Powinien wynosić `true`. W tym ćwiczeniu sprawdzasz walidację w przeglądarce.

## Zadanie 16. Tabela kosztów weekendu w Rzymie (prezentacja 11)

1. W sekcji planu podróży dodaj `table`. Jako pierwszy element wstaw `caption` z tekstem „Przykładowy budżet weekendu w Rzymie dla jednej osoby”.
2. W `thead` dodaj jeden wiersz `tr`. Nagłówki kolumn oznacz jako `th scope="col"`.
3. Przepisz poniższe cztery wiersze do `tbody`. Każdy wydatek oznacz jako `th scope="row"`, a koszt i uwagi jako `td`.
4. W `tfoot` dodaj wiersz „Razem” z sumą 960 zł. W trzeciej komórce wpisz „Budżet ćwiczeniowy”.

| Wydatek | Koszt (PLN) | Uwagi |
| --- | ---: | --- |
| Lot w obie strony | 420 | Cena za jedną osobę |
| Nocleg | 300 | Dwie noce |
| Jedzenie | 180 | Trzy dni |
| Transport miejski | 60 | Przejazdy na miejscu |

## Zadanie 17. FAQ o spacerze po Rzymie (prezentacja 12)

1. W `main` dodaj sekcję z `id="faq"` i nagłówkiem „Najczęstsze pytania”. W menu dodaj link „FAQ” do `#faq`.
2. Dodaj trzy elementy `details`. W każdym pierwszym dzieckiem ma być `summary` z pytaniem. Odpowiedź umieść w akapicie.

| Pytanie | Odpowiedź |
| --- | --- |
| Gdzie zaczyna się spacer? | Przy Koloseum. Następnie przejdź na Piazza Venezia i zakończ spacer przy Panteonie. |
| Co zabrać na spacer? | Wodę, wygodne buty i naładowany telefon z mapą. |
| Gdzie znajdę całą trasę? | Zobacz artykuł „Weekend w Rzymie”. |

3. W ostatniej odpowiedzi zamień „Weekend w Rzymie” w link do `#weekend-w-rzymie`. Jeżeli Twój artykuł ma inny identyfikator, użyj jego wartości.
4. Przejdź do każdego pytania klawiszem Tab i rozwiń je klawiszem Enter lub spacją. Sprawdź link do artykułu.

## Zadanie 18. Okno z listą rzeczy do spakowania (prezentacja 12)

1. W planie podróży dodaj `button type="button"` z `id="otworz-pakowanie"` i tekstem „Otwórz listę rzeczy do spakowania”.
2. Obok dodaj `dialog` z `id="pakowanie"` i `aria-labelledby="tytul-pakowania"`. W środku umieść nagłówek „Co spakować?” z `id="tytul-pakowania"`, listę (dokument tożsamości, butelka wody, wygodne buty, powerbank) i przycisk `type="button"` z `id="zamknij-pakowanie"`.
3. Przed zamykającym `</body>` dodaj `script`. Pobierz elementy przez `getElementById()`. Po kliknięciu „Otwórz” wywołaj na oknie `showModal()`, a po kliknięciu „Zamknij” wywołaj `close()`.
4. Otwórz okno klawiaturą. Zamknij je przyciskiem, potem powtórz próbę z Escape. Po zamknięciu sprawdź, czy fokus wraca do przycisku otwierającego.

## Zadanie 19. Postęp, trudność i kod kraju (prezentacja 13)

1. W planie wpisz pięć kroków: wybór terminu, rezerwacja lotu, rezerwacja noclegu, zaplanowanie trasy i pakowanie. Pierwsze trzy oznacz w tekście jako wykonane.
2. Dodaj `progress` z `id="postep-podrozy"`, `value="3"` i `max="5"`. Powiąż z nim etykietę „Postęp przygotowań” i obok wyświetl „Ukończono 3 z 5 kroków”.
3. Przy opisie spaceru dodaj `meter` z `id="trudnosc-spaceru"`, `min="1"`, `max="5"` i `value="2"`. Powiąż etykietę „Trudność spaceru” i obok wyświetl „2 na 5”.
4. Na liście krajów zapisz Włochy jako `<data value="IT">Włochy</data>`. W spisie artykułów dodaj akapit „Przykładowy wynik dla hasła Rzym” i w tytule „Weekend w Rzymie” obejmij słowo „Rzymie” znacznikiem `mark`.

## Zadanie 20. Osadź mapę Rzymu (prezentacja 14)

1. W artykule „Weekend w Rzymie” dodaj podtytuł „Mapa spaceru” i akapit „Zacznij przy Koloseum, przejdź przez Piazza Venezia i zakończ przy Panteonie”.
2. Pod akapitem dodaj `iframe`. Ustaw `title="Mapa centrum Rzymu"`, `width="600"`, `height="350"` i `loading="lazy"`.
3. Do `src` wstaw poniższy adres. W kodzie HTML zapisz separator parametrów jako `&amp;`.

```text
https://www.openstreetmap.org/export/embed.html?bbox=12.472%2C41.885%2C12.499%2C41.906&layer=mapnik
```

4. Pod ramką umieść link „Otwórz mapę centrum Rzymu w OpenStreetMap” z adresem poniżej. Otwórz stronę i sprawdź oba sposoby dostępu do mapy.

```text
https://www.openstreetmap.org/#map=15/41.895/12.486
```

5. **Rozszerzenie.** Wydrukuj własny plan podróży do pliku `plan-rzym.pdf` i umieść go obok `index.html`. Dodaj `object` z `data="./plan-rzym.pdf"` i `type="application/pdf"`. Wewnątrz umieść link awaryjny do PDF-u, a drugi link dodaj pod osadzeniem. W kopii roboczej zastąp `object` elementem `embed` ze ścieżką w `src`. Sprawdź, gdzie możesz umieścić link.

## Zadanie 21. Narysuj schemat spaceru w SVG (prezentacja 14)

1. Pod mapą dodaj `figure` i wewnątrz wstaw `svg` z `viewBox="0 0 600 180"`. To przestrzeń współrzędnych rysunku. Punkt `(0, 0)` znajduje się u góry po lewej.
2. Dodaj w SVG element `title` z unikalnym `id`. Na `svg` ustaw `role="img"` i `aria-labelledby` wskazujące to `id`.
3. Za pomocą `polyline` połącz trzy punkty z tabeli w podanej kolejności. Ustaw `fill="none"` oraz kolor i grubość linii przez `stroke` i `stroke-width`.
4. W każdym punkcie narysuj `circle`. Ustaw `cx` i `cy` zgodnie z tabelą oraz `r="9"`. Pod punktem dodaj nazwę przystanku za pomocą `text`.
5. Po SVG dodaj `figcaption` z tekstem „Trasa spaceru: Koloseum → Piazza Venezia → Panteon”. Odśwież stronę i sprawdź wszystkie etykiety przy powiększeniu 200%.

| Przystanek | X | Y |
| --- | ---: | ---: |
| Koloseum | 85 | 105 |
| Piazza Venezia | 300 | 60 |
| Panteon | 515 | 105 |

<details>
<summary>Gotowy kod SVG do wklejenia pod mapą</summary>

```html
<figure>
  <svg viewBox="0 0 600 180" width="600" height="180"
       style="max-width: 100%; height: auto"
       role="img" aria-labelledby="tytul-trasy-svg">
    <title id="tytul-trasy-svg">Schemat spaceru po Rzymie</title>
    <polyline points="85,105 300,60 515,105"
              fill="none" stroke="#145a83" stroke-width="5" />
    <g fill="#145a83">
      <circle cx="85" cy="105" r="9" />
      <circle cx="300" cy="60" r="9" />
      <circle cx="515" cy="105" r="9" />
    </g>
    <g fill="#222" font-family="sans-serif" font-size="17" text-anchor="middle">
      <text x="85" y="135">Koloseum</text>
      <text x="300" y="90">Piazza Venezia</text>
      <text x="515" y="135">Panteon</text>
    </g>
  </svg>
  <figcaption>Trasa spaceru: Koloseum → Piazza Venezia → Panteon.</figcaption>
</figure>
```

</details>

## Zadanie 22. Narysuj ten sam spacer w Canvas (prezentacja 14)

1. Pod wersją SVG dodaj osobny `figure` z elementem `canvas`. Nadaj mu `id="trasa-canvas"` i ustaw `width="600"` oraz `height="180"` jako atrybuty HTML. Pod rysunkiem dodaj widoczny podpis z kolejnością przystanków.
2. Przed `</body>` dodaj skrypt. Pobierz Canvas po identyfikatorze, a następnie pobierz kontekst przez `getContext("2d")`. W tablicy zapisz trzy nazwy i współrzędne z zadania 21.
3. Narysuj linię. Rozpocznij ścieżkę przez `beginPath()`, ustaw początek przez `moveTo(85, 105)`, a kolejne odcinki dodaj przez `lineTo(300, 60)` i `lineTo(515, 105)`. Wyświetl linię przez `stroke()`.
4. Dla każdego przystanku rozpocznij nową ścieżkę, narysuj koło przez `arc(x, y, 9, 0, 2 * Math.PI)` i wypełnij je przez `fill()`. Nazwę wypisz przez `fillText(nazwa, x, y + 30)`.
5. Odśwież stronę i porównaj rysunki. Zmień współrzędną Y przystanku Piazza Venezia z 60 na 40. Sprawdź, czy w Canvas przesunął się punkt, oba odcinki i etykieta. Wyłącz JavaScript i sprawdź, czy podpis z trasą jest nadal widoczny.

<details>
<summary>Gotowy kod HTML i JavaScript do zadania Canvas</summary>

Wklej HTML w artykule pod SVG.

```html
<figure>
  <canvas id="trasa-canvas" width="600" height="180"
          style="max-width: 100%; height: auto"
          role="img" aria-label="Schemat spaceru po Rzymie">
    Schemat spaceru po Rzymie. Kolejność przystanków podano pod rysunkiem.
  </canvas>
  <figcaption>Trasa spaceru: Koloseum → Piazza Venezia → Panteon.</figcaption>
</figure>
```

Wklej skrypt przed zamykającym znacznikiem `</body>`.

```html
<script>
  {
    const canvas = document.getElementById("trasa-canvas");
    const context = canvas.getContext("2d");

    if (context) {
      const stops = [
        { name: "Koloseum", x: 85, y: 105 },
        { name: "Piazza Venezia", x: 300, y: 60 },
        { name: "Panteon", x: 515, y: 105 },
      ];
      const [start, ...remainingStops] = stops;

      context.strokeStyle = "#145a83";
      context.lineWidth = 5;
      context.beginPath();
      context.moveTo(start.x, start.y);
      for (const stop of remainingStops) {
        context.lineTo(stop.x, stop.y);
      }
      context.stroke();

      context.font = "17px sans-serif";
      context.textAlign = "center";
      for (const stop of stops) {
        context.fillStyle = "#145a83";
        context.beginPath();
        context.arc(stop.x, stop.y, 9, 0, 2 * Math.PI);
        context.fill();

        context.fillStyle = "#222";
        context.fillText(stop.name, stop.x, stop.y + 30);
      }
    }
  }
</script>
```

</details>

## Część II. CSS — wygląd bloga podróżniczego

Pracuj na swoim `index.html` z zadań 1–22. Jeśli korzystasz z gotowego rozwiązania, usuń blok `<style>…</style>` z `head` oraz atrybuty `style` ze schematów SVG i Canvas. Treść, identyfikatory odnośników i skrypty bloga są punktem wyjścia. Możesz dopisywać klasy i neutralne kontenery potrzebne do układu.

### Zadanie 23. Podłącz arkusz stylów (CSS 01)

1. Obok `index.html` utwórz `style.css`. W `head` dodaj `<link rel="stylesheet" href="./style.css">`.
2. W arkuszu ustaw dla `body` tło `#f4f7fa` i kolor tekstu `#172c37`.
3. Odśwież stronę. W DevTools zaznacz `body` i w zakładce **Styles** znajdź swoją regułę oraz nazwę pliku. Wyłącz deklarację tła i włącz ją ponownie.

**Gotowe, gdy** obie deklaracje pochodzą z zewnętrznego arkusza.

### Zadanie 24. Sprawdź kaskadę i specyficzność (CSS 02)

1. Dodaj klasę `site-nav` do głównego `nav`. Upewnij się, że link „Artykuły” ma `href="#artykuly"`.
2. Wpisz kolejno reguły z poniższego bloku. Przed odświeżeniem przewidź kolor linku „Artykuły” i pozostałych linków menu.

```css
.site-nav a { color: #145a83; }
.site-nav a[href="#artykuly"] { color: #9a3412; }
.site-nav a { color: #126047; }
```

3. W **Styles** znajdź przekreślone deklaracje. Zapisz, czemu dla „Artykułów” wygrywa selektor atrybutu, a dla innych pozycji ostatnia reguła.
4. Dodaj klasę `country-list` do głównej listy krajów. Za pomocą `.country-list > li` dodaj odstęp `0.5rem` pod każdym krajem. Sprawdź, czy reguła nie obejmuje zagnieżdżonej listy miast.
5. Usuń trzy eksperymentalne reguły koloru menu. Docelowy kolor linków ustawisz w zadaniu 27.

### Zadanie 25. Ustaw szerokość i odstępy kart (CSS 03)

1. Dodaj klasę `post-card` do trzech artykułów w sekcji wpisów. Na pierwszej karcie tymczasowo ustaw `width: 240px`, `padding: 16px` i `border: 2px solid`. W **Computed** sprawdź model pudełkowy. Przy `content-box` zewnętrzna szerokość bez marginesów wynosi 276 px, a przy `border-box` wynosi 240 px.
2. Usuń tymczasowe wymiary. Ustaw globalnie `box-sizing: border-box` dla elementów i ich pseudoelementów `::before` oraz `::after`.
3. Dla `body` ustaw `max-width: 70rem`, `margin-inline: auto` i `padding-inline: 1rem`. Kartom nadaj `padding: 1rem`, obramowanie `1px solid #78909c` i promień narożników `0.75rem`.
4. Porównaj karty przy szerokości okna 360 px i 1280 px. Sprawdź w DevTools, co zmienia `padding` karty, a co margines strony.

### Zadanie 26. Zbuduj menu we Flexboxie i galerię w Gridzie (CSS 04)

1. Na `.site-nav ul` ustaw `display: flex`, `flex-wrap: wrap` i `gap: 0.5rem 1rem`. Wyzeruj wcięcie listy i usuń wypunktowanie menu. Linkom nadaj `display: inline-flex`, `align-items: center` i `min-height: 44px`.
2. Zgrupuj trzy elementy `figure` z galerii w kontenerze `.galeria`. Jeśli kontener już istnieje, użyj go.
3. Ustaw na galerii `display: grid`, `gap: 1rem` i na próbę `grid-template-columns: repeat(3, minmax(0, 1fr))`. Wyzeruj domyślne marginesy figur w galerii.
4. Zdjęciom w galerii ustaw `display: block`, `width: 100%`, `aspect-ratio: 4 / 3` i `object-fit: cover`. Porównaj zdjęcia przed i po kadrowaniu. Jeśli kadr odcina ważny szczegół, skoryguj go przez `object-position`.
5. W DevTools włącz podgląd Flexboxa i Grida. Wskaż, który element jest kontenerem, a które są jego bezpośrednimi dziećmi.

### Zadanie 27. Ustal wspólną paletę i typografię (CSS 05)

1. W `:root` zadeklaruj zmienne i użyj ich przez `var()`.

| Zmienna | Wartość | Zastosowanie |
| --- | --- | --- |
| `--color-bg` | `#f4f7fa` | Tło strony |
| `--color-surface` | `#ffffff` | Karty i pola formularza |
| `--color-text` | `#172c37` | Tekst główny |
| `--color-accent` | `#145a83` | Linki, przyciski i obrys fokusu |
| `--color-border` | `#78909c` | Obramowania |

2. Dla `body` użyj `font-family: system-ui, sans-serif`, rozmiaru `1rem` i `line-height: 1.6`. Nadaj `h1`, `h2` i `h3` odpowiednio `2.5rem`, `1.75rem` i `1.25rem`. Tekst akapitów artykułu ogranicz do `65ch`.
3. Przyciskom nadaj tło akcentu i biały tekst, a linki w treści pozostaw podkreślone. Sprawdź w próbniku koloru DevTools kontrast zwykłego tekstu na białej karcie i białego tekstu na przycisku. W obu parach oczekuj co najmniej 4.5:1.

### Zadanie 28. Dostosuj blog do telefonu i komputera (CSS 06)

1. Zastąp trzy kolumny galerii jedną w regule bazowej. Od `40rem` ustaw dwie kolumny, a od `64rem` trzy. Użyj `@media (min-width: …)`.
2. Tytułowi strony ustaw `font-size: clamp(1.8rem, 1rem + 3vw, 3rem)`. Dla `img, svg, canvas` ustaw `max-width: 100%` i `height: auto`.
3. Mapie nadaj `width: 100%`, `max-width: 600px`, `height: auto` i `aspect-ratio: 12 / 7`. Polom formularza ustaw szerokość `100%` do limitu `32rem`.
4. Owiń tabelę w `div` z klasą `table-scroll`, `tabindex="0"`, `role="region"` i `aria-label="Budżet weekendu w Rzymie"`. Ustaw na kontenerze `overflow-x: auto`, a tabeli nadaj `min-width: 30rem`.
5. Sprawdź blog w trybie urządzeń przy 360, 768 i 1280 px. Oczekuj odpowiednio jednej, dwóch i trzech kolumn. Poziome przewijanie na telefonie może dotyczyć kontenera tabeli. Sprawdź, czy po wejściu na kontener klawiszem Tab możesz przewinąć go strzałkami.

### Zadanie 29. Dodaj oznaczenie wyróżnionego wpisu i warstwę dialogu (CSS 07)

1. W nagłówku artykułu „Weekend w Rzymie” dodaj `span` z tekstem „Polecany” i klasą `post-card__badge`.
2. Od `40rem` ustaw `position: relative` na nagłówku tej karty i `position: absolute` na etykiecie, z `top: 0` i `right: 0`. Zarezerwuj w nagłówku `7rem` miejsca z prawej. Na mniejszym ekranie pozostaw etykietę w normalnym przepływie.
3. Na szerszym ekranie ustaw `position: sticky`, `top: 0`, `z-index: 10` i nieprzezroczyste tło na nagłówku **całej strony**. Dodaj klasę na tym nagłówku, aby reguła nie objęła nagłówków artykułów.
4. W tym samym zakresie szerokości dodaj `scroll-margin-top` dla sekcji i artykułów, np. `9rem`. Kliknij odnośniki menu i dopasuj odstęp do rzeczywistej wysokości nagłówka.
5. Ustaw tło `dialog::backdrop` na `rgb(23 44 55 / 65%)`. Otwórz okno pakowania i sprawdź, czy jego tło przykrywa również przyklejony nagłówek.

### Zadanie 30. Dodaj stany interakcji i animację (CSS 08)

1. Dla linków, przycisków, `summary` i pól formularza ustaw wyraźny `:focus-visible`, np. obrys `3px solid var(--color-accent)` z odsunięciem `3px`.
2. Dla przycisków ustaw ciemniejsze tło w `:hover` i `transform: translateY(1px)` w `:active`. Zdefiniuj przejście `background-color 150ms ease`. Wyróżnij pytanie otwarte w FAQ przez `details[open] > summary`, np. pogrubieniem.
3. Zdefiniuj `@keyframes dialog-in` przechodzące od `opacity: 0` i `transform: translateY(8px)` do `opacity: 1` i `transform: translateY(0)`. Przypisz `animation: dialog-in 180ms ease-out` do `dialog[open]`.
4. W `@media (prefers-reduced-motion: reduce)` wyłącz animację dialogu, przejście przycisków oraz przesunięcie w stanie `:active`.
5. Sprawdź klawiaturą menu, FAQ i dialog. W DevTools zasymuluj ograniczony ruch i otwórz dialog ponownie. Fokus ma pozostać widoczny, a okno ma pojawić się od razu.

### Zadanie 31. Uporządkuj arkusz stylów (CSS 09)

1. Ułóż reguły w `style.css` w kolejności: zmienne, baza i typografia, układ strony, komponenty. Reguły stanów i breakpointy trzymaj przy komponentach, których dotyczą.
2. Uporządkuj klasy kart według BEM. Użyj `.post-card` dla artykułu, `.post-card__title` dla tytułu i `.post-card__badge` dla etykiety. Dodaj `.post-card--featured` obok `.post-card` tylko na wpisie o Rzymie. Wyróżnij tę kartę obramowaniem w kolorze akcentu.
3. Wyciągnij powtarzane wartości odstępów i zaokrągleń do zmiennych, np. `--space-md: 1rem` i `--radius-card: 0.75rem`. Usuń nieużywane reguły oraz duplikaty.
4. Na próbę zmień `--color-accent` na `#126047`. Sprawdź, czy jedna zmiana aktualizuje linki, przyciski i obramowanie wyróżnionej karty. Przywróć paletę z zadania 27.
5. Oddaj `index.html`, `style.css` i wszystkie lokalne zasoby, do których odwołuje się Twój HTML. Dołącz zrzuty bloga przy 360 i 1280 px oraz jedno zdanie wyjaśniające wynik eksperymentu z zadania 24.
