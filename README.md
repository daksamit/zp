# 0104 · Materiały dla ucznia - „CSS w praktyce + pierwsze kroki w JavaScript"

Technologie webowe · ZST w Tarnowie × Akademia Tarnowska

Ten pakiet to wszystko, czego potrzebujesz na dzisiejszych zajęciach: instrukcja oraz gotowa baza startowa z 0103 - [index.html](index.html) i [style.css](style.css) (ostylowany fanpage zespołu „Bity z Podwórka"). Jeśli masz własny katalog `fanpage/` z poprzedniego spotkania, pracuj na nim; w razie potrzeby możesz wystartować od plików z tego pakietu.

## Spis treści

- [Plan spotkania (7:30–9:45)](#plan-spotkania-730945)
- [Część 1: Podsumowanie 0101–0103 (core) i aktywność na start](#część-1-podsumowanie-01010103-core-i-aktywność-na-start)
- [Część 2: Domknięcie CSS - Grid, animacje, sticky i klasy atomiczne](#część-2-domknięcie-css---grid-animacje-sticky-i-klasy-atomiczne)
- [Część 3: Pierwsze kroki w JavaScript](#część-3-pierwsze-kroki-w-javascript)
  - [Ściąga JS (Cheat Sheet na 0104)](#ściąga-js-cheat-sheet-na-0104)
- [Ćwiczenia praktyczne (praca samodzielna)](#ćwiczenia-praktyczne-praca-samodzielna)
- [Zakres w pigułce: musisz umieć · warto wiedzieć](#zakres-w-pigułce-musisz-umieć--warto-wiedzieć)
- [Przydatne linki](#przydatne-linki)

**Archiwum poprzednich spotkań:**
- **0102 (HTML5, semantyka, formularze, a11y):** [materiały (README)](archiwum/0102/README.md) · [plik startowy (index.html)](archiwum/0102/index.html)
- **0103 (CSS3, box model, Flexbox, RWD):** [materiały (README)](archiwum/0103/README.md) · [plik startowy (index.html)](archiwum/0103/index.html) · [podgląd box modelu w DevTools](archiwum/0103/devtools-box-model.png)

## Plan spotkania (7:30–9:45)

| Godziny | Co się dzieje | Uwagi |
|---|---|---|
| 7:30–7:50 | **Podsumowanie 0101–0103 (core) + aktywność na start** - najważniejsze pojęcia z sieci, HTML5 i CSS3, a zaraz po nich szybka runda aktywności (pytania, DevTools, konflikty CSS) | pierwsza część zajęć opiera się na Waszej aktywności (plusy za odpowiedzi) |
| 7:50–8:05 | **CSS Grid** - siatka dwuwymiarowa, `grid-template-columns`, `repeat()`, `gap`, `span` | praca samodzielna z tipami z README |
| 8:05–8:20 | **Animacje, `position: sticky` i klasy atomiczne** - `transition`, `transform`, `@keyframes`, przyklejona nawigacja, własne klasy pomocnicze (np. `padding`) | praca samodzielna z tipami z README |
| 8:20–9:00 | **Pierwsze kroki w JavaScript** - `<script>`, `console.log`, `let`/`const`, `addEventListener`, wzorce interakcji i ćwiczenia A/B/C | praca samodzielna z tipami i ściągą z README |
| 9:00–9:45 | **Sprawdzian semestralny (pisemny)** - zakres: cały semestr 0101–0104 | bez komputerów i bez AI - kartka i długopis |

Miej otwarte od początku zajęć: **VS Code z Live Server** oraz **Google Chrome z DevTools (`F12`)**. Pracujesz **samodzielnie** na podstawie tipów i podpowiedzi z tego README - gdy utkniesz, sprawdzaj DevTools (`F12`) i pytaj prowadzącego.

---

## Część 1: Podsumowanie 0101–0103 (core) i aktywność na start

Zanim przejdziemy do rundy aktywności i nowych tematów, zbierzmy w jednym miejscu **absolutny fundament** z trzech pierwszych spotkań:

### 0101 · Sieć, przeglądarka i DevTools

- **Jak działa WWW:** wpisujesz adres → **DNS** tłumaczy nazwę domeny na adres **IP** → przeglądarka wysyła żądanie **HTTP/HTTPS** do serwera → serwer odsyła kod statusu (`200 OK`, `404 Not Found`, `500 Server Error`) i pliki strony.
- **`index.html`:** domyślny plik startowy każdego katalogu na serwerze WWW.
- **Chrome DevTools (`F12`):** `Elements` (podgląd HTML, CSS i box modelu), `Console` (komunikaty i błędy JS), `Network` (żądania HTTP, kody statusu, czas ładowania).

### 0102 · HTML5, semantyka, formularze i dostępność (a11y)

- **Szkielet dokumentu:** `<!DOCTYPE html>`, `<html lang="pl">`, `<head>` (metadane, `<meta charset="UTF-8">`, `<meta name="viewport" ...>`, `<title>`), `<body>` (treść widoczna na stronie).
- **Semantyka zamiast „ściany divów":** `<header>`, `<nav>`, `<main>` (jeden na stronę), `<section>`, `<article>`, `<aside>`, `<footer>`.
- **Formularze:** każde pole ma etykietę `<label for="...">` powiązaną z `id` pola; walidacja w HTML przez `type` (`email`, `number`, `date`), `required`, `min`/`max`, `pattern`.
- **Dostępność (a11y):** każdy `<img>` ma opisowy `alt`, nagłówki `<h1>`–`<h6>` zachowują hierarchię (jeden `<h1>` na stronę), a strona da się obsłużyć klawiaturą (`Tab`).

### 0103 · CSS3, box model, Flexbox i RWD

- **Podpięcie CSS:** `<link rel="stylesheet" href="style.css">` w `<head>`.
- **Co znaczy kaskada (Cascade)?** Style „spływają" z góry na dół (od domyślnych stylów przeglądarki → przez zewnętrzny `style.css` → `<style>` → `style=""` w HTML). Gdy dwie reguły mają **tę samą siłę**, wygrywa ta zapisana **niżej w pliku** (późniejsza nadpisuje wcześniejszą).
- **Czym jest specyficzność (Specificity)?** To **waga (siła) selektora**, która rozstrzyga spór między regułami niezależnie od ich kolejności w pliku:
  `znacznik` (`0-0-1`, np. `p`) **<** `.klasa` / `:hover` / `[atrybut]` (`0-1-0`) **<** `#id` (`1-0-0`) **<** `style=""` (inline).
  Silniejszy selektor wygrywa **zawsze**, nawet jeśli leży na samej górze pliku.
- **Box model:** `content` → `padding` → `border` → `margin` (przezroczysty). Na starcie `style.css` zawsze dajemy `*, *::before, *::after { box-sizing: border-box; }`.
- **Flexbox (1D):** `display: flex` na **rodzicu** układa dzieci wzdłuż osi głównej (`justify-content`) i poprzecznej (`align-items`) z odstępem `gap` i zawijaniem `flex-wrap: wrap`.
- **RWD i kontrast:** elastyczne obrazy (`max-width: 100%; height: auto;`), `@media (max-width: 640px)` dla telefonów, kontrast tekstu min. **4.5 : 1** (WCAG AA) oraz wyraźny `:focus-visible`.

> **Aktywność zaraz po podsumowaniu:** na tablicy i w DevTools sprawdzimy na żywo, które reguły CSS wygrają (kaskada vs specyficzność), wyłapiemy błędy w HTML/CSS i rozgrzejemy się przed sprawdzianem. Ten zestaw z 0101–0103 to dokładnie fundament, od którego zaczynają studenci pierwszego roku na **Akademii Tarnowskiej** - zamykając dzisiejsze zajęcia, masz już pełną bazę pod projekty webowe jeszcze przed studiami.

---

## Część 2: Domknięcie CSS - Grid, animacje, sticky i klasy atomiczne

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

### 3. Klasy atomiczne (utility-first) w czystym CSS

Zamiast kopiować w `style.css` w dziesięciu miejscach te same linijki (`padding: 1rem;`, `margin-top: 1rem;`, `text-align: center;`), możesz stworzyć zestaw **klas atomicznych (pomocniczych)** - krótkich klas, z których każda odpowiada za **jedną konkretną rzecz** i może być użyta wielokrotnie w HTML:

```css
/* Własne klasy atomiczne w style.css */
.p-2 { padding: 0.5rem; }
.p-4 { padding: 1rem; }
.p-6 { padding: 1.5rem; }
.mt-4 { margin-top: 1rem; }
.text-center { text-align: center; }
```

```html
<!-- Wielokrotne użycie w różnych miejscach strony -->
<article class="p-4 mt-4">
  <h3>Wychodzi singiel „Kuchnia"</h3>
  <p>Premiera 30 października.</p>
</article>

<footer class="p-6 text-center">...</footer>
```

**Dlaczego klasy atomiczne optymalizują pracę i kod? Główne zalety:**

- **Mniejszy plik CSS (brak duplikacji):** reguła `.p-4 { padding: 1rem; }` jest zapisana w arkuszu tylko **raz**, zamiast powtarzać `padding: 1rem;` w kilkudziesięciu różnych klasach - plik CSS przestaje rosnąć liniowo wraz ze stroną, więc przeglądarka pobiera mniej danych.
- **Spójność wyglądu i łatwa edycja:** zmiana jednej klasy (lub zmiennej CSS, np. `--odstep-m`) natychmiast aktualizuje odstępy na całej stronie bez szukania po całym pliku.
- **Bezpieczeństwo zmian (brak efektów ubocznych):** dodanie lub usunięcie `.mt-4` na jednym elemencie w HTML dotyczy wyłącznie tego elementu - nie psujesz przypadkiem innych sekcji.
- **Szybsze pisanie i brak wymyślania sztucznych nazw:** nie tracisz czasu na tworzenie jednorazowych klas typu `.karta-koncertu-dolny-wrapper`.

| Podejście | Plusy | Minusy |
|---|---|---|
| **Klasy semantyczne (np. `.karta-koncertu`)** | czytelny HTML, wygląd opisany w jednym miejscu w CSS | przy dużym projekcie łatwo powielać te same `padding` / `margin` |
| **Klasy atomiczne (np. `.p-4`, `.mt-4`)** | mniejszy CSS bez powtórzeń, spójne odstępy, brak efektów ubocznych | dłuższe atrybuty `class="..."` w HTML |

Wniosek: **możesz łączyć oba podejścia** - semantyczne klasy na główne sekcje oraz własny mały zestaw klas atomicznych (np. na `padding`, `margin`, wyrównanie tekstu) wykorzystywany w wielu miejscach strony.

---

## Część 3: Pierwsze kroki w JavaScript

HTML to szkielet, CSS to wygląd, a **JavaScript (JS)** to zachowanie i reakcja na działania użytkownika. JS działa natywnie w każdej przeglądarce internetowej, a poza nią napędza m.in. środowisko **Node.js** (backend) oraz aplikacje takie jak **VS Code**.

### Jak uruchomić kod JavaScript? (4 sposoby)

| Sposób | Jak to zrobić | Kiedy używać |
|---|---|---|
| **1. Konsola w Chrome DevTools** | otwórz `F12` → zakładka **Console**, wpisz kod i naciśnij `Enter` | szybkie testy pojedynczych linijek, sprawdzanie zmiennych i `querySelector(...)` bez edycji plików |
| **2. Wewnątrz pliku HTML** | wstaw `<script> ... </script>` **tuż przed zamknięciem `</body>`** | krótkie eksperymenty i pierwsze ćwiczenia w jednym pliku |
| **3. Zewnętrzny plik `.js`** | utwórz `app.js` i podepnij `<script src="app.js" defer></script>` w `<head>` (lub bez `defer` przed `</body>`) | **docelowy sposób w projektach** - czysty podział HTML i JS; atrybut `defer` uruchamia skrypt dopiero po wczytaniu HTML |
| **4. W terminalu (Node.js)** | polecenie `node plik.js` w terminalu | uruchamianie JS poza przeglądarką (skrypty, narzędzia, backend) |

> **30-sekundowy test na start (Konsola DevTools):** otwórz swoją stronę w Chrome, wciśnij `F12` → zakładka **Console**, wklej poniższą linijkę i naciśnij `Enter`:
> ```js
> document.querySelector('h1').textContent = 'Zhackowane w DevTools!';
> ```
> Nagłówek strony zmieni się natychmiast (tylko lokalnie w Twojej przeglądarce - po odświeżeniu wróci). Właśnie zmodyfikowałeś **DOM** z poziomu JavaScriptu.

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

### Czym są interakcje i jak myśli nowoczesny frontend?

Gdy strona reaguje na kliknięcie, wpisanie tekstu czy najechanie kursorem, mówimy o **interakcji**. W przeglądarce działa to zawsze w tym samym rytmie:

1. **Zdarzenie (event):** użytkownik robi akcję (np. `click`, `input`, `submit`, `keydown`).
2. **Nasłuchiwanie (listener):** `addEventListener(...)` przechwytuje sygnał i uruchamia funkcję.
3. **Zmiana stanu i DOM:** funkcja aktualizuje dane (np. `licznik`) i zmienia wybrany fragment strony (**DOM** - np. `textContent` albo `classList.toggle`), **bez przeładowania całej strony**.

Warto od razu znać trzy wzorce, na których stoi cały nowoczesny frontend:

- **Rozdzielenie odpowiedzialności (HTML / CSS / JS):** HTML trzyma strukturę, CSS wygląd (np. reguły dla klasy `.jasny-motyw`), a JS **tylko przełącza klasy i dane** - zamiast ręcznie wpisywać style w stylu `element.style.color = 'red'`.
- **Programowanie sterowane zdarzeniami i stan (state):** wartości takie jak `let licznik = 0` czy `let czyMenuOtwarte = false` to **stan** aplikacji. Najpierw zmieniasz stan w JS, a potem odświeżasz widok w HTML.
- **Od czystego JS do komponentów:** dziś aktualizujesz DOM ręcznie (podejście **imperatywne**). W nowoczesnych frameworkach (np. React, Vue, Svelte - po opanowaniu fundamentów) buduje się **komponenty** (np. przycisk polubienia), które same odświeżają się przy zmianie stanu (podejście **deklaratywne**). Fundament pod spodem jest jednak ten sam: **zdarzenia, stan i DOM**.

> Na egzaminie **INF.03** prosta interakcja w JS (np. przycisk zmieniający tekst, liczbę lub klasę CSS po kliknięciu) to częsty element części praktycznej. Pełne podstawy JS (operatory, `if/else`, pętle, funkcje) rozłożymy na części pierwsze na **0201**, a do samodzielnej nauki od zera świetnie sprawdza się [javascript.info](https://javascript.info/).

### Ściąga JS (Cheat Sheet na 0104)

| Co chcesz zrobić | Zapis w JS / HTML | Przykład |
|---|---|---|
| Podpiąć skrypt w HTML | `<script>` tuż przed `</body>` | `<script>...</script>` lub `<script src="app.js" defer></script>` |
| Wypisać komunikat / debugować | `console.log(...)` | `console.log('Działa!', licznik);` |
| Zadeklarować stałą (niezmienną) | `const nazwa = wartość;` | `const zespol = 'Bity z Podwórka';` |
| Zadeklarować zmienną (zmienną) | `let nazwa = wartość;` | `let licznik = 0;` |
| Wstawić zmienną do tekstu | template string (odwrócony apostrof `` ` ``) | `` `Polubienia: ${licznik}` `` |
| Pobrać pierwszy pasujący element | `document.querySelector('selektor')` | `const btn = document.querySelector('#przycisk-lubie');` |
| Zmienić tekst wewnątrz elementu | `element.textContent = ...` | `btn.textContent = 'Polubiono!';` |
| Dodać lub usunąć klasę CSS | `element.classList.toggle('klasa')` | `document.body.classList.toggle('jasny-motyw');` |
| Zdefiniować funkcję | `function nazwa() { ... }` | `function obsluzKlik() { licznik++; }` |
| Zareagować na kliknięcie | `element.addEventListener('click', funkcja)` | `btn.addEventListener('click', obsluzKlik);` |

---

## Ćwiczenia praktyczne (praca samodzielna)

Pracujesz **samodzielnie** na swoim fanpage'u (lub na [index.html](index.html) i [style.css](style.css) z tego pakietu), korzystając z tipów, przykładów i ściąg powyżej. Zacznij od wariantu **A** i przechodź dalej w swoim tempie.

### Wariant A (podstawowy)

1. Przerób `.galeria-siatka` w `style.css` z Flexboxa na **CSS Grid** (`repeat(3, 1fr)` na desktopie oraz `1fr` na telefonie w `@media (max-width: 640px)` - albo użyj `auto-fit` i `minmax()`).
2. Przygotuj w `style.css` **własny zestaw klas atomicznych** (np. `.p-4`, `.p-6`, `.mt-4`, `.text-center`) i zastosuj je w co najmniej **3 różnych miejscach** w `index.html` (np. na kartach `<article>`, w `<footer>` albo `<aside>`).
3. Dodaj **`position: sticky; top: 0;`** do `<nav>`, żeby pasek nawigacji trzymał się góry ekranu przy przewijaniu, oraz płynną animację **`transition`** + **`transform: scale(...)`** przy `:hover` na kartach `<figure>` w galerii.
4. Dopisz przycisk **„Polub zespół"** i podłącz do niego w `<script>` prosty **licznik kliknięć** z użyciem `let`, `document.querySelector()` i `addEventListener('click', ...)`.

### Wariant B (rozszerzający)

1. Dodaj przycisk zmieniający główny nagłówek `<h1>` lub hasło zespołu po kliknięciu (`textContent`).
2. Dodaj przycisk **przełącznika motywu (dark / light mode)**, który po kliknięciu dodaje lub usuwa klasę na `<body>` za pomocą `document.body.classList.toggle('jasny-motyw')`, oraz dopisz odpowiednie zmienne CSS dla klasy `.jasny-motyw` w `style.css`.
3. Dodaj subtelną animację wejścia `@keyframes` dla nagłówka `<header>`.

### Wariant C (wyzwanie ⭐ dla szybkich)

Wybierz jedno z trzech zadań:
- **Licznik znaków w formularzu (zdarzenie `input`):** dodaj pod polem `<textarea id="utwor">` krótki tekst np. `Znaków: 0` i podłącz w JS zdarzenie `addEventListener('input', ...)`, które na żywo aktualizuje liczbę wpisanych znaków przez `pole.value.length`.
- **Menu hamburger na telefon:** dodaj przycisk „Menu" widoczny poniżej `640px`, który po kliknięciu rozwija/zwija listę w `<nav>` (przełączając klasę w JS).
- **Licznik czasu na stronie:** użyj `setInterval()`, aby co sekundę zwiększać i wyświetlać w stopce czas spędzony przez użytkownika na fanpage'u.

### Checklista weryfikacji

- [ ] galeria układa się w równą siatkę **CSS Grid** i nie rozjeżdża się na telefonie (`375px`),
- [ ] w `style.css` masz własne **klasy atomiczne** (np. na `padding` / `margin`) użyte w kilku miejscach w HTML,
- [ ] nawigacja `<nav>` zostaje przyklejona do góry strony podczas przewijania,
- [ ] w **DevTools → Console (`F12`)** nie ma żadnych czerwonych błędów JS,
- [ ] kliknięcie przycisku w JS realnie zmienia treść lub wygląd strony.

---

## Zakres w pigułce: musisz umieć · warto wiedzieć

### Musisz umieć - sam, bez podglądu

- **CSS Grid**: zbudować siatkę kolumn z `display: grid`, `grid-template-columns: repeat(..., 1fr)` i `gap`,
- **animacje, sticky i klasy atomiczne**: zastosować `transition` przy `:hover`, przykleić menu przez `position: sticky; top: 0;` oraz wydzielić powtarzalny styl (np. `padding`) do klasy pomocniczej wielokrotnego użytku,
- **podstawy JS**: uruchomić skrypt (`Console`, `<script>` przed `</body>` lub `src="app.js" defer`), zadeklarować `const`/`let`, wypisać tekst przez `console.log()` i podpiąć reakcję na kliknięcie przez `addEventListener('click', ...)`.

### Warto wiedzieć - umieć nazwać i wiedzieć, po co istnieje

- **Grid vs Flexbox**: Grid służy do układów dwuwymiarowych, Flexbox do jednowymiarowych,
- **`var` vs `let`/`const`**: `var` jest przestarzałe i ma problematyczny zasięg, dlatego w nowoczesnym JS używamy `const` i `let`,
- **klasy atomiczne (utility-first CSS)**: małe, jednofunkcyjne klasy wielokrotnego użytku (np. `.p-4`, `.mt-4`), które ograniczają duplikację CSS i zapewniają spójność odstępów,
- **wzorce interakcji (zdarzenie → stan → DOM)**: rozdzielenie HTML/CSS/JS, przełączanie klas zamiast ręcznego stylowania w JS.

---

## Przydatne linki

- [MDN Web Docs - CSS Grid Layout](https://developer.mozilla.org/pl/docs/Web/CSS/CSS_grid_layout) - dokumentacja siatki Grid.
- [CSS-Tricks: A Complete Guide to CSS Grid](https://css-tricks.com/snippets/css/complete-guide-grid/) - wizualna ściąga z właściwości kontenera i elementów Grid.
- [Grid Garden (po polsku)](https://cssgridgarden.com/#pl) - krótka gra utrwalająca CSS Grid.
- [javascript.info - The Modern JavaScript Tutorial](https://javascript.info/) - kompletny, przejrzysty przewodnik po współczesnym JavaScript od podstaw.
- [MDN Web Docs - Pierwsze kroki z JavaScript](https://developer.mozilla.org/pl/docs/Learn/JavaScript/First_steps) - łagodne wprowadzenie do JS po polsku.
