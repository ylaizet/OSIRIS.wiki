# Validation_Status

## Data Element Concept

| Attribute               | Value                                         |
|:------------------------|:----------------------------------------------|
| ObjectClass             | Validation                                    |
| ObjectProperty          | Status                                        |
| DataElementConcept      | Validation_Status                             |
| ObjectPropertyLabelEN   | Status                                        |
| ObjectPropertyLabelFR   | Status                                        |
| DataElementConceptDefEN | Validation status of the detected alteration  |
| DataElementConceptDefFR | Status de validation de l'altération détectée |

## Specifications

| Attribute              | Value                           |
|:-----------------------|:--------------------------------|
| FormatConceptualDomain | String                          |
| Required               | mandatory if ObjectClass is set |

## Usage

| Attribute   | Value     |
|:------------|:----------|
| Examples    | Validated |

## ConceptualDomain

| ValueMeaning   | LabelValueMeaning   |
|:---------------|:--------------------|
| OSIRIS:O18-1   | Not Validated       |
| OSIRIS:O18-2   | Validated           |
