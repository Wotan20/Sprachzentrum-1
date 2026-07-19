# Sprachzentrum v0.4

Das Projekt ist als Vite-Web-App mit Supabase-Migration und Vercel-Konfiguration aufgebaut.

## Wichtig wegen des bisherigen Fehlers

In deinem Supabase-Projekt existiert bereits eine ältere Testtabelle `entries`, die noch keine Spalte `workspace_id` besitzt.  
Die neue Migration entfernt ausschließlich die bisherigen Sprachzentrum-Testtabellen und erstellt sie korrekt neu.

Bereits vorhandene Benutzerkonten in `auth.users` bleiben erhalten.

## Schnellster Weg auf dem Handy

1. Öffne `SUPABASE_EINRICHTUNG_EINMAL_AUSFUEHREN.txt`.
2. Kopiere den vollständigen Inhalt.
3. Supabase → SQL Editor → New query.
4. Alten Editorinhalt vollständig löschen.
5. Den neuen Inhalt einfügen und **Run** drücken.
6. Erwartetes Ergebnis: `Success. No rows returned`.

Das ist dieselbe Datei wie die eigentliche Migration unter:
`supabase/migrations/20260719000100_reset_and_create_schema.sql`

## GitHub und Vercel

1. Entpacke das ZIP.
2. Erstelle bei GitHub ein neues Repository, zum Beispiel `sprachzentrum`.
3. Lade den gesamten Inhalt dieses Ordners hoch.
4. Vercel → Add New → Project.
5. GitHub-Repository importieren.
6. Vercel erkennt Vite automatisch.
7. Environment Variables setzen:
   - `VITE_SUPABASE_URL`
   - `VITE_SUPABASE_PUBLISHABLE_KEY`
8. Deploy ausführen.

Die Werte stehen in `.env.example`.

## Konten und gemeinsamer Sprachraum

1. Eine Person erstellt ein Konto.
2. Sie erstellt den Sprachraum.
3. Im Kontomenü erscheint der Einladungscode.
4. Die zweite Person erstellt ein eigenes Konto.
5. Sie tritt mit diesem Code bei.

## Sicherheit

- Kein Secret Key befindet sich im Projekt.
- Der Publishable Key ist für Browser-Apps vorgesehen.
- Row Level Security beschränkt Daten auf Mitglieder des Sprachraums.
- Favoriten und Lernstände sind pro Benutzer getrennt.
- Wörter, Kategorien und Audioaufnahmen sind gemeinsam.
