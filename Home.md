# OSIRIS Data Elements Concepts

## Patient

| Property                                     | Definition EN                                                                                                        |
|:---------------------------------------------|:---------------------------------------------------------------------------------------------------------------------|
| [Id](wiki/)                                  | Patient ID in the center providing the information                                                                   |
| [Gender](wiki/FHIR:AdministrativeGender)     | Gender of the patient                                                                                                |
| [Ethnicity](wiki/FHIR:Race)                  | Ethnicity of the patient                                                                                             |
| [BirthDate](wiki/)                           | Date of birth of the patient                                                                                         |
| [DeathDate](wiki/)                           | Date of death of the patient                                                                                         |
| [ProviderCenterId](wiki/)                    | Center ID of the center providing the information                                                                    |
| [OriginCenterId](wiki/)                      | Center ID of the center of origin of the patient                                                                     |
| [CauseOfDeath](wiki/UMLS:C0007465)           | Description of the cause of death of the patient                                                                     |
| [LastNewsDate](wiki/)                        | Date of last news (= date of last patient visit if there is no other information available) (day is set to the 15th) |
| [LastNewsStatus](wiki/OSIRIS:LastNewsStatus) | Indicator of the patient's last known vital status (alive or deceased)                                               |

## Consent

| Property                              | Definition EN                |
|:--------------------------------------|:-----------------------------|
| [Date](wiki/)                         | Date of consent signature    |
| [GeneticAnalysisAuthorization](wiki/) | Consent for genetic analysis |

## RelatedPathology

| Property                    | Definition EN                                                                 |
|:----------------------------|:------------------------------------------------------------------------------|
| [PathologyCode](wiki/ICD10) | International code for the related disease (other than cancer). 3 characters. |
| [DiagnosisDate](wiki/)      | Date of diagnosis for the related disease.                                    |
| [PathologyEndDate](wiki/)   | Date of the end of the related disease (if occuring and known)                |

## FamilyCancerHistory

| Property                                              | Definition EN                                                         |
|:------------------------------------------------------|:----------------------------------------------------------------------|
| [TopographyCode](wiki/ICDO3:Topography)               | International code for the localization of the oncologic primary site |
| [Parentage](wiki/OSIRIS:FamilyCancerHistoryParentage) | Family relationship                                                   |

## TumorPathologyEvent

| Property                                                     | Definition EN                                                                                                                                                                             |
|:-------------------------------------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Type](wiki/OSIRIS:EventType)                                | The field "Type" allows to describe the "Cancer" event as a global disease, as well as the various events constituting this disease (primary tumor, local relapse, metastatic relapse...) |
| [StartDate](wiki/)                                           | Date of start of cancer event or disease                                                                                                                                                  |
| [EndDate](wiki/)                                             | Date of end of cancer event or disease                                                                                                                                                    |
| [PerformanceStatus](wiki/OMS:PerformanceStatus)              | Definition of the autonomy scale (Karnofsky scale or OMS)                                                                                                                                 |
| [G8](wiki/)                                                  | Tool for the evaluation of the general condition of the patient                                                                                                                           |
| [HistologicalGradeType](wiki/OSIRIS:HistologicalGradeType)   | List of histological grading scales                                                                                                                                                       |
| [HistologicalGradeValue](wiki/OSIRIS:HistologicalGradeValue) | Value of histological grade                                                                                                                                                               |
| [StadeType](wiki/OSIRIS:StadeType)                           | List of stage scales                                                                                                                                                                      |
| [StadeValue](wiki/OSIRIS:StadeValue)                         | Stage value                                                                                                                                                                               |
| [DiagnosisDate](wiki/)                                       | Date of diagnosis of the tumor event                                                                                                                                                      |
| [TopographyCode](wiki/ICDO3:Topography)                      | Localisation of the primary tumor                                                                                                                                                         |
| [MorphologyCode](wiki/ICDO3:Morphology)                      | Code international de la lésion / type histologique / morphologie de l'événement tumoral                                                                                                  |
| [Laterality](wiki/OSIRIS:Laterality)                         | Laterality of location (if it exists)                                                                                                                                                     |

## TNM

| Property                             | Definition EN                                                |
|:-------------------------------------|:-------------------------------------------------------------|
| [T](wiki/OSIRIS:T_TNM)               | Size of the tumor, propagation the site of the primary tumor |
| [N](wiki/OSIRIS:N_TNM)               | Propagation at the ganglion level                            |
| [M](wiki/OSIRIS:M_TNM)               | Remote propagation, presence of metastases                   |
| [TNMVersion](wiki/OSIRIS:TNMVersion) | TNM classification version                                   |
| [TNMType](wiki/OSIRIS:TNMType)       | c, p, r,...                                                  |

## Analysis

| Property                         | Definition EN    |
|:---------------------------------|:-----------------|
| [Code](wiki/)                    | Code of analysis |
| [Type](wiki/OSIRIS:AnalysisType) | Type of analysis |
| [Date](wiki/)                    | Date of analysis |

## ResponseEvaluation

| Property                     | Definition EN                            |
|:-----------------------------|:-----------------------------------------|
| [Date](wiki/)                | Date of assessment of treatment response |
| [Status](wiki/OSIRIS:RECIST) | Assessment of treatment response         |

## Biomarker

| Property                          | Definition EN   |
|:----------------------------------|:----------------|
| [Code](wiki/OSIRIS:BiomarkerCode) | Biomarker name  |
| [Value](wiki/)                    | Biomarker value |
| [Unit](wiki/)                     | Biomarker unit  |

## Treatment

| Property                                                       | Definition EN                                   |
|:---------------------------------------------------------------|:------------------------------------------------|
| [Type](wiki/OSIRIS:TreatmentType)                              | Type of treatment                               |
| [LineNumber](wiki/)                                            | Line of treatment                               |
| [ActivityCode](wiki/CCAM)                                      | CCAM code of the medical act                    |
| [StartDate](wiki/)                                             | Date of treatment start                         |
| [EndDate](wiki/)                                               | Date of treatment end                           |
| [ClinicalTrialContext](wiki/)                                  | Treatment performed in a clinical study setting |
| [ClinicalTrialName](wiki/)                                     | Name of the clinical study                      |
| [ClinicalTrialId](wiki/)                                       | NCT identifier of the clinical study            |
| [SurgeryResectionQuality](wiki/OSIRIS:SurgeryResectionQuality) | Quality of resection (anapath)                  |
| [SurgeryNature](wiki/)                                         | Nature of the surgery                           |

## AdverseEvent

| Property                       | Definition EN                                                                                                          |
|:-------------------------------|:-----------------------------------------------------------------------------------------------------------------------|
| [Code](wiki/MedDRA_CTCAE-v5.0) | International code of the adverse event occurring during treatment (excluding other cancer), only the first 4 letters. |
| [Date](wiki/)                  | Date of the diagnosis of the adverse event                                                                             |
| [EndDate](wiki/)               | End date of the adverse event (if known)                                                                               |
| [Grade](wiki/)                 | Grade of the adverse event                                                                                             |

## Drug

| Property         | Definition EN                                           |
|:-----------------|:--------------------------------------------------------|
| [Code](wiki/ATC) | Therapeutic classification code (5th level if possible) |
| [Name](wiki/)    | Name of the molecule                                    |

## BiologicalSample

| Property                                             | Definition EN                                                            |
|:-----------------------------------------------------|:-------------------------------------------------------------------------|
| [SampleExternalAccession](wiki/)                     | Unique identifier of the sample                                          |
| [Parent Sample External Accession](wiki/)            | Unique identifier of the parent sample (if there is one, example histo#) |
| [CollectDate](wiki/)                                 | Date of sampling                                                         |
| [TopographyCode](wiki/ICDO3:Topography)              | Code of tumor localization                                               |
| [Nature](wiki/OSIRIS:SampleNature)                   | Nature of the sample                                                     |
| [Origin](wiki/OSIRIS:SampleOrigin)                   | Nature of the original sample (Healthy or Tumoral)                       |
| [StorageTemperature](wiki/OSIRIS:StorageTemperature) | Mode of preservation                                                     |
| [TumorCellularity](wiki/)                            | Percentage of tumor cells quantified in the sample                       |

## Technology

| Property                                           | Definition EN                                                        |
|:---------------------------------------------------|:---------------------------------------------------------------------|
| [TechnicalProtocol](wiki/OSIRIS:TechnicalProtocol) | Protocol used for the experiment                                     |
| [PlatformName](wiki/OSIRIS:PlatformName)           | Technological platform name (provider followed by the platform name) |
| [PlatformAccession](wiki/)                         | GEO Identifier of the platform                                       |
| [DateOfExperiment](wiki/)                          | Date when the experiment was performed                               |

## Panel

| Property                      | Definition EN                                                                                 |
|:------------------------------|:----------------------------------------------------------------------------------------------|
| [Name](wiki/OSIRIS:PanelName) | Name of the panel targeted by the experimental analysis (provider followed by the panel name) |

## AnalysisProcess

| Property                      | Definition EN                                                            |
|:------------------------------|:-------------------------------------------------------------------------|
| [AnalyticPipelineCode](wiki/) | Identifier of the pipeline used into the analysis (unique in the center) |

## OmicAnalysis

| Property                                           | Definition EN                                                    |
|:---------------------------------------------------|:-----------------------------------------------------------------|
| [AlgorithmicCellularity](wiki/)                    | Calculated percentage of tumor cells in sample                   |
| [AlgorithmicPloidy](wiki/OSIRIS:AlgorithmicPloidy) | Calculated number of sets of chromosomes in a cell of the sample |
| [NumberOfBreakPoints](wiki/)                       | Calculated number of break points in genomic profile             |

## AlterationOnSample

| Property                                                      | Definition EN                                                                                         |
|:--------------------------------------------------------------|:------------------------------------------------------------------------------------------------------|
| [AlterationType](wiki/OSIRIS:AlterationType)                  | General type of the detected genetic alteration (high level type)                                     |
| [Pathogenicity](wiki/OSIRIS:AlterationOnSample_Pathogenicity) | Conclusion of the biologist on the pathogenicity of the variant before the Molecular Tumor Board      |
| [Actionability](wiki/OSIRIS:AlterationOnSample_Actionability) | Conclusion of the clinicians wether the variant is actionable or not during the Molecular Tumor Board |
| [ProposedForOrientation](wiki/)                               | Is the ClinicalTumorBoardConclusion used to orient the treatment decision ?                           |

## Validation

| Property                               | Definition EN                                         |
|:---------------------------------------|:------------------------------------------------------|
| [Type](wiki/OSIRIS:ValidationType)     | Type of validation of the detected alteration         |
| [Method](wiki/)                        | Validation method depending on the type of validation |
| [Status](wiki/OSIRIS:ValidationStatus) | Validation status of the detected alteration          |

## Alteration

| Property                             | Definition EN                                                                                 |
|:-------------------------------------|:----------------------------------------------------------------------------------------------|
| [Chromosome](wiki/OSIRIS:Chromosome) | Chromosome containing the genetic finding                                                     |
| [GenomicStart](wiki/)                | Nucleotide location for start of genomic finding on the positive (+) genomics strand, 1-based |
| [GenomicStop](wiki/)                 | Nucleotide location for end of genomic finding on the positive (+) genomic strand, 1-based    |
| [GenomeBuild](wiki/FHIR:Sequence)    | Genome Build used for reference                                                               |
| [Cytoband](wiki/)                    | Cytogenetic location                                                                          |

## GenomeEntity

| Property                                     | Definition EN                                                 |
|:---------------------------------------------|:--------------------------------------------------------------|
| [Type](wiki/OSIRIS:GenomeEntityType)         | Type of the genome entity. For eg: gene, mRNA, ncRNA...       |
| [Database](wiki/OSIRIS:GenomeEntityDatabase) | Database of the genome entity                                 |
| [Id](wiki/)                                  | Identifier of the genome entity in the genome entity database |
| [Symbol](wiki/)                              | Hugo gene symbol                                              |

## Fusion

| Property                       | Definition EN                                                |
|:-------------------------------|:-------------------------------------------------------------|
| [Type](wiki/OSIRIS:FusionType) | Type of the fusion event. For eg: translocation, readthrough |
| [Point5prime](wiki/)           | Position of the fusion point on the 5 prime partner          |
| [Point3prime](wiki/)           | Position of the fusion point on the 3 prime partner          |
| [InFrame](wiki/)               | Specify whether the fusion is in frame                       |
| [NbSpanningPair](wiki/)        | Number of reads pairs spanning the fusion                    |
| [NbSplitReads](wiki/)          | Number of reads containing the fusion point                  |

## CNV

| Property                                                 | Definition EN                                                                                                   |
|:---------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------|
| [SegmentIntensity](wiki/)                                | Intensity of the measured signal                                                                                |
| [SegmentGenomicStatus](wiki/OSIRIS:SegmentGenomicStatus) | Copy number status                                                                                              |
| [CopyNumber](wiki/)                                      | Estimated DNA copy number                                                                                       |
| [LOH](wiki/)                                             | Is the segment located in a region of loss of heterozygosity ? (can be independant from copy number information |

## Variant

| Property                                       | Definition EN                                                                                                                   |
|:-----------------------------------------------|:--------------------------------------------------------------------------------------------------------------------------------|
| [ReferenceAllele](wiki/)                       | Plus strand reference allele at this position. Include the sequence deleted for a deletion, or '-' for an insertion.            |
| [AlternativeAllele](wiki/)                     | Plus strand observed alternative allele at this position. Include the sequence inserted for a insertion, or '-' for a deletion. |
| [DNASequenceVariationType](wiki/LOINC:48019-4) | Codified type of the DNA sequence variation                                                                                     |

## Annotation

| Property                                                               | Definition EN                                                                                        |
|:-----------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------|
| [ReferenceType](wiki/OSIRIS:Annotation_ReferenceType)                  |                                                                                                      |
| [ReferenceDatabase](wiki/OSIRIS:Annotation_ReferenceDatabase)          |                                                                                                      |
| [ReferenceValue](wiki/)                                                |                                                                                                      |
| [PfamDomain](wiki/)                                                    | Pfams domains related to alteration position                                                         |
| [PfamId](wiki/)                                                        | Identifier of Pfams domains related to alteration position                                           |
| [MutationPredictionAlgorithm](wiki/OSIRIS:MutationPredictionAlgorithm) | Algorithm to predict the variation effect over the protein                                           |
| [MutationPredictionValue](wiki/)                                       | Prediction of the variation effect over the protein                                                  |
| [MutationPredictionScore](wiki/)                                       | Level of confidence of the prediction of the variation effect over the protein                       |
| [DNARegionName](wiki/)                                                 | Human readable name for the region of interest related to the transcript (eg: exon1, intron1, UTR3') |
| [DNASequenceVariation](wiki/)                                          | HGVS nomenclature on the chosen transcript                                                           |
| [AminoAcidChange](wiki/)                                               | HGVS nomenclature on the chosen protein transcript                                                   |
| [GenomicSequenceVariation](wiki/)                                      | HGVS nomenclature on the given GenomeReferenceSequenceId.                                            |
| [RNASequenceVariation](wiki/)                                          | HGVS nomenclature on the given TranscriptReferenceSequenceId and experimentely observed on RNA.      |
| [AminoAcidChangeType](wiki/OSIRIS:AminoAcidChangeType)                 | HGVS nomenclature of changes at protein-level                                                        |
| [FusionPrimeEnd](wiki/OSIRIS:Annotation_FusionPrimeEnd)                | Prime end of the fusion partner                                                                      |
| [Strand](wiki/OSIRIS:Strand)                                           | Strand                                                                                               |
| [Symbol](wiki/LOINC:48018-6)                                           | Gene symbol (HUGO) of the gene                                                                       |

## VariantInSample

| Property                                 | Definition EN                                                                               |
|:-----------------------------------------|:--------------------------------------------------------------------------------------------|
| [PositionReadDepth](wiki/)               | Total sequencing depth at the variant position observed in the specimen                     |
| [VariantReadDepth](wiki/)                | Sequencing depth of the alternative allele at the variant position observed in the specimen |
| [StrandBias](wiki/)                      | Indication of the existence of strand bias at the variant position                          |
| [GenomicSourceClass](wiki/LOINC:LL378-1) | Genomic class of the variant (eg: germline, somatic, and prenatal)                          |
| [AllelicState](wiki/LOINC:LL381-5)       | Level of allelic occurrence of a DNA Sequence Variation                                     |

## GeneExpression

| Property                                   | Definition EN                                                              |
|:-------------------------------------------|:---------------------------------------------------------------------------|
| [DataType](wiki/OSIRIS:ExpressionDataType) | Type of the expression value corresponding to the level of data processing |
| [Value](wiki/)                             | Numerical value for expression                                             |
