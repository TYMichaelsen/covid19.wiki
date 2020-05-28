## The SSI metadata file (metadata.tsv)

Description of Meta Data at the Source: [ssi](https://miba.ssi.dk/-/media/arkiv/subsites/miba-og-haiba/dokument/dokumentation-af-covid-19-data.pdf?la=en)

This file is converted by our code to match the nextstrain format by renaming some of the fields. 

Actual fields found: 

|Entity|Field (name in GUI) |Desc.|DataType|Example| 
|----|----|----|----|----| 
| Patient | ssi_id |  |str|`SSI-999`|
|? | extraction_id | |str| `EXT-CJ012-6-A`| 
|? | library_id | |str| `LIB-CJ024-34-A-1` | 
|? | gisaid_id | | |`hCoV-19/DK/ALAB-SSI-113/2020` or `Fail` | 
|VirusSample| genome_qc |Quality Control|str| `HQ` or `MQ` or `genome-fail` | 
| ? | curate_exclude | ?| |`Duplikat` or **null** | 
|VirusSample| SampleDate | | |`2020-03-09`| 
|? | journal_reg |? |str | `CJ012` | 
|? | journal_seq |? |str | `CJ024` | 
|? | library_conc |? |float | `36.34` | 
|? | sample_type | If it is all samples why do we need it? | str| `SAMPLE`| 
|? | sequenced |If it is always yes, why do we need it? |str|`Yes`| 
|? | qpcr_ct  | ?| str | `UDP0281`| 
|? | barcode  | maybe part of the previous one | | | 
|SequencingMethod| primer | |str|`V3.1`| 
|SequencingMethod| library_method| |str| `aau_long` or `artic_long-tailed`| 
|? | EpiLBnr | | | `20201237` | 
|Patient|Sex| |str|`F` or `M` | 
|PatientResidence| ZipCodeCity | | | | 
|PatientResidence| NUTS3Text | Danish Stat. Region|str | `Østsjælland` | 
|PatientResidence| NUTS3Code | Danish Stat. Region |str |  `DK021`| 
|PatientResidence| Region (Admin Division) |Danish Health Region |str | `Sjælland` | 
|? | KMA |?|int |1380| 
|? | Applicant |?|str|122.1516368| 
|DiseaseProgression| SymptomsStartDate | |Date|`2020-03-06` | 
|DiseaseProgression| Symptoms | |str|`Feber,Hoste,Dyspnoe,Andet`| 
|EpidemInvestigation|Travel|Has a recent history of travel|str|`Y` or `N`| 
|EpidemInvestigation| CountryOfTravel || |`Italy`| 
|EpidemInvestigation| PlaceOfInfection_EN | | |`Italy`| 
|EpidemInvestigation| PlaceOfInfection_DA | | |`Italien`| 
|EpidemInvestigation| ContactWithCase | Had contact with a known other case|str| `Y` (16 lines)| 
|Patient| Occupation||str |`Sygeplejerske`| 
|? | LastUpdateEpiMiBa |? | | | 
|Patient| SampleAge | |int|42| 
|Patient| SampleAgeGrp | |str|40-49| 
|Patient| ReportAge | |int|42| 
|Patient| ReportAgeGrp | |str|40-49| 
|DiseaseProgression| EpilprResp_start | Required Respiratory Assistance (?) |BOOL|FALSE/TRUE| 
|DiseaseProgression| EpilprResp | On Respiratory Assistance (?) |BOOL|FALSE/TRUE| 
|DiseaseProgression| EpilprVent_start | Required ventilation (?) |BOOL|FALSE/TRUE|
|DiseaseProgression| EpilprVent | On ventilator (?)|BOOL|FALSE/TRUE| 
|DiseaseProgression| EpilprECMO_start | Req. Heart-Lung Machine (?)|BOOL|FALSE/TRUE| 
|DiseaseProgression| EpilprECMO| On Heart-Lung Machine (?)|BOOL|FALSE/TRUE| 
|DiseaseProgression| EpilprHeart| ?|BOOL|FALSE/TRUE| 
|DiseaseProgression| EpilprHeart_start| ?|BOOL|FALSE/TRUE| 
|PatientMedicalHistory | Diabet |Is this history? |str|FALSE/FALSK/SAND/TRUE| 
|PatientMedicalHistory | Neuro |Is this history? |str|FALSE/FALSK/SAND/TRUE| 
|PatientMedicalHistory | Cancer |Is this history?|str|FALSE/FALSK/SAND/TRUE| 
| | Adipos |?| | | 
| | Nyre |?| | | 
| | Haem_c |?| | | 
| | Card_dis |?| | | 
| | Resp_dis |?| | | 
| | Immu_dis |?| | | 
| | Other_risk |?| | | 
| | CodR_DateOfDeath | ? |Date| `2020-04-08` | 
| | CodR_Death60Days | ? |str|`SAND` or `TRUE`| 
| | CPR_Death60Days  | ? |str|`SAND` or `TRUE`| 
|DiseaseProgression| CPR_DateOfDeath | Date of Death in CPR system | Date| | 
|PatientResidence| Parishcode | | | | 
|PatientResidence| ParishName | |str.|Østervold,Kbhvn| 
| ?| batchId Timestamp |? | | | 
| DiseaseProgression| CodR_Death30Days |?|str|`SAND` or `TRUE`| 
|DiseaseProgression | CPR_Death30Days  |?|str|`SAND` or `TRUE`| 
| DiseaseProgression| DateOfDeath_final |?|Date| `2020-04-08` | 
| DiseaseProgression| Death60Days_final |?|str|`SAND` or `TRUE`| 
| DiseaseProgression| Death30Days_final |?|str|`SAND` or `TRUE`| 
|Patient| CitizenshipCode  | | | | 
|Patient| CitizenshipText  | | | | 
|PatientResidence| MunicipalityCode | | | | 
|DiseaseProgression | EpiLPRFirstAdm | | | | 
| DiseaseProgression| EpiLPRFirst_in  | | | | 
|DiseaseProgression | EpiLPRFirst_out  | | | | 
| DiseaseProgression| EpiLPRLastAdm | | | | 
| DiseaseProgression| EpiLPRLast_in | | | | 
|DiseaseProgression | EpiLPRLast_out | | | | 
|DiseaseProgression | EpiLprICU_in | | | | 
|DiseaseProgression | EpiLprICU_out | | | | 
|DiseaseProgression | EpilprICT | | | | 
|DiseaseProgression | EpilprICT_start  | | | | 
| | RegAdmission | | | | 
| | Reg_RegionCode | | | | 
| | RegHospital | | | | 
| | RegDepartment | | | | 
| | RegICU | | | | 
| | Speciality | | | | 
| | RegReport_time | | | | 
|Patient| COVID19_Status | |int|Infected(0),Recovered(1),Dead(2)| 
|Patient| COVID19_EndDate  |Recovery/Death Date|Date| | 
| | COVID19_rule | | | | 
|Patient| Pregnancy | |boolean|1/0| 
|Patient| Doctor | |boolean|1/0| 
|Patient| Nurse | |boolean|1/0| 
|Patient| HealthAssist | | | | 
| | NewlyAdmDate | | | | 
| | newlyAdm | | | | 
| | LastDsc  | | | | 
| | LastAdm  | | | | 
| | FirstDsc | | | | 
| | FirstAdm | | | | 
| | RegLast_out | | | | 
| | RegLast_in | | | | 
| | RegFirst_out | | | | 
| | RegFirst_in | | | | 
| | RegRespICU | | | | 
| | region_eng | | | | 
| | muncipal | | | | 
| | long | | | | 
| | lat | | | | 
| | n_count status | | | | 
| | upload_date | | | | 
| | lineage | | | | 
| | lineages_version  | | | | 

**Examples above are taken from different rows to preserve anonymity**