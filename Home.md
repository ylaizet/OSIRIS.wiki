# OSIRIS Data Elements Concepts

## Patient

| Property                                          | Definition EN                                                                                                        |
|:--------------------------------------------------|:---------------------------------------------------------------------------------------------------------------------|
| [Id](wiki/Patient_Id)                             | Patient ID in the center providing the information                                                                   |
| [Gender](wiki/Patient_Gender)                     | Gender of the patient                                                                                                |
| [Ethnicity](wiki/Patient_Ethnicity)               | Ethnicity of the patient                                                                                             |
| [BirthDate](wiki/Patient_BirthDate)               | Date of birth of the patient                                                                                         |
| [DeathDate](wiki/Patient_DeathDate)               | Date of death of the patient                                                                                         |
| [ProviderCenterId](wiki/Patient_ProviderCenterId) | Center ID of the center providing the information                                                                    |
| [OriginCenterId](wiki/Patient_OriginCenterId)     | Center ID of the center of origin of the patient                                                                     |
| [CauseOfDeath](wiki/Patient_CauseOfDeath)         | Description of the cause of death of the patient                                                                     |
| [LastNewsDate](wiki/Patient_LastNewsDate)         | Date of last news (= date of last patient visit if there is no other information available) (day is set to the 15th) |
| [LastNewsStatus](wiki/Patient_LastNewsStatus)     | Indicator of the patient's last known vital status (alive or deceased)                                               |

## Consent

| Property                                                                  | Definition EN                |
|:--------------------------------------------------------------------------|:-----------------------------|
| [Date](wiki/Consent_Date)                                                 | Date of consent signature    |
| [GeneticAnalysisAuthorization](wiki/Consent_GeneticAnalysisAuthorization) | Consent for genetic analysis |

## RelatedPathology

| Property                                                   | Definition EN                                                                 |
|:-----------------------------------------------------------|:------------------------------------------------------------------------------|
| [PathologyCode](wiki/RelatedPathology_PathologyCode)       | International code for the related disease (other than cancer). 3 characters. |
| [DiagnosisDate](wiki/RelatedPathology_DiagnosisDate)       | Date of diagnosis for the related disease.                                    |
| [PathologyEndDate](wiki/RelatedPathology_PathologyEndDate) | Date of the end of the related disease (if occuring and known)                |

## FamilyCancerHistory

| Property                                                  | Definition EN                                                         |
|:----------------------------------------------------------|:----------------------------------------------------------------------|
| [TopographyCode](wiki/FamilyCancerHistory_TopographyCode) | International code for the localization of the oncologic primary site |
| [Parentage](wiki/FamilyCancerHistory_Parentage)           | Family relationship                                                   |

## TumorPathologyEvent

| Property                                                                  | Definition EN                                                                                                                                                                             |
|:--------------------------------------------------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Type](wiki/TumorPathologyEvent_Type)                                     | The field 'Type' allows to describe the 'Cancer' event as a global disease, as well as the various events constituting this disease (primary tumor, local relapse, metastatic relapse...) |
| [StartDate](wiki/TumorPathologyEvent_StartDate)                           | Date of start of cancer event or disease                                                                                                                                                  |
| [EndDate](wiki/TumorPathologyEvent_EndDate)                               | Date of end of cancer event or disease                                                                                                                                                    |
| [PerformanceStatus](wiki/TumorPathologyEvent_PerformanceStatus)           | Definition of the autonomy scale (Karnofsky scale or OMS)                                                                                                                                 |
| [G8](wiki/TumorPathologyEvent_G8)                                         | Tool for the evaluation of the general condition of the patient                                                                                                                           |
| [HistologicalGradeType](wiki/TumorPathologyEvent_HistologicalGradeType)   | List of histological grading scales                                                                                                                                                       |
| [HistologicalGradeValue](wiki/TumorPathologyEvent_HistologicalGradeValue) | Value of histological grade                                                                                                                                                               |
| [StadeType](wiki/TumorPathologyEvent_StadeType)                           | List of stage scales                                                                                                                                                                      |
| [StadeValue](wiki/TumorPathologyEvent_StadeValue)                         | Stage value                                                                                                                                                                               |
| [DiagnosisDate](wiki/TumorPathologyEvent_DiagnosisDate)                   | Date of diagnosis of the tumor event                                                                                                                                                      |
| [TopographyCode](wiki/TumorPathologyEvent_TopographyCode)                 | Localisation of the primary tumor                                                                                                                                                         |
| [MorphologyCode](wiki/TumorPathologyEvent_MorphologyCode)                 | Code international de la lésion / type histologique / morphologie de l'événement tumoral                                                                                                  |
| [Laterality](wiki/TumorPathologyEvent_Laterality)                         | Laterality of location (if it exists)                                                                                                                                                     |

## TNM

| Property                    | Definition EN                                                |
|:----------------------------|:-------------------------------------------------------------|
| [T](wiki/TNM_T)             | Size of the tumor, propagation the site of the primary tumor |
| [N](wiki/TNM_N)             | Propagation at the ganglion level                            |
| [M](wiki/TNM_M)             | Remote propagation, presence of metastases                   |
| [Version](wiki/TNM_Version) | TNM classification version                                   |
| [Type](wiki/TNM_Type)       | c, p, r,...                                                  |

## Analysis

| Property                   | Definition EN    |
|:---------------------------|:-----------------|
| [Code](wiki/Analysis_Code) | Code of analysis |
| [Type](wiki/Analysis_Type) | Type of analysis |
| [Date](wiki/Analysis_Date) | Date of analysis |

## ResponseEvaluation

| Property                                 | Definition EN                            |
|:-----------------------------------------|:-----------------------------------------|
| [Date](wiki/ResponseEvaluation_Date)     | Date of assessment of treatment response |
| [Status](wiki/ResponseEvaluation_Status) | Assessment of treatment response         |

## Biomarker

| Property                      | Definition EN   |
|:------------------------------|:----------------|
| [Code](wiki/Biomarker_Code)   | Biomarker name  |
| [Value](wiki/Biomarker_Value) | Biomarker value |
| [Unit](wiki/Biomarker_Unit)   | Biomarker unit  |

## Treatment

| Property                                                          | Definition EN                                   |
|:------------------------------------------------------------------|:------------------------------------------------|
| [Type](wiki/Treatment_Type)                                       | Type of treatment                               |
| [LineNumber](wiki/Treatment_LineNumber)                           | Line of treatment                               |
| [ActivityCode](wiki/Treatment_ActivityCode)                       | CCAM code of the medical act                    |
| [StartDate](wiki/Treatment_StartDate)                             | Date of treatment start                         |
| [EndDate](wiki/Treatment_EndDate)                                 | Date of treatment end                           |
| [ClinicalTrialContext](wiki/Treatment_ClinicalTrialContext)       | Treatment performed in a clinical study setting |
| [ClinicalTrialName](wiki/Treatment_ClinicalTrialName)             | Name of the clinical study                      |
| [ClinicalTrialId](wiki/Treatment_ClinicalTrialId)                 | NCT identifier of the clinical study            |
| [SurgeryResectionQuality](wiki/Treatment_SurgeryResectionQuality) | Quality of resection (anapath)                  |
| [SurgeryNature](wiki/Treatment_SurgeryNature)                     | Nature of the surgery                           |

## AdverseEvent

| Property                             | Definition EN                                                                                                          |
|:-------------------------------------|:-----------------------------------------------------------------------------------------------------------------------|
| [Code](wiki/AdverseEvent_Code)       | International code of the adverse event occurring during treatment (excluding other cancer), only the first 4 letters. |
| [Date](wiki/AdverseEvent_Date)       | Date of the diagnosis of the adverse event                                                                             |
| [EndDate](wiki/AdverseEvent_EndDate) | End date of the adverse event (if known)                                                                               |
| [Grade](wiki/AdverseEvent_Grade)     | Grade of the adverse event                                                                                             |

## Drug

| Property               | Definition EN                                           |
|:-----------------------|:--------------------------------------------------------|
| [Code](wiki/Drug_Code) | Therapeutic classification code (5th level if possible) |
| [Name](wiki/Drug_Name) | Name of the molecule                                    |

## BiologicalSample

| Property                                                                 | Definition EN                                                            |
|:-------------------------------------------------------------------------|:-------------------------------------------------------------------------|
| [ExternalAccession](wiki/BiologicalSample_ExternalAccession)             | Unique identifier of the sample                                          |
| [ParentExternalAccession](wiki/BiologicalSample_ParentExternalAccession) | Unique identifier of the parent sample (if there is one, example histo#) |
| [CollectDate](wiki/BiologicalSample_CollectDate)                         | Date of sampling                                                         |
| [TopographyCode](wiki/BiologicalSample_TopographyCode)                   | Code of tumor localization                                               |
| [Nature](wiki/BiologicalSample_Nature)                                   | Nature of the sample                                                     |
| [Origin](wiki/BiologicalSample_Origin)                                   | Nature of the original sample (Healthy or Tumoral)                       |
| [StorageTemperature](wiki/BiologicalSample_StorageTemperature)           | Mode of preservation                                                     |
| [TumorCellularity](wiki/BiologicalSample_TumorCellularity)               | Percentage of tumor cells quantified in the sample                       |

## Technology

| Property                                               | Definition EN                                                        |
|:-------------------------------------------------------|:---------------------------------------------------------------------|
| [TechnicalProtocol](wiki/Technology_TechnicalProtocol) | Protocol used for the experiment                                     |
| [PlatformName](wiki/Technology_PlatformName)           | Technological platform name (provider followed by the platform name) |
| [PlatformAccession](wiki/Technology_PlatformAccession) | GEO Identifier of the platform                                       |
| [DateOfExperiment](wiki/Technology_DateOfExperiment)   | Date when the experiment was performed                               |

## Panel

| Property                | Definition EN                                                                                 |
|:------------------------|:----------------------------------------------------------------------------------------------|
| [Name](wiki/Panel_Name) | Name of the panel targeted by the experimental analysis (provider followed by the panel name) |

## AnalysisProcess

| Property                                                          | Definition EN                                                            |
|:------------------------------------------------------------------|:-------------------------------------------------------------------------|
| [AnalyticPipelineCode](wiki/AnalysisProcess_AnalyticPipelineCode) | Identifier of the pipeline used into the analysis (unique in the center) |

## OmicAnalysis

| Property                                                           | Definition EN                                                    |
|:-------------------------------------------------------------------|:-----------------------------------------------------------------|
| [AlgorithmicCellularity](wiki/OmicAnalysis_AlgorithmicCellularity) | Calculated percentage of tumor cells in sample                   |
| [AlgorithmicPloidy](wiki/OmicAnalysis_AlgorithmicPloidy)           | Calculated number of sets of chromosomes in a cell of the sample |
| [NumberOfBreakPoints](wiki/OmicAnalysis_NumberOfBreakPoints)       | Calculated number of break points in genomic profile             |

## AlterationOnSample

| Property                                                                 | Definition EN                                                                                         |
|:-------------------------------------------------------------------------|:------------------------------------------------------------------------------------------------------|
| [AlterationType](wiki/AlterationOnSample_AlterationType)                 | General type of the detected genetic alteration (high level type)                                     |
| [Pathogenicity](wiki/AlterationOnSample_Pathogenicity)                   | Conclusion of the biologist on the pathogenicity of the variant before the Molecular Tumor Board      |
| [Actionability](wiki/AlterationOnSample_Actionability)                   | Conclusion of the clinicians wether the variant is actionable or not during the Molecular Tumor Board |
| [ProposedForOrientation](wiki/AlterationOnSample_ProposedForOrientation) | Is the ClinicalTumorBoardConclusion used to orient the treatment decision ?                           |

## Validation

| Property                         | Definition EN                                         |
|:---------------------------------|:------------------------------------------------------|
| [Type](wiki/Validation_Type)     | Type of validation of the detected alteration         |
| [Method](wiki/Validation_Method) | Validation method depending on the type of validation |
| [Status](wiki/Validation_Status) | Validation status of the detected alteration          |

## Alteration

| Property                                     | Definition EN                                                                                 |
|:---------------------------------------------|:----------------------------------------------------------------------------------------------|
| [Chromosome](wiki/Alteration_Chromosome)     | Chromosome containing the genetic finding                                                     |
| [GenomicStart](wiki/Alteration_GenomicStart) | Nucleotide location for start of genomic finding on the positive (+) genomics strand, 1-based |
| [GenomicStop](wiki/Alteration_GenomicStop)   | Nucleotide location for end of genomic finding on the positive (+) genomic strand, 1-based    |
| [GenomeBuild](wiki/Alteration_GenomeBuild)   | Genome Build used for reference                                                               |
| [Cytoband](wiki/Alteration_Cytoband)         | Cytogenetic location                                                                          |

## GenomeEntity

| Property                               | Definition EN                                                 |
|:---------------------------------------|:--------------------------------------------------------------|
| [Type](wiki/GenomeEntity_Type)         | Type of the genome entity. For eg: gene, mRNA, ncRNA...       |
| [Database](wiki/GenomeEntity_Database) | Database of the genome entity                                 |
| [Id](wiki/GenomeEntity_Id)             | Identifier of the genome entity in the genome entity database |
| [Symbol](wiki/GenomeEntity_Symbol)     | Hugo gene symbol                                              |

## Fusion

| Property                                         | Definition EN                                                |
|:-------------------------------------------------|:-------------------------------------------------------------|
| [Type](wiki/Fusion_Type)                         | Type of the fusion event. For eg: translocation, readthrough |
| [Point5prime](wiki/Fusion_Point5prime)           | Position of the fusion point on the 5 prime partner          |
| [Chromosome5prime](wiki/Fusion_Chromosome5prime) |                                                              |
| [Point3prime](wiki/Fusion_Point3prime)           | Position of the fusion point on the 3 prime partner          |
| [Chromosome3prime](wiki/Fusion_Chromosome3prime) |                                                              |
| [InFrame](wiki/Fusion_InFrame)                   | Specify whether the fusion is in frame                       |
| [NbSpanningPair](wiki/Fusion_NbSpanningPair)     | Number of reads pairs spanning the fusion                    |
| [NbSplitReads](wiki/Fusion_NbSplitReads)         | Number of reads containing the fusion point                  |

## CNV

| Property                                              | Definition EN                                                                                                   |
|:------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------|
| [SegmentIntensity](wiki/CNV_SegmentIntensity)         | Intensity of the measured signal                                                                                |
| [SegmentGenomicStatus](wiki/CNV_SegmentGenomicStatus) | Copy number status                                                                                              |
| [CopyNumber](wiki/CNV_CopyNumber)                     | Estimated DNA copy number                                                                                       |
| [LOH](wiki/CNV_LOH)                                   | Is the segment located in a region of loss of heterozygosity ? (can be independant from copy number information |
| [SegmentSize](wiki/CNV_SegmentSize)                   |                                                                                                                 |

## Variant

| Property                                                          | Definition EN                                                                                                                   |
|:------------------------------------------------------------------|:--------------------------------------------------------------------------------------------------------------------------------|
| [ReferenceAllele](wiki/Variant_ReferenceAllele)                   | Plus strand reference allele at this position. Include the sequence deleted for a deletion, or '-' for an insertion.            |
| [AlternativeAllele](wiki/Variant_AlternativeAllele)               | Plus strand observed alternative allele at this position. Include the sequence inserted for a insertion, or '-' for a deletion. |
| [DNASequenceVariationType](wiki/Variant_DNASequenceVariationType) | Codified type of the DNA sequence variation                                                                                     |

## Annotation

| Property                                                                   | Definition EN                                                                                        |
|:---------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------|
| [ReferenceType](wiki/Annotation_ReferenceType)                             |                                                                                                      |
| [ReferenceDatabase](wiki/Annotation_ReferenceDatabase)                     |                                                                                                      |
| [ReferenceValue](wiki/Annotation_ReferenceValue)                           |                                                                                                      |
| [MutationPredictionAlgorithm](wiki/Annotation_MutationPredictionAlgorithm) | Algorithm to predict the variation effect over the protein                                           |
| [MutationPredictionValue](wiki/Annotation_MutationPredictionValue)         | Prediction of the variation effect over the protein                                                  |
| [MutationPredictionScore](wiki/Annotation_MutationPredictionScore)         | Level of confidence of the prediction of the variation effect over the protein                       |
| [PfamDomain](wiki/Annotation_PfamDomain)                                   | Pfams domains related to alteration position                                                         |
| [PfamId](wiki/Annotation_PfamId)                                           | Identifier of Pfams domains related to alteration position                                           |
| [DNARegionName](wiki/Annotation_DNARegionName)                             | Human readable name for the region of interest related to the transcript (eg: exon1, intron1, UTR3') |
| [DNASequenceVariation](wiki/Annotation_DNASequenceVariation)               | HGVS nomenclature on the chosen transcript                                                           |
| [AminoAcidChange](wiki/Annotation_AminoAcidChange)                         | HGVS nomenclature on the chosen protein transcript                                                   |
| [GenomicSequenceVariation](wiki/Annotation_GenomicSequenceVariation)       | HGVS nomenclature on the given GenomeReferenceSequenceId.                                            |
| [RNASequenceVariation](wiki/Annotation_RNASequenceVariation)               | HGVS nomenclature on the given TranscriptReferenceSequenceId and experimentely observed on RNA.      |
| [AminoAcidChangeType](wiki/Annotation_AminoAcidChangeType)                 | nomenclature of changes at protein-level                                                             |
| [FusionPrimeEnd](wiki/Annotation_FusionPrimeEnd)                           | Prime end of the fusion partner                                                                      |
| [Strand](wiki/Annotation_Strand)                                           | Strand                                                                                               |
| [OnSplicingSite](wiki/Annotation_OnSplicingSite)                           | Indicate wether the variant is on a splicing site                                                    |

## VariantInSample

| Property                                                      | Definition EN                                                                               |
|:--------------------------------------------------------------|:--------------------------------------------------------------------------------------------|
| [PositionReadDepth](wiki/VariantInSample_PositionReadDepth)   | Total sequencing depth at the variant position observed in the specimen                     |
| [VariantReadDepth](wiki/VariantInSample_VariantReadDepth)     | Sequencing depth of the alternative allele at the variant position observed in the specimen |
| [StrandBias](wiki/VariantInSample_StrandBias)                 | Indication of the existence of strand bias at the variant position                          |
| [GenomicSourceClass](wiki/VariantInSample_GenomicSourceClass) | Genomic class of the variant (eg: germline, somatic, and prenatal)                          |
| [AllelicState](wiki/VariantInSample_AllelicState)             | Level of allelic occurrence of a DNA Sequence Variation                                     |

## GeneExpression

| Property                                 | Definition EN                                                              |
|:-----------------------------------------|:---------------------------------------------------------------------------|
| [DataType](wiki/GeneExpression_DataType) | Type of the expression value corresponding to the level of data processing |
| [Value](wiki/GeneExpression_Value)       | Numerical value for expression                                             |
