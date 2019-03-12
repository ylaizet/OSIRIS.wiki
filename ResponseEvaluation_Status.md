# ResponseEvaluation_Status

## Data Element Concept

| Attribute               | Value                                  |
|:------------------------|:---------------------------------------|
| ObjectClass             | ResponseEvaluation                     |
| ObjectProperty          | Status                                 |
| DataElementConcept      | ResponseEvaluation_Status              |
| ObjectPropertyLabelEN   | Status                                 |
| ObjectPropertyLabelFR   | Statut de l'évaluation de la réponse   |
| DataElementConceptDefEN | Assessment of treatment response       |
| DataElementConceptDefFR | Evaluation de la réponse au traitement |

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
| RECIST:CR      | Complete Response   |
| RECIST:PR      | Partial Response    |
| RECIST:SD      | Stable disease      |
| RECIST:PD      | Progressive Disease |
| RECIST:NE      | Not evaluable       |
