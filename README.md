# Stampa3D+ per Bambu Lab / Printer3D+ for Bambu Lab

[![HACS Custom](https://img.shields.io/badge/HACS-Custom-41BDF5.svg)](https://hacs.xyz)
![Home Assistant](https://img.shields.io/badge/Home%20Assistant-2024.10%2B-03a9f4)
![Versione](https://img.shields.io/badge/versione-1.0.1-orange)
![License](https://img.shields.io/badge/license-MIT-green)

**🇮🇹 [Italiano](#-italiano) · 🇬🇧 [English](#-english)**

> ⚠️ **Progetto indipendente e amatoriale.** Non esiste alcuna associazione con Bambu Lab: questa card non è affiliata, sponsorizzata, approvata o supportata da Bambu Lab. «Bambu Lab», «A1», «A1 mini» e «AMS lite» sono citati solo per indicare la compatibilità; i marchi appartengono ai rispettivi proprietari.
>
> ⚠️ **Independent hobby project.** There is no association with Bambu Lab: this card is not affiliated with, sponsored, endorsed or supported by Bambu Lab. “Bambu Lab”, “A1”, “A1 mini” and “AMS lite” are mentioned only to indicate compatibility; trademarks belong to their respective owners.

![Printer3D+ for Bambu Lab](images/preview.png)

## 🇮🇹 Italiano

Una card per **Home Assistant** che disegna in 3D la tua **Bambu Lab A1** o **A1 mini** e la fa muovere mentre stampa. Usa i dati dell'integrazione [Bambu Lab](https://github.com/greghesp/ha-bambulab), che deve essere già installata.

- 🖨️ **Due modelli**: A1 a due colonne e A1 mini a braccio, riconosciuti da soli.
- 🎬 **Si muove davvero**: testa, piatto e asse Z durante la stampa, livellamento, cambio filamento, pausa e fine stampa. I movimenti sono una simulazione: l'altezza e la fase sono quelle vere, il percorso della testa no.
- 🚀 **Il tuo pezzo cresce** sul piatto usando l'immagine vera del modello, oppure un vaso, un cubo o una stella.
- 🎨 **AMS lite solo se c'è**: quattro bobine con i colori veri e la quantità rimasta. Gira quella in uso e il filo scorre nel tubo. Senza AMS compare la bobina esterna.
- 🌡️ Tempo rimasto, ora di fine, strato, temperature, umidità dell'AMS, velocità, ventola, Wi-Fi e ore totali.
- ⏯️ Luce, telecamera e, se la stampante li permette, pausa, riprendi e ferma (con conferma).
- 📱 Telefono e tablet, tutto dall'editor visuale, italiano e inglese.

![Stili](images/styles.png)

### Installazione con HACS

1. **HACS** → **⋮** → **Repository personalizzati**.
2. Incolla `https://github.com/alfazulu77/bambulab-printer3d-card`, categoria **Dashboard**, **Aggiungi**.
3. Cerca **Stampa3D+ per Bambu Lab** e premi **Scarica**.
4. Ricarica la pagina (nell'app: chiudila e riaprila).

HACS aggiunge da solo la risorsa `/hacsfiles/bambulab-printer3d-card/printer3d-plus-card.js`.

### Installazione manuale

1. Scarica [`printer3d-plus-card.js`](https://github.com/alfazulu77/bambulab-printer3d-card/raw/main/printer3d-plus-card.js).
2. Copialo in `/config/www/printer3d-plus-card.js`. Se `www` non esiste, creala e riavvia Home Assistant.
3. **Impostazioni → Plance → ⋮ → Risorse → Aggiungi risorsa** (serve la *Modalità avanzata* nel profilo):
   - URL: `/local/printer3d-plus-card.js`
   - Tipo: **Modulo JavaScript**
4. Ricarica la pagina.

Quando aggiorni il file, cambia l'URL in `/local/printer3d-plus-card.js?v=2` (poi `?v=3`…), altrimenti resta in memoria la versione vecchia.

> Usa **un solo** metodo: con entrambi la card viene caricata due volte.

### Aggiungere e personalizzare la card

1. Apri la plancia, tocca la **matita** in alto a destra e poi **Aggiungi scheda**.
2. Cerca **Stampa3D+** e scegli il sensore **Stato di stampa** della stampante. Le altre entità vengono trovate da sole.
3. Apri le sezioni dell'editor e premi **Salva**. Se vedi il codice YAML, tocca **Mostra editor visuale**.

| Sezione | Cosa si cambia |
|---|---|
| **Stampante e sfondo** | modello, **punto di vista**, sfondo, colori, lucine, specchia |
| **Pezzo stampato** | immagine vera, vaso, cubo o stella, colore, parte mancante in trasparenza |
| **AMS e bobine** | AMS automatico, sempre o mai; bobina esterna |
| **Animazioni** | complete, ridotte o spente, velocità |
| **Riquadri e comandi** | cosa mostrare, colore, luce, telecamera |
| **Altri sensori** | sensori a piacere, per esempio il consumo della presa |

I numeri delle bobine nel disegno sono quelli degli slot. La posizione nel disegno può essere diversa da quella dell'AMS reale.

**Pausa e Ferma non ci sono?** Con i firmware recenti la stampante accetta questi comandi solo in *modalità LAN* con *modalità sviluppatore*: senza, l'integrazione non crea i pulsanti e la card non li mostra.

## 🇬🇧 English

A **Home Assistant** card that draws your **Bambu Lab A1** or **A1 mini** in 3D and moves it while it prints. It needs the [Bambu Lab](https://github.com/greghesp/ha-bambulab) integration.

- A1 (two columns) and A1 mini (cantilever), detected automatically.
- Toolhead, bed and Z axis move while printing, levelling, changing filament, pausing and finishing. Movements are simulated: height and stage are real, the toolhead path is not.
- The object grows on the bed using the real model image, or a vase, cube or star.
- The AMS lite is drawn only when present, with real colours and remaining filament; the active spool turns. Without AMS you see the external spool.
- Time left, end time, layer, temperatures, AMS humidity, speed, fan, Wi-Fi, hours, light, camera and, if the printer allows it, pause, resume and stop.

### Install with HACS

HACS → ⋮ → Custom repositories → `https://github.com/alfazulu77/bambulab-printer3d-card`, category **Dashboard**. Download **Stampa3D+ per Bambu Lab** and reload the page.

### Manual install

1. Download [`printer3d-plus-card.js`](https://github.com/alfazulu77/bambulab-printer3d-card/raw/main/printer3d-plus-card.js) and copy it to `/config/www/printer3d-plus-card.js` (create `www` if missing, then restart Home Assistant).
2. **Settings → Dashboards → ⋮ → Resources → Add resource**: URL `/local/printer3d-plus-card.js`, type **JavaScript module**.
3. Reload the page. After each update change the URL to `?v=2`, `?v=3`… Use only one of the two methods.

### Customise with the visual editor

Tap the **pencil**, then **Add card**, search **Printer3D+** and choose the **Print status** sensor: all other entities are found automatically. Open the editor sections to change model, point of view, colours, printed object, AMS, animations and boxes. If you see YAML, tap **Show visual editor**.

Pause and Stop appear only if the integration exposes those buttons (recent firmware needs LAN mode with developer mode).

## Uso / Usage

```yaml
type: custom:printer3d-plus-card
entity: sensor.a1_print_status   # sensor.…_stato_di_stampa
name: Bambu Lab A1
```

| Opzione / Option | Valori / Values | Predefinito / Default |
|---|---|---|
| `entity` | sensore stato di stampa / print status sensor | |
| `name`, `language` | testo / text, `auto` `it` `en` | |
| `model` | `auto` `a1` `mini` | `auto` |
| `view`, `mirror` | `angle` `front` `above`, `true` `false` | `angle`, `false` |
| `scene` | `studio` `shelf` `plain` | `studio` |
| `body_color` `accent_part` `wall_color` `desk_color` `accent_color` | `'#d3d7dc'` o/or `[211, 215, 220]` | |
| `decoration` | `none` `party` `christmas` | `none` |
| `object`, `object_color` | `cover` `vase` `cube` `star`, colore / colour | `cover` |
| `show_ghost` | `true` `false` | `true` |
| `show_ams`, `show_external` | `auto` `always` `never` | `auto` |
| `animations` | `full` `light` `off` (anche per dispositivo, finestra Info / also per device, Info window) | `full` |
| `speed` | 0.3–2 | `1` |
| `controls` | `full` `compact` `none` | `full` |
| `show_temps` `show_filaments` `show_footer` `show_buttons` | `true` `false` | `true` |
| `light` `camera` `cover_image` | entità / entity | auto |
| `extra`, `extra_title` | elenco / list: `entity` `name` `icon` | |

Il disegno è una versione semplificata delle stampanti. / The drawing is a simplified version of the printers.

Licenza MIT / MIT licence.

## Versioni / Changelog

La versione installata si legge in fondo alla scheda **Info** della card. / The installed version is shown at the bottom of the **Info** tab.

- **1.0.1** – nome con Bambu Lab e nota di non affiliazione / name with Bambu Lab and non-affiliation notice
- **1.0.0** – prima versione / first version
