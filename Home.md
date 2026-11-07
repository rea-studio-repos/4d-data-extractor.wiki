# 4D Data Extractor · Compatibility / Compatibilité

![4D Data Extractor](https://raw.githubusercontent.com/rea-studio-repos/4d-data-extractor/main/assets/showcase.webp)

[English](#english) · [Français](#français) · [Español](#español) · [Deutsch](#deutsch)

## English

### Mac OS Classic databases: preserve resource forks

For a database originating from Mac OS Classic, we recommend placing the structure and data file together in a SIT or SITX archive created on an older Mac or in an emulator running Mac OS Classic. This preserves resource forks when transferring the files to Mac or Windows.

Recovery may sometimes remain possible even if resource forks are missing or damaged, provided the required structure and data are still readable.

4D Data Extractor opens SIT archives and SITX variants supported by its built-in readers directly, without first extracting them in another application.

Some SITX variants, including Method 34, may require an additional StuffIt reader. SIT/SITX support does not mean that every compression method is self-contained.

macOS 14 or later (Apple Silicon) · Windows 10 / 11.

Validation date: 6 November 2026 · application 1.3.13 (21).

| Version / family | Source structure | Compiled structure | Validated exports |
|---|:---:|:---:|---|
| 2.x | ✓ | — | SQLite |
| 3.x | ✓ | — | SQLite |
| 4.x | ✓ | — | SQLite |
| 4D First | ✓ | — | SQLite |
| 5.5 | ✓ | ✓ | SQLite · JSON · XML |
| 6.0 | ✓ | ✓ | SQLite · JSON · XML |
| 6.5 | ✓ | — | SQLite · JSON · XML |
| 6.5.7 | — | ✓ | SQLite · JSON · XML |
| 6.5.9 | ✓ | ✓ | SQLite · JSON · XML |
| 2003 | ✓ | ✓ | SQLite · JSON · XML |
| 2004 | ✓ | ✓ | SQLite · JSON · XML |
| v11 | DB4D | DB4D | SQLite · JSON · XML |
| v12 | DB4D | DB4D | SQLite · JSON · XML |

✓ = extraction tested for this structure type. — = no tested sample for this structure type. DB4D = extraction tested; source/compiled classification remains to be qualified. Historical version labels describe the tested samples; the application shows the detected family.

## Français

### Bases Mac OS Classic : préserver les forks de ressources

Pour une base provenant de Mac OS Classic, il est préférable de réunir la structure et le fichier de données dans une archive SIT ou SITX créée depuis un ancien Mac ou un émulateur exécutant Mac OS Classic. Cette préparation préserve les forks de ressources lors du transfert vers Mac ou Windows.

Même si les forks de ressources sont manquants ou endommagés, une récupération peut parfois rester possible lorsque la structure et les données nécessaires sont encore lisibles.

4D Data Extractor ouvre directement les archives SIT et les variantes SITX compatibles avec ses lecteurs intégrés, sans décompression préalable dans un autre programme.

Certaines variantes SITX, notamment Method 34, peuvent nécessiter un lecteur StuffIt complémentaire. La prise en charge de SIT/SITX ne signifie donc pas que toutes leurs méthodes de compression sont autonomes.

macOS 14 ou version ultérieure (Apple Silicon) · Windows 10 / 11.

Validation du 6 novembre 2026 · application 1.3.13 (21).

| Version / famille | Structure source | Structure compilée | Exports validés |
|---|:---:|:---:|---|
| 2.x | ✓ | — | SQLite |
| 3.x | ✓ | — | SQLite |
| 4.x | ✓ | — | SQLite |
| 4D First | ✓ | — | SQLite |
| 5.5 | ✓ | ✓ | SQLite · JSON · XML |
| 6.0 | ✓ | ✓ | SQLite · JSON · XML |
| 6.5 | ✓ | — | SQLite · JSON · XML |
| 6.5.7 | — | ✓ | SQLite · JSON · XML |
| 6.5.9 | ✓ | ✓ | SQLite · JSON · XML |
| 2003 | ✓ | ✓ | SQLite · JSON · XML |
| 2004 | ✓ | ✓ | SQLite · JSON · XML |
| v11 | DB4D | DB4D | SQLite · JSON · XML |
| v12 | DB4D | DB4D | SQLite · JSON · XML |

✓ = extraction testée pour ce type de structure. — = aucun témoin testé pour ce type. DB4D = extraction testée ; distinction source/compilée à qualifier. Les classements historiques désignent les témoins testés ; l’application affiche la famille détectée.

## Español

### Bases de Mac OS Classic: conservar los forks de recursos

Para una base procedente de Mac OS Classic, recomendamos reunir la estructura y el archivo de datos en un archivo SIT o SITX creado desde un Mac antiguo o un emulador que ejecute Mac OS Classic. Así se conservan los forks de recursos durante la transferencia a Mac o Windows.

A veces es posible recuperar los datos aunque los forks de recursos falten o estén dañados, siempre que la estructura y los datos necesarios sigan siendo legibles.

4D Data Extractor abre directamente los archivos SIT y las variantes SITX compatibles con sus lectores integrados, sin descomprimirlos previamente en otro programa.

Algunas variantes SITX, incluida Method 34, pueden necesitar un lector StuffIt adicional. La compatibilidad con SIT/SITX no significa que todos sus métodos de compresión sean autónomos.

macOS 14 o posterior (Apple Silicon) · Windows 10 / 11.

Validación: 6 de noviembre de 2026 · aplicación 1.3.13 (21).

| Versión / familia | Estructura fuente | Estructura compilada | Exportaciones validadas |
|---|:---:|:---:|---|
| 2.x | ✓ | — | SQLite |
| 3.x | ✓ | — | SQLite |
| 4.x | ✓ | — | SQLite |
| 4D First | ✓ | — | SQLite |
| 5.5 | ✓ | ✓ | SQLite · JSON · XML |
| 6.0 | ✓ | ✓ | SQLite · JSON · XML |
| 6.5 | ✓ | — | SQLite · JSON · XML |
| 6.5.7 | — | ✓ | SQLite · JSON · XML |
| 6.5.9 | ✓ | ✓ | SQLite · JSON · XML |
| 2003 | ✓ | ✓ | SQLite · JSON · XML |
| 2004 | ✓ | ✓ | SQLite · JSON · XML |
| v11 | DB4D | DB4D | SQLite · JSON · XML |
| v12 | DB4D | DB4D | SQLite · JSON · XML |

✓ = extracción probada para este tipo de estructura. — = sin muestra probada de este tipo. DB4D = extracción probada; clasificación fuente/compilada pendiente. Las etiquetas históricas describen las muestras probadas; la aplicación muestra la familia detectada.

## Deutsch

### Mac OS Classic: Resource Forks erhalten

Bei einer Datenbank aus Mac OS Classic empfehlen wir, Struktur- und Datendatei gemeinsam in ein SIT- oder SITX-Archiv zu packen. Erstellen Sie das Archiv auf einem älteren Mac oder in einem Emulator mit Mac OS Classic, damit die Resource Forks bei der Übertragung auf Mac oder Windows erhalten bleiben.

Auch bei fehlenden oder beschädigten Resource Forks kann eine Wiederherstellung manchmal möglich sein, sofern die benötigte Struktur und die Daten noch lesbar sind.

4D Data Extractor öffnet SIT-Archive und SITX-Varianten, die seine integrierten Leser unterstützen, direkt. Ein vorheriges Entpacken in einem anderen Programm ist nicht erforderlich.

Einige SITX-Varianten, darunter Method 34, können einen zusätzlichen StuffIt-Leser benötigen. Die Unterstützung von SIT/SITX bedeutet daher nicht, dass alle Kompressionsmethoden eigenständig verarbeitet werden.

macOS 14 oder neuer (Apple Silicon) · Windows 10 / 11.

Validierung: 6. November 2026 · Anwendung 1.3.13 (21).

| Version / Familie | Quellstruktur | Kompilierte Struktur | Validierte Exporte |
|---|:---:|:---:|---|
| 2.x | ✓ | — | SQLite |
| 3.x | ✓ | — | SQLite |
| 4.x | ✓ | — | SQLite |
| 4D First | ✓ | — | SQLite |
| 5.5 | ✓ | ✓ | SQLite · JSON · XML |
| 6.0 | ✓ | ✓ | SQLite · JSON · XML |
| 6.5 | ✓ | — | SQLite · JSON · XML |
| 6.5.7 | — | ✓ | SQLite · JSON · XML |
| 6.5.9 | ✓ | ✓ | SQLite · JSON · XML |
| 2003 | ✓ | ✓ | SQLite · JSON · XML |
| 2004 | ✓ | ✓ | SQLite · JSON · XML |
| v11 | DB4D | DB4D | SQLite · JSON · XML |
| v12 | DB4D | DB4D | SQLite · JSON · XML |

✓ = Extraktion für diesen Strukturtyp getestet. — = kein getestetes Beispiel dieses Typs. DB4D = Extraktion getestet; Einordnung als Quellstruktur oder kompilierte Struktur noch offen. Historische Bezeichnungen beschreiben die getesteten Beispiele; die Anwendung zeigt die erkannte Familie.

---

[REA Studio](https://rea.com.co/) · [Releases](https://github.com/rea-studio-repos/4d-data-extractor/releases)
