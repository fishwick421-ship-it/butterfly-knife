# Butterfly Knife (Fabric, Minecraft 26.1.2)

Rein kosmetisches Butterfly-Messer im bunten, gelben Cartoon-Stil. Kein Schaden, keine Spielvorteile.

## Bedienung

- **Rechtsklick** klappt das Messer auf und zu (zwei verschiedene 3D-Modelle).
- **Offen** leuchtet es (Enchantment-Glanz) und gibt gelbe Funken ab, solange es in der Haupthand liegt.
- Beim Umschalten gibt es ein Klick-Geräusch und einen kleinen Partikel-Schub.

## Crafting

```
 .  Eisen  .
Eisen  Gelber Farbstoff  Eisen
Stock  .  Stock
```

Zutaten: 3 Eisenbarren, 1 gelber Farbstoff, 2 Stöcke. Ergibt 1 Butterfly-Messer.
Im Kreativmodus: Reiter „Werkzeuge und Hilfsmittel“.

## Installation

1. Java 25 und Minecraft 26.1.2 mit dem Fabric Loader (0.18.4 oder neuer) installieren.
2. Die **Fabric API** für 26.1.2 in den `mods`-Ordner legen.
3. `butterfly-knife-1.0.0.jar` ebenfalls in den `mods`-Ordner legen
   (Windows: `%appdata%\.minecraft\mods`).
4. Minecraft mit dem Fabric-Profil starten.

Die Mod läuft auf Client und Server. Auf einem Server muss sie auf beiden Seiten installiert sein,
sonst fehlen Item und Modell.

## JAR bauen

Es liegt keine fertige JAR im Projekt, weil beim Erstellen keine Verbindung zu den Fabric-Servern möglich war.
Bauen geht so:

- **GitHub Actions:** Projekt in ein GitHub-Repository hochladen. Der Workflow `.github/workflows/build.yml`
  baut automatisch. Die JAR liegt danach unter *Actions → letzter Lauf → Artifacts → butterfly-knife-jar*.
- **Lokal:** Java 25 und Gradle 9.4 installieren, im Projektordner `gradle build` ausführen.
  Die JAR liegt dann in `build/libs/butterfly-knife-1.0.0.jar` (nicht die `-sources`-Datei).

## FPS-Schonung

- Zwei Modelle aus je 6 einfachen Quadern, keine Rundungen, eine 16x16-Textur.
- Kein eigener Renderer und kein Shader. Leuchten läuft über den vanilla Enchantment-Glanz.
- Partikel: 3–8 beim Umschalten, danach höchstens 1 Partikel alle 12 Ticks, nur bei offenem Messer in der Haupthand.

## Stil

Gelber Griff mit schwarzem Cartoon-Umriss, orange Bänder, hellblaue Klinge mit weißem Glanzpunkt, roter Drehstift.
Alles ist eigenes Design, keine geschützte Figur oder Marke.

## Hinweis zum Stand

Der Code wurde ohne Zugriff auf die Minecraft-Bibliotheken geschrieben und ist **nicht kompiliert und nicht im Spiel getestet**.
Minecraft 26.1 hat viele Umbenennungen gebracht. Falls der Build bei einem Klassennamen (zum Beispiel `Identifier`)
oder einer Methodensignatur (`inventoryTick`) fehlschlägt, genügt meist eine kleine Anpassung.
Die Fehlermeldung des Builds zeigt die Stelle.
Modell-Anzeige (Position in der Hand, Größe im Inventar) lässt sich in den `display`-Blöcken der beiden Modelldateien unter
`src/main/resources/assets/butterflyknife/models/item/` nachjustieren.
