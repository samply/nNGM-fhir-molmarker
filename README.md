# nNGM-fhir-molmarker

FHIR-R4-Profile (4.0.1) des **nNGM-Konsortiums** (nationales Netzwerk Genomische Medizin, Lungenkrebs) für **molekulare Daten des NGS-Panels**. Sie beschreiben, wie Datenabsender molekulare Befunde per FHIR liefern, damit der FHIR-Import der EDC-Software **MedicalSyn** die nNGM-eCRF-Formulare befüllen kann.

> **Status:** Entwurf (Version 0.3.1, `draft`). Die Profile sind noch nicht mit einem FHIR-Validator geprüft und können sich ändern.

## Inhalt

Das Repository enthält bisher das Formular **Panel** (Functional Design NDP 2.0):

| Profil | Inhalt | MII-Basisprofil |
|---|---|---|
| `1_Profile-nNGM-DiagnosticReport-NGS-Befund` | NGS-Befund, bündelt alle Ergebnisse | `mii-pr-mtb-ngs-bericht` |
| `1_Profile-nNGM-Observation-Einfache-Variante` | Einfache Variante (SNV/Indel) | `mii-pr-mtb-einfache-variante` |
| `1_Profile-nNGM-Observation-CNV` | Copy Number Variation | `mii-pr-mtb-copy-number-variant` |
| `1_Profile-nNGM-Observation-Strukturvariante` | Strukturvariante (RNA-Fusion) | `mii-pr-mtb-rna-fusion` |
| `1_Profile-nNGM-Observation-TMB` | Tumormutationslast | `mii-pr-mtb-mutationslast` |
| `1_Profile-nNGM-Observation-Diagnostische-Implikation` | Biologische Interpretation, MET-Phänotyp | `mii-pr-mtb-diagnostische-implikation` |

Dazu kommen fünf Extensions, CodeSystems und ValueSets sowie ein Beispiel-Bundle (`Examples/`).

Geplant: Immunhistochemie, ISH/FISH und weitere Untersuchungen.

## Verzeichnisse

```
Profiles/          StructureDefinitions (Profile)
Extensions/        nNGM-Extensions
CodeSystems/       nNGM-CodeSystems
ValueSets/         nNGM-ValueSets
Examples/          Beispiel-Bundle (NGS-Panel)
PackageManifests/  package.json (Paket de.uk-koeln.nngm.molekular)
```

Dateien mit der Endung `.xml` enthalten FHIR-XML.

## Aufbau der Profile

- Jedes Profil schränkt ein MII-Profil per `derivation = constraint` ein. Eine nNGM-Extension kommt nur dazu, wenn die MII kein passendes Element hat.
- Im Differential stehen nur die Elemente, die ein Datenabsender liefern soll, oder die der Empfänger zur Unterscheidung braucht (`Observation.code`, `component.code`). Bei kodierten Werten ist nur `coding.code` relevant.
- Jedes nNGM-Feld hat ein Mapping `nNGM-Schema` auf den Feldpfad im Functional Design. Der Kommentar enthält die deutsche Feldbezeichnung. Alle gemappten Elemente sind `mustSupport`.
- **Abweichung von der MII:** Pflichtelemente der MII (Kardinalität min 1) werden nicht erzwungen, weil keine Validierung stattfindet. 

## Offene Punkte

Keine

## Abhängigkeiten

`package.json`: MII Kerndatensatz (MTB, MolGen, Onkologie) und `hl7.fhir.uv.genomics-reporting` 3.0.0.

## Arbeitsweise

Änderungen erfolgen zuerst in diesem GitHub-Repository und werden dann in das Simplifier-Projekt übernommen, damit GitHub die zentrale Quelle bleibt.

## Lizenz und Kontakt

Herausgeber: nNGM Konsortium. Lizenz laut `package.json`: CC0-1.0. Rückfragen über das nNGM-Konsortium.
