# 0104 · Materiały dla ucznia - „CSS w praktyce + pierwsze kroki w JavaScript"

Technologie webowe · ZST w Tarnowie × Akademia Tarnowska

Ten pakiet to wszystko, czego potrzebujesz na dzisiejszych zajęciach: instrukcja oraz gotowa baza startowa z 0103 - [index.html](index.html) i [style.css](style.css) (ostylowany fanpage zespołu „Bity z Podwórka"). Jeśli masz własny katalog `fanpage/` z poprzedniego spotkania, pracuj na nim; w razie potrzeby możesz wystartować od plików z tego pakietu.

Dziś **domykasz warsztat CSS** (Grid, animacje, `position: sticky`), **publikujesz swoją stronę w internecie** pod własnym adresem URL, zobaczysz jak wygląda praca z **Tailwind CSS**, a na koniec przeżyjesz „moment wow" i napiszesz **pierwszy skrypt w JavaScript**. Spotkanie zamyka **pisemny sprawdzian semestralny** z całego semestru zimowego (0101–0104).

## Plan spotkania

| Czas | Co się dzieje | Uwagi |
|---|---|---|
| 10' | **Powtórka semestralna** - szybka runda pytań z 0101–0103 (sieć, DevTools, HTML5, CSS3) | rozgrzewka przed sprawdzianem; aktywność nagradzana plusem |
| 10' | **CSS Grid** - siatka dwuwymiarowa, `grid-template-columns`, `repeat()`, `gap`, `span` | przerabiamy galerię fanpage'a na siatkę Grid |
| 10' | **Animacje i `position: sticky`** - `transition`, `transform`, `@keyframes`, przyklejona nawigacja | efekty znane z prawdziwych stron |
| 5' | **Jak w branży: Tailwind CSS i atomic CSS** - jedno demo porównawcze | świadomość branżowa (nie uczymy się składni Tailwinda) |
| 10' | **Publikacja strony w internecie** - hosting statyczny i własny publiczny adres URL | Twój pierwszy deployment! |
| 15' | **Pierwsze kroki w JavaScript** - „moment wow" (hamburger + dark mode), `<script>`, `console.log`, `let`/`const`, `addEventListener` | piszemy razem z prowadzącym; ćwiczenia A/B/C domykasz w domu |
| 15' | *Przerwa* | |
| 60' | **Sprawdzian semestralny (pisemny)** - zakres: cały semestr 0101–0104 | bez komputerów i bez AI - kartka i długopis |

Miej otwarte od początku zajęć: **VS Code z Live Server** oraz **Google Chrome z DevTools (`F12`)**.

---

## Część 1: Domknięcie CSS - Grid, animacje i sticky

### 1. CSS Grid: siatka w dwóch wymiarach

Flexbox świetnie układa elementy **w jednym kierunku** (wiersz albo kolumna). Gdy chcesz ułożyć karty w równą **siatkę wierszy i kolumn** naraz, użyj **CSS Grid** na rodzicu (np. `.galeria-siatka`):

```css
.galeria-siatka {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1rem;
}
```

Co tu się dzieje?
- `display: grid` - włącza tryb siatki na kontenerze.
- `grid-template-columns: repeat(3, 1fr)` - tworzy 3 równe kolumny (`1fr` = jedna równa część dostępnego miejsca).
- `gap: 1rem` - odstęp między wierszami i kolumnami.
- `grid-column: span 2` na wybranym dziecku - sprawia, że jedna karta rozciąga się na 2 kolumny.

Responsywna siatka bez dodatkowych media queries:

```css
.galeria-siatka {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 1rem;
}
```

#### Grid vs Flexbox - kiedy czego użyć?

| Sytuacja | Wybierz | Dlaczego |
|---|---|---|
| Poziome menu `nav ul`, rząd przycisków, formularz | **Flexbox** | układ jednowymiarowy (1 oś - wiersz lub kolumna) |
| Galeria zdjęć, siatka kart produktów, układ całej strony | **CSS Grid** | układ dwuwymiarowy (wiersze i kolumny jednocześnie) |
| Wyrównanie ikony i tekstu wewnątrz jednego przycisku | **Flexbox** | elementy mają różną szerokość i dopasowują się do treści |

### 2. Animacje i `position: sticky`

Strona przestaje być „sztywna", gdy dodasz płynne przejścia i przyklejoną nawigację:

- **`transition`** - wygładza zmianę właściwości (np. przy `:hover`), zamiast nagłego przeskoku:
  ```css
  .galeria-siatka figure {
    transition: transform 0.25s ease, border-color 0.25s ease;
  }

  .galeria-siatka figure:hover {
    transform: translateY(-4px) scale(1.02);
    border-color: var(--kolor-akcentu);
  }
  ```
- **`transform`** - przesuwa (`translate`), powiększa (`scale`) lub obraca (`rotate`) element bez psucia układu sąsiednich pudełek.
- **`@keyframes` + `animation`** - pozwala zapisać wieloetapową animację (np. płynne pojawienie się nagłówka przy wejściu na stronę):
  ```css
  @keyframes pojawienie {
    from {
      opacity: 0;
      transform: translateY(10px);
    }
    to {
      opacity: 1;
      transform: translateY(0);
    }
  }

  header {
    animation: pojawienie 0.5s ease-out;
  }
  ```
- **`position: sticky`** - przykleja element do górnej krawędzi okna podczas przewijania:
  ```css
  nav {
    position: sticky;
    top: 0;
    z-index: 10;
    background-color: var(--kolor-tla);
    padding: 0.75rem 0;
  }
  ```

### 3. Jak w branży: Tailwind CSS i atomic CSS

W prawdziwych projektach komercyjnych spotkasz podejście **utility-first (atomic CSS)**, takie jak **Tailwind CSS**. Zamiast pisać własne klasy w `style.css`, składasz wygląd z gotowych mikrokłas bezpośrednio w HTML:

```html
<!-- Ta sama karta w Tailwind CSS (tylko do podglądu - bez osobnego pliku CSS) -->
<article class="rounded-xl border border-slate-700 bg-slate-800 p-6 text-slate-100">
  <h3 class="text-lg font-bold text-amber-400">Wychodzi singiel „Kuchnia"</h3>
  <p class="mt-2 text-slate-300">Premiera 30 października.</p>
</article>
```

| Podejście | Plusy | Minusy |
|---|---|---|
| **Czysty CSS (nasz kurs, INF.03)** | czytelny HTML, pełna kontrola, zero zewnętrznych zależności | wolniejsze pisanie dużych makiet od zera |
| **Tailwind / atomic CSS** | bardzo szybkie prototypowanie, spójne odstępy i kolory (design tokens) | długie atrybuty `class="..."` w HTML, trudniejszy start bez znajomości czystego CSS |

Wniosek: **najpierw fundamenty (czysty CSS), potem narzędzia**. Każda klasa Tailwinda (`p-6`, `flex`, `gap-4`) mapuje się 1:1 na właściwości CSS, które już znasz.

---

## Część 2: Publikacja strony w internecie (deployment)

Pliki leżące tylko na Twoim dysku widzi wyłącznie Twój komputer (`localhost` / `127.0.0.1`). Żeby pokazać fanpage znajomym lub nauczycielowi pod prawdziwym adresem URL, musisz wrzucić projekt na serwer:

1. Upewnij się, że główny plik w katalogu projektu nazywa się dokładnie **`index.html`**, a wszystkie ścieżki do CSS i obrazków są względne (np. `href="style.css"`, bez `C:\Users\...`).
2. Załóż darmowe konto na wybranym hostingu statycznym (np. **GitHub Pages** lub **Netlify** / **Netlify Drop**).
3. Wgraj cały katalog projektu (`index.html`, `style.css` oraz ewentualny folder `images/`).
4. Otwórz wygenerowany adres `https://...` na telefonie i sprawdź, czy strona działa.

> Właśnie zrobiłeś swój pierwszy **deployment** - pierwszego deploya studenci Akademii Tarnowskiej robią na pierwszym roku, a Ty zaliczasz ten kamień milowy jeszcze przed studiami.

---

## Część 3: Pierwsze kroki w JavaScript

HTML to szkielet, CSS to wygląd, a **JavaScript (JS)** to zachowanie i reakcja na działania użytkownika.

- JS jest **jedynym językiem programowania działającym natywnie w przeglądarce** (według danych **W3Techs** używa go **98,9%** stron internetowych). Poza przeglądarką napędza m.in. **Node.js** (backend) oraz aplikacje takie jak **VS Code**.
- Własny skrypt podpinamy w HTML znacznikiem `<script>` **tuż przed zamknięciem `</body>`**, żeby przeglądarka zdążyła wczytać elementy strony, zanim kod zacznie ich szukać.

### Podstawy składni na dziś

```html
<script>
  // Komentarz jednoliniowy: sprawdzamy w Konsoli DevTools (F12 -> Console), czy JS działa
  console.log('Skrypt fanpage został uruchomiony!');

  /* Komentarz wieloliniowy:
     const - stała (nie zmienimy jej później)
     let   - zmienna (wartość może się zmieniać, np. licznik)
     var   - stary zapis z problemami zasięgu - NIE używamy */
  const nazwaZespolu = 'Bity z Podwórka'; // string (tekst)
  let liczbaPolubien = 0;                 // number (liczba)
  const czyAktywny = true;                // boolean (prawda/fałsz)

  // Template string (odwrócony apostrof ` `) pozwala wstawiać zmienne przez ${...}
  console.log(`Witaj na stronie zespołu ${nazwaZespolu}!`);
</script>
```

### Reakcja na kliknięcie: `querySelector` i `addEventListener`

Zamiast mieszać JS z HTML przez atrybut `onclick="..."`, w nowoczesnym kodzie łączymy elementy w skrypcie:

```html
<button id="przycisk-lubie" type="button">Polub zespół (0)</button>

<script>
  // 1. Pobieramy element ze strony po selektorze CSS
  const przycisk = document.querySelector('#przycisk-lubie');
  let licznik = 0;

  // 2. Funkcja opisująca, co ma się wydarzyć po kliknięciu
  function obsluzKlikniecie() {
    licznik = licznik + 1;
    przycisk.textContent = `Polub zespół (${licznik})`;
  }

  // 3. Nasłuchujemy zdarzenia 'click'
  przycisk.addEventListener('click', obsluzKlikniecie);
</script>
```

> Na egzaminie **INF.03** prosta interakcja w JS (np. przycisk zmieniający tekst, liczbę lub klasę CSS po kliknięciu) to częsty element części praktycznej. Pełne podstawy JS (operatory, `if/else`, pętle, funkcje) rozłożymy na części pierwsze na **0201**.

---

## Ćwiczenia praktyczne

Zacznij od wariantu **A** na swoim fanpage'u (lub na [index.html](index.html) i [style.css](style.css) z tego pakietu). Zrób tyle, ile zdążysz na zajęciach, a resztę domknij w ramach zadania domowego.

### Wariant A (podstawowy)

1. Przerób `.galeria-siatka` w `style.css` z Flexboxa na **CSS Grid** (`repeat(3, 1fr)` na desktopie oraz `1fr` na telefonie w `@media (max-width: 640px)` - albo użyj `auto-fit` i `minmax()`).
2. Dodaj **`position: sticky; top: 0;`** do `<nav>`, żeby pasek nawigacji trzymał się góry ekranu przy przewijaniu.
3. Dodaj płynną animację **`transition`** oraz **`transform: scale(...)`** przy `:hover` na kartach `<figure>` w galerii.
4. Dopisz przycisk **„Polub zespół"** i podłącz do niego w `<script>` prosty **licznik kliknięć** z użyciem `let`, `document.querySelector()` i `addEventListener('click', ...)`.

### Wariant B (rozszerzający)

1. Dodaj przycisk zmieniający główny nagłówek `<h1>` lub hasło zespołu po kliknięciu (`textContent`).
2. Dodaj przycisk **przełącznika motywu (dark / light mode)**, który po kliknięciu dodaje lub usuwa klasę na `<body>` za pomocą `document.body.classList.toggle('jasny-motyw')`, oraz dopisz odpowiednie zmienne CSS dla klasy `.jasny-motyw` w `style.css`.
3. Dodaj subtelną animację wejścia `@keyframes` dla nagłówka `<header>`.

### Wariant C (wyzwanie ⭐ dla szybkich)

Wybierz jedno z dwóch zadań:
- **Menu hamburger na telefon:** dodaj przycisk „Menu" widoczny poniżej `640px`, który po kliknięciu rozwija/zwija listę w `<nav>` (przełączając klasę w JS).
- **Licznik czasu na stronie:** użyj `setInterval()`, aby co sekundę zwiększać i wyświetlać w stopce czas spędzony przez użytkownika na fanpage'u.

### Checklista weryfikacji

- [ ] galeria układa się w równą siatkę **CSS Grid** i nie rozjeżdża się na telefonie (`375px`),
- [ ] nawigacja `<nav>` zostaje przyklejona do góry strony podczas przewijania,
- [ ] w **DevTools → Console (`F12`)** nie ma żadnych czerwonych błędów JS,
- [ ] kliknięcie przycisku w JS realnie zmienia treść lub wygląd strony,
- [ ] strona jest opublikowana w internecie i otwiera się pod publicznym adresem URL.

---

## Zadanie domowe (30–45 min)

1. **Dokończ ćwiczenia JS** (wariant A i B; chętne osoby także C) i **zaktualizuj opublikowaną stronę** w internecie.
2. **Mini audyt koleżeński:** wyślij link do swojej opublikowanej strony koledze lub koleżance z grupy - sprawdźcie sobie nawzajem: co działa bez zarzutu, a co warto poprawić (układ na telefonie, kontrast, działanie przycisków JS).
3. **Powtórka po sprawdzianie:** jeśli dzisiejszy sprawdzian semestralny pokazał dział, w którym czujesz się mniej pewnie (0101–0104), wróć do materiałów w katalogu `archiwum/` przed startem semestru letniego.
4. **Przygotuj się do pierwszej kartkówki w semestrze letnim (0201):**
   - **CSS Grid** (`display: grid`, `grid-template-columns`, `repeat()`, `fr`, `gap`),
   - **media queries (`@media`)**,
   - **publikacja strony w internecie** (co musi mieć katalog, rola `index.html`, ścieżki względne),
   - **podstawy JavaScript** (zmienne `let`/`const`, typy `string`/`number`/`boolean`, `console.log`, `document.querySelector`, `addEventListener`).

Na **0201** wchodzimy w solidne podstawy JavaScript: operatory, instrukcje warunkowe, pętle, funkcje i debugowanie w DevTools.

---

## Zakres w pigułce: musisz umieć · warto wiedzieć · poza zakresem

### Musisz umieć - sam, bez podglądu

- **CSS Grid**: zbudować siatkę kolumn z `display: grid`, `grid-template-columns: repeat(..., 1fr)` i `gap`,
- **animacje i sticky**: zastosować `transition` przy `:hover` oraz przykleić menu przez `position: sticky; top: 0;`,
- **publikacja strony**: przygotować katalog z `index.html` i ścieżkami względnymi do wgrania na serwer,
- **podstawy JS**: wstawić `<script>` przed `</body>`, zadeklarować `const`/`let`, wypisać tekst przez `console.log()` i podpiąć reakcję na kliknięcie przez `addEventListener('click', ...)`.

### Warto wiedzieć - umieć nazwać i wiedzieć, po co istnieje

- **Grid vs Flexbox**: Grid służy do układów dwuwymiarowych, Flexbox do jednowymiarowych,
- **`var` vs `let`/`const`**: `var` jest przestarzałe i ma problematyczny zasięg, dlatego w nowoczesnym JS używamy `const` i `let`,
- **Tailwind CSS / atomic CSS**: podejście oparte na klasach użytkowych w HTML, przyspieszające pracę w projektach po opanowaniu fundamentów CSS.

### Poza zakresem na dziś

- **operatory, instrukcje `if/else`, pętle `for`/`while`, zaawansowana manipulacja DOM** - zaczynamy na **0201**,
- **nauka klas Tailwind CSS i konfiguracja narzędzi budowania (Vite, npm)** - nie obowiązują na kursie ani na egzaminie INF.03.

---

## Przydatne linki

- [MDN Web Docs - CSS Grid Layout](https://developer.mozilla.org/pl/docs/Web/CSS/CSS_grid_layout) - dokumentacja siatki Grid.
- [CSS-Tricks: A Complete Guide to CSS Grid](https://css-tricks.com/snippets/css/complete-guide-grid/) - wizualna ściąga z właściwości kontenera i elementów Grid.
- [Grid Garden (po polsku)](https://cssgridgarden.com/#pl) - krótka gra utrwalająca CSS Grid.
- [MDN Web Docs - Pierwsze kroki z JavaScript](https://developer.mozilla.org/pl/docs/Learn/JavaScript/First_steps) - łagodne wprowadzenie do JS.
- [GitHub Pages](https://pages.github.com/) oraz [Netlify Drop](https://app.netlify.com/drop) - darmowe sposoby publikacji statycznej strony w internecie.
