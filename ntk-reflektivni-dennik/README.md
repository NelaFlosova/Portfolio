# Reflektivní deník — Národní technická knihovna

Jednostránkový statický web. Úkol 1 do předmětu **ISKM03 – Literatura, knihovní
procesy a trh** (Filozofická fakulta MU).

Celý web je jeden soubor: `index.html` (HTML + CSS + JS). Žádný build, žádné
frameworky. Stačí otevřít `index.html` v prohlížeči, nebo celou složku nahrát na
GitHub Pages / Netlify.

```
ntk-reflektivni-dennik/
├─ index.html     ← veškerý HTML, CSS i JS
├─ fonts/         ← General Sans (woff; woff2 lze doplnit)
├─ img/           ← fotografie (doplnit)
├─ audio/         ← hala.mp3, studovna.mp3 (doplnit)
└─ README.md
```

---

## 1. Jak doplnit text

Všude, kde chybí tvůj text, je blok s přerušovaným červeným rámečkem:

```html
<div class="todo">
  <p class="todo-label">DOPLNIT · ODPOVĚĎ</p>
  <p class="todo-hint">Popiš orientaci v budově: vstup, centrální prostor…</p>
</div>
```

**Postup:** celý `<div class="todo">…</div>` smaž a na jeho místo napiš svůj text
v odstavcích:

```html
<p>První odstavec odpovědi.</p>
<p>Druhý odstavec odpovědi.</p>
```

Mezery mezi odstavci se nastaví samy.

Hranaté závorky typu `[Jméno Příjmení]`, `[datum]`, `[…]` nahraď skutečnými
údaji — jsou v hlavičce, v metadatech nahrávek, v popiskách fotek, v kolofonu
a v seznamu zdrojů.

### Citace ze zdroje

```html
<blockquote class="src">
  <p>[Citace nebo parafráze ze zdroje — vlož přesnou formulaci.]</p>
  <footer><cite>([Příjmení], [rok], s. [X])</cite></footer>
</blockquote>
```

Text citace vlož do `<p>`, do `<cite>` napiš odkaz v textu. Pod citací je řádek
„Opora ve zdroji“ s tipem, kde oporu hledat — ten po dopsání odpovědi můžeš
smazat, nebo přepsat na skutečný zdroj.

---

## 2. Jak vložit fotku

1. Soubor ulož do `img/`. Doporučení: JPG, delší strana max. 2000 px, do ~400 kB,
   název bez diakritiky a mezer — např. `a1-centralni-prostor.jpg`.
2. V `index.html` najdi příslušný `<figure>`. Uvnitř je zakomentovaná ukázka
   a pod ní placeholder:

```html
<figure>
  <!-- <img src="img/a1-centralni-prostor.jpg" alt="Centrální prostor NTK."> -->
  <div class="ph" aria-hidden="true">
    <p class="ph-label">Foto · tip</p>
    <p class="ph-text">Celkový pohled do centrálního prostoru</p>
  </div>
  <figcaption>[Popisek]. Foto: [autorka], [datum].</figcaption>
</figure>
```

3. Odkomentuj `<img>` (smaž `<!--` a `-->`), celý `<div class="ph">…</div>` smaž
   a doplň `alt` i popisek:

```html
<figure>
  <img src="img/a1-centralni-prostor.jpg" alt="Centrální prostor NTK s galeriemi a studijními místy.">
  <figcaption>Centrální prostor knihovny. Foto: Nela Flosová, 14. 10. 2026.</figcaption>
</figure>
```

**`alt` je povinný.** Popiš, co je na fotce vidět, jednou věcnou větou — ne
„fotka knihovny“.

**Číslování „Obr. 1, Obr. 2…“ se doplňuje samo** (CSS counter). Když figuru
smažeš nebo přidáš, všechny ostatní se přečíslují. Do `<figcaption>` tedy číslo
nepiš.

---

## 3. Jak vložit nahrávku

Do `audio/` ulož dva soubory s přesně těmito názvy:

| Soubor | Přehrávač |
|---|---|
| `audio/hala.mp3` | 01 — Vstupní hala / atrium |
| `audio/studovna.mp3` | 02 — Studovna |

Nic víc není potřeba — v HTML se už odkazuje na tyto cesty. Doporučení: MP3,
128 kbps mono, do 2–3 minut (soubor do ~3 MB).

Dokud soubory chybí, přehrávač je zašedlý a píše **„Nahrávka zatím není
nahraná“**. Po vložení hlášení zmizí samo a čas se načte z metadat.

Pak ještě doplň metadata nahrávky (místo, datum a čas, délka) a blok
DOPLNIT · REFLEXE AKUSTIKY pod přehrávačem.

Chceš-li jiný název souboru, změň `src` u `<audio>`:

```html
<audio data-audio preload="metadata" src="audio/muj-nazev.mp3"></audio>
```

---

## 4. Jak smazat otázku

Blok A má 8 otázek (povinných je 6), blok B má 6 otázek (povinné jsou 4).
Nepotřebné smaž.

Každá otázka je obalená komentáři. Smaž **vše od `START` po `KONEC` včetně obou
komentářů**:

```html
<!-- ===== A3 · START ===== -->
<section class="q grid" id="a3" data-toc="A3 · Návštěvnost" …>
  …
</section>
<!-- ===== A3 · KONEC ===== -->
```

Po smazání se **samo** opraví:

- **obsah** na začátku stránky (generuje se z atributů `data-toc`),
- **počítadlo „Zbývá doplnit“** v horní liště,
- **číslování fotek** „Obr. N“,
- **číslování částí** „01 /“, „02 /“ u nadpisů.

Nic jiného upravovat nemusíš. Kódy otázek (A1, A2, …) zůstanou původní — to je
správně, odpovídají zadání předmětu.

Stejným způsobem jde smazat i celá nahrávka (`NAHRÁVKA 01 · START` … `KONEC`).

---

## 5. Kde se počítá „Zbývá doplnit“

V horní liště vpravo. Číslo = počet elementů s třídou `.todo` na stránce.
Počítá se při načtení stránky:

```js
var n = document.querySelectorAll('.todo').length;
```

(funkce `countTodos()` v `<script>` na konci `index.html`)

Takže: **každý blok DOPLNIT, který smažeš a nahradíš textem, sníží číslo o 1.**
Když dojde na nulu, rámeček počítadla zešedne — deník je hotový.

Kdybys chtěla někde nechat poznámku pro sebe, která se nemá počítat, nedávej jí
třídu `todo`.

---

## 6. Písmo

| Písmo | Použití | Odkud |
|---|---|---|
| **General Sans** | sazba, nadpisy | lokálně v `fonts/` |
| **JetBrains Mono** | kódy otázek, metadata, popisky | Google Fonts (CDN) |
| **Newsreader** (kurzíva) | citace ze zdrojů | Google Fonts (CDN) |

General Sans je v `fonts/` jako `.woff` (Fontshare, ITF Free Font License) —
jsou to tytéž soubory, které používá tvoje portfolio. `@font-face`
v `index.html` zkouší **nejdřív `.woff2`** a teprve pak `.woff`. Chceš-li menší
datový objem a samostatný řez Bold:

1. Stáhni General Sans z <https://www.fontshare.com/fonts/general-sans>.
2. Z balíčku vyber `.woff2` soubory a vlož je do `fonts/` pod názvy:
   - `GeneralSans-Regular.woff2`
   - `GeneralSans-Medium.woff2`
   - `GeneralSans-Semibold.woff2`
   - `GeneralSans-Bold.woff2`
3. Nic dalšího nenastavuj, `index.html` je načte sám.

Google Fonts se tahají z internetu. Bez připojení se použijí systémové záložky
(monospace a Georgia) — web zůstane čitelný, jen trochu jinak vypadá.

---

## 7. Tisk a PDF

`Cmd + P` → tiskový styl je černobílý, bez horní lišty a bez přehrávačů,
u odkazů ukazuje URL v `< >`. Hodí se jako záloha k odevzdání v PDF.

V dialogu nech **„Tisk pozadí“ vypnuté** a velikost 100 %.

---

## 8. Dobré vědět

- **Tmavý režim** se přepíná podle nastavení systému (`prefers-color-scheme`),
  nikde se nepřepíná ručně.
- **Animace** (nástup titulku, plynulý scroll) se automaticky vypnou, když má
  člověk v systému zapnuté omezení pohybu. Text je vidět vždy.
- **Červená barva** `#E5391C` je jediná signální barva. Používá se jen pro kódy
  otázek, aktivní navigaci, odkazy při najetí a bloky DOPLNIT. Nepřidávej další.
- **Nevymýšlej fakta o NTK.** Čísla, názvy služeb a data si ověř na webu NTK,
  v knihovním řádu nebo ve výroční zprávě a cituj je.
- Před odevzdáním zkontroluj, že počítadlo je na **0** a že v textu nezůstaly
  žádné `[hranaté závorky]`.
