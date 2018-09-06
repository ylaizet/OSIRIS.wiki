# OSIRIS Data Elements Concepts

## Patient

| Property                                | Definition EN                                                                                                        |
|:----------------------------------------|:---------------------------------------------------------------------------------------------------------------------|
| [Id]()                                  | Patient ID in the center providing the information                                                                   |
| [Gender](fhir:administrativegender)     | Gender of the patient                                                                                                |
| [Ethnicity](fhir:race)                  | Ethnicity of the patient                                                                                             |
| [BirthDate]()                           | Date of birth of the patient                                                                                         |
| [DeathDate]()                           | Date of death of the patient                                                                                         |
| [ProviderCenterId]()                    | Center ID of the center providing the information                                                                    |
| [OriginCenterId]()                      | Center ID of the center of origin of the patient                                                                     |
| [CauseOfDeath](umls:c0007465)           | Description of the cause of death of the patient                                                                     |
| [LastNewsDate]()                        | Date of last news (= date of last patient visit if there is no other information available) (day is set to the 15th) |
| [LastNewsStatus](osiris:lastnewsstatus) | Indicator of the patient's last known vital status (alive or deceased)                                               |

## Consent

| Property                         | Definition EN                |
|:---------------------------------|:-----------------------------|
| [Date]()                         | Date of consent signature    |
| [GeneticAnalysisAuthorization]() | Consent for genetic analysis |

## RelatedPathology

| Property               | Definition EN                                                                 |
|:-----------------------|:------------------------------------------------------------------------------|
| [PathologyCode](icd10) | International code for the related disease (other than cancer). 3 characters. |
| [DiagnosisDate]()      | Date of diagnosis for the related disease.                                    |
| [PathologyEndDate]()   | Date of the end of the related disease (if occuring and known)                |

## FamilyCancerHistory

| Property                                         | Definition EN                                                         |
|:-------------------------------------------------|:----------------------------------------------------------------------|
| [TopographyCode](icdo3:topography)               | International code for the localization of the oncologic primary site |
| [Parentage](osiris:familycancerhistoryparentage) | Family relationship                                                   |

## TumorPathologyEvent

| Property                                                | Definition EN                                                                                                                                                                             |
|:--------------------------------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Type](osiris:eventtype)                                | The field "Type" allows to describe the "Cancer" event as a global disease, as well as the various events constituting this disease (primary tumor, local relapse, metastatic relapse...) |
| [StartDate]()                                           | Date of start of cancer event or disease                                                                                                                                                  |
| [EndDate]()                                             | Date of end of cancer event or disease                                                                                                                                                    |
| [PerformanceStatus](oms:performancestatus)              | Definition of the autonomy scale (Karnofsky scale or OMS)                                                                                                                                 |
| [G8]()                                                  | Tool for the evaluation of the general condition of the patient                                                                                                                           |
| [HistologicalGradeType](osiris:histologicalgradetype)   | List of histological grading scales                                                                                                                                                       |
| [HistologicalGradeValue](osiris:histologicalgradevalue) | Value of histological grade                                                                                                                                                               |
| [StadeType](osiris:stadetype)                           | List of stage scales                                                                                                                                                                      |
| [StadeValue](osiris:stadevalue)                         | Stage value                                                                                                                                                                               |
| [DiagnosisDate]()                                       | Date of diagnosis of the tumor event                                                                                                                                                      |
| [TopographyCode](icdo3:topography)                      | Localisation of the primary tumor                                                                                                                                                         |
| [MorphologyCode](icdo3:morphology)                      | Code international de la lésion / type histologique / morphologie de l'événement tumoral                                                                                                  |
| [Laterality](osiris:laterality)                         | Laterality of location (if it exists)                                                                                                                                                     |

## TNM

| Property                        | Definition EN                                                |
|:--------------------------------|:-------------------------------------------------------------|
| [T](osiris:t_tnm)               | Size of the tumor, propagation the site of the primary tumor |
| [N](osiris:n_tnm)               | Propagation at the ganglion level                            |
| [M](osiris:m_tnm)               | Remote propagation, presence of metastases                   |
| [TNMVersion](osiris:tnmversion) | TNM classification version                                   |
| [TNMType](osiris:tnmtype)       | c, p, r,...                                                  |

## Analysis

| Property                    | Definition EN    |
|:----------------------------|:-----------------|
| [Code]()                    | Code of analysis |
| [Type](osiris:analysistype) | Type of analysis |
| [Date]()                    | Date of analysis |

## ResponseEvaluation

| Property                | Definition EN                            |
|:------------------------|:-----------------------------------------|
| [Date]()                | Date of assessment of treatment response |
| [Status](osiris:recist) | Assessment of treatment response         |

## Biomarker

| Property                     | Definition EN   |
|:-----------------------------|:----------------|
| [Code](osiris:biomarkercode) | Biomarker name  |
| [Value]()                    | Biomarker value |
| [Unit]()                     | Biomarker unit  |

## Treatment

| Property                                                  | Definition EN                                   |
|:----------------------------------------------------------|:------------------------------------------------|
| [Type](osiris:treatmenttype)                              | Type of treatment                               |
| [LineNumber]()                                            | Line of treatment                               |
| [ActivityCode](ccam)                                      | CCAM code of the medical act                    |
| [StartDate]()                                             | Date of treatment start                         |
| [EndDate]()                                               | Date of treatment end                           |
| [ClinicalTrialContext]()                                  | Treatment performed in a clinical study setting |
| [ClinicalTrialName]()                                     | Name of the clinical study                      |
| [ClinicalTrialId]()                                       | NCT identifier of the clinical study            |
| [SurgeryResectionQuality](osiris:surgeryresectionquality) | Quality of resection (anapath)                  |
| [SurgeryNature]()                                         | Nature of the surgery                           |

## AdverseEvent

| Property                  | Definition EN                                                                                                          |
|:--------------------------|:-----------------------------------------------------------------------------------------------------------------------|
| [Code](meddra_ctcae-v5.0) | International code of the adverse event occurring during treatment (excluding other cancer), only the first 4 letters. |
| [Date]()                  | Date of the diagnosis of the adverse event                                                                             |
| [EndDate]()               | End date of the adverse event (if known)                                                                               |
| [Grade]()                 | Grade of the adverse event                                                                                             |

## Drug

| Property    | Definition EN                                           |
|:------------|:--------------------------------------------------------|
| [Code](atc) | Therapeutic classification code (5th level if possible) |
| [Name]()    | Name of the molecule                                    |

## BiologicalSample

| Property                                        | Definition EN                                                            |
|:------------------------------------------------|:-------------------------------------------------------------------------|
| [SampleExternalAccession]()                     | Unique identifier of the sample                                          |
| [Parent Sample External Accession]()            | Unique identifier of the parent sample (if there is one, example histo#) |
| [CollectDate]()                                 | Date of sampling                                                         |
| [TopographyCode](icdo3:topography)              | Code of tumor localization                                               |
| [Nature](osiris:samplenature)                   | Nature of the sample                                                     |
| [Origin](osiris:sampleorigin)                   | Nature of the original sample (Healthy or Tumoral)                       |
| [StorageTemperature](osiris:storagetemperature) | Mode of preservation                                                     |
| [TumorCellularity]()                            | Percentage of tumor cells quantified in the sample                       |

## Technology

| Property                                      | Definition EN                                                        |
|:----------------------------------------------|:---------------------------------------------------------------------|
| [TechnicalProtocol](osiris:technicalprotocol) | Protocol used for the experiment                                     |
| [PlatformName](osiris:platformname)           | Technological platform name (provider followed by the platform name) |
| [PlatformAccession]()                         | GEO Identifier of the platform                                       |
| [DateOfExperiment]()                          | Date when the experiment was performed                               |

## Panel

| Property                 | Definition EN                                                                                 |
|:-------------------------|:----------------------------------------------------------------------------------------------|
| [Name](osiris:panelname) | Name of the panel targeted by the experimental analysis (provider followed by the panel name) |

## AnalysisProcess

| Property                 | Definition EN                                                            |
|:-------------------------|:-------------------------------------------------------------------------|
| [AnalyticPipelineCode]() | Identifier of the pipeline used into the analysis (unique in the center) |

## OmicAnalysis

| Property                                      | Definition EN                                                    |
|:----------------------------------------------|:-----------------------------------------------------------------|
| [AlgorithmicCellularity]()                    | Calculated percentage of tumor cells in sample                   |
| [AlgorithmicPloidy](osiris:algorithmicploidy) | Calculated number of sets of chromosomes in a cell of the sample |
| [NumberOfBreakPoints]()                       | Calculated number of break points in genomic profile             |

## AlterationOnSample

| Property                                                 | Definition EN                                                                                         |
|:---------------------------------------------------------|:------------------------------------------------------------------------------------------------------|
| [AlterationType](osiris:alterationtype)                  | General type of the detected genetic alteration (high level type)                                     |
| [Pathogenicity](osiris:alterationonsample_pathogenicity) | Conclusion of the biologist on the pathogenicity of the variant before the Molecular Tumor Board      |
| [Actionability](osiris:alterationonsample_actionability) | Conclusion of the clinicians wether the variant is actionable or not during the Molecular Tumor Board |
| [ProposedForOrientation]()                               | Is the ClinicalTumorBoardConclusion used to orient the treatment decision ?                           |

## Validation

| Property                          | Definition EN                                         |
|:----------------------------------|:------------------------------------------------------|
| [Type](osiris:validationtype)     | Type of validation of the detected alteration         |
| [Method]()                        | Validation method depending on the type of validation |
| [Status](osiris:validationstatus) | Validation status of the detected alteration          |

## Alteration

| Property                        | Definition EN                                                                                 |
|:--------------------------------|:----------------------------------------------------------------------------------------------|
| [Chromosome](osiris:chromosome) | Chromosome containing the genetic finding                                                     |
| [GenomicStart]()                | Nucleotide location for start of genomic finding on the positive (+) genomics strand, 1-based |
| [GenomicStop]()                 | Nucleotide location for end of genomic finding on the positive (+) genomic strand, 1-based    |
| [GenomeBuild](fhir:sequence)    | Genome Build used for reference                                                               |
| [Cytoband]()                    | Cytogenetic location                                                                          |

## GenomeEntity

| Property                                | Definition EN                                                 |
|:----------------------------------------|:--------------------------------------------------------------|
| [Type](osiris:genomeentitytype)         | Type of the genome entity. For eg: gene, mRNA, ncRNA...       |
| [Database](osiris:genomeentitydatabase) | Database of the genome entity                                 |
| [Id]()                                  | Identifier of the genome entity in the genome entity database |
| [Symbol]()                              | Hugo gene symbol                                              |

## Fusion

| Property                  | Definition EN                                                |
|:--------------------------|:-------------------------------------------------------------|
| [Type](osiris:fusiontype) | Type of the fusion event. For eg: translocation, readthrough |
| [Point5prime]()           | Position of the fusion point on the 5 prime partner          |
| [Point3prime]()           | Position of the fusion point on the 3 prime partner          |
| [InFrame]()               | Specify whether the fusion is in frame                       |
| [NbSpanningPair]()        | Number of reads pairs spanning the fusion                    |
| [NbSplitReads]()          | Number of reads containing the fusion point                  |

## CNV

| Property                                            | Definition EN                                                                                                   |
|:----------------------------------------------------|:----------------------------------------------------------------------------------------------------------------|
| [SegmentIntensity]()                                | Intensity of the measured signal                                                                                |
| [SegmentGenomicStatus](osiris:segmentgenomicstatus) | Copy number status                                                                                              |
| [CopyNumber]()                                      | Estimated DNA copy number                                                                                       |
| [LOH]()                                             | Is the segment located in a region of loss of heterozygosity ? (can be independant from copy number information |

## Variant

| Property                                  | Definition EN                                                                                                                   |
|:------------------------------------------|:--------------------------------------------------------------------------------------------------------------------------------|
| [ReferenceAllele]()                       | Plus strand reference allele at this position. Include the sequence deleted for a deletion, or '-' for an insertion.            |
| [AlternativeAllele]()                     | Plus strand observed alternative allele at this position. Include the sequence inserted for a insertion, or '-' for a deletion. |
| [DNASequenceVariationType](loinc:48019-4) | Codified type of the DNA sequence variation                                                                                     |

## Annotation

| Property                                                          | Definition EN                                                                                        |
|:------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------|
| [ReferenceType](osiris:annotation_referencetype)                  |                                                                                                      |
| [ReferenceDatabase](osiris:annotation_referencedatabase)          |                                                                                                      |
| [ReferenceValue]()                                                |                                                                                                      |
| [PfamDomain]()                                                    | Pfams domains related to alteration position                                                         |
| [PfamId]()                                                        | Identifier of Pfams domains related to alteration position                                           |
| [MutationPredictionAlgorithm](osiris:mutationpredictionalgorithm) | Algorithm to predict the variation effect over the protein                                           |
| [MutationPredictionValue]()                                       | Prediction of the variation effect over the protein                                                  |
| [MutationPredictionScore]()                                       | Level of confidence of the prediction of the variation effect over the protein                       |
| [DNARegionName]()                                                 | Human readable name for the region of interest related to the transcript (eg: exon1, intron1, UTR3') |
| [DNASequenceVariation]()                                          | HGVS nomenclature on the chosen transcript                                                           |
| [AminoAcidChange]()                                               | HGVS nomenclature on the chosen protein transcript                                                   |
| [GenomicSequenceVariation]()                                      | HGVS nomenclature on the given GenomeReferenceSequenceId.                                            |
| [RNASequenceVariation]()                                          | HGVS nomenclature on the given TranscriptReferenceSequenceId and experimentely observed on RNA.      |
| [AminoAcidChangeType](osiris:aminoacidchangetype)                 | HGVS nomenclature of changes at protein-level                                                        |
| [FusionPrimeEnd](osiris:annotation_fusionprimeend)                | Prime end of the fusion partner                                                                      |
| [Strand](osiris:strand)                                           | Strand                                                                                               |
| [Symbol](loinc:48018-6)                                           | Gene symbol (HUGO) of the gene                                                                       |

## VariantInSample

| Property                            | Definition EN                                                                               |
|:------------------------------------|:--------------------------------------------------------------------------------------------|
| [PositionReadDepth]()               | Total sequencing depth at the variant position observed in the specimen                     |
| [VariantReadDepth]()                | Sequencing depth of the alternative allele at the variant position observed in the specimen |
| [StrandBias]()                      | Indication of the existence of strand bias at the variant position                          |
| [GenomicSourceClass](loinc:ll378-1) | Genomic class of the variant (eg: germline, somatic, and prenatal)                          |
| [AllelicState](loinc:ll381-5)       | Level of allelic occurrence of a DNA Sequence Variation                                     |

## GeneExpression

| Property                              | Definition EN                                                              |
|:--------------------------------------|:---------------------------------------------------------------------------|
| [DataType](osiris:expressiondatatype) | Type of the expression value corresponding to the level of data processing |
| [Value]()                             | Numerical value for expression                                             |
