## The SSI metadata file (metadata.tsv)

Description of Meta Data at the Source: [ssi](https://miba.ssi.dk/-/media/arkiv/subsites/miba-og-haiba/dokument/dokumentation-af-covid-19-data.pdf?la=en)

This file is converted by our code to match the nextstrain format by renaming some of the fields. 

Actual fields found: 

|Entity|Field (name in GUI) |Desc.|Type|Example|Comment|
|----|----|----|----|----|----|
| Patient | ssi_id | Identifier to SSI database |str|`SSI-999` or `HH-999`|
|VirusSample | extraction_id | AAU identifier for extracted DNA |str| `EXT-CJ012-6-A`| 
|VirusSample | library_id | AAU identifier for sequence library |str| `LIB-CJ024-34-A-1` | 
|VirusSample | gisaid_id | GISAID ID |str|`hCoV-19/DK/ALAB-SSI-113/2020` or `Fail` | Not sure there should be fail here @TYM |
|VirusSample| genome_qc |Quality Control|str| `HQ` or `MQ` or `genome-fail` | 
| ? | curate_exclude | Quality Control| |`Duplikat` or **null** | Reasons to exclude genome |
|VirusSample| SampleDate | | |`2020-03-09`| 
|? | journal_reg |? |str | `CJ012` | Lab journal documenting sample registration |
|? | journal_seq |? |str | `CJ024` | Lab journal documenting library preparation|
|? | library_conc |? |float | `36.34` | Library concentration |
|? | sample_type | If it is all samples why do we need it? | str| `SAMPLE`| Used to exclude control samples |
|Patient | sequenced |If it is always yes, why do we need it? |str|`Yes`| Used to keep track of what is sequenced|
|? | qpcr_ct  | ?| str | `UDP0281`| Should not be barcode check @MA |
|? | barcode  | maybe part of the previous one | | | Should be the barcode used for the library | 
|SequencingMethod| primer | |str|`V3.1`| 
|SequencingMethod| library_method| |str| `aau_long` or `artic_long-tailed`| @MA check should be the same for these|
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
|PatientMedicalHistory | Diabet |Diabetes |str|FALSE/FALSK/SAND/TRUE| 
|PatientMedicalHistory | Neuro |Neurological Deficiency |str|FALSE/FALSK/SAND/TRUE| 
|PatientMedicalHistory | Cancer |Cancer|str|FALSE/FALSK/SAND/TRUE| 
|PatientMedicalHistory | Adipos | Obesity |str |FALSE/FALSK/SAND/TRUE| 
|PatientMedicalHistory | Nyre | Prexisting Kidney disease|str |FALSE/FALSK/SAND/TRUE| 
|PatientMedicalHistory | Haem_c | Prexisting Hematological disease|str |FALSE/FALSK/SAND/TRUE| 
|PatientMedicalHistory | Card_dis | Prexisting Cardiological disease|str |FALSE/FALSK/SAND/TRUE| 
|PatientMedicalHistory | Resp_dis | Prexisting Respiratory disease|str |FALSE/FALSK/SAND/TRUE| 
|PatientMedicalHistory | Immu_dis | Prexisting Immunological disease|str |FALSE/FALSK/SAND/TRUE| 
|PatientMedicalHistory | Other_risk | Prexisting other risk factors |str |FALSE/FALSK/SAND/TRUE| 
| | CodR_DateOfDeath | ? |Date| `2020-04-08` | 
| | CodR_Death60Days | ? |str|`SAND` or `TRUE`| 
| | CPR_Death60Days  | ? |str|`SAND` or `TRUE`| 
|DiseaseProgression| CPR_DateOfDeath | Date of Death in CPR system | Date| | 
|PatientResidence| Parishcode | |int|7206| 
|PatientResidence| ParishName | |str|Østervold,Kbhvn| 
| ?| batchId Timestamp |? | | | 
| DiseaseProgression| CodR_Death30Days |?|str|`SAND` or `TRUE`| 
|DiseaseProgression | CPR_Death30Days  |?|str|`SAND` or `TRUE`| 
| DiseaseProgression| DateOfDeath_final |?|Date| `2020-04-08` | 
| DiseaseProgression| Death60Days_final |?|str|`SAND` or `TRUE`| 
| DiseaseProgression| Death30Days_final |?|str|`SAND` or `TRUE`| 
|Patient| CitizenshipCode  | | | | 
|Patient| CitizenshipText  | | | | 
|PatientResidence| MunicipalityCode |Danish Municipality (Kommune) |int|157 | 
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
|DiseaseProgression | RegAdmission | | | | 
|DiseaseProgression | Reg_RegionCode | | | | 
|DiseaseProgression | RegHospital | Where diagnosed? Hospitalized?| | | 
|DiseaseProgression | RegDepartment | Where hospitalized?| | | 
|DiseaseProgression | RegICU |  | | | 
|DiseaseProgression | Speciality | ? | | | 
| | RegReport_time | | | | 
|Patient| COVID19_Status | |int|Infected(0),Recovered(1),Dead(2)| 
|Patient| COVID19_EndDate  |Recovery/Death Date|Date| | 
| | COVID19_rule | | | | 
|Patient| Pregnancy | |BOOL|1/0| 
|Patient| Doctor | |BOOL|1/0| 
|Patient| Nurse | |BOOL|1/0| 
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
|?| region_eng |Is this the patient region or the health system region? | | | 
|PatientResidence| muncipal | | | | 
| | long | of what?| | | 
| | lat | of what?| | | 
| | n_count status | | | | 
| | upload_date | | | | 
| VirusSample| lineage | | | | Current clade assignment based on pangolin |
| Strain| lineages_version  | | | | Version of the clade naming|

**Examples above are taken from different rows to preserve anonymity**