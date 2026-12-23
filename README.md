# Chasm Zero / Sima Cero

**Vertical smuggling, thermal stealth, and enclosed memory in 2088 Dublin.**  
*Contrabando vertical, sigilo térmico y memoria secuestrada en el Dublín de 2088.*

![Chasm Zero — Spire of Dublin cover](images/portada.png)

A bilingual (English & Spanish) three-session, single-night cyberpunk tabletop RPG set across real Northside Dublin locations — from DCU Glasnevin and Parnell Street to the Casino at Marino, Clontarf Road, and a 35-metre SRT rope descent beneath the twin chimneys of Poolbeg. Built around the standalone two-page **Thermal Signature / Firma Térmica** 2d6 narrative engine.

*Un juego de rol ciberpunk bilingüe (inglés y español) para tres sesiones en una sola noche a través de localizaciones reales del Northside de Dublín — desde DCU Glasnevin y Parnell Street hasta el Casino at Marino, Clontarf Road y un descenso vertical de 35 metros bajo las chimeneas de Poolbeg. Incluye el motor narrativo propio **Thermal Signature / Firma Térmica** (2d6) completo en dos páginas.*

---

## Direct PDF Downloads / Descargas directas

### English Edition — *Chasm Zero*

| File | Format | Pages | Size | Direct download |
| :--- | :--- | :---: | :---: | :--- |
| **Game Master's Book** | A5 · Complete setting, 2-page rules, 3-act thriller, pregens & GM reference | 53 | 13.8 MB | [`en/main.pdf`](https://github.com/samtzai/chasm-zero/raw/main/en/main.pdf) |
| **Players' Booklet** | A5 · 100% spoiler-free · Northside primer, 2-page rules & 4 PC sheets | 12 | 5.4 MB | [`en/players.pdf`](https://github.com/samtzai/chasm-zero/raw/main/en/players.pdf) |
| **Printable Handouts** | A4 · Cut-out Thermal Signature Clock, Cold & Overclock tokens, Tyvek strips, Canon cards, map & Ending Debate cards | 8 | 95 KB | [`en/handouts.pdf`](https://github.com/samtzai/chasm-zero/raw/main/en/handouts.pdf) |

### Edición en español — *Sima Cero*

| Archivo | Formato | Páginas | Tamaño | Descarga directa |
| :--- | :--- | :---: | :---: | :--- |
| **Libro del Director** | A5 · Ambientación, reglas en 2 páginas, aventura en 3 actos, fichas y referencia | 56 | 13.8 MB | [`es/main.pdf`](https://github.com/samtzai/chasm-zero/raw/main/es/main.pdf) |
| **Cuaderno de Jugadores** | A5 · 100 % sin spoilers · Contexto del Northside, reglas en 2 páginas y 4 fichas | 14 | 5.4 MB | [`es/jugadores.pdf`](https://github.com/samtzai/chasm-zero/raw/main/es/jugadores.pdf) |
| **Atrezzo Imprimible** | A4 · Reloj recortable de Firma Térmica, fichas de Frío y Overclock, tiras Tyvek, tarjetas de El Canon, mapa y tarjetas de debate final | 8 | 94 KB | [`es/atrezzo.pdf`](https://github.com/samtzai/chasm-zero/raw/main/es/atrezzo.pdf) |

---

## At a Glance / Ficha rápida

- **Players / Mesa:** 3–4 players + 1 GM (3 core PCs — Amaia, Tunde, Ciara — + 1 optional 4th PC, Mateus) · *3–4 jugadores + 1 Director*
- **Length / Duración:** 3 sessions × 2.5–3 h · One single night (Friday 19 to Saturday 20 November 2088)
- **System / Sistema:** *Thermal Signature / Firma Térmica* — 2d6 + Approach (*Rope/Cuerda*, *Wire/Cable*, *Street/Calle*), Specialty (+1d6 keep best 2), shared 6-segment Thermal Clock, shared Cold pool, and Doolin-4 Overclock
- **Factions / Facciones:** The Canon (*El Canon*), The Casino Lodge (*La Logia del Casino*), and The Pookas / Comhar (*Los Pookas / Comhar*)
- **Endings / Finales:** 3 sharp verdicts (*Climate-Controlled Cage / Jaula Climatizada*, *The Vault / La Bóveda*, *Common Watt / Vatio Común*) — the chosen ending always happens; a 6− adds a lasting cost

## Printable Handouts / Contenido del atrezzo (A4)

| Page | English (`en/handouts.pdf`) | Español (`es/atrezzo.pdf`) |
| :---: | :--- | :--- |
| 01 | Cover & GM prep index | Portada e índice del Director |
| 02 | Cut-out Thermal Signature Clock + Cold & Overclock tokens | Reloj recortable de Firma Térmica + fichas de Frío y Overclock |
| 03 | Handout 1 (Nora's Tyvek Note) & Handout 2 (Redbrick Terminal) | Atrezzo 1 (Nota de Nora) y Atrezzo 2 (Terminal de Redbrick) |
| 04 | Handout 3 (Session 1 closer strip + 6 Doolin-4 Overclock strips) | Atrezzo 3 (Tira de cierre S1 + 6 tiras de Overclock de Doolin-4) |
| 05 | Handout 4 (The Canon Notification Cards, 6 cards) | Atrezzo 4 (Notificaciones de El Canon, 6 tarjetas) |
| 06 | Handout 5 (Spoiler-free Northside-to-Poolbeg Map) | Atrezzo 5 (Mapa sin spoilers del Northside a Poolbeg) |
| 07 | Handout 6 (Ending Debate Cards — 3 endings) | Atrezzo 6 (Tarjetas de Debate Final — 3 finales) |
| 08 | Handout 7 (Doolin-4 Customisation & Night Tracker) | Atrezzo 7 (Ficha de Doolin-4 y registro de pistas) |

## Repository Structure / Estructura

```text
common/chasm.sty         Shared bilingual XeLaTeX design system ([english]/[spanish], [players]/[jugadores], [handouts]/[atrezzo], [print]/[impresion])
images/                  13 text-free 35mm documentary Dublin photographs (Spire cover, 8 scenes, 4 character portraits)
en/                      English edition sources & compiled PDFs (main.pdf, players.pdf, handouts.pdf)
es/                      Spanish edition sources & compiled PDFs (main.pdf, jugadores.pdf, atrezzo.pdf)
```

### Building from source / Compilar desde fuentes

Requires XeLaTeX with `IBM Plex Serif`, `Fira Sans`, `Barlow Condensed`, and `IBM Plex Mono`:

```bash
cd en && xelatex main.tex && xelatex main.tex && xelatex players.tex && xelatex players.tex && xelatex handouts.tex && xelatex handouts.tex
cd ../es && xelatex main.tex && xelatex main.tex && xelatex jugadores.tex && xelatex jugadores.tex && xelatex atrezzo.tex && xelatex atrezzo.tex
```

## Credits & Licence / Créditos y licencia

- **Writing, design & layout / Texto, diseño y maquetación:** samtzai
- **Photography / Ilustraciones:** text-free 35mm documentary-style night photography generated for this edition
- **Typography / Tipografías:** IBM Plex Serif, Fira Sans, Barlow Condensed, and IBM Plex Mono (OFL)
- **Licence / Licencia:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)
