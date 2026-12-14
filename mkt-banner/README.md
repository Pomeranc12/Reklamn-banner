# MKT 1 – Reklamní bannery (AURA Pulse)

Projekt obsahuje dvě designově sladěné varianty reklamního banneru pro fiktivní bezdrátová sluchátka **AURA Pulse** (značka **AURA Sound**) s aktivním potlačením hluku (ANC), vložené do ukázkového technologického magazínu **TechMag**.

## Cílová skupina
Studenti a mladí pracující ve věku **18–35 let**, kteří často cestují MHD či vlakem nebo pracují v rušném prostředí a hledají kvalitní zvuk, pohodlí a klid na soustředění.

## Přehled variant a velikost souborů

| Varianta | Formát / Rozměr | Soubory | Velikost | UTM parametr (`utm_content`) |
| :--- | :--- | :--- | :--- | :--- |
| **A – Statický banner** | JPEG (`728 × 90 px`) | `images/aura-top.jpeg` | **[DOPLŇ např. XX.XX KB]** | `static_728x90` |
| **B – Animovaný HTML5 banner** | HTML + CSS (`300 × 250 px`) | `banner-HTML5/index.html` + `banner-HTML5/style.css` | **[DOPLŇ součet např. X.XX KB]** | `html5_300x250` |

*Poznámka: Velikost HTML5 banneru je součet všech jeho místních souborů (`index.html` a `style.css`).*

## Kdy zvolit statický a kdy animovaný banner?

* **Statický banner (JPG/PNG)** bych zvolil/a v případě, kdy je potřeba rychlá a levná výroba, maximální kompatibilita napříč weby a reklamními systémy nebo u jednoduchého sdělení, které nepotřebuje pohyb (např. sleva, připomenutí značky). Výhodou je jednoduché nasazení přes `<a>` a `<img>`, nevýhodou menší schopnost upoutat pozornost.
* **Animovaný HTML5 banner (HTML/CSS/JS)** se vyplatí u hlavních kampaní a uvedení nového produktu na trh, kde je potřeba zaujmout pohybem, postupně dávkovat informace (nadpis → podnadpis → CTA) nebo zdůraznit funkci produktu (v našem případě pulzující zvukové vlny ANC). Výhodou je ostrost vektorové grafiky a často i menší datová velikost než u bitmapového obrázku; nevýhodou je náročnější tvorba a nutnost vkládat banner izolovaně (např. přes `<iframe>`).

## Struktura projektu
- `index.html`, `style.css` – ukázkový web TechMag s vloženými bannery
- `images/aura-top.jpeg` – statický banner 728 × 90 px
- `banner-HTML5/` – samostatný animovaný HTML5 banner 300 × 250 px
