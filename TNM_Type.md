# TNM_Type

## Data Element Concept

| Attribute               | Value       |
|:------------------------|:------------|
| ObjectClass             | TNM         |
| ObjectProperty          | Type        |
| DataElementConcept      | TNM_Type    |
| ObjectPropertyLabelEN   | TNM Type    |
| ObjectPropertyLabelFR   | Type de TNM |
| DataElementConceptDefEN | c, p, r,... |
| DataElementConceptDefFR | c, p, r,... |

## Specifications

| Attribute              | Value                                          |
|:-----------------------|:-----------------------------------------------|
| FormatConceptualDomain | String                                         |
| Required               | optional, mandatory if either T, N or M is set |

## Usage

| Attribute   | Value   |
|:------------|:--------|
| Examples    |         |

## ConceptualDomain

| ValueMeaning   | LabelValueMeaning            |
|:---------------|:-----------------------------|
| c              | Clinique                     |
| p              | Pathologique                 |
| y              | Après traitement neoadjuvant |
| u              | Radiologique                 |
| UMLS:C0439673  | Unknown                      |
