# Terms

Section | Term | Status
--- | --- | ---
Basic metadata | [Shortname](#shortname) | Required
Basic metadata | [Title](#title) | Required
Basic metadata | [Publishing organization](#publishing-organization) | Required
Basic metadata | [Type](#type) | Required
Basic metadata | [Subtype](#subtype) | Share if available
Basic metadata | [Metadata language](#metadata-language) | Required
Basic metadata | [Data language](#data-language) | Required
Basic metadata | [Update frequency](#update-frequency) | Required
Basic metadata | [Data license](#data-license) | Required
Basic metadata | [Description](#description) | Required
Basic metadata | [Resource contacts](#resource-contacts) | Required
Basic metadata | [Resource creators](#resource-creators) | Required
Basic metadata | [Metadata providers](#metadata-providers) | Required
Geographic coverage | [Bounding box](#bounding-box) | Required
Geographic coverage | [Description](#description-1) | Required
Taxonomic coverage | [Description](#description-2) | Required
Taxonomic coverage | [Taxa](#taxa) | Required
Temporal coverage | [Temporal coverage](#temporal-coverage) | Required
Keywords | [GBIF provided keywords](#gbif-provided-keywords) | Required
Keywords | [Free keywords](#free-keywords) | Required

# Details

## Basic metadata

### Shortname

Format:

- `dbcode-occurrences`: for occurrence and sampling-event datasets (which both contain occurrences)
- `dbcode-checklist`: for checklist datasets

The use of ~~`dbcode-events`~~ has been discontinued, because datasets might change format (Occurrence Core vs Event Core) and we want the shortname to be stable.

Examples:

```yaml
watervogels-occurrences # dbcode + occurrences
vis-inland-occurrences  # dbcode + subset + occurrences
alien-fishes-checklist  # topic + checklist
```

### Title

Format:

- `DBCODE - Longer descriptive title of dataset in Flanders, Belgium`

Examples:

```
ABV - Common breeding birds in Flanders, Belgium
PINK - Amphibia monitoring for the permanent surveillance of coastal areas in Flanders, Belgium
```

### Publishing organization

Is automatically set by the IPT.

### Type

Is automatically set by the IPT.

```
Occurrence
Sampling event
Checklist
```

### Subtype

- `Observation`: for occurrence datasets
- `Inventory thematic`: for invasive species checklists
- `Inventory regional`: for regional checklists

### Metadata language

```
English
```

### Data language

```
English
```

### Update frequency

- `Not planned`: for dead datasets
- `Annually` or other period: for ongoing monitoring
- `As needed`: for datasets with irregular updates

### Data license

```
Public domain (CC0 1.0)
```

For non-INBO dataset, the license should be discussed with the data owner. License should either be CC0 or CC-BY.

### Description

#### Paragraph 1 `Required`

_Note: this guidelines is not yet completed. Mention data paper reference (+ DOI) + end with something like: "Issues with the dataset can be reported at: https://github.com/trias-project/alien-fishes-checklist"_

Checklist example:

> The _Checklist of non-native freshwater fishes in Flanders, Belgium_ is a species checklist dataset published by the Research Institute for Nature and Forest (INBO). The dataset contains information on 23 alien fish species occurring in Flemish natural and semi-natural waterbodies, detected in sampling between 1992 and 2006. This species checklist was assessed within the framework of the Freshwater Fish Monitoring Network by Verreycken et al. (2007) and reassessed for Verreycken et al. (2018). Here it is published as a standardized Darwin Core Archive and includes for each species: the scientific name, kingdom, and stable taxon ID (in the taxon core), the Dutch and English vernacular name (in the vernacular names extension), the year of first introduction and last assessment in Flanders (given as a year range in the event date in the distribution extension), coarse habitat information (in the species profile extension) and the pathway(s) of introduction, native range(s), and invasion stage in Flanders (in the description extension). The dataset can be used for researching and managing aquatic invasions or compiling regional and national registries of alien species. Issues with the dataset can be reported at: https://github.com/trias-project/alien-fishes

#### Paragraph 2 `Share if available`

This paragraph contains information on withheld data, data generalizations and recommendations on data use (e.g. caveats for species modelling):

Examples:

> The following information is not included in the dataset and available upon request: outliers, temperature, speed, accelerometer data, GPS metadata (fix time, number of satellites used, vertical accuracy), bird biometrics data measured during tagging (bill length, bill depth, tarsus length, wing length, body mass), life history data (day of ringing, age, resightings by volunteers), as well as growth data of chicks.
 
> Generalized and/or withheld information: location information is generalized to 5 x 5 km² Universal Transverse Mercator (UTM) grid cells. Observer name, exact XY-coordinates, toponyms, and photographs are not included in the published dataset, but are known in the source database.

> Captured bullfrogs were almost always removed from the environment and humanely killed, while the other occurrences are recorded bycatch, which were released upon catch (see bibliography for detailed descriptions of the methods). Therefore, caution is advised when using these data for trend analysis, distribution range calculation, or other. 

#### Paragraph 3 `Required`

This paragraph contains a standard phrasing (that can be copy/pasted) regarding our open data approach:

For INBO datasets:

> We have released this dataset to the public domain under a Creative Commons Zero waiver. We would appreciate it if you follow the INBO norms for data use (https://www.inbo.be/en/norms-data-use) when using the data. If you have any questions regarding this dataset, don't hesitate to contact us via the contact information provided in the metadata or via opendata@inbo.be.

For TrIAS datasets:

> We have released this dataset to the public domain under a Creative Commons Zero waiver. We would appreciate it if you follow the GBIF citation guidelines (https://www.gbif.org/citation-guidelines) when using the data. If you have any questions regarding this dataset, don't hesitate to contact us via the contact information provided in the metadata or via https://twitter.com/trias_project.

#### Paragraph 4 `Share if available`

This paragraph includes an acknowledgement of the funding agency.

Examples:

> The publication of this dataset was supported by the INBO as part of the Flemish contribution to LifeWatch.

> The bird tracking network generating these data is supported by the INBO and VLIZ as part of the Flemish contribution to LifeWatch.

### Resource contacts

The equivalent of corresponding author(s): keep the number of contacts to a minimum (one or two).

### Resource creators

Should include all people who contributed significantly to the dataset. The order of the creators = the order of the authors in the citation. The lead author should be first. We generally put the persons who took care of publishing the dataset last.

_Note: the form requires a first name + last name, making it difficult to add non-person contributors (e.g. `all butterfly recorders`, which is included in the [IPT](https://ipt.inbo.be/resource?r=dagvlinders-natuurpunt-occurrences#citation) but dropped in [GBIF](https://www.gbif.org/dataset/1f968e89-ca96-4065-91a5-4858e736b5aa#citation)). Therefore, try to have all involved organizations represented via a person._

### Metadata providers

Should include those who wrote the dataset metadata. In most cases this includes the lead author and the one/two persons who took care of publishing the dataset.

### Contact format

Item | Status | Remark
:--- | :---: | ---
First name | Required | 
Last name | Required | 
~~Position~~ | Leave empty | Sometimes hard to assign and can change throughout time
Organization | Required  | Use full name, e.g. `Research Institute for Nature and Forest (INBO)`
~~Address~~ | Leave empty | Nobody is going to send a letter
~~City~~ | Leave empty | 
~~State/Province~~ | Leave empty | Not that useful for Belgian datasets
Country | Required | Useful at an international scale
~~Postal code~~ | Leave empty | 
~~Phone~~ | Leave empty | 
Email | Share if available | Main means to contact someone
Home page  | Share if available | To be able to acknowledge involved organizations/projects, this should be the homepage of the organization/project this person is working on, not his/her personal home page (is served by ORCID).
Personnel directory + identifier | Share if available | Should be an ORCID

## Geographic coverage

### Bounding box

- `2.53, 5.94, 50.67, 51.51` for Flanders
- `2.53, 6.41, 49.49, 51.51` for Belgium

### Description

Keep concise. Bare minimum should be the name of the geographical area: `Flanders, Belgium`. Useful things to mention:

- Habitats in which species were found

Examples:

> Riparian habitats along the river Leie in Flanders, Belgium. This 202 km river originates in Pas-de-Calais, France and drains into the river Scheldt in Ghent, Belgium. Sampling occurred in the section between Zulte and Deinze.

> The rivers Grote Nete and Kleine Nete in Flanders, Belgium. The Grote Nete (Big Nete) originates near Hechtel in the province of Limburg, while the Kleine Nete (Small Nete) originates more northwest near Retie in the province of Antwerp. Both rivers flow west and join in Lier (Antwerp), where they continue as the Nete.

> Flanders, Belgium. Most of the data originate from the province of Antwerp, as this province currently holds the main stronghold of the American bullfrog population.

> The tracked birds breed at the southern North Sea coast in three colonies, located in the ports of Zeebrugge (Belgium), Ostend (Belgium) and Vlissingen-Oost (the Netherlands). During the breeding season, their foraging range includes the west of Belgium and the Netherlands, northern France, the North Sea, and the English Channel. The Lesser Black-backed Gulls migrate south in winter, mainly hibernating in the south of Spain, Portugal, and North Africa.

## Taxonomic coverage

### Description

Keep concise. Useful things to mention:

- The sampling focus (is often not a monophyletic group): `alien macro invertebrates`, `waterbirds`
- The number of species present in the dataset. Note: this is not the same as the number of unique scientific names, use `taxonRank` to filter
- Percentages of the 3 best represented groups

Example:

> The sampling focus for this dataset is American bullfrog (Lithobates catesbeianus (Shaw 1802) syn. Rana catesbeiana Shaw 1802), which represents 25% of the occurrences. The other occurrences are recorded bycatch (native amphibians, fish, non-native crayfish, invertebrates).

### Taxa

Detailed partitions of the taxonomy are generated by [GBIF on a dataset page](https://www.gbif.org/dataset/ea95fd9b-58dc-4e48-b51f-9380e9804607/metrics), so it is not useful to _manually_ provide (and maintain) the full taxonomic coverage of a dataset here. Useful things to mention:

- **Kingdom(s)** included in the dataset
- **Phylum(s)** included in the dataset
- Lower taxonomic ranks until the number of groups at a rank exceeds 6
- The English vernacular names (use Wikipedia) in lowercase and with `&` for combinations of names, e.g.: `ducks, geese & swans`
- The (limited number of) species with specific sampling focus, if applicable

Example:

> - **Kingdom**: Animalia (animals)
> - **Phylum**: Chordata, Arthropoda
> - **Class**: Actinopterygii (ray-finned fishes),  Amphibia (amphibians),  Crustacea (Crustaceans),  Insecta (insects)
> - **Species**: Lithobates catesbeianus (American bullfrog)

## Temporal coverage

Use `Temporal coverage type` = `Date range` and populate with the minimum and maximum date (in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) `YYYY-MM-DD` ) derived from the data. If a dataset has logical temporal subsets, those could be provided in `Living time period`.

Example:

> - **Start Date / End Date**: 2013-05-17 / 2016-08-31
> - **Living Time Period**: breeding season 2013
> - **Living Time Period**: migration/wintering season 2013-2014
> - **Living Time Period**: breeding season 2014
> - **Living Time Period**: migration/wintering season 2014-2015

## Keywords

### GBIF provided keywords

Automatically added by the IPT:

- `GBIF Dataset Type Vocabulary: http://rs.gbif.org/vocabulary/gbif/dataset_type.xml`
- `GBIF Dataset Subtype Vocabulary: http://rs.gbif.org/vocabulary/gbif/dataset_subtype.xml`

### Free keywords

- Use thesaurus `n/a`
- Keywords should only use capital letters where required
- Restrict to a maximum of 10 keywords

Keywords to avoid:

- `open data`: too general, applies to every dataset

Keywords to include (in order):

- Keywords from related article, if applicable
- Sampling focus: `alien species`, `juvenile fish`, `riparian habitat`
- Taxonomic group: `fishes`
- Region: `Flanders, Belgium`
- Project: `TrIAS`

Examples:

> movement ecology, bird migration, bird tracking, GPS tracking, Lesser Black-backed Gull, Herring Gull, LifeWatch, UvA-BiTS

> inventory, alien species, macroinvertebrates, Crustacea, Mollusca, Flanders, Belgium, TrIAS

> juvenile fish, riparian habitat, river bank, spawning ground, foreshore, water management

## Associated parties

Leave empty. Add involved people as resource creators instead.

## Project data

### Title

...

### Identifier

...

### Description

...

### Funding

...

### Study area description

...

### Design description

...

## Sampling methods

### Study extent

...

### Sampling description

...

### Quality control

...

### Step description

...

## Citations

### Resource citation

...

#### Resource citation identifier

...

### Bibliographic citations

...

### Citation format

...

## Collection data

...

## External links

### Resource homepage

...

### Other data formats

...

## Additional metadata

### Date created

...

### Data last published

...

### Resource logo URL

...

### Purpose

...

### Maintenance description

...

### Additional information

...

### Alternative identifiers

...