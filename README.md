# Titan Realms (Fabric 1.21.1)

Gigantische Strukturen in Overworld, Nether und End - jede mit 1 Boss, 10 Minibossen, Kisten und Boss-Waffen.

## Bauen
1. JDK 21 installieren.
2. Gradle-Wrapper erzeugen (einmalig): `gradle wrapper --gradle-version 8.10`
   (oder `gradlew`-Dateien aus dem fabric-example-mod kopieren)
3. `./gradlew build` -> `build/libs/titan-realms-1.0.0.jar` in den mods-Ordner (zusammen mit Fabric API).
   Zum Testen: `./gradlew runClient`

## Strukturen finden
/locate structure titanrealms:great_pyramid      (Overworld)
/locate structure titanrealms:dark_spire         (Overworld)
/locate structure titanrealms:titan_ziggurat     (Overworld)
/locate structure titanrealms:inferno_citadel    (Nether)
/locate structure titanrealms:void_obelisk       (End, äußere Inseln)
/locate structure titanrealms:void_pyramid       (End, äußere Inseln)
/locate structure #titanrealms:giant_structures  (alle)
Direkt platzieren zum Testen: /place structure titanrealms:great_pyramid

## Items
/give @s titanrealms:sun_blade  usw. (siehe Kreativ-Tab "Titan Realms")
