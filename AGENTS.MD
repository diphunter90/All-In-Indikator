# Projektkontext: TradingView BTC/Gold Indikator

Wir arbeiten an einem Pine Script v6 TradingView-Indikator für BTC und Gold/XAU. Ziel ist ein Overlay-Indikator für Scalping, Daytrading und Swingtrading über mehrere Timeframes: 1m, 3m, 5m, 15m, 1h, 4h, 1D, W.

Der ursprüngliche Indikator kombiniert:
- Auto-Timeframe-Profile
- EMA-Trendfilter
- Higher-Timeframe-Bias
- VWAP + VWAP-Bänder
- MFI/RSI-Reversal-Logik
- CMF/OBV/MFI Moneyflow
- Volumen-Spikes und Vektor-Kerzen
- MFI-Divergenzen
- automatische Support-/Resistance-Zonen
- Long-/Short-Score-System
- A/B Entry-Qualität
- ATR-basierte Entry/SL/TP-Level
- Dashboard und Alerts

Wichtig: Der Nutzer war mit den späteren BTC/XAU-spezifischen Anpassungen unzufrieden. Besonders die Änderungen an BTC/XAU-Profilen, EMA-Paaren und asset-spezifischen ADX/ATR/S/R-Faktoren haben die Signalqualität subjektiv verschlechtert: Short-Signale kamen teils vor Long-Bewegungen und umgekehrt.

Aktueller sicherer Arbeitsstand:
- Bevorzugte Datei: `outputs/sg_btc_gold_autotf_scalper_CLEAN_DIRECTIONAL.pine`
- Original-Rollback: `outputs/sg_original_user_indicator_ROLLBACK.pine`
- Nicht weiterverwenden ohne Prüfung: `TV_VISIBLE`, `STABLE`, `FULL`, alte experimentelle BTC/XAU-Versionen

Clean-Version:
- BTC/XAU-spezifische EMA-/ATR-/ADX-/S/R-Faktoren wurden wieder entfernt.
- Alte Auto-EMA-Logik wurde wiederhergestellt:
  - Scalp Fast: 9/21
  - Scalp Mid: 21/55
  - Intraday: 34/89
  - 4H: 50/100
  - Daily/W: 50/200
- Bias-Filter steht standardmäßig auf `Strict`, um Signale gegen den Haupttrend zu reduzieren.
- VWAP wird immer angezeigt, um frühere `showVWAP`-Fehler zu vermeiden.

MCP-Konfiguration:
- `pinescript-docs` ist in `/Users/stefan/.codex/config.toml` konfiguriert:
  - `command = "uvx"`
  - `args = ["pinescript-mcp"]`
  - Geprüfter Stand: `pinescript-mcp 0.7.5`, lokal startbar.
  - Zweck: Pine Script v6 Doku/Lookup, z.B. `validate_function`, `get_functions`, `resolve_topic`, `search_docs`, `get_doc`, `get_section`.
  - Wichtig: kein echter TradingView-Compiler/Linter, aber hilfreich für v6-Funktionsnamen und bekannte Fallen wie `ta.adx` -> `ta.dmi(...)`.
- `tradingview` ist in `/Users/stefan/.codex/config.toml` konfiguriert:
  - `command = "uvx"`
  - `args = ["--from", "tradingview-mcp-server", "tradingview-mcp"]`
  - Geprüfter Stand: `tradingview-mcp-server 0.7.1`, lokal startbar.
  - Zweck: TradingView-Screener/Analyse-Tools wie `top_gainers`, `top_losers`, `bollinger_scan`, `rating_filter`, `coin_analysis`, Volume-Scanner, Multi-Timeframe-Analyse, Backtests, Yahoo-Preisabfragen und Market-Snapshot.
- Hinweis: In einer laufenden Codex-Session können diese MCPs trotz Installation nicht sofort als direkte `mcp__...` Tools sichtbar sein. Wenn sie fehlen, zuerst `tool_search` prüfen; falls nötig Codex/MCP-Session neu laden. Die lokalen Startbefehle wurden bereits erfolgreich über `uvx` geprüft.

Wichtige Arbeitsregel:
Keine großen Umbauten mehr ohne zuerst Stabilität zu prüfen. Erst kleine, nachvollziehbare Änderungen machen. Nach jeder Änderung Pine-spezifisch auf undeclared identifiers, vollständige Datei, vorhandene plots/alerts und Endmarker prüfen.

Wenn neue Optimierungen gemacht werden:
1. Original-Rollback-Dateien nicht überschreiben.
2. Script-Änderungen immer in der zuständigen bestehenden `.pine` Datei machen; nicht bei jeder Änderung eine neue `.pine` Datei oder neue `outputs/` Version erstellen.
3. Neue `.pine` Dateien nur erstellen, wenn der Nutzer es ausdrücklich verlangt oder vorher klar begründet und abgestimmt wurde.
4. Nur eine Logikgruppe pro Iteration ändern.
5. Keine asset-spezifischen BTC/XAU-Spezialregeln einbauen, bevor sie separat getestet wurden.
6. Fokus: Richtungsstabilität, weniger falsche Gegenbewegungs-Signale, klare Long/Short-Bias-Filter.

Der Nutzer möchte einen verlässlichen Indikator für BTC und Gold, keine überoptimierte experimentelle Version.
