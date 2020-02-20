# KAAS (KEGG Automatic Annotation Server)

## 1.What sort of data is it? What sort of information does it offer us?

The KEGG Automatic Annotation Server (KAAS) is a tool that was developed to better assign K numbers and pathway mapping in KEGG Orthology (KO)database[1]. In the KEGG Orhotology system that data that is stored is are the KO elements which are ortholog groups connected to a gene product in the KEGG pathway diagram. The information offered in the KEGG orthology is genomes to their biological systems and environment.

## 2.When and where was it published? Was it published?
KAAS was originally published in [KAAS: an automatic genome annotation and pathway reconstruction server](https://academic.oup.com/nar/article/35/suppl_2/W182/2923177 ). It was last updated in 2015. 


## 3. Is this annotation set updated regularly or is it a static source?
Technically it is a tool that was last updated in 2015 but uses KEGG which was last updated in 2020.

## 4. Where can I find this data? (link to the download web address or ftp site or publication where it can be found)
Data can be found by submitting to the KASS Server and then can be downloaded when the job is complete from the job URL or can be sent by email. Job request link is found on the main web page [here](https://www.genome.jp/kegg/kaas/) 

## 5. How is the data formatted and released? Does it exist in some sort of standard file format?
Data is released in formate containing three parts. In the first part, the genes queried have their K numbers with them. In the second part, there is a BRITE hierarchy list that orders the genes that were annotated based on the BRITE database. Finally, there is a pathway map.


## 6. What identifiers are associated with these annotations?
Annotations use KEGG orthology (KO) identifiers