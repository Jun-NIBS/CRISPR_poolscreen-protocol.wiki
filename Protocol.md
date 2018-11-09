* Genome-wide CRISPR-Cas9 screens
* 1.The lentiviral gRNA plasmid library for genome-wide CRISPR-Cas9 screen was obtained from Addgene (#50947)33; amplification of the library and preparation of the lentivirus were performed following the protocol provided by Addgene.  ###质粒文库购买
* 2.In brief, 1 μl of library DNA (10 ng μl−1) was used to transform 25 μl of electrocompetent E. coli (TaKaRa). Transformed colonies (>6 × 107) were scraped off the Luria-Bertani (LB) plates into the media, and plasmids were exacted by using the GoldHi EndoFree Plasmid Maxi Kit (CWBIO). 
* ###sgRNA质粒文库扩增与抽提
* 3.To prepare the virus library, 293T cells in the 15-cm dish were transfected with 25 μg of library DNA together with 15 μg of psPAX2 and 10 μg of pMD2.G. 
* ###lenti-virus package慢病毒包装
* 4.Eight hours after transfection, the media were changed to high-serum DMEM (20% FBS with 25 mM HEPES). Another 40 h later, the media (from twenty 15-cm dishes of transfected cells) were collected and centrifuged at 3,000 r.p.m. for 10 min. The supernatant was filtered through a 0.22-μm membrane and aliquots of 30 ml were stored at −80 °C.
* ###转染8h后换液，高血清！！（20%FBS），40h小时后收培养基，离心，收上清，过0.22um滤膜，分装30ml然后冻-80℃。
* In the pilot experiment, the volume of the lentivirus library required for achieving an MOI of 0.3 for infecting the target cell line was determined in the 12-well plate format.       ###12-well plate测MOI。

* For the large scale screen, Tlr4−/− iBMDM cells stably expressing the Cas9 protein were seeded in the 15-cm dish (2 × 10^6 cells in 20 ml media per dish) and a total of 2 × 107 cells were infected with the gRNA lentivirus library.  
* ###20ml的media，一个大盘  ，共10盘的细胞，一次感染。

* Sixty hours after infection, cells were re-seeded at a density of 1 × 10^5ml−1 in fresh media supplemented with 5 μg ml−1puromycin (to eliminate non-infected cells). 

* After 6 to 8 days, ∼3 × 10^8cells from five culture dishes were electroporated with LPS to trigger caspase-11-mediated pyroptosis9, or stimulated with LFn–BsaK/protective antigen (PA) to induce caspase-1-mediated pyroptosis4; another 3 × 108 cells were left untreated as the control sample. Each screen was repeated another time. 
* ### LPS实验组筛选

* Surviving cells were collected after growing to near 90% confluence and lysed in the SNET buffer (20 mM Tris-HCL(pH 8.0), 5 mM EDTA, 400 mM NaCl, 400 µg ml−1 Proteinase K and 1% SDS).    ###富集细胞回收，裂解

* Genomic DNAs of each group of cells were prepared by using the phenol-chloroform extraction and isopropanol precipitation method. The DNA was dissolved in H2O (4–5 μg μl−1) and used as the templates for amplification of the gRNA. 
* ##酚氯仿-异丙醇沉淀法抽提gDNA。

* The gRNAs were amplified by a two-step PCR method using the Titanium Taq DNA polymerase (Clontech Laboratories).  ###二轮PCR/巢式PCR）-Hiseq2500建库。
* In the first step, six 50-μl PCR reactions (each containing 50 μg of genomic DNA template) were performed with the forward primer 50bp-F and the reverse primer 50bp-R; the PCR program used is 94 ° C for 180 s, 16 cycles of 94 ° C for 30 s, 60 ° C for 10 s and 72 ° C for 25 s, and a final 2-min extension at 68 ° C.                                     
* ###第一轮用50bp-F//50bp-R扩增。
* Products of the first-step PCR were pooled together and used as the template for the second-step PCR. Also six 50-μl PCR reactions (each containing 1 μl of the first-step PCR product) were performed with the forward primer Index-F and one of the reverse primers (Index-R1 to R6): Index-R1 for the control sample, Index-R2 for the replicate control sample, Index-R3 for the caspase-11 screen, Index-R4 for the replicate caspase-11 screen, Index-R5 for the caspase-1 screen and Index-R6 for the replicate caspase-1 screen.     ###六个index,分别标记3个筛选group的两个重复。
* The PCR program used is 94 ° C for 180 s, 18 cycles of 94 ° C for 30 s, 54 ° C for 10 s and 72 ° C for 18 s, and a final 2-min extension at 68 ° C. 
* Products of the second-step PCR reactions were subjected to electrophoresis on the 1.5% agarose gel; the DNAs (the 310-bp band) were extracted and sequenced at the HiSeq2500 instrument (Illumina) by using the 50-bp single-end sequencing protocol. The first 19 nucleotides from each sequencing read are the gRNA sequence recovered from the library.     ###Hiseq2500  测SE50即可。
* The frequency of each gRNA was obtained by dividing the gRNA read number by the total sample read number; the fold of enrichment was calculated by comparing the frequency of each gRNA in the experiment sample with that in the control sample. 
* ###fold change 计算方法。
* The top 50 gRNA hits from the caspase-11 screen were examined and 18 genes that are conserved in human and mouse were identified for siRNA knockdown validation in HeLa cells. HeLa cells expressed caspase-4 but not caspase-5 (Extended Data Fig. 1b) and respond robustly to cytosolic LPS9,10. 

* For each gene, a mixture of two independent siRNAs was used and the knockdown efficiency of 12 of those having mRNA expression in HeLa cells was confirmed. Importantly, only siRNAs targeting human GSDMD, besides the control CASP4-targeting siRNA, could efficiently block cytosolic LPS-induced pyroptosis (Extended Data Fig. 1c). When assayed individually, the two GSDMD-targeting siRNAs both showed potent inhibition of HeLa cell pyroptosis (Extended Data Fig. 1d).






* ref. https://www.nature.com/articles/nature15514#methods
