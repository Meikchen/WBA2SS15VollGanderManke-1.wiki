#Die Ressourcen belaufen sich auf:

**User**
* ID : integer (Wird vom System vergeben)
* Name : String
* Wohnort: String

**Unterressource Kameras**
* ID : integer (wird vom System vergeben)
* Hersteller : String
* Modell: String
* Baujahr: String
* Typ: String (z.B. DSLR, Camcorder, Kompaktkamera, GoPro etc.)
* Objektive : String
* Tage gebucht: ? (Boolean)

**Unterressource Objektive**
* ID : integer (wird vom System vergeben)
* Hersteller: String
* Modell: String
* Typ: String (Makro, Tele, Fischauge, Weitwinkel)
* Kompatibilität: String (Hersteller)
* Brennweite: String (z.B. 36 mm)
* Ideal für: String (geeignetes Anwendungsgebiet)
* Tage gebucht: ? (Boolean)
**Unterressource Stative**
* ID: integer  (wird vom System vergeben)
* Hersteller: String
* Modell: String
* Typ : String
* Tage gebucht: ? (Boolean)

**Unterressource Halterung**
* ID: integer (wird vom System vergeben)
* Hersteller: String
* Modell: String
* Befestigungsmethode: String (z.B. Saugnapf, Klettverschluss etc)
* Kompatibilität mit folgenden Systemen: String
* Tage gebucht: ? (Boolean)

**Unterressourcen Drohnen**
* ID: integer (wird vom System vergeben)
* Hersteller: String
* Modell: String
* Kamera integriert ja/nein: integer (1,0)
* Akkulaufzeit in Stunden: integer
* Kompatibilität mit folgenden Systemen: String
* Steuerung: String
* Tage gebucht: ? (Boolean)

**Unterressource Beleuchtung**
* ID: integer (wird vom System vergeben)
* Hersteller: String
* Modell: String
* Typ: String (Blitzgerät, Adapterbeleuchtung)
* Leistung in Volt: int
* Stromquelle: String (Über Kameraakku oder benötigt eigene Stromquelle)
* Tage gebucht: ? (Boolean)