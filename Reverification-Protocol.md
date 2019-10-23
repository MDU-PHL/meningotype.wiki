Software tools are likely to be updated/improved as time passes, and the database against which sequences are checked will become more complete as laboratories contribute more and more complete sequences. Occasionally these updates will necessitate changes to this pipeline.

### Conditions for re-verification

*Reverification* is performed on a small subset of assemblies used in the original validation. These can be found in `/home/khhor/dev/VALIDATION/MMS144/assemblies`.

Reverification should be performed if:

* The database which `meningotype` are dependent on are updated (`dupdate`)
* The assembler which is used to generate assemblies is upgraded (`aupdate`)
* Minor changes to `meningotype` which may impact running the tool (`mupdate`).


### Conditions for re-validation

*Revalidation* will be performed on all isolates included in the original validation. Additional isolates may be included in the revalidation set to test any new functionalities.
Revalidation should be performed if:

* Major changes are made to `meningotyper` that may impact the accuracy of serogroup, porA and/or fetA reporting, including but not limited to a change in input datatype or sequence identification.

### Running verification/validation

1. If reverifying `meningotype` because of an assembler update, compress existing assemblies into an archive and reassemble reads from verification isolates, outputing them into the reverification directory.

2. Edit the `config.toml` file in the `meningotype` directory
* Edit the path to verification if needed. This should only be necessary if performing revalidation.
* Edit the verification type. This MUST be one of `mupdate` to reflect changes to `meningotype` code base, `aupdate` to reflect changes to the assembler used or `dupdate` to reflect changes to the databases.

3. In the `meningotype` directory
```
invoke run-verification
```
4. Inspect the results. If results reflect a positive outcome (ie everything passes), proceed to Writing verification document below. Otherwise use the results to identify and if resolve any problems with the new changes and return to step 1.

### Writing verification document.
1. Edit the `meningotype_config.yaml` in the `/home/khhor/dev/VALIDATION/MMS144/`
* Check that paths to data and verification documents is accurate
* If assembler is updated alter to reflect the assembler used.
* Uncomment the types of results (and appendix) to reflect the verification type. More than one may be uncommented
at a time ie Meningotyper_update and DB_update. REQUIRED
* Add in a comma separated list of changes ie updated assembler to shovill v1.0.10, meningotype now outputs MLST. REQUIRED
* Add in any other text that may be useful to describe the method of verification ie version of DB or assembler to `any_other_method_text`
* Add in some discussion, ie this verification shows 100% concordance with validation data to `some_discussion_text`
2. In the `meningotype` directory 
```
invoke write-verification
```
This will generate a word document that should can be downloaded for email and a config file to record all settings used to generate the document.

3. If the verification/validation has been successful inform
* Tag and push changes to meningotype to `github`
* Inform Anders Gonçalves DaSilva or Torsten Seemann so that the container can be updated
* Inform MDDI that an update has occured
* Inpsect verifcation document and email to MDDI, QUALITY and BIOINFORMATICS.

### Reverification isolates with expected results

Dummy ID|Source|Year|PCR serotype|PorA|FetA|Comments|
--------|------|----|------------|----|----|--------|
2999-00001|Human|2011|W|"P1.18-1,3"|F5-2||
2999-00002|Human|2011|B|"P1.19-11,5-11"|F5-1||
2999-00003|Human|2016|W|"P1.5,2"|F1-1||
2999-00004|Human|2017|Y|"P1.5-1,10-1"|F4-1||
2999-00005|PTP|2017|W/Y|"P1.5-1,10-1"|F4-1||
2999-00006|Human|2018|W/Y|"P1.5-1,2-2"|F5-8||
2999-00007|Human|2017|W|"P1.None,2"|F1-1||
2999-00008|Human|2017|C|"P1.5,2"|-||
2999-00009|Human|2018|C|"P1.5,2"|-||
2999-00010|PTP|2018|W/Y|"P1.5-1,10-1"|F4-1||
2999-00011|PTP|2018|C|"P1.19-1,15-11"|F1-7||
2999-00012|PTP|2018|W|"P1.5,2"|F1-146||
2999-00013|Human|2012|B|"P1.18-1,34"|F1-5||
2999-00014|Human|2016|B|"P1.22,9"|F5-12||
2999-00015|Human|2016|B|"P1.22,14"|F5-5||
2999-00016|Human|2017|B|"P1.7,16-26"|F3-3||
2999-00017|Human|2016|B|"P1.7-2,4"|F1-5||
2999-00018|Human|2018|B|"P1.7-2,4"|F5-9||
2999-00019|Human|2019|Y|"P1.5-1,10-1"|F4-1|Serotype unable to be determined by meningotype|
2999-00020|Human|2019|W|"P1.5,2"|F1-1|Serotype unable to be determined by meningotype|
2999-00021|Human|2019|B|"P1.5,2"|F1-1|Serotype unable to be determined by meningotype|
2999-00022|Human|2019|W|"P1.5,2"|F1-1|Serotype unable to be determined by meningotype|
2999-00023|Human|2019|B|"P1.18-1,3"|F1-5|Serotype unable to be determined by meningotype|
