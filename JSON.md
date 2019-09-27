# JSON #
様々なリソースに関して、Elasticsearchロード用JSONを設計する

## Common ##
* BioSample JSONに基づいて共通構造案
   * Setは配列で扱う
   * Mandatory Element: identifier, name, title, description, dateCreated, dateModified, datePublished
   * Optional Element:  organism, db_xrefs, attributes, qualifiers,...
```
[
  {
    "identifier": "",
    "dateCreated": "",
    "dateModified": "",
    "datePublished": "",
    "name": "",
    "title": "",
    "description": "",
    "organism": {
      "name": "",
      "identifier": ""
    },
    "db_xrefs": [
      {
        "name": "",
        "identifier": ""
      }
    ],
    "attributes": [
      {
        "name": "",
        "value": ""
      }
    ]
  }
]
```

## BioSample ##
* MicrobeDB.jp JSON (DM4) モデル

```
[
  {
    "identifier": "SAMN12022782",
    "db_xrefs": [
      {
        "name": "SRA",
        "identifier": "SRS4946609"
      }
    ],
    "dateCreated": "2019-06-11T14:22:06.180",
    "dateModified": "2019-06-11T15:32:24.313",
    "datePublished": "2019-06-11T00:00:00.000",
    "name": "template_blank3_2018",
    "title": "AA",
    "description": "",
    "organism": {
      "name": "pollen metagenome",
      "identifier": "1628154"
    },
    "package": "Metagenome.environmental.1.0",
    "attributes": [
      {
        "name": "host",
        "value": "honey bee colony"
      },
      {
        "name": "isolation_source",
        "value": "pollen"
      },
      {
        "name": "collection_date",
        "value": "2017-05-29"
      },
      {
        "name": "geo_loc_name",
        "value": "USA:Pennsylvania:Philadelphia"
      },
      {
        "name": "lat_lon",
        "value": "39.950932 N 75.169833 W"
      },
      {
        "name": "replicate",
        "value": "27"
      }
    ]
  }
]
```
## BioProject ##
* 太田さんに確認、https://github.com/inutano/sra_metadata_toolkit

## DRA ##
* 太田さんに確認

### SUBMISSION ###
### STUDY ### 
### RUN ### 
### SAMPLE ###
### EXPERIMENT ### 
### ANALYSIS ###

## JGA ##
* 検討する
### Study ###
* https://ddbj.nig.ac.jp/jga/viewer/view/study/JGAS00000000004
```
#StudySet @StudySetType
[
# STUDY, @StudyType
{
"IDENTIFIERS": "", @com:IdentifierType, 0 OR 1
"DESCRIPTOR": [
  "STUDY_TITLE":"" # 1必須
    "STUDY_TYPES":[{"STUDY_TYPE": ""},{}] # 1以上
  "STUDY_ABSTRACT":"", # 1必須
  "CENTER_PROJECT_NAME": "", # 0 OR 1、
  "RELATED_STUDIES":[
    {"RELATED_STUDY": "", #
     "RELATED_LINK": "",
     "IS_PRIMARY": bool}
  ]
   "GRANTS":[
    {"GRANT": ""},  @typeGrant、1以上
  ],
   "PUBLICATIONS":[
    {"PUBLICATION": ""}, @typePublication、 1以上
   ].
]
"STUDY_LINKS": "", @com:LinkType, 0 OR 1
"STUDY_ATTRIBUTES": [
  {"STUDY_ATTRIBUTE": ""}, @com:AttributeType、 1以上
  ]
}
]
```
### Dataset ###
### Policy ###

## GEA ##

## Trad ##
* DDBJ Trad. Validator入力形式案
https://github.com/ddbj/ddbj_validator/wiki/DDBJ-Annotated-Sequence-Validator
```
{
  "COMMON": {
    "COMMON#feature::DIVISION": {
      "location": null,
      "qualifiers": [
        {
          "key": "division",
          "value": "HTG"
        }
      ],
      "feature": "DIVISION"
    },
    "COMMON#feature::SUBMITTER": {
      "location": null,
      "qualifiers": [
        {
          "key": "ab_name",
          "value": "Fujisawa,T."
        },
        {
          "key": "contact",
          "value": "Takatomo Fujisawa"
        },
        {
          "key": "email",
          "value": "tf@kazusa.or.jp"
        },
        {
          "key": "url",
          "value": "http://www.bio.nite.go.jp/"
        },
        {
          "key": "phone",
          "value": "81-438-52-3951"
        },
        {
          "key": "fax",
          "value": "81-438-52-3918"
        },
        {
          "key": "institute",
          "value": "National Institute of Technology and Evaluation, NITE"
        },
        {
          "key": "department",
          "value": "Bioresource Information Center, Department of Biotechnology"
        },
        {
          "key": "country",
          "value": "Japan"
        },
        {
          "key": "state",
          "value": "Tokyo"
        },
        {
          "key": "city",
          "value": "Shibuya"
        },
        {
          "key": "street",
          "value": "2-49-10 Nishihara"
        },
        {
          "key": "zip",
          "value": "151-0066"
        }
      ],
      "feature": "SUBMITTER"
    },
.
.
.
  "Chromosome": {
    "Chromosome#feature:1..6788435:source": {
      "location": "1..6788435",
      "qualifiers": [
        {
          "key": "organism",
          "value": "Arthrospira platensis NIES-39"
        },
        {
          "key": "mol_type",
          "value": "genomic DNA"
        },
        {
          "key": "strain",
          "value": "NIES-39"
        },
        {
          "key": "ff_definition",
          "value": "Arthrospira platensis NIES-39 DNA, nearly complete genome"
        }
      ],
      "feature": "source"
    },
    "Chromosome#feature:1..6788435:TOPOLOGY": {
      "location": "1..6788435",
      "qualifiers": [
        {
          "key": "circular",
          "value": null
        }
      ],
      "feature": "TOPOLOGY"
    },
    "Chromosome#feature:870293..877493:gap": {
      "location": "870293..877493",
      "qualifiers": [
        {
          "key": "estimated_length",
          "value": "known"
        }
      ],
      "feature": "gap"
    },
    "Chromosome#feature:1018568..1021302:gap": {
      "location": "1018568..1021302",
      "qualifiers": [
        {
          "key": "estimated_length",
          "value": "known"
        }
      ],
      "feature": "gap"
    },
    "Chromosome#feature:1582613..1585836:gap": {
      "location": "1582613..1585836",
      "qualifiers": [
        {
          "key": "estimated_length",
          "value": "known"
        }
      ],
      "feature": "gap"
    },
.
.
.
    "Chromosome#feature:152..412:CDS": {
      "location": "152..412",
      "qualifiers": [
        {
          "key": "locus_tag",
          "value": "NIES39_A00010"
        },
        {
          "key": "codon_start",
          "value": "1"
        },
        {
          "key": "transl_table",
          "value": "11"
        },
        {
          "key": "product",
          "value": "hypothetical protein"
        }
      ],
      "feature": "CDS"
    },
    "Chromosome#feature:complement(377..724):CDS": {
      "location": "complement(377..724)",
      "qualifiers": [
        {
          "key": "locus_tag",
          "value": "NIES39_A00020"
        },
        {
          "key": "codon_start",
          "value": "1"
        },
        {
          "key": "transl_table",
          "value": "11"
        },
        {
          "key": "product",
          "value": "hypothetical protein"
        }
      ],
      "feature": "CDS"
    },
.
.
.
}
```
## Taxonomy ##

```
{
  "identifier" : "taxid:1148",
  "type" : "Taxon",
  "equivalentName" : [ "Synechocystis sp. (strain PCC 6803)", "Synechocystis sp. (PCC 6803)" ],
  "geneticCode" : "GeneticCode11",
  "geneticCodeMt" : "GeneticCode0",
  "includes" : [ "Synechocystis sp. PCC 6803 B", "Synechocystis sp. PCC 6803 A" ],
  "misspelling" : [ "Synechocystis sp.PCC6803", "Synechocystis PCC6803", "Synechocystis 6803", "Synechocystis sp. PCC6803" ],
  "rank" : "Species",
  "scientificName" : "Synechocystis sp. PCC 6803",
  "synonym" : [ "Aphanocapsa sp. N-1", "Aphanocapsa sp. (strain N-1)", "Synechocystis sp. ATCC 27184", "Synechocystis sp. (ATCC 27184)" ],
  "identifier" : 1148,
  "label" : "Synechocystis sp. PCC 6803",
  "seeAlso" : "taxup:1148",
  "subClassOf" : "taxid:1142",
  "sameAs" : [ "taxobo2:1148", "taxddbj:1148", "taxncbi:1148", "taxobo0:1148", "taxobo1:1148" ]
}


```
```
@base <http://ddbj.nig.ac.jp/ontologies/taxonomy/> .
@prefix : <> .
@prefix owl: <http://www.w3.org/2002/07/owl#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix dc: <http://purl.org/dc/elements/1.1/> .
@prefix dcterms: <http://purl.org/dc/terms/> .
@prefix taxid: <http://identifiers.org/taxonomy/> .
@prefix taxddbj: <http://ddbj.nig.ac.jp/ontologies/taxonomy/> .
@prefix taxncbi: <http://www.ncbi.nlm.nih.gov/taxonomy/> .
@prefix taxobo0: <http://purl.obolibrary.org/obo/NCBITaxon_> .
@prefix taxobo1: <http://purl.org/obo/owl/NCBITaxon#> .
@prefix taxobo2: <http://www.berkeleybop.org/ontologies/owl/NCBITaxon#> .
@prefix taxup: <http://purl.uniprot.org/taxonomy/> .
@prefix pubmed: <http://identifiers.org/pubmed/> .

taxid:1148      a       :Taxon .
taxid:1148      rdfs:subClassOf taxid:1142 .
taxid:1148      dcterms:identifier      1148 .
taxid:1148      owl:sameAs      taxddbj:1148 .
taxid:1148      owl:sameAs      taxncbi:1148 .
taxid:1148      owl:sameAs      taxobo0:1148 .
taxid:1148      owl:sameAs      taxobo1:1148 .
taxid:1148      owl:sameAs      taxobo2:1148 .
taxid:1148      rdfs:seeAlso    taxup:1148 .
taxid:1148      :rank   :Species .
taxid:1148      :geneticCode    :GeneticCode11 .
taxid:1148      :geneticCodeMt  :GeneticCode0 .
taxid:1148      rdfs:label      "Synechocystis sp. PCC 6803" .
taxid:1148      :scientificName "Synechocystis sp. PCC 6803" .
taxid:1148      :synonym        "Aphanocapsa sp. (strain N-1)" .
taxid:1148      :synonym        "Aphanocapsa sp. N-1" .
taxid:1148      :misspelling    "Synechocystis 6803" .
taxid:1148      :misspelling    "Synechocystis PCC6803" .
taxid:1148      :synonym        "Synechocystis sp. (ATCC 27184)" .
taxid:1148      :equivalentName "Synechocystis sp. (PCC 6803)" .
taxid:1148      :equivalentName "Synechocystis sp. (strain PCC 6803)" .
taxid:1148      :synonym        "Synechocystis sp. ATCC 27184" .
taxid:1148      :includes       "Synechocystis sp. PCC 6803 A" .
taxid:1148      :includes       "Synechocystis sp. PCC 6803 B" .
taxid:1148      :misspelling    "Synechocystis sp. PCC6803" .
taxid:1148      :misspelling    "Synechocystis sp.PCC6803" 
```