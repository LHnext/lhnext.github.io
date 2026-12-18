# Roadmap — nächste Schritte

Stand: 2026-09-24. Diese Datei sammelt die nächsten Schritte für LH.next (technischer Name `lhnext`).

## 1. Vor Live-Gang (bestehende offene Punkte)

- [ ] Echte Preise in `shop.html` eintragen (`[PREIS ERGÄNZEN]`-Platzhalter ersetzen)
- [ ] `agb.html` von Anwalt/Steuerberater prüfen lassen (Haftungsklauseln, Zahlungsfristen)
- [ ] `widerruf.html` von Anwalt/Steuerberater prüfen lassen (Fristbeginn, vorzeitiges Erlöschen)
- [ ] Kleinunternehmer-Umsatzgrenzen im Auge behalten (§ 19 Abs. 1 UStG)

## 2. WooCommerce-Projekt (`woocommerce/`) — weiterhin inaktiv

- [ ] Hosting-Anbieter wählen (Managed WordPress, PHP 8+/MySQL)
- [ ] Zahlungsanbieter entscheiden (Stripe/PayPal via WooCommerce-Plugin)
- [ ] Rechtstexte für echten Bestellprozess erweitern (siehe `woocommerce/README.md`)
- [ ] Erst nach Preisfestlegung + rechtlicher Prüfung aktivieren — keine Verlinkung vom Hauptmenü, bis alle Voraussetzungen erfüllt sind

## 3. Danach (mittelfristig)

- [ ] Werkzeuge-Seite um weitere Systeme ergänzen (aktuell nur VCDS/VCP, ODIS als Platzhalter)
- [ ] Portfolio mit echten Beispielprojekten füllen
- [x] Anfrageformular (`shop.html`) auf Web3Forms umgestellt (AJAX-Versand + Bestätigung „Anfrage gesendet“, mailto als Fallback). **Offen:** echten Web3Forms-Access-Key in `shop.html` eintragen (Platzhalter `DEIN-WEB3FORMS-ACCESS-KEY`) und Datenschutzerklärung um Web3Forms (Auftragsverarbeitung/Drittland) ergänzen.
- [x] Eigene Domain `www.lhnext.de` eingerichtet (`CNAME`, `url` in `_config.yml`). **Offen:** DNS beim Registrar auf GitHub Pages zeigen lassen (extern).
