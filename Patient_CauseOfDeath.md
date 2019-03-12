# Patient_CauseOfDeath

## Data Element Concept

| Attribute               | Value                                            |
|:------------------------|:-------------------------------------------------|
| ObjectClass             | Patient                                          |
| ObjectProperty          | CauseOfDeath                                     |
| DataElementConcept      | Patient_CauseOfDeath                             |
| ObjectPropertyLabelEN   | Cause of death                                   |
| ObjectPropertyLabelFR   | Cause de décès                                   |
| DataElementConceptDefEN | Description of the cause of death of the patient |
| DataElementConceptDefFR | Descriptif de la cause de décès du patient       |

## Specifications

| Attribute              | Value                         |
|:-----------------------|:------------------------------|
| FormatConceptualDomain | String                        |
| Required               | mandatory if DeathDate is set |

## Usage

| Attribute   | Value   |
|:------------|:--------|
| Examples    |         |

## ConceptualDomain

| ValueMeaning   | LabelValueMeaning          |
|:---------------|:---------------------------|
| UMLS:C1707251  | Other cancer               |
| UMLS:C3262234  | Other cause                |
| UMLS:C0679861  | Complications of treatment |
| UMLS:C0027651  | Neoplasm                   |
| UMLS:C0277589  | Death of unknown cause     |
