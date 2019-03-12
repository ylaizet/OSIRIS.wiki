# BiologicalSample_Origin

## Data Element Concept

| Attribute               | Value                                              |
|:------------------------|:---------------------------------------------------|
| ObjectClass             | BiologicalSample                                   |
| ObjectProperty          | Origin                                             |
| DataElementConcept      | BiologicalSample_Origin                            |
| ObjectPropertyLabelEN   | Origin                                             |
| ObjectPropertyLabelFR   | Nature du prélèvement (tumoral / sain)             |
| DataElementConceptDefEN | Nature of the original sample (Healthy or Tumoral) |
| DataElementConceptDefFR | Nature du prélèvement d'origine (Sain ou Tumoral)  |

## Specifications

| Attribute              | Value                           |
|:-----------------------|:--------------------------------|
| FormatConceptualDomain | String                          |
| Required               | mandatory if ObjectClass is set |

## Usage

| Attribute   | Value   |
|:------------|:--------|
| Examples    |         |

## ConceptualDomain

| ValueMeaning   | LabelValueMeaning   |
|:---------------|:--------------------|
| OSIRIS:O59-1   | Normal              |
| OSIRIS:O59-2   | Tumoral             |
| UMLS:C0439673  | Unknown             |
