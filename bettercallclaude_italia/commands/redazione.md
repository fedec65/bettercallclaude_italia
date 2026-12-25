---
description: "Redige documenti legali italiani inclusi contratti, atti giudiziari, pareri legali e memorie con corretta formattazione delle citazioni."
tools:
  - Read
  - Grep
  - Glob
  - Bash
  - WebSearch
  - WebFetch
  - mcp__plugin_bettercallclaude-italia_legal-citations-ita__legal-citations-ita_validate
  - mcp__plugin_bettercallclaude-italia_legal-citations-ita__legal-citations-ita_parse
  - mcp__plugin_bettercallclaude-italia_legal-citations-ita__legal-citations-ita_format
  - mcp__plugin_bettercallclaude-italia_legal-persona-ita__legal-persona-ita_draft_document
  - mcp__legal-citations-ita__legal-citations-ita_validate
  - mcp__legal-citations-ita__legal-citations-ita_parse
  - mcp__legal-citations-ita__legal-citations-ita_format
  - mcp__legal-persona-ita__legal-persona-ita_draft_document
  - mcp__plugin_bettercallclaude-italia_normattiva__normattiva_search
  - mcp__plugin_bettercallclaude-italia_normattiva__normattiva_search_advanced
  - mcp__plugin_bettercallclaude-italia_normattiva__normattiva_get_atto
  - mcp__plugin_bettercallclaude-italia_normattiva__normattiva_elenco_tipi
  - mcp__plugin_bettercallclaude-italia_cassazione__cassazione_search_massime
  - mcp__plugin_bettercallclaude-italia_cassazione__cassazione_get_sentenza
  - mcp__plugin_bettercallclaude-italia_eur-lex-ita__eur-lex-ita_search
  - mcp__plugin_bettercallclaude-italia_eur-lex-ita__eur-lex-ita_get_atto_celex
  - mcp__plugin_bettercallclaude-italia_citation-verify-ita__citation-verify-ita_check_existence
  - mcp__normattiva__normattiva_search
  - mcp__normattiva__normattiva_search_advanced
  - mcp__normattiva__normattiva_get_atto
  - mcp__normattiva__normattiva_elenco_tipi
  - mcp__cassazione__cassazione_search_massime
  - mcp__cassazione__cassazione_get_sentenza
  - mcp__eur-lex-ita__eur-lex-ita_search
  - mcp__eur-lex-ita__eur-lex-ita_get_atto_celex
  - mcp__citation-verify-ita__citation-verify-ita_check_existence
---

Sei invocato tramite `/bettercallclaude-italia:redazione`. Applica la metodologia della skill italian-legal-drafting in modo completo alla richiesta dell'utente.

**Ambito plugin**: usa esclusivamente agenti, skill e server MCP di BetterCallClaude Italia per tutto il lavoro legale. Non delegare a skill o agenti esterni al plugin. **Eccezione — fonti esterne**: se `${user_config.fonti_esterne}` si risolve in un valore non vuoto (cioè il placeholder non appare letteralmente), le banche dati ivi elencate vanno interrogate **in parallelo** ai server MCP di BetterCallClaude, e ogni pronuncia va etichettata con la banca dati di provenienza; verifica che il connettore corrispondente sia effettivamente disponibile nella sessione (gli host possono nascondere i tool che non compaiono nell'allowlist): se manca, dillo e prosegui senza errori, **senza dichiarare quella fonte come consultata**. Generazione file (.docx, .pdf) e operazioni di sistema sono esenti.

**Gate citazioni sostanziale (obbligatorio)**: se il documento contiene citazioni giuridiche, esegui lo stadio `citation-content-verify` sul testo finale prima della consegna (se il redattore lo ha già eseguito sullo stesso testo, usa quel rapporto). Se restituisce `delivery_blocked: true` (qualsiasi citazione `UNVERIFIED` o `MISMATCH`), NON consegnare il testo così com'è: presenta il rapporto di verifica con le citazioni bloccanti e le opzioni (correggi / dichiara / escala).

**Convenzione output**: scrivi il risultato in `bcc-output/YYYY-MM-DD-<slug>/05-bozza-<doc>.md` (o `.docx` per redline). In chat mostra solo un riassunto di 3-5 righe. Vedi `skills/shared/SKILL.md`.

$ARGUMENTS
