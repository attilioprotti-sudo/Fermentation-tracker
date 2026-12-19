# Fermentation Tracker 🌶️

Web app single-page per il calcolo della salamoia, la stima della piccantezza (SHU) e il tracciamento dei lotti di fermentazione in grammi (unità metriche). Interfaccia in italiano, mobile-first, con tema chiaro/scuro.

**Nessuna dipendenza, nessuna build, funziona offline.**

## Come usare

Apri `index.html` nel browser (doppio clic o trascinalo nella finestra del browser). Tutto il CSS e il JavaScript sono inclusi nel file: non serve un server.

## Funzionalità

### Calcolatore
- Modalità **Mash** (sale come % del solo peso netto ingredienti) o **Salamoia** (sale come % di ingredienti + acqua).
- Peso lordo opzionale con calcolo automatico del netto (lordo − tara), tara con preset rapidi modificabili, peso acqua attivo solo in modalità Salamoia.
- Percentuale di sale con pulsanti rapidi (2%, 2.5%, 3%, 3.5%) e output in tempo reale arrotondato a 0.1 g.
- Pulsante **Salva come nuovo lotto** che precompila il form dei lotti.

### Salse & SHU
- Calcolatore di piccantezza media pesata su più ingredienti, con preset SHU (Carolina Reaper, Trinidad Scorpion, Habanero, Cayenna, Diavolicchio/Calabrese…) e varietà personalizzate.
- Indicatore di fascia: Dolce / Medio / Piccante / Estremo.
- Pulsante **Usa questo peso nel calcolatore sale** per trasferire la massa dei peperoncini al calcolatore.
- Helper imbottigliamento: liquido acidificante (5–30% del peso finale), grammi da aggiungere e peso finale stimato.

### I miei Lotti
- Form completo: nome, data di avvio, metodo, chiusura, peso netto, % sale, grammi, SHU stimati, pH (con avviso per pH ≥ 4.0 e validazione 0–14), data imbottigliamento, note, stato.
- Card con badge, giorni di fermentazione calcolati dinamicamente, cambio stato rapido, modifica ed eliminazione con conferma.
- Filtri per stato e ricerca per nome.

### Persistenza e backup
- Lotti, preset di tara e ingredienti personalizzati salvati automaticamente in `localStorage`.
- Pulsanti **Esporta backup (JSON)** / **Importa backup (JSON)** nel footer.

## Nota sui dati

I dati restano nel browser (`localStorage`) del dispositivo: non vengono inviati da nessuna parte. Esporta regolarmente un backup JSON per non perdere i lotti (ad es. cambiando browser o dispositivo).
