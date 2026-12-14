# Report shape

The look is `knowledge/chat-report-style.md`; this file fixes the content of each block and the three forms
a run can end in. Italian, no em dashes, no en dashes, no tables, no links, no page identifiers. Never a
preamble before the H1 and never a comment after the last block.

## Clean run

```
# ✈️ Travel DB · venerdì 1 gennaio

> Pulito · nessuna Alta o Media · 52 pagine elencate · 6 aperte
> Prima cosa: niente
```

## Stopped run

The skill is missing or Notion does not answer.

```
# ✈️ Travel DB · venerdì 1 gennaio

> Run fermo: Notion non risponde
> Prima cosa: ricollega Notion e rilancia l'audit
```

## Findings run

```
# ✈️ Travel DB · venerdì 1 gennaio

> 🔴 **2 alta** · 4 media · 1 corrette · 52 pagine elencate · 9 aperte
> Prima cosa: compila Prima di partire su El Salvador.

---

## 🔴 Urgenti

### Travel

1. **El Salvador e Cabarete** · Compila Prima di partire con trip-itinerary · *parte il 20/01, nessuna scadenza in lista*

### Nations

2. **Poland 🇵🇱** · Verifica chi governa e aggiorna la sezione politica · *footer 2024-11, viaggio il 14/03*

---

## 🟦 Travel · 1 media

### trip-itinerary

3. **Varsavia** · Sposta date e volo sulla pagina Travel · *dato di viaggio sulla pagina City*

---

## 🟩 City · 2 media

### nation-city-pages

4. **Cracovia** · Completa le sezioni 6 e 8 · *placeholder [Hotel 1] e [Club 1], tre celle vuote*

### travel-db-repair

5. **Dubai** · Comprimi il corpo, nessun dato va perso · *106.835 caratteri su 42.000, sezione 7 da 18.074*

---

## 🟨 Nations · 1 media

### travel-db-repair

6. **Poland 🇵🇱** · Annida il toggle Storia del paese dentro la sezione 1 · *11.003 caratteri su 3.500, sopra la sezione 1*

---

## 🧹 Pulizia · 1 correzioni sicure

### Belgrado · relazione Nation impostata su Serbia, unica corrispondenza
```

On demand, a `## 📝 Note` block closes the report with `### Bassa` and `### Da verificare`, numbered on.

## Rules the blocks obey

- Ordered by severity, then by how soon a trip depends on the page. An Alta on a page nobody travels to in
  the next three months sits below an Alta on next week's destination.
- The reason names the token, the field or the section. "Incompleta" is not a finding, `placeholder [Hotel
  1] in sezione 6` is.
- A density finding carries **the measured number against the cap** and names the longest section. The
  word `lunga` is not a finding.
- The action starts with its verb and names who does it: `nation-city-pages` in enrichment mode,
  `trip-itinerary`, `travel-db-repair`, or Clem.
- A fix applied automatically appears under `🧹 Pulizia` and is counted in the dashboard. A change that is
  not in the report did not happen.
- `Da verificare` collects every suspicion the run did not confirm, with the age that raised it. It is the
  agenda for the next run, so on demand it is never left out to make the report look shorter.
