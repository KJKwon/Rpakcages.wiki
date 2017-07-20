# biomaRt Package  

### Quick Start  

    library("biomaRt")  
 
>Select database  
  
    ensembl = useMart("ensembl")  

>Check version of database  

    listDatasets(ensembl)  

                              dataset                                 description                version
    1         amexicanus_gene_ensembl                 Cave fish genes (AstMex102)              AstMex102
    2         mlucifugus_gene_ensembl                  Microbat genes (Myoluc2.0)              Myoluc2.0
    3          sharrisii_gene_ensembl      Tasmanian devil genes (Devil_ref v7.0)         Devil_ref v7.0
    4        cfamiliaris_gene_ensembl                       Dog genes (CanFam3.1)              CanFam3.1
    5          mmusculus_gene_ensembl                     Mouse genes (GRCm38.p5)              GRCm38.p5
    6            sscrofa_gene_ensembl                     Pig genes (Sscrofa10.2)            Sscrofa10.2



>Select one of database  

    mart = useMart(biomart = "ensembl", dataset = "hsapiens_gene_ensembl")  

>Check filters  
>**Filters use as input to the query**  
  
    filters = listFilters(ensembl)  
    filters = [1:5,]  
  
                                         name                                                      description
    1                         chromosome_name                                         Chromosome/scaffold name
    2                                   start                                                            Start
    3                                     end                                                              End
    4                              band_start                                                       Band Start
    5                                band_end                                                         Band End

>Check Attributes  
>**Attributes use as vector of one want to retrieve(output)**  

    attributes = listAttributes(ensembl)  
    attributes[1:10,]  

                                                                  name  
    1                                                  ensembl_gene_id  
    2                                            ensembl_transcript_id  
    3                                               ensembl_peptide_id  
    4                                                  ensembl_exon_id  
    5                                                      description  
    6                                                  chromosome_name  
    7                                                   start_position  
    8                                                     end_position  
    9                                                           strand  
    10                                                            band  
    11                                                transcript_start      

>Building biomaRt query  

    results = getBM(attributes = c("refseq_mrna", "hgnc_symbol"), filters = "refseq_mrna", values = geneList, mart = mart)  