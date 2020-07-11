# DDBJ全レコードのJSONを設計する #
各レコード／オブジェクトについてElasticsearchロード用JSONを設計する
## 対象レコード
* JGA
* DRA
* BioProject
* BioSample
* Trad
* GEA
* Taxonomy
* JVar
* MetaboBank（予定）

## 関連情報 ##
* https://github.com/inutano/sra_metadata_toolkit (DBCLS太田さん)
* https://github.com/inutano/insdc-accessions
* MicrobeDB.jp BioSample JSON (DM4) モデル
* https://schema.org/mainEntity
* https://github.com/inutano/chip-atlas/tree/master/rdf
* https://gist.github.com/inutano/80cade97ae6375be9d0c4b5e48436642
* https://github.com/w3c/dxwg/wiki/Qualified-relations


## 基本構造 ##
* BioSample JSONに基づいた共通構造案
   * Setは配列で扱う
   * Mandatory Element: identifier, name, title, description, dateCreated, dateModified, datePublished, isPartOf
   * Optional Element:  organism, db_xrefs, attributes, qualifiers,...

```
  {
    "identifier": "",    # schema:identifier
    "type": "jga-dataset"# @type
    "isPartOf": "JGA",   # schema:isPartOf, foaf:primaryTopic
    "url": "",           # schema:url
    "sameAs": "",        # schema:sameAs, (secondary)url
    "dateCreated": "",   # schema:dateCreated
    "dateModified": "",  # schema:dateModified
    "datePublished": "", # schema:datePublished
    "name": "",          # schema:name
    "title": "",         # ddbj:title
    "description": "",   # schema:description
    "organism": {        # ddbj:organism
      "type": "Taxonomy", # @type
      "name": "Homo sapiens",
      "identifier": "9606"
      }         
    "dbXrefs": [              # ddbj:dbXrefs, dcat:relation
      {
        "type": "jga-study", # @type
        "identifier": "xxxx" # schema:identifier
        "url": "",
      }
    ],
    distribution: [          #schema:distribution
      {
        type: "DataDownload",
        encodingFormat: "JSON",
        contentUrl: "https%3A%2F%2Fddbj.nig.ac.jp%2Fresource%2Fjga-dataset%2FJGAD00000000059.json"
      },
      {
        type: "DataDownload",
        encodingFormat: "JSON-LD",
        contentUrl: "https%3A%2F%2Fddbj.nig.ac.jp%2Fresource%2Fjga-dataset%2FJGAD00000000059.jsonld"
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

### XML ###
```
%efetch -db sra -id SRX7050853
<?xml version="1.0"  ?>
<EXPERIMENT_PACKAGE_SET>
<EXPERIMENT_PACKAGE><EXPERIMENT accession="SRX7050853" alias="CFsamples1"><IDENTIFIERS><PRIMARY_ID>SRX7050853</PRIMARY_ID></IDENTIFIERS><TITLE>cfDNA in CF</TITLE><STUDY_REF accession="SRP226811"><IDENTIFIERS><PRIMARY_ID>SRP226811</PRIMARY_ID></IDENTIFIERS></STUDY_REF><DESIGN><DESIGN_DESCRIPTION>plasma cfDNA sequencing</DESIGN_DESCRIPTION><SAMPLE_DESCRIPTOR accession="SRS5567808"><IDENTIFIERS><PRIMARY_ID>SRS5567808</PRIMARY_ID></IDENTIFIERS></SAMPLE_DESCRIPTOR><LIBRARY_DESCRIPTOR><LIBRARY_NAME>CFsamples1</LIBRARY_NAME><LIBRARY_STRATEGY>WGS</LIBRARY_STRATEGY><LIBRARY_SOURCE>GENOMIC</LIBRARY_SOURCE><LIBRARY_SELECTION>RANDOM</LIBRARY_SELECTION><LIBRARY_LAYOUT><SINGLE/></LIBRARY_LAYOUT></LIBRARY_DESCRIPTOR></DESIGN><PLATFORM><ILLUMINA><INSTRUMENT_MODEL>NextSeq 550</INSTRUMENT_MODEL></ILLUMINA></PLATFORM></EXPERIMENT><SUBMISSION lab_name="Virology" center_name="University of Washington Laboratory Medicine" accession="SRA984354" alias="SUB6448963"><IDENTIFIERS><PRIMARY_ID>SRA984354</PRIMARY_ID></IDENTIFIERS></SUBMISSION><Organization type="institute"><Name>University of Washington Laboratory Medicine</Name><Address postal_code="98102"><Department>Virology</Department><Institution>University of Washington Laboratory Medicine</Institution><Street>1616 Eastlake Ave E</Street><City>Seattle</City><Sub>WA</Sub><Country>United States of America</Country></Address><Contact email="gerbix@gmail.com"><Address postal_code="98102"><Department>Virology</Department><Institution>University of Washington Laboratory Medicine</Institution><Street>1616 Eastlake Ave E</Street><City>Seattle</City><Sub>WA</Sub><Country>United States of America</Country></Address><Name><First>Alexander</First><Last>Greninger</Last></Name></Contact></Organization><STUDY center_name="BioProject" alias="PRJNA578933" accession="SRP226811"><IDENTIFIERS><PRIMARY_ID>SRP226811</PRIMARY_ID><EXTERNAL_ID namespace="BioProject" label="primary">PRJNA578933</EXTERNAL_ID></IDENTIFIERS><DESCRIPTOR><STUDY_TITLE>cfDNA sequencing in cystic fibrosis</STUDY_TITLE><STUDY_TYPE existing_study_type="Other"/><STUDY_ABSTRACT>Plasma cfDNA reads mapping to bacteria in select cystic fibrosis patients</STUDY_ABSTRACT></DESCRIPTOR></STUDY><SAMPLE alias="CFsamples" accession="SRS5567808"><IDENTIFIERS><PRIMARY_ID>SRS5567808</PRIMARY_ID><EXTERNAL_ID namespace="BioSample">SAMN13087590</EXTERNAL_ID></IDENTIFIERS><TITLE>CF</TITLE><SAMPLE_NAME><TAXON_ID>646099</TAXON_ID><SCIENTIFIC_NAME>human metagenome</SCIENTIFIC_NAME></SAMPLE_NAME><SAMPLE_LINKS><SAMPLE_LINK><XREF_LINK><DB>bioproject</DB><ID>578933</ID><LABEL>PRJNA578933</LABEL></XREF_LINK></SAMPLE_LINK></SAMPLE_LINKS><SAMPLE_ATTRIBUTES><SAMPLE_ATTRIBUTE><TAG>host</TAG><VALUE>Homo sapiens</VALUE></SAMPLE_ATTRIBUTE><SAMPLE_ATTRIBUTE><TAG>isolation_source</TAG><VALUE>sputum</VALUE></SAMPLE_ATTRIBUTE><SAMPLE_ATTRIBUTE><TAG>collection_date</TAG><VALUE>2018</VALUE></SAMPLE_ATTRIBUTE><SAMPLE_ATTRIBUTE><TAG>geo_loc_name</TAG><VALUE>USA: Seattle</VALUE></SAMPLE_ATTRIBUTE><SAMPLE_ATTRIBUTE><TAG>lat_lon</TAG><VALUE>47.60 N 122.33 W</VALUE></SAMPLE_ATTRIBUTE><SAMPLE_ATTRIBUTE><TAG>BioSampleModel</TAG><VALUE>Metagenome or environmental</VALUE></SAMPLE_ATTRIBUTE></SAMPLE_ATTRIBUTES></SAMPLE><Pool><Member member_name="" accession="SRS5567808" sample_name="CFsamples" sample_title="CF" spots="868" bases="65100" tax_id="646099" organism="human metagenome"><IDENTIFIERS><PRIMARY_ID>SRS5567808</PRIMARY_ID><EXTERNAL_ID namespace="BioSample">SAMN13087590</EXTERNAL_ID></IDENTIFIERS></Member></Pool><RUN_SET><RUN accession="SRR10340787" alias="CFbacterial.fastq" total_spots="868" total_bases="65100" size="112212" load_done="true" published="2019-10-24 19:43:17" is_public="true" cluster_name="public" static_data_available="1"><IDENTIFIERS><PRIMARY_ID>SRR10340787</PRIMARY_ID></IDENTIFIERS><EXPERIMENT_REF accession="SRX7050853"><IDENTIFIERS/></EXPERIMENT_REF><Pool><Member member_name="" accession="SRS5567808" sample_name="CFsamples" sample_title="CF" spots="868" bases="65100" tax_id="646099" organism="human metagenome"><IDENTIFIERS><PRIMARY_ID>SRS5567808</PRIMARY_ID><EXTERNAL_ID namespace="BioSample">SAMN13087590</EXTERNAL_ID></IDENTIFIERS></Member></Pool><SRAFiles><SRAFile cluster="public" filename="CFbacterial.fastq" url="https://sra-pub-src-2.s3.amazonaws.com/SRR10340787/CFbacterial.fastq.1" size="200691" date="2019-10-24 11:02:27" md5="8259fe427e30d320ce3c0e80ab6e7d8e" semantic_name="fastq" supertype="Original" sratoolkit="0"><Alternatives url="https://sra-pub-src-2.s3.amazonaws.com/SRR10340787/CFbacterial.fastq.1" free_egress="worldwide" access_type="anonymous" org="AWS"/><Alternatives url="gs://sra-pub-src-2/SRR10340787/CFbacterial.fastq.1" free_egress="gs.US" access_type="gcp identity" org="GCP"/></SRAFile><SRAFile cluster="public" filename="SRR10340787" url="https://sra-download.ncbi.nlm.nih.gov/traces/sra71/SRR/010098/SRR10340787" size="113447" date="2019-10-24 11:02:36" md5="0363235e31140005deff7d24d53f0525" semantic_name="run" supertype="Primary ETL" sratoolkit="1"><Alternatives url="https://sra-download.ncbi.nlm.nih.gov/traces/sra71/SRR/010098/SRR10340787" free_egress="worldwide" access_type="anonymous" org="NCBI"/><Alternatives url="s3://sra-pub-run-9/SRR10340787/SRR10340787.1" free_egress="s3.us-east-1" access_type="aws identity" org="AWS"/><Alternatives url="gs://sra-pub-run-9/SRR10340787/SRR10340787.1" free_egress="gs.US" access_type="gcp identity" org="GCP"/></SRAFile></SRAFiles><CloudFiles><CloudFile filetype="fastq" provider="gs" location="gs.US"/><CloudFile filetype="fastq" provider="s3" location="s3.us-east-1"/><CloudFile filetype="run" provider="gs" location="gs.US"/><CloudFile filetype="run" provider="s3" location="s3.us-east-1"/></CloudFiles><Statistics nreads="2" nspots="868"><Read index="0" count="868" average="75" stdev="0"/><Read index="1" count="0" average="0" stdev="0"/></Statistics><Databases><Database><Table name="SEQUENCE"><Statistics source="meta"><Rows count="868"/><Elements count="65100"/></Statistics></Table></Database></Databases><Bases cs_native="false" count="65100"><Base value="A" count="16826"/><Base value="C" count="15866"/><Base value="G" count="15967"/><Base value="T" count="16441"/><Base value="N" count="0"/></Bases></RUN></RUN_SET></EXPERIMENT_PACKAGE>
</EXPERIMENT_PACKAGE_SET>
```
### JSON ###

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

```
{
identifier: "JGAD00000000059",
type: "jga-dataset",
url: "https%3A%2F%2Fddbj.nig.ac.jp%2Fresource%2Fjga-dataset%2FJGAD00000000059",
sameAs: null,
isPartOf: "jga",
organism: {
  name: "Homo sapiens",
  identifier: "9606"
  },
dbXrefs: [
{ identifier: "JGAP00000000001", type: "POLICY", url: "https%3A%2F%2Fddbj.nig.ac.jp%2Fresource%2FPOLICY%2FJGAP00000000001"},
{ identifier: "JGAS00000000059", type: "JGA_STUDY", url: "https%3A%2F%2Fddbj.nig.ac.jp%2Fresource%2FJGA_STUDY%2FJGAS00000000059"}
],
properties: {
  center_name: "Individual",
  DESCRIPTION: "RNA-Seq and DNA methylation data of human non-alcoholic fatty liver disease",
  TITLE: "Human non-alcoholic fatty liver disease, RNA-Seq, DNA methylation analysis",
  accession: "JGAD00000000059",
  POLICY_REF: {
    refcenter: "nbdc",
    accession: "JGAP00000000001",
    refname: "JGAP00000000001"
  }
},
distribution: [
  { type: "DataDownload", encodingFormat: "JSON", contentUrl: "https%3A%2F%2Fddbj.nig.ac.jp%2Fresource%2Fjga-dataset%2FJGAD00000000059.json"},
  { type: "DataDownload", encodingFormat: "JSON-LD", contentUrl: "https%3A%2F%2Fddbj.nig.ac.jp%2Fresource%2Fjga-dataset%2FJGAD00000000059.jsonld"}
],
dateCreated: "2016-06-23 00:33:19.175935",
dateModified: "2017-10-31 07:46:25.174",
datePublished: "2017-03-09 04:55:22.259881"
}
```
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