The following checks are performed. In general, errors are fixed / replaced with a null value where possible. All errors, omissions and warnings are logged. The script performing these checks is [here](https://github.com/KasperSkytte/covid19/blob/iss19/bi_system/data_cleansing_metadata.py).
## Value checks

* Boolean fields should be `TRUE`/`FALSE`, if Danish is used (`SAND`/`FALSK`) convert, otherwise replace with an empty string.
* Sex field should be `M`/`F` otherwise replace with an empty string.
* Date fields should contain a valid date
* Dimension keys (e.g. municipality code) are looked up in the corresponding dimension table

## Record integrity checks

* If duplicate SSI-ID exists use the first only
* Number of fields in each row should be the same.

## Common sense checks (warnings only, data is retained)

* If COVID_Status is set, COVID_End should be set as well - TBD
* Pregnant persons are expected to be Female and have an age of between 18 and 45 - TBD
* Age matches age group - TBD
