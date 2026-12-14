# Chat report style

**Scope: opt-in.** This file applies **only** to a skill or a scheduled task that cites it by name in its own output step (today: `travel-db-audit`). Every other skill keeps its own output format, even when this file sits beside it in the package; never apply it because it is there. Where a skill cites it, it fixes **how the chat report looks**. The skill that uses it fixes **what goes in each block**. Italian, no em dashes and no en dashes, as in every Travel OS report. Same standard as Founder OS (`founder-os-config/references/chat-report-style.md`) and RealEstate OS (`knowledge/chat-report-style.md`): change all three together.

The goal: a complete report that reads like a designed page, calm to the eye, every line aligned. The layout is learned once and the same thing sits in the same place every run.

## 1. Hierarchy, always the same

| Level | Used for | Form |
|---|---|---|
| H1 | the title, once | `# <emoji> <Titolo> · <giorno> <data>` |
| Dashboard | right under the H1 | a quote of 2 lines: the counts, then `Prima cosa: <azione>` |
| `---` | before every H2 | always, with a blank line above and below |
| H2 | a block (urgent, a database, the fixes, the notes) | `## <emoji> <Nome>`, optionally `· <short facts>` after it |
| H3 | a group inside a block (a type of action, a day) | `### <Gruppo>`, optionally `· <short facts>` after it, no emoji |
| Item | one action | numbered list line (§3) |

Never skip a level (no H3 without its H2), never bold text in place of a heading, never a heading with nothing under it, except a day heading that carries its facts (§4). A blank line before and after every heading.

## 2. Emoji: few, fixed, one meaning each

Emoji are signposts, not decoration. **Only on H1 and H2**, plus ⚠️ on conflict items. Nothing on H3, nothing on items, nothing in the dashboard except 🔴 before the urgent count.

- H1: one emoji for the report's subject (✈️ for every Travel OS report).
- H2 blocks: 🔴 Urgenti · 📅 Settimana · 🧹 Pulizia · 📊 Numeri · 📝 Note.
- H2 contexts: 🟦 Travel, 🟩 City, 🟨 Nations, always in this order; ⬜ for what belongs to none.
- Items: ⚠️ only on a calendar conflict.

## 3. The item

```
n. **<Oggetto>** · <Verbo e cosa fare> · *<perché: cifra, data, conseguenza>*
```

- Three parts in this order, ` · ` between them. The object in bold, the action plain and starting with its verb, the reason in italics.
- One line on a phone where possible, never more than two.
- Numbers run once across the whole report, never restarting, so the person can answer by number. Only actions are numbered.
- Items of a group form a tight list.

## 4. Alignment: no loose lines

**Inside a block, every line is a list item.** A plain line next to a numbered list sits at a different indent and breaks the column. So information that is not an action never stands on its own line:

- facts about a group or a day go **in its H3**, after ` · `: `### Travel · viaggi entro 90 giorni`. A day with only facts is just its heading;
- totals of a block go **in its H2**: `## 🧹 Pulizia · 2 correzioni sicure`;
- the log file name and other run facts go **in the dashboard**.

## 5. Never

Tables in the report (they break on a phone), bullets, nested lists, plain lines between list items, paragraphs of explanation, message identifiers or links, a preamble before the H1, a comment after the last block. The technical detail goes to the skill's log or file.

## 6. Skeleton

```
# ✈️ Travel DB · venerdì 1 gennaio

> 🔴 **2 alta** · 4 media · 1 corrette · 52 pagine elencate · 9 aperte
> Prima cosa: compila Prima di partire su El Salvador.

---

## 🔴 Urgenti

### Travel · viaggi entro 90 giorni

1. **El Salvador e Cabarete** · Compila Prima di partire con trip-itinerary · *parte il 20/01, nessuna scadenza in lista*

### City

2. **San Salvador** · Correggi la relazione Nation con travel-db-repair · *la pagina non compare nel viaggio di gennaio*

---

## 🟦 Travel · 1 media

### trip-itinerary

3. **Varsavia** · Sposta date e volo sulla pagina Travel · *dato di viaggio su una pagina permanente*

---

## 🟩 City · 3 media

### travel-db-repair

4. **Dubai** · Comprimi il corpo · *106.835 caratteri su 42.000, sezione 7 da 18.074*

---

## 🧹 Pulizia · 1 correzioni sicure

### Belgrado · relazione Nation impostata su Serbia
```

## 7. Using it from another skill or scheduled task

A skill: in its output step, write `Format the chat report with knowledge/chat-report-style.md`, then define only its own blocks (which H2, which H3, what is urgent).

A scheduled task whose prompt is plain text: add one line, `Formatta il report finale secondo lo stile di knowledge/chat-report-style.md (plugin Travel OS)`, and say which blocks it should have.

## Checks for this file

- [ ] One H1, dashboard quote under it, `---` before every H2, H3 only inside an H2, blank lines around headings.
- [ ] Emoji only on H1, H2, the urgent count and conflict items.
- [ ] Every item `n. **Oggetto** · Verbo… · *perché*`; one numbering across the report, actions only.
- [ ] No plain line inside a block: facts in the H3 or H2, run facts in the dashboard.
- [ ] No table, no bullets, no identifiers, nothing before the H1 or after the last block.
