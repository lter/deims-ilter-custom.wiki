# Changes worth mentioning

Structural changes from ILTER D6 to ILTER D7

While most structural tenets of ILTER remain the same, a few things have changed.

First, we did away with all the test structures, all content types and vocabularies that were used for experimental purposes.

## Custom Content types (**CCT**)

Most stay the same, but there is some consolidation, and some splits.

* **Book** module (and content type) is disabled.
* **Committee Members** dissapears, specialized fields are grouped in the **Person **CCT
* **Dataset Metadata** ILTER used a variant of the DEIMS Data Set. In D7, this becomes the **Data Set**.
* **Data Source** former **data file structure** is preserved and will recover a role for the resource.
* **Feed** and **Feed item** go away
* **Panel** goes bust
* **Research Project** though unused in ILTER, is part of DEIMS and is preserved
* **Research Site** splits in two. Coordinates, Altitudes and other locative descriptions remain in the Research Site, but the bulk of this 100+ field CCT goes to **Site**.
* **Resources** may be migrated in files
* **Variable** deprecated, changed for a compound field. Was unused before (and Data Source), but may acquire a role now

##Vocabularies

Many are deprecated, others migrated.
Here is a correspondence:

`| vid | Deims D6 name                           | Deims D7           `
`+-----+-----------------------------------------+----------------------`
`|   1 | EnvEurope_datapolicy                    | EnvEurope Datapolicy`
`|   2 | ILTER Discipline                        | ILTER Discipline`
`|   3 | EnvThesOLD                              | EnvThesOLD`
`|   6 | Protection Programs                     | `
`|   5 | Networks                                | Networks        `
`|   7 | Forums                                  | Forum                         `
`|  12 | EUNIS Habitats                          | `
`|  11 | EnvThes3                                | LTER Controlled Vocabulary`
`|  10 | EnvTHES                                 | `
`|  13 | INSPIRE Spatial Data and EUNIS Habitats | `
`|  14 |                                         | `
`|     |                                         | Core Areas`
`|     |                                         | Section`
`|     |                                         | Station Keywords`
`|     |                                         | Tags`


##Entities
Multigroups (see in Dataset metadata and Field Collections may have become simple fields or Entities.
