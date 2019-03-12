# TumorPathologyEvent_Type

## Data Element Concept

| Attribute               | Value                                                                                                                                                                                                           |
|:------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ObjectClass             | TumorPathologyEvent                                                                                                                                                                                             |
| ObjectProperty          | Type                                                                                                                                                                                                            |
| DataElementConcept      | TumorPathologyEvent_Type                                                                                                                                                                                        |
| ObjectPropertyLabelEN   | Type                                                                                                                                                                                                            |
| ObjectPropertyLabelFR   | Type d'événement                                                                                                                                                                                                |
| DataElementConceptDefEN | The field 'Type' allows to describe the 'Cancer' event as a global disease, as well as the various events constituting this disease (primary tumor, local relapse, metastatic relapse...)                       |
| DataElementConceptDefFR | Le champ 'Type' permet de décrire à la fois l'événement 'Cancer' en tant que maladie globale que les différents événements constituant cette maladie (Tumeur initiale, Récidive locale, Récidive métastatique). |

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

| ValueMeaning   | LabelValueMeaning                          |
|:---------------|:-------------------------------------------|
| UMLS:C1882062  | Neoplasm                                   |
| UMLS:C2939419  | Metastatic Malignant Neoplasm (NCI:C36263) |
| UMLS:C0521158  | Recurrent tumor                            |
| UMLS:C0677930  | Primary tumor                              |
| UMLS:C0439673  | Unknown                                    |
