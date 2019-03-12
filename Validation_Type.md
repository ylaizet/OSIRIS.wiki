# Validation_Type

## Data Element Concept

| Attribute               | Value                                         |
|:------------------------|:----------------------------------------------|
| ObjectClass             | Validation                                    |
| ObjectProperty          | Type                                          |
| DataElementConcept      | Validation_Type                               |
| ObjectPropertyLabelEN   | Type                                          |
| ObjectPropertyLabelFR   | Type                                          |
| DataElementConceptDefEN | Type of validation of the detected alteration |
| DataElementConceptDefFR | Type de validation de l'altération détectée   |

## Specifications

| Attribute              | Value                           |
|:-----------------------|:--------------------------------|
| FormatConceptualDomain | String                          |
| Required               | mandatory if ObjectClass is set |

## Usage

| Attribute   | Value                      |
|:------------|:---------------------------|
| Examples    | Experimental, by biologist |

## ConceptualDomain

| ValueMeaning   | LabelValueMeaning   |
|:---------------|:--------------------|
| OSIRIS:O16-1   | Experimental        |
| OSIRIS:O16-2   | By biologist        |
| OSIRIS:O16-3   | In silico           |
