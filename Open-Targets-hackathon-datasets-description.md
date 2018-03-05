# Open Targets and PharmaProjects gene-indication pairs

## PharmaProjects gene-indication pairs

Filename: [Pprojects_drugs_TTlabel.csv](https://storage.googleapis.com/biodata-west-hackathon/version1/Pprojects_drugs_TTlabel.csv)
Number of rows (including header): **14549**
 
**Note this data is interpreted from Pharmaprojects XML output (as of 5Aug2017) and cannot be kept in any form beyond the period of this workshop. Errors in interpretation may have occurred.**

| Column name         | Description |
| --------------------|-------------| 
| target_indication | Target indication pair |
| ensembl_gene_id | target identifier (ENSEMBL) |
| disease_id | disease identifier (EFO) |
| entrez_id | target identifier (EntrezGene) |
| MeSH_ID | disease identifier (Medical Subject Heading) |
| Disease Type | Neoplasm (cancer) or Non-Neoplasm |
| Clinical Label_PP (Succeeded; Clinical Failure; In Progress Clinical) | Indicates the best reported outcome for any asset for this target-indication pair |
| Furthest Phase | Indicates the furthest reported phase for any asset for this target-indication pair. This includes assets reported as In Progress Clinical |
| Therapeutic Direction (Activator; Inhibitor; Mixed/Unknown) | Indicates the collective nature of the assets if >90% are in the same direction |
| Indication with First Clinical Outcome of Target (Y;N) | Indicates whether the indication was the first one with a reported clinical outcome for the indicated target |
| Types of Assets (Selective; Non-Selective) | Indicated whether the assets are reported by Pharamaprojects to be against a single target or multiple targets |
| Suggested Dataset Utility (Training; Test; Neither) | For those TIP pairs reported as First Clinical Outcomes, we have chosen ~80% of these as "Training" and 20% as "Test", doing our best to balance the indications attempted by each.  Note that outcome data is very highly correlated (similar diseases are subsequently attempted with assets against a successfully treated disease), and so typical cross-validation schemes are not useful |
	
## Open Targets gene-disease associations per datatype 

Filename:  [gene_disease_associations_datatypes_with_expression.csv](https://storage.googleapis.com/biodata-west-hackathon/version1/gene_disease_associations_datatypes_with_expression.csv)
Number of rows x columns: **2304670 rows x 18 columns**

This file is a dump of the Open Targets database summarising all the gene-disease associations per type of evidence (genetics, somatic mutations, transcriptomic studies, clinical trials, affected pathways, disease relevant animal model, text-mining).

For convenience, we have added the GTEx specific expression when known.

| Column name         | Description |
| --------------------|-------------|
| key                 | target-disease pair |
| entrez_id           | Entrez gene identifier |
| ensembl_gene_id     | Ensembl gene identifier |
| symbol              | gene symbol |
| disease_id          | disease identifier |
| disease_label       | disease name |
| is_direct  | Is the association drawn from a direct evidence or propagated based on the disease classification? |
| overall_score       | overall score of the association (aggregate the others) |
| genetic_association   | genetic association score
| somatic_mutation | somatic mutation score (from all somatic datasources)|
| known_drug | Clinical trial score based on ChEMBL evidence |
| rna_expression | mRNA differential expression score |
| affected_pathway | Affected pathways score (combines Reactome and SlapEnrich) |
| animal_model | Animal model score based on Phenodigm |
| literature | Europe PMC score |
| tissue_label| Relevant tissue name when known |
| source| GTEx v6 |
| max_fold_change| gene expression fold change (if mRNA expression in the indicated tissue for this gene is at least 5-fold above the median tissue and within 5-fold of the highest expression tissue) |
| expression_score | normalised gene expression score for max_fold_change | 

```shell
head -10 gene_disease_associations_datatype_with_expression.csv
,entrez_id,ensembl_gene_id,symbol,disease_id,disease_label,direct_association,overall_score,genetic_association,somatic_mutation,known_drug,rna_expression,affected_pathway,animal_model,literature,tissue_label,source,max_fold_change,expression_score
0,11162.0,ENSG00000170917,NUDT6,EFO_0002427,myeloid neoplasm,False,1.37716e-05,0.0,0.0,0.0,1.37716e-05,0.0,0.0,0.0,Unspecified,Unspecified,0.0,0
1,23049.0,ENSG00000157106,SMG1,EFO_0000405,digestive system disease,False,0.0810675861111,0.0,0.0,0.0,0.0,0.0,0.0,0.0810675861111,Unspecified,Unspecified,0.0,0
2,11162.0,ENSG00000170917,NUDT6,EFO_1000478,Pituitary Gland Adenoma,True,0.011032,0.0,0.0,0.0,0.0,0.0,0.0,0.011032,Unspecified,Unspecified,0.0,0
3,54498.0,ENSG00000088826,SMOX,Orphanet_586,Cystic fibrosis,True,0.0319529549508,0.0,0.0,0.0,0.0,0.0,0.0,0.0319529549508,Unspecified,Unspecified,0.0,0
4,11162.0,ENSG00000170917,NUDT6,EFO_1000018,bladder disease,False,0.02772,0.0,0.0,0.0,0.0,0.0,0.0,0.02772,Unspecified,Unspecified,0.0,0
5,4521.0,ENSG00000106268,NUDT1,EFO_0001071,lung carcinoma,True,0.157592774405,0.0,0.0,0.0,0.0,0.0,0.0,0.157592774405,Unspecified,Unspecified,0.0,0
6,1468.0,ENSG00000183048,SLC25A10,HP_0003110,Abnormality of urine homeostasis,False,0.020039,0.0,0.0,0.0,0.0,0.0,0.0,0.020039,Unspecified,Unspecified,0.0,0
7,64710.0,ENSG00000069275,NUCKS1,EFO_0000311,cancer,True,0.123851540634,0.00020651795,0.0,0.0,1.903e-06,0.0,0.0,0.123799699702,Unspecified,Unspecified,0.0,0
8,4914.0,ENSG00000198400,NTRK1,EFO_0004220,Chronic Hepatitis C infection,True,0.014578,0.0,0.0,0.0,0.0,0.0,0.0,0.014578,Unspecified,Unspecified,0.0,0
```

## Gene disease associations per datasource

Filename:  [gene_disease_associations_datasources_with_expression.csv](https://storage.googleapis.com/biodata-west-hackathon/version1/gene_disease_associations_datasource_with_expression.csv)
Number of rows x columns: ** 2304670 rows x 28 columns **

| Column name         | Description |
| --------------------|-------------|
| key                 | target-disease pair |
| entrez_id           | Entrez gene identifier |
| ensembl_gene_id     | Ensembl gene identifier |
| symbol              | gene symbol |
| disease_id          | disease identifier |
| disease_label       | disease name |
| is_direct  | Is the association drawn from a direct evidence or propagated based on the disease classification? |
| overall_score       | overall score of the association (aggregate the others) |
| expression_atlas    | Expression Atlas association score
| uniprot             | UniProt genetic score |
| gwas_catalog        | GWAS Catalog genetic score |
| phewas_catalog      | PheWAS Catalog genetic score |
| eva| EVA (ClinVar) genetic score |
| uniprot_literature| UniProt literature curated genetic score |
| genomics_england| Genomics England PanelApp genetic score |
| gene2phenotype| Gene2Phenotype genetic score |
| reactome| Reactome affected pathways score |
| slapenrich| SlapEnrich cancer affected pathways score |
| phenodigm| Phenodigm (Animal model) score |
| cancer_gene_census| Cancer Gene Census score |
| eva_somatic| EVA (ClinVar) somatic mutations score |
| uniprot_somatic| UniProt somatic mutations score |
| intogen| InToGEN cancer driver gene score |
| chembl| ChEMBL clinical trial score |
| europepmc| EuroPMC literature score |
| tissue_label| Relevant tissue name when known |
| source| GTEx v6 |
| max_fold_change| gene expression fold change (if mRNA expression in the indicated tissue for this gene is at least 5-fold above the median tissue and within 5-fold of the highest expression tissue) |
| expression_score | normalised gene expression score for max_fold_change | 

# Supplementary files for prediction methods

## Gene information 

Filename: [gene_info_qtq.csv](https://storage.googleapis.com/biodata-west-hackathon/version1/gene_info_qtq.csv)

All the gene features you might need to build your prediction model are stored in this file. 
It contains the symbol, identifiers (gene locus and protein), type (e.g. protein-coding or not), cellular location, protein class) of the genes as well as their Gene Ontology annotations.

| Column name         | Description |
| --------------------|-------------| 
| symbol | gene symbol |
| hgnc_id | HGNC official identifier |
| entrez_id |  Entrez gene identifier |
| ensembl_gene_id | ENSEMBL gene identifier |
| uniprot_id | UniProt protein identifier (note that there can be several proteins for one gene) |
| locus_type | type of this genomic locus |
| locus_group | group classification for this genomic locus |
| go_id | Gene Ontology (GO)  term identifier |
| go_label | Gene Ontology (GO) term name |
|evidence_type | evidence type according to GO (please refer to )|
|reported_count | how many times this type of evidence has been reported (useful for replicability) |
|protein_class | ChEMBL druggable genome classification of the protein |
|target_class | target class |
|topology_type | topology information |
|target_location | Cellular location |
|ExAC_LoF | Resilient to Loss of Function according to ExAC |
|pc_mouse_gene_identity | mouse ortholog |
|GTEX_median_all_tissues | median expression across all GTEx tissues |
|description | gene description |

## GTEx gene expression and disease relevance

Filename: [gene_disease_gtex_tissue_expression.csv.gz](https://storage.googleapis.com/biodata-west-hackathon/version1/gene_disease_gtex_tissue_expression.csv.gz)

This compressed file contains the relation between 2 important pieces of information to build the prediction model:
*  A) The relevant tissue for a disease from a systematic mining of the scientific literature (see [this scientific report by Vinod Kumar and colleagues at GSK](https://www.nature.com/articles/srep36205))
* B) The genes specifically expressed in the disease-affected tissue

Hence, it's possible to combine the tissue and expression in your model to assess if successful drug targets are also expressed at the protein-level.

| Column name         | Description |
| --------------------|-------------| 
| entrez_id |  Entrez gene identifier |
| ensembl_gene_id | ENSEMBL gene identifier |
| symbol | gene symbol |
| disease_id | disease identifier |
| disease_label | disease name |
| tissue_label | tissue name as described in GTEx |
| source | GTEx version 6 |
| max_fold_change | gene expression fold change (if mRNA expression in the indicated tissue for this gene is at least 5-fold above the median tissue and within 5-fold of the highest expression tissue) |
| expression_score | normalised gene expression score for max_fold_change | 

In the example below, the gene MUC7 is specifically expressed in the Salivary Gland.
```shell
gunzip -c gene_disease_gtex_tissue_expression.csv.gz | head -5
0,entrez_id,ensembl_gene_id,symbol,disease_id,disease_label,tissue_label,source,max_fold_change,expression_score
0,4589,ENSG00000171195,MUC7,EFO_0007383,Mumps virus infectious disease,Minor Salivary Gland,GTExv6,57385.21,0.99
1,4589,ENSG00000171195,MUC7,EFO_1000384,Mixed Tumor of the Salivary Gland,Minor Salivary Gland,GTExv6,57385.21,0.99
2,4589,ENSG00000171195,MUC7,EFO_0003826,salivary gland neoplasm,Minor Salivary Gland,GTExv6,57385.21,0.99
3,4589,ENSG00000171195,MUC7,EFO_1000344,Major Salivary Gland Carcinoma,Minor Salivary Gland,GTExv6,57385.21,0.99
```
We can double-check that on the [Open Targets portal](http://www.targetvalidation.org/target/ENSG00000171195):

![MUC7 RNA expression](https://github.com/opentargets/biodatawest_hackathon/raw/master/resources/MUC7_RNA_expression.png)

## Disease tissue location (EFO to Uberon)

Filename: [disease_uberon_location.csv](https://storage.googleapis.com/biodata-west-hackathon/version1/disease_uberon_location.csv)

Open Targets integrates disease, phenotype and anatomical information using controlled vocabularies organised in ontologies. The [Experimental Factor Ontology (EFO)](https://www.ebi.ac.uk/efo/) developed and maintained at EMBL-EBI is used extensively in Open Targets to annotate the evidence linking a gene to a disease, GWAS trait or phenotype. EFO contains information about the relevant tissue for a disease too. In this case, tissues are annotated using the [Uberon](http://uberon.github.io/) cross-species ontology which covers anatomical structures. The following file is an index of disease and the 'location' of the disease in a tissue.


| Column name         | Description |
| --------------------|-------------|
| disease_id | disease identifier |
| disease_location_id | UBERON location identifier |
| disease_location_label | UBERON location corresponding name |

For instance, the following rows:
```
41,EFO_0003760,UBERON_0000955,brain
42,EFO_1000310,UBERON_0000160,intestine
```
corresponds to 
* central nervous system cyst (EFO_0003760) located in the brain
* Juvenile Polyp (EFO_1000310) located in the intestine

You can use the anatomical location feature in your prediction method. 



