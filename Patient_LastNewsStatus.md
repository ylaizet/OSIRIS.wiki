# Patient_LastNewsStatus

## Data Element Concept

| Attribute               | Value                                                                      |
|:------------------------|:---------------------------------------------------------------------------|
| ObjectClass             | Patient                                                                    |
| ObjectProperty          | LastNewsStatus                                                             |
| DataElementConcept      | Patient_LastNewsStatus                                                     |
| ObjectPropertyLabelEN   | Last News Status                                                           |
| ObjectPropertyLabelFR   | Etat aux dernières nouvelles                                               |
| DataElementConceptDefEN | Indicator of the patient's last known vital status (alive or deceased)     |
| DataElementConceptDefFR | Indicateur de l'état du patient aux dernières nouvelles (Vivant ou décédé) |

## Specifications

| Attribute              | Value     |
|:-----------------------|:----------|
| FormatConceptualDomain | String    |
| Required               | mandatory |

## Usage

| Attribute   | Value   |
|:------------|:--------|
| Examples    |         |

## ConceptualDomain

| ValueMeaning   | LabelValueMeaning      |
|:---------------|:-----------------------|
| UMLS:C2584946  | Alive (finding)        |
| UMLS:C1546956  | Patient Outcome - Died |
| UMLS:C0439673  | Unknown                |
