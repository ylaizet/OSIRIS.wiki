# CLINICAL
---

## Patient

| ObjectClass | ObjectProperty | DataElementConcept | ConceptualDomain | DataElementConceptDefFR | DataElementConceptDefEN | IdDataElementConcept |
| ----------- | -------------- | ------------------ | ---------------- | ----------------------- | ----------------------- | -------------------- |
| Patient | Id | Id du patient |  | Identifiant du patient dans le centre transmetteur de l'information |  | C1 |
| Patient | Gender | Sexe | [v3 Code System AdministrativeGender](ConceptualDomain#v3-code-system-administrativegender) | Sexe du patient |  | C2 |
| Patient | Ethnicity | Ethnicité | [HL7 v3 Code System Race](ConceptualDomain#hl7-v3-code-system-race) | Origine ethnique du patient |  | C3 |
| Patient | BirthDate | Date de naissance |  | Date de naissance du patient |  | C4 |
| Patient | DeathDate | Date de décès |  | Date de décès du patient |  | C5 |
| Patient | CenterId | Id du Centre |  | Identifiant du centre transmetteur de l'information |  | C6 |
| Patient | CauseOfDeath | Cause du décès | [UMLS:C0007465](ConceptualDomain#umlsc0007465) | Descriptif de la cause de décès du patient |  | C7 |
| Patient | LastNewsDate | Date de dernières nouvelles |  | Date de dernières nouvelles du patient (= date de dernière venue du patient si aucune autre information disponible) |  | C8 |
| Patient | LastNewsStatus | Etat aux dernières nouvelles |  | Indicateur de l'état du patient aux dernières nouvelles (Vivant ou décédé) |  | C9 |

## Consent

| ObjectClass | ObjectProperty | DataElementConcept | ConceptualDomain | DataElementConceptDefFR | DataElementConceptDefEN | IdDataElementConcept |
| ----------- | -------------- | ------------------ | ---------------- | ----------------------- | ----------------------- | -------------------- |
| Consent | ExpirationDate | Date de validité du consentement |  | Date limite de validité du consentement |  | C10 |
| Consent | IntrinsicAnalysisAuth | Autorisation pour analyses en constitutionnelle |  | Autorisation pour analyses en constitutionnel |  | C11 |
| Consent | SomaticAnalysisAuth | Autorisation pour analyses en somatique |  | Autorisation pour analyses en somatique |  | C12 |

## RelatedPathology

| ObjectClass | ObjectProperty | DataElementConcept | ConceptualDomain | DataElementConceptDefFR | DataElementConceptDefEN | IdDataElementConcept |
| ----------- | -------------- | ------------------ | ---------------- | ----------------------- | ----------------------- | -------------------- |
| RelatedPathology | PathologyCode | Code | [ICD-10](ConceptualDomain#icd-10) | Code international de la pathologie associée (hors autre cancer). |  | C13 |
| RelatedPathology | DiagnosisDate | Date |  | Date du diagnostic de la pathologie associée |  | C14 |
| RelatedPathology | PathologyEndDate | Date de fin |  | Date de fin de la pathologie associée (si elle existe et est connue). |  | C15 |

## CancerHistory

| ObjectClass | ObjectProperty | DataElementConcept | ConceptualDomain | DataElementConceptDefFR | DataElementConceptDefEN | IdDataElementConcept |
| ----------- | -------------- | ------------------ | ---------------- | ----------------------- | ----------------------- | -------------------- |
| CancerHistory | DiagnosisDate | Date de diagnostic |  | Date de diagnostic de l'antécédent carcinologique |  | C16 |
| CancerHistory | TopographyCode | Code Localisation | [CIM-O-3 Topo](ConceptualDomain#cim-o-3-topo) | Code international de la localisation de l'antécédent carcinologique |  | C17 |
| CancerHistory | MorphologyCode | Code Morphologie / Lésion | [CIM-O-3 Morpho](ConceptualDomain#cim-o-3-morpho) | Code international de la lésion / type histologique / morphologie de l'antécédent carcinologique |  | C18 |
| CancerHistory | Type | Type | [CancerHistoryType](ConceptualDomain#cancerhistorytype) | Type d'antécédent (Personnel ou Familial) |  | C19 |

## TumorPathologyEvent

| ObjectClass | ObjectProperty | DataElementConcept | ConceptualDomain | DataElementConceptDefFR | DataElementConceptDefEN | IdDataElementConcept |
| ----------- | -------------- | ------------------ | ---------------- | ----------------------- | ----------------------- | -------------------- |
| TumorPathologyEvent | Type | Type d'événement | [EventType](ConceptualDomain#eventtype) | Le champ 'Type' permet de décrire à la fois l'événement 'Cancer' en tant que maladie globale que les différents événements constituant cette maladie (Tumeur initiale, Récidive locale, Récidive métastatique). |  | C20 |
| TumorPathologyEvent | StartDate | Date de début de l'évènement |  | Date de début de l'événement tumoral ou de la maladie |  | C21 |
| TumorPathologyEvent | PerformanceStatus | Echelle d'autonomie / Performance status | [OMS](ConceptualDomain#oms) | Définition de l'échelle d'autonomie (échelle de Karnofsky ou OMS) |  | C22 |
| TumorPathologyEvent | G8 | Outil de dépistage G8 | [G8](ConceptualDomain#g8) | outil d'évaluation de l'état général des patients âgés ayant un cancer |  | C23 |
| TumorPathologyEvent | T | T |  | Taille de la tumeur, propagation sur le site de la tumeur primitive |  | C24 |
| TumorPathologyEvent | N | N |  | Propagation au niveau ganglionnaire |  | C25 |
| TumorPathologyEvent | M | M |  | Propagation à distance, présence de métastases |  | C26 |
| TumorPathologyEvent | TNMVersion | Version du TNM | [TNMVersion](ConceptualDomain#tnmversion) | Version de la classification TNM |  | C27 |
| TumorPathologyEvent | TNMType | Type de TNM | [TNMType](ConceptualDomain#tnmtype) | c, p, r,... |  | C28 |
| TumorPathologyEvent | HistologicalGradeType | HistologicalGradeType |  | Liste des échelles de grading histologique |  | C29 |
| TumorPathologyEvent | HistologicalGradeValue | HistologicalGradeValue |  | Valeur du grade histologique |  | C30 |
| TumorPathologyEvent | StadeType | StadeType |  | Liste des échelles de stade |  | C31 |
| TumorPathologyEvent | StadeValue | StadeValue |  | Valeur du stade |  | C32 |
| TumorPathologyEvent | DiagnosisDate | Date du diagnostic |  | Date du diagnostic de l'événement tumoral |  | C33 |
| TumorPathologyEvent | TopographyCode | Code Localisation | [CIM-O-3 Topo](ConceptualDomain#cim-o-3-topo) | Code international de la localisation de l'événement tumoral |  | C34 |
| TumorPathologyEvent | MorphologyCode | Code Morphologie / Lésion | [CIM-O-3 Morpho](ConceptualDomain#cim-o-3-morpho) | Code international de la lésion / type histologique / morphologie de l'événement tumoral |  | C35 |
| TumorPathologyEvent | Laterality | Latéralité | [Laterality](ConceptualDomain#laterality) | Latéralité de la localisation (si elle existe) |  | C36 |

## Analysis

| ObjectClass | ObjectProperty | DataElementConcept | ConceptualDomain | DataElementConceptDefFR | DataElementConceptDefEN | IdDataElementConcept |
| ----------- | -------------- | ------------------ | ---------------- | ----------------------- | ----------------------- | -------------------- |
| Analysis | Type | Type d'examen |  | Type de l'examen |  | C37 |
| Analysis | AnalysisDate | Date d'examen |  | Date de l'examen |  | C38 |

## Biomarker

| ObjectClass | ObjectProperty | DataElementConcept | ConceptualDomain | DataElementConceptDefFR | DataElementConceptDefEN | IdDataElementConcept |
| ----------- | -------------- | ------------------ | ---------------- | ----------------------- | ----------------------- | -------------------- |
| Biomarker | BiomarkerCode | Code du marqueur |  | Nom du marqueur |  | C39 |
| Biomarker | BiomarkerStatus | Statut du marqueur |  | Statut de marqueur |  | C40 |

## Treatment

| ObjectClass | ObjectProperty | DataElementConcept | ConceptualDomain | DataElementConceptDefFR | DataElementConceptDefEN | IdDataElementConcept |
| ----------- | -------------- | ------------------ | ---------------- | ----------------------- | ----------------------- | -------------------- |
| Treatment | Type | Type de traitement | [TreatmentType](ConceptualDomain#treatmenttype) | Type de traitement |  | C41 |
| Treatment | ActivityCode | Codification de l'acte | [CCAM](ConceptualDomain#ccam) | Code CCAM de l'acte |  | C42 |
| Treatment | StartDate | Date de début |  | Date de début du traitement |  | C43 |
| Treatment | EndDate | Date de fin |  | Date de fin du traitement |  | C44 |
| Treatment | ClinicalTrialContext | Clinical trial (Yes &#124; No) |  | Traitement effectué dans un contexte d'étude clinique |  | C45 |

## Treatment (Type=Surgery)

| ObjectClass | ObjectProperty | DataElementConcept | ConceptualDomain | DataElementConceptDefFR | DataElementConceptDefEN | IdDataElementConcept |
| ----------- | -------------- | ------------------ | ---------------- | ----------------------- | ----------------------- | -------------------- |
| Treatment (Type=Surgery) | ResectionQuality | Qualité de la résection (anapath) | [SurgeryResection](ConceptualDomain#surgeryresection) | Qualité de la résection (anapath) |  | C46 |
| Treatment (Type=Surgery) | Nature | Nature de la chirurgie |  | Nature de la chirurgie |  | C47 |

## AdverseEvent

| ObjectClass | ObjectProperty | DataElementConcept | ConceptualDomain | DataElementConceptDefFR | DataElementConceptDefEN | IdDataElementConcept |
| ----------- | -------------- | ------------------ | ---------------- | ----------------------- | ----------------------- | -------------------- |
| AdverseEvent | Code | Code de l'événement indésirable |  | Code international de l'événement indésirable survenu en cours de traitement (hors autre cancer). |  | C48 |
| AdverseEvent | Date | Date de l'événement indésirable |  | Date du diagnostic de l'événement indésirable |  | C49 |
| AdverseEvent | EndDate | Date de fin |  | Date de fin de l'événement indésirable (si elle est connue) |  | C50 |

## Drug

| ObjectClass | ObjectProperty | DataElementConcept | ConceptualDomain | DataElementConceptDefFR | DataElementConceptDefEN | IdDataElementConcept |
| ----------- | -------------- | ------------------ | ---------------- | ----------------------- | ----------------------- | -------------------- |
| Drug | Code | Code molécule | [ATC 5e niveau](ConceptualDomain#atc-5e-niveau) | Code de la classification thérapeutique |  | C51 |
| Drug | DrugName | Nom de la molécule | [ATC 5e niveau](ConceptualDomain#atc-5e-niveau) | Nom de la molécule |  | C52 |

## BiologicalSample

| ObjectClass | ObjectProperty | DataElementConcept | ConceptualDomain | DataElementConceptDefFR | DataElementConceptDefEN | IdDataElementConcept |
| ----------- | -------------- | ------------------ | ---------------- | ----------------------- | ----------------------- | -------------------- |
| BiologicalSample | SampleId | Id unique de l'échantillon | [MIABIS-39](ConceptualDomain#miabis-39) | Identifiant unique de l'échantillon |  | C53 |
| BiologicalSample | ParentSampleId | Identifiant unique de l'échantillon parent | [MIABIS-40](ConceptualDomain#miabis-40) | Identifiant unique de l'échantillon parent (s'il en existe un) |  | C54 |
| BiologicalSample | ParentSampleRef | Référence du prélèvement |  | Numéro de référence du prélèvement (numéro utilisé généralement à la réception d'un ensemble d'échantillons au laboratoire correspondant à un même acte de prélèvement) |  | C55 |
| BiologicalSample | CollectDate | Date du prélèvement | [MIABIS-43](ConceptualDomain#miabis-43) | Date du prélèvement |  | C56 |
| BiologicalSample | TopographyCode | Code Localisation | [CIM-O-3 Topo](ConceptualDomain#cim-o-3-topo) | Code de la localisation tumorale |  | C57 |
| BiologicalSample | SampleNature | Nature de l'échantillon | [MIABIS-41](ConceptualDomain#miabis-41) | La nature de l'échantillon |  | C58 |
| BiologicalSample | SampleOrigin | Nature du prélèvement (tumoral / sain) | [MIABIS-41](ConceptualDomain#miabis-41) | Nature du prélèvement d'origine (Sain ou Tumoral) |  | C59 |
| BiologicalSample | StorageTemperature | Mode de conservation | [MIABIS-43](ConceptualDomain#miabis-43) | Le mode de conservation |  | C60 |
| BiologicalSample | TumorCellularity | % de cellules tumorales |  | Le pourcentage de cellules tumorales quantifié dans l'échantillon |  | C61 |

# OMIC
---

## Specimen

| ObjectClass | ObjectProperty | DataElementConcept | ConceptualDomain | DataElementConceptDefFR | DataElementConceptDefEN | IdDataElementConcept |
| ----------- | -------------- | ------------------ | ---------------- | ----------------------- | ----------------------- | -------------------- |
| Specimen | SpecimenId | SpecimenId |  |  | Genetic sample or derived product identifier | O3 |

## Technology

| ObjectClass | ObjectProperty | DataElementConcept | ConceptualDomain | DataElementConceptDefFR | DataElementConceptDefEN | IdDataElementConcept |
| ----------- | -------------- | ------------------ | ---------------- | ----------------------- | ----------------------- | -------------------- |
| Technology | TechnicalProtocol | TechnicalProtocol | [OSIRIS:TechnicalProtocol](ConceptualDomain#osiristechnicalprotocol) |  | Protocol used for the experiment | O6 |
| Technology | PlatformName | PlatformName | [OSIRIS:PlatformName](ConceptualDomain#osirisplatformname) |  | Technological platform name (provider followed by the platform name) | O7 |
| Technology | PlatformAccession | PlatformAccession | [OSIRIS:PlatformAccession](ConceptualDomain#osirisplatformaccession) |  | GEO Identifier of the platform | O8 |
| Technology | DateOfExperiment | DateOfExperiment | [OSIRIS:DateOfExperiment](ConceptualDomain#osirisdateofexperiment) |  | Date when the experiment was performed | O9 |

## Panel

| ObjectClass | ObjectProperty | DataElementConcept | ConceptualDomain | DataElementConceptDefFR | DataElementConceptDefEN | IdDataElementConcept |
| ----------- | -------------- | ------------------ | ---------------- | ----------------------- | ----------------------- | -------------------- |
| Panel | PanelName | PanelName | [OSIRIS:PanelName](ConceptualDomain#osirispanelname) |  | Name of the panel targeted by the experimental analysis (provider + name) | O10 |

## AnalysisProcess

| ObjectClass | ObjectProperty | DataElementConcept | ConceptualDomain | DataElementConceptDefFR | DataElementConceptDefEN | IdDataElementConcept |
| ----------- | -------------- | ------------------ | ---------------- | ----------------------- | ----------------------- | -------------------- |
| AnalysisProcess | AnalyticPipelineCode | AnalyticPipelineCode | [OSIRIS:AnalyticPipelineCode](ConceptualDomain#osirisanalyticpipelinecode) |  | Identifier of the pipeline used into the analysis (unique in the center) | O11 |

## Experiment on specimen

| ObjectClass | ObjectProperty | DataElementConcept | ConceptualDomain | DataElementConceptDefFR | DataElementConceptDefEN | IdDataElementConcept |
| ----------- | -------------- | ------------------ | ---------------- | ----------------------- | ----------------------- | -------------------- |
| Experiment on specimen | AlgorithmicCellularity | AlgorithmicCellularity | [OSIRIS:AlgorithmicCellularity](ConceptualDomain#osirisalgorithmiccellularity) |  | Calculated percentage of tumor cells in sample | O12 |
| Experiment on specimen | AlgorithmicPloïdy | AlgorithmicPloïdy | [OSIRIS:AlgorithmicPloïdy](ConceptualDomain#osirisalgorithmicploïdy) |  | Calculated number of sets of chromosomes in a cell of the sample | O13 |

## Experiment on specimen CpyNb Quality filter

| ObjectClass | ObjectProperty | DataElementConcept | ConceptualDomain | DataElementConceptDefFR | DataElementConceptDefEN | IdDataElementConcept |
| ----------- | -------------- | ------------------ | ---------------- | ----------------------- | ----------------------- | -------------------- |
| Experiment on specimen CpyNb Quality filter | NumberOfBreakPoints | NumberOfBreakPoints | [OSIRIS:NumberOfBreakPoints](ConceptualDomain#osirisnumberofbreakpoints) |  | Calculated number of break points in genomic profile | O14 |

## Alteration in specimen

| ObjectClass | ObjectProperty | DataElementConcept | ConceptualDomain | DataElementConceptDefFR | DataElementConceptDefEN | IdDataElementConcept |
| ----------- | -------------- | ------------------ | ---------------- | ----------------------- | ----------------------- | -------------------- |
| Alteration in specimen | AlterationType | AlterationType | [OSIRIS:AlterationType](ConceptualDomain#osirisalterationtype) |  | General type of the detected genetic alteration (high level type) | O15 |

## Validation

| ObjectClass | ObjectProperty | DataElementConcept | ConceptualDomain | DataElementConceptDefFR | DataElementConceptDefEN | IdDataElementConcept |
| ----------- | -------------- | ------------------ | ---------------- | ----------------------- | ----------------------- | -------------------- |
| Validation | ValidationType | ValidationType | [OSIRIS:ValidationType](ConceptualDomain#osirisvalidationtype) |  | Type of validation of the detected alteration | O16 |
| Validation | ValidationMethod | ValidationMethod | [OSIRIS:ValidationMethod](ConceptualDomain#osirisvalidationmethod) |  | Validation method depending on the type of validation | O17 |
| Validation | ValidationStatus | ValidationStatus | [OSIRIS:ValidationStatus](ConceptualDomain#osirisvalidationstatus) |  | Validation status of the detected alteration | O18 |

## Alteration

| ObjectClass | ObjectProperty | DataElementConcept | ConceptualDomain | DataElementConceptDefFR | DataElementConceptDefEN | IdDataElementConcept |
| ----------- | -------------- | ------------------ | ---------------- | ----------------------- | ----------------------- | -------------------- |
| Alteration | Chromosome | Chromosome | [OSIRIS:Chromosome](ConceptualDomain#osirischromosome) |  | Chromosome containing the genetic finding | O19 |
| Alteration | GenomicStart | GenomicStart | [FHIR:extension-geneticsGenomicStart](ConceptualDomain#fhirextension-geneticsgenomicstart) |  | Nucleotide location for start of genomic finding on the positive (+) genomics strand, 1-based | O20 |
| Alteration | GenomicStop | GenomicStop | [FHIR:extension-geneticsGenomicStop](ConceptualDomain#fhirextension-geneticsgenomicstop) |  | Nucleotide location for end of genomic finding on the positive (+) genomic strand, 1-based | O21 |
| Alteration | GenomeBuild | GenomeBuild | [FHIR:extension-geneticsGenomeBuild](ConceptualDomain#fhirextension-geneticsgenomebuild) |  | Genome Build used for reference | O22 |
| Alteration | Cytoband | Cytoband | [OSIRIS:Cytoband](ConceptualDomain#osiriscytoband) |  | Cytogenetic location | O23 |

## Genome entity

| ObjectClass | ObjectProperty | DataElementConcept | ConceptualDomain | DataElementConceptDefFR | DataElementConceptDefEN | IdDataElementConcept |
| ----------- | -------------- | ------------------ | ---------------- | ----------------------- | ----------------------- | -------------------- |
| Genome entity | GenomeEntityType | GenomeEntityType | [OSIRIS:GenomeEntityType](ConceptualDomain#osirisgenomeentitytype) |  | Type of the genome entity. For eg: gene, mRNA, ncRNA... | O24 |
| Genome entity | GenomeEntityDatabase | GenomeEntityDatabase | [OSIRIS:GenomeEntityDatabase](ConceptualDomain#osirisgenomeentitydatabase) |  | Database of the genome entity | O25 |
| Genome entity | GenomeEntityId | GenomeEntityId | [FHIR:extension-observation-geneticsGene](ConceptualDomain#fhirextension-observation-geneticsgene) |  | Identifier of the genome entity in the genome entity database | O26 |
| Genome entity | GeneSymbol | GeneSymbol | [LOINC:48018-6](ConceptualDomain#loinc48018-6) |  | Hugo gene symbol | O27 |

## Fusion

| ObjectClass | ObjectProperty | DataElementConcept | ConceptualDomain | DataElementConceptDefFR | DataElementConceptDefEN | IdDataElementConcept |
| ----------- | -------------- | ------------------ | ---------------- | ----------------------- | ----------------------- | -------------------- |
| Fusion | FusionType | FusionType | [OSIRIS:FusionType](ConceptualDomain#osirisfusiontype) |  | Type of the fusion event. For eg: translocation, readthrough | O28 |
| Fusion | FusionTranscript | FusionTranscript | [OSIRIS:FusionTranscript](ConceptualDomain#osirisfusiontranscript) |  | Have been found from a fusion transcript ? | O29 |
| Fusion | FusionTranscriptReference | FusionTranscriptReference | [OSIRIS:FusionTranscriptReference](ConceptualDomain#osirisfusiontranscriptreference) |  | Accession number of observed fusion | O30 |
| Fusion | GeneSymbol | FusionGeneSymbol5prime | [LOINC:48018-6](ConceptualDomain#loinc48018-6) |  | Gene symbol (HUGO) of the gene involved in the fusion on 5 prime end | O31 |
| Fusion | FusionRegionName5prime | FusionRegionName5prime | [FHIR:extension-observation-geneticsDNARegionName](ConceptualDomain#fhirextension-observation-geneticsdnaregionname) |  | Human readable name for the region of interest from the 5 prime fusion partner. For eg : Exon, Intron | O32 |
| Fusion | TranscriptReferenceSequenceId | FusionTranscriptReferenceSequenceId5prime | [FHIR:extension-observation-geneticsTranscriptReferenceSequenceId](ConceptualDomain#fhirextension-observation-geneticstranscriptreferencesequenceid) |  | Reference identifier for cDNA transcript of the 5 prime fusion partner, with version, from NCBI's RefSeq or ENSEMBL. | O33 |
| Fusion | FusionStrand5prime | FusionStrand5prime | [OSIRIS:FusionStrand5prime](ConceptualDomain#osirisfusionstrand5prime) |  | Strand of the 5 prime fusion partner | O34 |
| Fusion | FusionPoint5prime | FusionPoint5prime | [OSIRIS:FusionPoint5prime](ConceptualDomain#osirisfusionpoint5prime) |  | Position of the fusion point on the 5 prime partner | O35 |
| Fusion | GeneSymbol | FusionGeneSymbol3prime | [LOINC:48018-6](ConceptualDomain#loinc48018-6) |  | Gene symbol (HUGO) of the gene involved in the fusion on 3 prime end | O36 |
| Fusion | FusionRegionName3prime | FusionRegionName3prime | [FHIR:extension-observation-geneticsDNARegionName](ConceptualDomain#fhirextension-observation-geneticsdnaregionname) |  | Human readable name for the region of interest from the 3 prime fusion partner. For eg : Exon, Intron | O37 |
| Fusion | TranscriptReferenceSequenceId | FusionTranscriptReferenceSequenceId3prime | [FHIR:extension-observation-geneticsTranscriptReferenceSequenceId](ConceptualDomain#fhirextension-observation-geneticstranscriptreferencesequenceid) |  | Reference identifier for cDNA transcript of the 3 prime fusion partner, with version, from NCBI's RefSeq or ENSEMBL. | O38 |
| Fusion | FusionStrand3prime | FusionStrand3prime | [OSIRIS:FusionStrand3prime](ConceptualDomain#osirisfusionstrand3prime) |  | Strand of the 3 prime fusion partner | O39 |
| Fusion | FusionPoint3prime | FusionPoint3prime | [OSIRIS:FusionPoint3prime](ConceptualDomain#osirisfusionpoint3prime) |  | Position of the fusion point on the 3 prime partner | O40 |
| Fusion | FusionInFrame | FusionInFrame | [OSIRIS:FusionInFrame](ConceptualDomain#osirisfusioninframe) |  | Specify whether the fusion is in frame | O41 |

## Fusion Analysis

| ObjectClass | ObjectProperty | DataElementConcept | ConceptualDomain | DataElementConceptDefFR | DataElementConceptDefEN | IdDataElementConcept |
| ----------- | -------------- | ------------------ | ---------------- | ----------------------- | ----------------------- | -------------------- |
| Fusion Analysis | FusionAnnotationReferentiel | FusionAnnotationReferentiel | [OSIRIS:FusionAnnotationReferentiel](ConceptualDomain#osirisfusionannotationreferentiel) |  | Reference database to annotate the fusion | O42 |
| Fusion Analysis | FusionAnnotationValue | FusionAnnotationValue | [OSIRIS:FusionAnnotationValue](ConceptualDomain#osirisfusionannotationvalue) |  | Annotation of the fusion | O43 |

## Fusion QualityFilter

| ObjectClass | ObjectProperty | DataElementConcept | ConceptualDomain | DataElementConceptDefFR | DataElementConceptDefEN | IdDataElementConcept |
| ----------- | -------------- | ------------------ | ---------------- | ----------------------- | ----------------------- | -------------------- |
| Fusion QualityFilter | FusionNbSpanningPair | FusionNbSpanningPair | [OSIRIS:FusionNbSpanningPair](ConceptualDomain#osirisfusionnbspanningpair) |  | Number of reads pairs spanning the fusion | O44 |
| Fusion QualityFilter | FusionNbSplitReads | FusionNbSplitReads | [OSIRIS:FusionNbSplitReads](ConceptualDomain#osirisfusionnbsplitreads) |  | Number of reads containing the fusion point | O46 |

## Segment copy number

| ObjectClass | ObjectProperty | DataElementConcept | ConceptualDomain | DataElementConceptDefFR | DataElementConceptDefEN | IdDataElementConcept |
| ----------- | -------------- | ------------------ | ---------------- | ----------------------- | ----------------------- | -------------------- |
| Segment copy number | SegmentIntensity | SegmentIntensity | [OSIRIS:SegmentIntensity](ConceptualDomain#osirissegmentintensity) |  | Intensity of the measured signal | O47 |
| Segment copy number | SegmentGenomicStatus | SegmentGenomicStatus | [OSIRIS:SegmentGenomicStatus](ConceptualDomain#osirissegmentgenomicstatus) |  | Copy number status | O49 |
| Segment copy number | CopyNumber | CopyNumber | [OSIRIS:CopyNumber](ConceptualDomain#osiriscopynumber) |  | Estimated DNA copy number | O50 |

## Segment LOH

| ObjectClass | ObjectProperty | DataElementConcept | ConceptualDomain | DataElementConceptDefFR | DataElementConceptDefEN | IdDataElementConcept |
| ----------- | -------------- | ------------------ | ---------------- | ----------------------- | ----------------------- | -------------------- |
| Segment LOH | LossOfHeterozygosity | LossOfHeterozygosity | [OSIRIS:LossOfHeterozygosity](ConceptualDomain#osirislossofheterozygosity) |  | Is the segment located in a region of loss of heterozygosity ? (can be independant from copy number information | O51 |

## Reference variant

| ObjectClass | ObjectProperty | DataElementConcept | ConceptualDomain | DataElementConceptDefFR | DataElementConceptDefEN | IdDataElementConcept |
| ----------- | -------------- | ------------------ | ---------------- | ----------------------- | ----------------------- | -------------------- |
| Reference variant | ReferenceAllele | ReferenceAllele | [FHIR:Sequence.referenceAllele](ConceptualDomain#fhirsequencereferenceallele) |  | Plus strand reference allele at this position. Include the sequence deleted for a deletion, or '-' for an insertion. | O53 |
| Reference variant | AlternativeAllele | AlternativeAllele | [FHIR:Sequence.observedAllele](ConceptualDomain#fhirsequenceobservedallele) |  | Plus strand observed alternative allele at this position. Include the sequence inserted for a insertion, or '-' for a deletion. | O54 |
| Reference variant | DNASequenceVariationType | DNASequenceVariationType | [LOINC:48019-4](ConceptualDomain#loinc48019-4) |  | Codified type of the DNA sequence variation | O55 |
| Reference variant | VariationDatabase | VariationDatabase | [OSIRIS:VariationDatabase](ConceptualDomain#osirisvariationdatabase) |  | Name of the variation database | O56 |
| Reference variant | VariationId | VariationId | [OSIRIS:VariationId](ConceptualDomain#osirisvariationid) |  | Identifier for variant in the variation database | O57 |
| Reference variant | PfamDomain | PfamDomain | [OSIRIS:PfamDomain](ConceptualDomain#osirispfamdomain) |  | Pfams domains related to alteration position | O58 |
| Reference variant | PfamId | PfamId | [OSIRIS:PfamId](ConceptualDomain#osirispfamid) |  | Identifier of Pfams domains related to alteration position | O59 |
| Reference variant | MutationPredictionAlgorithm | MutationPredictionAlgorithm | [OSIRIS:MutationPredictionAlgorithm](ConceptualDomain#osirismutationpredictionalgorithm) |  | Algorithm to predict the variation effect over the protein | O63 |
| Reference variant | MutationPredictionValue | MutationPredictionValue | [OSIRIS:MutationPredictionValue](ConceptualDomain#osirismutationpredictionvalue) |  | Prediction of the variation effect over the protein | O64 |
| Reference variant | MutationPredictionScore | MutationPredictionScore | [OSIRIS:MutationPredictionScore](ConceptualDomain#osirismutationpredictionscore) |  | Level of confidence of the prediction of the variation effect over the protein | O65 |
| Reference variant | DNARegionName | DNARegionName | [FHIR:extension-observation-geneticsDNARegionName](ConceptualDomain#fhirextension-observation-geneticsdnaregionname) |  | Human readable name for the region of interest related to the transcript (eg: exon1, intron1, UTR3') | O66 |

## Protein

| ObjectClass | ObjectProperty | DataElementConcept | ConceptualDomain | DataElementConceptDefFR | DataElementConceptDefEN | IdDataElementConcept |
| ----------- | -------------- | ------------------ | ---------------- | ----------------------- | ----------------------- | -------------------- |
| Protein | ProteinReferenceDatabase | ProteinReferenceDatabase | [OSIRIS:ProteinReferenceDatabase](ConceptualDomain#osirisproteinreferencedatabase) |  | Name of the protein reference database | O67 |
| Protein | ProteinReferenceSequenceId | ProteinReferenceSequenceId | [FHIR:extension-observation-geneticsProteinReferenceSequenceId](ConceptualDomain#fhirextension-observation-geneticsproteinreferencesequenceid) |  | Reference identifier of the protein transcript | O68 |

## Exonic variant

| ObjectClass | ObjectProperty | DataElementConcept | ConceptualDomain | DataElementConceptDefFR | DataElementConceptDefEN | IdDataElementConcept |
| ----------- | -------------- | ------------------ | ---------------- | ----------------------- | ----------------------- | -------------------- |
| Exonic variant | TranscriptReferenceDatabase | TranscriptReferenceDatabase | [OSIRIS:TranscriptReferenceDatabase](ConceptualDomain#osiristranscriptreferencedatabase) |  | Name of the sequence reference database | O69 |
| Exonic variant | TranscriptReferenceSequenceId | TranscriptReferenceSequenceId | [FHIR:extension-observation-geneticsTranscriptReferenceSequenceId](ConceptualDomain#fhirextension-observation-geneticstranscriptreferencesequenceid) |  | Reference identifier of the transcript | O70 |
| Exonic variant | DNASequenceVariation | DNASequenceVariation | [FHIR:extension-observation-geneticsDNASequenceVariation](ConceptualDomain#fhirextension-observation-geneticsdnasequencevariation) |  | HGVS nomenclature on the chosen transcript | O71 |
| Exonic variant | AminoAcidChange | AminoAcidChange | [FHIR:extension-observation-geneticsAminoAcidChange](ConceptualDomain#fhirextension-observation-geneticsaminoacidchange) |  | HGVS nomenclature on the chosen protein transcript | O72 |
| Exonic variant | GenomicSequenceVariation | GenomicSequenceVariation | [OSIRIS:GenomicSequenceVariation](ConceptualDomain#osirisgenomicsequencevariation) |  | HGVS nomenclature on the given GenomeReferenceSequenceId. | O73 |
| Exonic variant | RNASequenceVariation | RNASequenceVariation | [OSIRIS:RNASequenceVariation](ConceptualDomain#osirisrnasequencevariation) |  | HGVS nomenclature on the given TranscriptReferenceSequenceId and experimentely observed on RNA. | O74 |
| Exonic variant | AminoAcidChangeType | AminoAcidChangeType | [OSIRIS:AminoAcidChangeType](ConceptualDomain#osirisaminoacidchangetype) |  | HGVS nomenclature of changes at protein-level | O75 |

## Variant in specimen

| ObjectClass | ObjectProperty | DataElementConcept | ConceptualDomain | DataElementConceptDefFR | DataElementConceptDefEN | IdDataElementConcept |
| ----------- | -------------- | ------------------ | ---------------- | ----------------------- | ----------------------- | -------------------- |
| Variant in specimen | PositionCoverage | PositionCoverage | [OSIRIS:PositionCoverage](ConceptualDomain#osirispositioncoverage) |  | Total coverage at the variant position observed in the specimen | O76 |
| Variant in specimen | VariantCoverage | VariantCoverage | [OSIRIS:VariantCoverage](ConceptualDomain#osirisvariantcoverage) |  | Coverage of the alternative allele at the variant position observed in the specimen | O77 |
| Variant in specimen | StrandBias | StrandBias | [OSIRIS:StrandBias](ConceptualDomain#osirisstrandbias) |  | Indication of the existence of strand bias at the variant position | O78 |
| Variant in specimen | GenomicSourceClass | GenomicSourceClass | [LOINC:LL378-1](ConceptualDomain#loincll378-1) |  | Genomic class of the variant (eg: germline, somatic, and prenatal) | O79 |
| Variant in specimen | AllelicState | AllelicState | [LOINC:LL381-5](ConceptualDomain#loincll381-5) |  | Level of allelic occurrence of a DNA Sequence Variation | O80 |
| Variant in specimen | MolecularTumorBoardConclusion | MolecularTumorBoardConclusion | [ACMG](ConceptualDomain#acmg) |  | Conclusion of the biologist on the pathogenicity of the variant before the Molecular Tumor Board | O81 |
| Variant in specimen | ClinicalTumorBoardConclusion | ClinicalTumorBoardConclusion | [OBI](ConceptualDomain#obi) |  | Conclusion of the clinicians wether the variant is actionable or not during the Molecular Tumor Board | O82 |
| Variant in specimen | ProposedForOrientation | ProposedForOrientation | [OBI](ConceptualDomain#obi) |  | Is the ClinicalTumorBoardConclusion used to orient the treatment decision ? | O83 |

## Gene expression

| ObjectClass | ObjectProperty | DataElementConcept | ConceptualDomain | DataElementConceptDefFR | DataElementConceptDefEN | IdDataElementConcept |
| ----------- | -------------- | ------------------ | ---------------- | ----------------------- | ----------------------- | -------------------- |
| Gene expression | ExpressionDataType | ExpressionDataType | [OSIRIS:ExpressionDataType](ConceptualDomain#osirisexpressiondatatype) |  | Type of the expression value corresponding to the level of data processing | O84 |
| Gene expression | ExpressionValue | ExpressionValue | [OSIRIS:ExpressionValue](ConceptualDomain#osirisexpressionvalue) |  | Numerical value for expression | O85 |
| Gene expression | ExpressionPvalue | ExpressionPvalue | [OSIRIS:ExpressionPvalueAdjustmentMethod](ConceptualDomain#osirisexpressionpvalueadjustmentmethod) |  | p-value of the dataset comparison through a statistical method | O86 |
| Gene expression | ExpressionPvalueAdjustmentMethod | ExpressionPvalueAdjustmentMethod | [OSIRIS:ExpressionPvalueAdjustmentMethod](ConceptualDomain#osirisexpressionpvalueadjustmentmethod) |  | Method used to adjust the nominal value of the p-value when multiple tests are performed in parallel | O87 |
