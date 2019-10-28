# DDBJ JGA/DRA/BioSample/BioProject JSON #
各レコード／オブジェクトについてElasticsearchロード用JSONを設計する

## 関連情報 ##
* https://github.com/inutano/sra_metadata_toolkit (DBCLS太田さん)
* MicrobeDB.jp BioSample JSON (DM4) モデル

## 基本構造 ##
* BioSample JSONに基づいた共通構造案
   * Setは配列で扱う
   * Mandatory Element: identifier, name, title, description, dateCreated, dateModified, datePublished
   * Optional Element:  organism, db_xrefs, attributes, qualifiers,...

```
  {
    "identifier": "",
    "dateCreated": "",
    "dateModified": "",
    "datePublished": "",
    "name": "",
    "title": "",
    "description": "",
    "db_xrefs": [
      {
        "name": "",
        "identifier": ""
      }
    ]
  }
]
```

## BioSample ##

### XML ###
```
%efetch -db biosample -id SAMN12022782  -format full -mode xml
<?xml version="1.0" ?>
<BioSampleSet>
<BioSample access="public" publication_date="2019-06-11T00:00:00.000" last_update="2019-06-11T15:32:24.313" submission_date="2019-06-11T14:22:06.180" id="12022782" accession="SAMN12022782">
   <Ids>
     <Id db="BioSample" is_primary="1">SAMN12022782</Id>
     <Id db_label="Sample name">template_blank3_2018</Id>
     <Id db="SRA">SRS4946609</Id>
   </Ids>
   <Description>
     <Title>AA</Title>
     <Organism taxonomy_id="1628154" taxonomy_name="pollen metagenome">
       <OrganismName>pollen metagenome</OrganismName>
     </Organism>
   </Description>
   <Owner>
     <Name>Penn State University</Name>
     <Contacts>
       <Contact email="sponslerdb@gmail.com">
         <Name>
           <First>Douglas</First>
           <Last>Sponsler</Last>
         </Name>
       </Contact>
     </Contacts>
   </Owner>
   <Models>
     <Model>Metagenome or environmental</Model>
   </Models>
   <Package display_name="Metagenome or environmental; version 1.0">Metagenome.environmental.1.0</Package>
   <Attributes>
     <Attribute attribute_name="host" harmonized_name="host" display_name="host">honey bee colony</Attribute>
     <Attribute attribute_name="isolation_source" harmonized_name="isolation_source" display_name="isolation source">pollen</Attribute>
     <Attribute attribute_name="collection_date" harmonized_name="collection_date" display_name="collection date">2017-05-29</Attribute>
     <Attribute attribute_name="geo_loc_name" harmonized_name="geo_loc_name" display_name="geographic location">USA:Pennsylvania:Philadelphia</Attribute>
     <Attribute attribute_name="lat_lon" harmonized_name="lat_lon" display_name="latitude and longitude">39.950932 N 75.169833 W</Attribute>
     <Attribute attribute_name="replicate">27</Attribute>
   </Attributes>
   <Links/>
   <Status status="live" when="2019-06-11T14:22:06.180"/>
 </BioSample>
 </BioSampleSet>
```

### JSON ###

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

### XML ###

```
%efetch -db bioproject -id PRJNA51625  -format full -mode xml
<?xml version="1.0" ?>
<RecordSet><DocumentSummary uid="51625">
    <Project>
        <ProjectID>
            <ArchiveID accession="PRJNA51625" archive="NCBI" id="51625"/>
        </ProjectID>
        <ProjectDescr>
            <Name>Epichloe festucae Fl1</Name>
            <Title>Epichloe festucae Fl1 genome sequencing</Title>
            <ProjectReleaseDate>2011-09-19T00:00:00Z</ProjectReleaseDate>
            <LocusTagPrefix biosample_id="SAMN02981348">EFESTFL1</LocusTagPrefix>
        </ProjectDescr>
        <ProjectType>
            <ProjectTypeSubmission>
                <Target capture="eWhole" material="eGenome" sample_scope="eMonoisolate">
                    <Organism species="35717" taxID="877507">
                        <OrganismName>Epichloe festucae Fl1</OrganismName>
                        <Strain>Fl1</Strain>
                        <Supergroup>eEukaryotes</Supergroup>
                        <GenomeSize units="Kb">35800.000000</GenomeSize>
                    </Organism>
                </Target>
                <Method method_type="eSequencing"/>
                <Objectives>
                    <Data data_type="eAssembly"/>
                </Objectives>
                <ProjectDataTypeSet>
                    <DataType>Genome sequencing and assembly</DataType>
                </ProjectDataTypeSet>
            </ProjectTypeSubmission>
        </ProjectType>
    </Project>
    <Submission submitted="2010-08-19">
        <Description>
            <!-- Submitter information has been removed -->
            <Organization role="owner" type="center">
                <Name abbr="University of Kentucky">University of Kentucky</Name>
                <!-- Contact information has been removed -->
            </Organization>
            <Access>public</Access>
        </Description>
    </Submission>
</DocumentSummary>

</RecordSet>
```

### JSON ###


## DRA/SUBMISSION ##
## DRA/STUDY ## 
## DRA/RUN ##
## DRA/SAMPLE ##
## DRA/EXPERIMENT ## 
## DRA/ANALYSIS ##

## JGA/Study ##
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
## JGA/Dataset ##
あとで
## JGA/Policy ##
あとで
## GEA ##
あとで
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
* http://ddbj.nig.ac.jp/ontologies/taxonomy/1148

```
{
  "identifier" : "1148",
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