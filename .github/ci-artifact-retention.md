# Aufbewahrung von GitHub Actions Testartefakten

Neue temporäre Testlaufprotokolle, Testberichte und QA-Zwischenbuilds, die ein Workflow als Artefakt hochlädt, bleiben **zehn Kalendertage** gespeichert. Bei `actions/upload-artifact` setzt der Upload-Schritt deshalb ausdrücklich `retention-days: 10`. GitHub lässt die Datei danach automatisch ablaufen.

Keine zusätzlichen Uploads allein wegen dieser Regel einführen. Freigegebene Release-Pakete separat im vorgesehenen Release-Kanal aufbewahren. Quellcode, vorhandene Artefakte, der organisationsweite Standard für native Workflow-Logs und bestehende Releases werden durch diese Regel nicht geändert.
