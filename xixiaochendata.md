### Data update

#### **1. Functional variants** 

##### 1.1 GTEx eQTL

Old: None

Update: 

```bash
/BioII/xixiaochen/project/POSTAR3/human_hg38/human_RBP_CLIPdb_eCLIP.gene_annotation.GTEx_eQTL.hg38.txt
#chr	start	end	GTEx_eQTL.tissue_type	0 . tissue_type	eGene(s)	SNV	ref	alt	novel	GTEx_eQTL
#22.82 GB
```

##### 1.2 GTEx sQTL

Old: None

Update: 

```bash
/BioII/xixiaochen/project/POSTAR3/human_hg38/human_RBP_CLIPdb_eCLIP.gene_annotation.GTEx_sQTL.hg38.txt
#chr	start	end	GTEx_sQTL.tissue_type	0	. tissue_type	Intron(s)	SNV	ref	alt	novel	GTEx_sQTL
#13.93 GB
```

##### 1.3 ClinVar

Old:

```bash
/BioII/zhuyumin/backup/POSTAR2/database/human_hg38/human_disease/human_RBP_eCLIP.gene_annotation.ClinVar.hg38.txt
#chr	start	end	disease_ClinVar_1	0	. Disease Classified_criteria	Pathogenic	SNV	ref	alt PMID_24234437	
#217.6 MB
/BioII/zhuyumin/backup/POSTAR2/database/human_hg38/human_disease/human_RBP_CLIPdb.gene_annotation.ClinVar.hg38.txt
#chr	start	end	disease_ClinVar_2	0	. Disease Classified_criteria	Pathogenic	SNV	ref	alt PMID_24234437	
#101.1 MB
```

Update:

```bash
/BioII/xixiaochen/project/POSTAR3/human_hg38/human_RBP_CLIPdb_eCLIP.gene_annotation.ClinVar.hg38.txt
#chr	start	end	ClinVar	0	. Clinical_significance	novel	novel	SNV	ref	alt	ClinVar
#1.46 GB
```

#### 2. Cancer somatic mutations

##### 2.1 PanTCGA

Old: 

```bash
/BioII/zhuyumin/backup/POSTAR2/database/human_hg38/human_disease/human_RBP_CLIPdb.gene_annotation.TCGA_CancerWES.hg38.txt
#chr	start	end	TCGA_CancerWES_XXXXXXX	0	. Disease TCGA_sample_id	SNV	ref	alt dbSNP_id PMID_24390350
#5.34 GB
/BioII/zhuyumin/backup/POSTAR2/database/human_hg38/human_disease/human_RBP_eCLIP.gene_annotation.TCGA_CancerWES.hg38.txt
#chr	start	end	TCGA_CancerWES_XXXXXXX	0	. Disease TCGA_sample_id	SNV	ref	alt dbSNP_id PMID_24390350
#2.27 GB
```

```bash
/BioII/zhuyumin/backup/POSTAR2/database/human_hg38/human_disease/human_RBP_CLIPdb.gene_annotation.CancerWGS.hg38.txt
#chr	start	end	disease_CancerWGS_XXXXXXX	0	. Cancer_type	Tissue_type	TCGA_sample_id	SNV	ref	alt	PMID_23945592
#2.38 GB
/BioII/zhuyumin/backup/POSTAR2/database/human_hg38/human_disease/human_RBP_eCLIP.gene_annotation.CancerWGS.hg38.txt
#chr	start	end	disease_CancerWGS_XXXXXXX	0	. Cancer_type	Tissue_type	TCGA_sample_id	SNV	ref	alt	PMID_23945592
#897.1 MB
```

Update:

```bash
/BioII/xixiaochen/project/POSTAR3/human_hg38/human_RBP_CLIPdb_eCLIP.gene_annotation.PanTCGA.hg38.txt
#chr	start	end	PanTCGA	0	. Tumor_type	TCGA_sample_id	SNV	ref	alt	novel	PanTCGA.liftover_GRCh38
#7.04 GB
```

##### 2.2 PCAWG

Old: None

Update:

```bash
/BioII/xixiaochen/project/POSTAR3/human_hg38/human_RBP_CLIPdb_eCLIP.gene_annotation.PCAWG.hg38.txt
#chr	start	end	PCAWG	0	. Tumor_type	ICGC_sample_ID	SNV	ref	alt	novel	PCAWG.liftover_GRCh38
#4.54 GB
```

##### 2.3 CCLE

Old: None

Update:

```bash
/BioII/xixiaochen/project/POSTAR3/human_hg38/human_RBP_CLIPdb_eCLIP.gene_annotation.CCLE.hg38.txt
#chr	start	end	CCLE	0	. Tumor_type	CCLE_sample_ID	SNV	ref	alt	novel	CCLE.liftover_GRCh38
#2.17 GB
```

##### 2.4 COSMIC

Old:

```bash
/BioII/zhuyumin/backup/POSTAR2/database/human_hg38/human_disease/human_RBP_CLIPdb.gene_annotation.COSMIC.txt
#chr	start	end	disease_COSMIC_XXXXXX	0	. Cancer_type	Carcinoma	Score	SNV	ref	alt	COSMIC_Mutant
#3.19 G
/BioII/zhuyumin/backup/POSTAR2/database/human_hg38/human_disease/human_RBP_eCLIP.gene_annotation.COSMIC.hg38.txt
#chr	start	end	disease_COSMIC_XXXXXX	0	. Cancer_type	Carcinoma	Score	SNV	ref	alt	COSMIC_Mutant
#1.55 G
```

Update: None

#### 3. Disease-associated variants

##### 3.1 GWAS Catalog

Old:

```bash
/BioII/zhuyumin/backup/POSTAR2/database/human_hg38/human_disease/human_RBP_CLIPdb.gene_annotation.GWASdb2.hg38.txt
#chr	start	end	disease_GWASdb2_XXXXX	0	. Tissue	Cancer_type	P-value	dbSNP_id	ref	alt	PMID_XXXXXXXX
#84.6 MB
/BioII/zhuyumin/backup/POSTAR2/database/human_hg38/human_disease/human_RBP_eCLIP.gene_annotation.GWASdb2.hg38.txt
#chr	start	end	disease_GWASdb2_XXXXX	0	. Tissue	Cancer_type	P-value	dbSNP_id	ref	alt	PMID_XXXXXXXX
#17.1 MB
```

Update:

```bash
/BioII/xixiaochen/project/POSTAR3/human_hg38/human_RBP_CLIPdb_eCLIP.gene_annotation.GWAS_Catalog.hg38.txt
#chr	start	end	GWAS_Catalog	0	. GWAS_trait	GWAS_trait	NA	SNV	NA	NA	PMID_XXXXXXXX
#66.4 MB
```

##### 3.2 De novo mutations

Old: None

Update:

```bash
/BioII/xixiaochen/project/POSTAR3/human_hg38/human_RBP_CLIPdb_eCLIP.gene_annotation.denovo_db.hg38.txt
#chr	start	end	denovo_db	0	. Phenotype	Phenotype	SNV	ref	alt	novel	PMID_XXXXXXXX
#389.0 MB
```

#### 4. SNPs

##### 4.1 1000 Genomes

Old: None

Update:

```bash
/BioII/xixiaochen/project/POSTAR3/human_hg38/human_RBP_CLIPdb_eCLIP.gene_annotation.1KG.hg38.txt
#chr	start	end	AF=EAS,EUR,AFR,AMR,SAS	0	. ref	alt
#25.67 GB
```

##### 4.2 gnomAD

Old: None

Update:

```bash
/BioII/xixiaochen/project/POSTAR3/human_hg38/human_RBP_CLIPdb_eCLIP.gene_annotation.gnomAD.hg38.txt
#chr	start	end	AF	0	. ref	alt
#184.74 GB
```

##### 4.3 NCBI_SNP

Old:

```bash
/BioII/zhuyumin/backup/POSTAR2/database/human_hg38/human_SNP/human_RBP_CLIPdb.SNP.gene_annotation.hg38.txt
#chr	start	end	dbSNP_id	0	. ref	alt
#82.19 GB
/BioII/zhuyumin/backup/POSTAR2/database/human_hg38/human_SNP/human_RBP_eCLIP.SNP.gene_annotation.hg38.txt
#chr	start	end	dbSNP_id	0	. ref	alt
#16.95 GB
```

Update:

```bash
/BioII/xixiaochen/project/POSTAR3/human_hg38/human_RBP_CLIPdb_eCLIP.SNP.gene_annotation.hg38.txt
#chr	start	end	dbSNP_id	0	. ref	alt
#192.98 GB
```

#### 5. RNA editing

Old:

```bash
/BioII/zhuyumin/backup/POSTAR2/database/human_hg38/human_crosstalk/human_RBP_CLIPdb.RNAediting.gene_annotation.hg38.txt
#chr	start	end		human_RNAediting_XXX	0	strand 	Tissue_type	Editing_level
#874.4 MB
/BioII/zhuyumin/backup/POSTAR2/database/human_hg38/human_crosstalk/human_RBP_eCLIP.RNAediting.gene_annotation.hg38.txt
#chr	start	end		human_RNAediting_XXX	0	strand 	Tissue_type	Editing_level
#109.3 MB
```

Update:

```bash
/BioII/xixiaochen/project/POSTAR3/human_hg38/human_RBP_CLIPdb_eCLIP.gene_annotation.GTEx_RNA_editing.hg38.txt
#chr	start	end		GTEx_RNA_editing	0	strand 	Tissue_type	Editing_level
#7.30 GB
```

#### 6. Conserved RNA structures (CRSs)

Old: None

Update:

```bash
/BioII/xixiaochen/project/POSTAR3/human_hg38/human_RBP_CLIPdb_eCLIP.gene_annotation.CRS.hg38.txt
#chr	start	end		CRS	0	strand 	ID	Sequence	Structure
#1.57 GB

```