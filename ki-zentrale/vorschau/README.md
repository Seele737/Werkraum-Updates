# KI-Zentrale 1.12.1-preview

Separate, unsignierte Testfassung auf Basis des veröffentlichten Pakets 1.12.1. Der reguläre Updatekanal bleibt unverändert. Keine privaten Konfigurationsdateien enthalten.

## Lokal mit Beispieldaten testen

In einem eigenen entpackten Testordner unter Linux mit Python 3 starten. Die Demo arbeitet mit Beispieldaten. Bitte nur in einer abgeschotteten Testumgebung betreiben, da der Server standardmäßig auf allen Schnittstellen lauscht.

```bash
KIZ_CONFIG="$PWD/demo-config.json" python3 ki_zentrale.py serve --demo --port 18765 --data "$PWD/demo-daten"
```

Im Browser http://127.0.0.1:18765 öffnen. Die Demozugangsdaten stehen beim Start im Terminal. Mit Strg+C beenden.

## Bedienung

- Downloads → Hugging Face → Dateien zeigt pro Variante eine grobe Speichereinschätzung. Bei fehlenden Messwerten stehen 12 GiB VRAM, 22 GiB RAM und 8 vCPU als Ersatzwerte bereit. Grau markiert offene Fragen. Die Ampel ist kein Benchmark.
- KI & Modelle → Modellbibliothek → Verbinden am Zusatz → Hauptmodell wählen → Beim Bildstart mitladen → Speichern. Ohne Haken bleibt die Zuordnung eine Gruppierung. Automatisch setzt die manuelle Wahl zurück.
- Die explizite Verbindung ersetzt beim nächsten Bildstart die gleichartige Profilvorgabe. Pro Rolle ist eine Datei möglich. Die bisherigen Profile bleiben erhalten. Die Erkennung nutzt Dateikopf und Dateiname. Familienkompatibilität vor dem Laden prüfen.
- Qwen Image Edit nutzt Textencoder, Sehteil für Fotos, VAE und optional LoRA. FLUX kann T5-XXL, CLIP-L, VAE und LoRA zugeordnet bekommen. SDXL und SD 1.5 unterstützen hier VAE und LoRA. Nur das von der vorhandenen Bild-KI erkannte Qwen-Hauptmodell unterstützt die Fotobearbeitung. Andere Kombinationen lassen sich gruppieren.
- Fehlende explizite Verbindungen lassen sich aus der Bibliothek lösen. Nach Änderungen an den Dateien neu durchsuchen.

## Stand der Prüfung

Demo-API, Ampel und Startparameter mit Testdateien geprüft. Kein realer GPU-Lauf und keine visuelle Browserabnahme. Vor der regulären Freigabe am Zielsystem prüfen und über den bestehenden Signierprozess veröffentlichen.
