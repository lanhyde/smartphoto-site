---
layout: default
title: SmartPhoto-Datenschutzerklärung
lang: de
---

{% include langs.html kind="privacy" %}

# SmartPhoto-Datenschutzerklärung

Gültig ab: 13. Dezember 2026

SmartPhoto ist eine App zum Organisieren, Anzeigen und Bearbeiten von Fotos unter Windows. Diese Erklärung beschreibt, wie SmartPhoto mit Ihren Daten umgeht. Bei Abweichungen zwischen den Sprachfassungen ist die vereinfacht-chinesische Fassung maßgeblich.

## Zusammenfassung

- Fotos, Gesichter, Orte und Erkennungsergebnisse werden ausschließlich auf Ihrem PC gespeichert und nicht hochgeladen.
- Es gibt kein Konto, es werden keine Nutzungsstatistiken erhoben und es gibt keine Werbung.
- SmartPhoto stellt nur in den unten unter „Funktionen mit Internetverbindung“ aufgeführten Fällen eine Netzwerkverbindung her, und in keinem davon werden Ihre Fotos gesendet.

## Auf Ihrem PC gespeicherte Daten

SmartPhoto speichert folgende Daten auf Ihrem PC, um Ihre Fotos zu organisieren und zu durchsuchen:

- Den Fotoindex: Dateispeicherort, Aufnahmezeitpunkt, Ort, Abmessungen usw. sowie Miniaturansichten.
- Erkennungsergebnisse: Text in Fotos, Ergebnisse der Inhaltsanalyse, Gruppierungen von Gesichtern und Haustieren sowie die von Ihnen vergebenen Namen.
- Ihre Aktionen: Favoriten, Alben, Bearbeitungsverlauf, Einstellungen usw.

Diese Daten werden im Datenordner von SmartPhoto gespeichert (den Sie unter „Einstellungen › Diagnose“ öffnen können). Sie werden nicht in die Fotodateien geschrieben und beim Exportieren oder Teilen von Fotos nicht mitgegeben. Bei der aus dem Microsoft Store installierten Version löscht Windows diesen Ordner bei der Deinstallation.

Die Fotodateien selbst verbleiben in den von Ihnen gewählten Ordnern. SmartPhoto ändert Fotodateien nur, wenn Sie Vorgänge wie Bearbeiten, Löschen oder Verschieben ausführen; gelöschte Fotos werden zunächst nach „Zuletzt gelöscht“ verschoben.

**Gesichtserkennung**: Erfolgt auf Ihrem PC und kann unter „Einstellungen › Personen und Haustiere“ deaktiviert werden. Beim Deaktivieren werden alle Gesichts- und Haustierdaten sowie die von Ihnen vergebenen Namen gelöscht. Fotos im privaten Album werden nicht analysiert.

**Privates Album**: Fotos werden verschlüsselt und in einem von Ihnen gewählten Ordner gespeichert (standardmäßig „Dokumente\SmartPhoto Private“). SmartPhoto speichert Ihr Kennwort nicht; wenn Sie das Kennwort vergessen und keinen Wiederherstellungsschlüssel haben, kann niemand die Fotos öffnen.

**Sicherung**: Wird nur in einen von Ihnen selbst gewählten Ordner geschrieben.

## Funktionen mit Internetverbindung

In den folgenden Fällen stellt SmartPhoto eine Netzwerkverbindung her. Darüber hinaus erfolgen Organisation, Erkennung und Bearbeitung vollständig auf Ihrem PC und benötigen kein Netzwerk.

| Funktion | Verbundener Dienst | Gesendete Inhalte |
| --- | --- | --- |
| Herunterladen von KI-Modellen (Inhaltssuche, Visuelle Suche, Retusche, Motiv freistellen, Automatisch kolorieren; wenn Sie die Funktion aktivieren oder zum ersten Mal verwenden) | Hugging Face (huggingface.co) | Eine gewöhnliche Datei-Downloadanfrage. Es werden keine Fotos gesendet. |
| Onlinekarte (Abfrage beim ersten Öffnen der Karte; in den Einstellungen deaktivierbar) | OpenFreeMap (tiles.openfreemap.org) | Der angezeigte Kartenausschnitt. Weder Fotos noch deren Aufnahmeorte werden gesendet. |
| Über LocalSend empfangen (standardmäßig deaktiviert) | Geräte im selben lokalen Netzwerk | Von anderen Geräten gesendete Dateien werden nur innerhalb des lokalen Netzwerks empfangen, ohne Umweg über das Internet. |
| Spotify-Musik (nur, wenn Sie Ihre eigene Client ID eingeben und sich anmelden) | Spotify (accounts.spotify.com, api.spotify.com) | Die Anmeldedaten werden von der Spotify-Webseite verarbeitet; SmartPhoto liest die Titel der von Ihnen angegebenen Playlists. Die Anmeldeinformationen werden in der Windows-Anmeldeinformationsverwaltung gespeichert. |
| Öffnen von Webseiten (z. B. „Auf Wikipedia ansehen“ in der visuellen Suche oder Erweiterungsseiten im Microsoft Store) | Die von Ihrem Browser geöffnete Website | Wird von Ihrem Browser geöffnet; es gilt die Datenschutzerklärung der jeweiligen Website. |

Beim Verbinden mit den oben genannten Diensten sehen diese – wie bei jeder gewöhnlichen Netzwerkanfrage – Ihre IP-Adresse und ähnliche Informationen; es gelten die Datenschutzerklärungen der jeweiligen Dienste.

## Was wir nicht tun

- Wir laden keine Fotos, Gesichtsdaten oder Standortinformationen hoch.
- Wir erheben keine Nutzungsstatistiken oder Absturzberichte. Die bei einem Fehler erzeugte crash.log wird nur auf Ihrem PC gespeichert; wir sehen sie nur, wenn Sie sie uns selbst senden.
- Wir zeigen keine Werbung an und geben keine Daten an Dritte weiter oder verkaufen sie.

## Microsoft Store

Bei Installation und Aktualisierung über den Microsoft Store verarbeitet Microsoft die zugehörigen Daten (z. B. Download- und Kaufverlauf) gemäß seiner eigenen Datenschutzerklärung. SmartPhoto hat keinen Zugriff auf diese Daten.

## Kinder

SmartPhoto erhebt von niemandem personenbezogene Daten, auch nicht von Kindern.

## Änderungen dieser Erklärung

Wenn sich diese Erklärung ändert, aktualisieren wir diese Seite und passen das Gültigkeitsdatum an.

## Kontakt

Bei Fragen senden Sie bitte eine E-Mail an {{ site.support_email }}.
