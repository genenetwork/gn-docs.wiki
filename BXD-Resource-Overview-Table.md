# BXD Resource Overview Table
## Data sets needing Arthur's help: Rows 20-24
#### Started March 26, 2019 (R Williams and P Prins)
#### This table way too big for markup to be an effective long term solution, but at least now we have a table architecture


| Index | GN Menu Type Name  | Data Source and Date | Systems | Study ID | Case or Strain | Data Type | Sex | Stage Age |  Treatment | GN IDs | N | Platform | Trait Rows | Transform | Units | Study Notes | N QTLs LOD>5 | Highest LRS | QC Notes | Contact | Public Status |
|------:| ------------------ |:---------------------|:--------|:--------:|:---------------|:--------|:---|:---------|:----------------|:-------|--:|:---------|-----------:|:----------|:------|:-------------|------------:|------------:|:---------|:--------|:--------|

|1| Phenotypes | BXD Phenotypes | all | GN602 | strain | diverse | both | adult | many | [GN602](http://gn1.genenetwork.org/webqtl/main.py?FormID=sharinginfo&GN_AccessionId=602) | 37 | many | 7563 | transform | units |  also includes some metagenomic and metabolite data | 264 | NA | work in progress | Robert Williams <rwilliams@uthsc.edu> |

|2| Genotypes | BXD Genotypes| genomics | GN600 | strain | DNA | both | adult | control | [GN600](http://datafiles.genenetwork.org/download/GN600/BXD_current.geno) | 198 | Affy, GigaMUGA, other | 7300 | transform | units | SNPs, SSLPs, eQTLs| NA | NA | upgrading with 152 full genome sequences | Robert Williams <rwilliams@uthsc.edu> |

|3| Adipose tissue, brown fat | EPFL/LISP (Oct2013) | metabolism | 178 | strain | mRNA | male | adult| control chow diet | [GN469](http://gn1.genenetwork.org/webqtl/main.py?FormID=sharinginfo&GN_AccessionId=469) | 37 | Affy Gene 2.0ST | 41345 | transform | units | gene level analysis | 1166 | 147.4 | QC by eQTL fine | Johan Auwerx <johan.auwerx@epfl.ch> |

|4| Adipose tissue, brown fat | EPFL/LISP (Oct2013) |metabolism | 178 | strain | mRNA | male | adult| control chow diet  |[GN470](http://gn1.genenetwork.org/webqtl/main.py?FormID=sharinginfo&GN_AccessionId=470) | 37 | Affy Gene 2.0ST | 269751 | transform | units | exon level analysis | 5943 | 144.9 | QC by eQTL fine | Johan Auwerx <johan.auwerx@epfl.ch> |

|5| Adipose tissue, white fat | EPFL/LISP (Feb2016)| metabolism | 427 | strain | mRNA | male| adult| high fat and chow diets | [GN777](http://gn1.genenetwork.org/webqtl/main.py?FormID=sharinginfo&GN_AccessionId=777) | 42 | Clariom D, Affy MTA 1.0 | 65770 | transform | units |gene level| 2514 | 159.9 | Corrected Mar 2019, now passes eQTL QC | Johan Auwerx <johan.auwerx@epfl.ch> |

|6| Adipose tissue, white fat | EPFL/LISP (Feb2016) | metabolism | 427 | strain | mRNA | male | adult | high fat diet|[GN778](http://gn1.genenetwork.org/webqtl/main.py?FormID=sharinginfo&GN_AccessionId=778) | 38 | Clariom D, Affy MTA 1.0 | 65770 | transform | units | gene level | 1887 | 142.6 | Corrected Mar 2019, now passes eQTL QC | Johan Auwerx <johan.auwerx@epfl.ch> |

|7|  Adipose tissue, white fat | EPFL/LISP (Feb2016) | metabolism | 427 | strain | mRNA | male| adult | control chow diet  | [GN778](http://gn1.genenetwork.org/webqtl/main.py?FormID=sharinginfo&GN_AccessionId=778) | 42 | Clariom D, Affy MTA 1.0 | 65770 | transform | units | gene level | 1443 | 124.2 | QC by eQTL fine | Johan Auwerx <johan.auwerx@epfl.ch> |

|8| Adipose tissue, brown fat | EPFL/ETHZ (Apr2016) |metabolism | 178 | strain |  proteome | male | adult| control chow diet | [GN797](http://gn1.genenetwork.org/webqtl/main.py?FormID=sharinginfo&GN_AccessionId=797) | 37 | Light SWATH | 2304 | transform | units | total proteome | 48 | 51.8 | QC by eQTL fine | Ruedi Aebersold <aebersold@imsb.biol.ethz.ch> |

|9|Adipose tissue, brown fat | EPFL/ETHZ (Apr2016) | metabolism | 178  | strain | proteome | male | adult| control chow diet | [GN798](http://gn1.genenetwork.org/webqtl/main.py?FormID=sharinginfo&GN_AccessionId=798) | 37 | Light SWATH | 2304 | transform | units | mitochondrial proteome | 16 | 36.8 | QC by eQTL fine | Ruedi Aebersold <aebersold@imsb.biol.ethz.ch> |

|10| Adrenal gland | INIA (Jun2012) | metabolism, endocrinology | 145 | strain | mRNA | both | adult | control chow diet | [GN388](http://gn1.genenetwork.org/webqtl/main.py?FormID=sharinginfo&GN_AccessionId=388) | 53 | Affy Gene 1.0ST | 34760 | transform | units | gene level | 1110 | 159.7 | QC by eQTL fine | Robert Williams <rwilliams@uthsc.edu> |

|11| Adrenal gland | INIA (Jun2012) | metabolism, endocrinology | 145 | strain |  mRNA | female | adult | control |[GN426](http://gn1.genenetwork.org/webqtl/main.py?FormID=sharinginfo&GN_AccessionId=426) | 50 | Affy Gene 1.0ST|34760 | transform | units | gene level | 700 | 132.6 | QC by eQTL fine | Robert Williams <rwilliams@uthsc.edu> |

|12| Adrenal gland | INIA (Jun 2012) | metabolism, endocrinology | 145 | strain |  mRNA | male | adult | control |[GN425](http://gn1.genenetwork.org/webqtl/main.py?FormID=sharinginfo&GN_AccessionId=425)| 46 | Affy Gene 1.0ST | 34760 | transform | units | gene level | 745 | 128.7 | QC by eQTL fine| Robert Williams <rwilliams@uthsc.edu> |

|13| Adrenal gland |  INIA (Jun2012) | metabolism, endocrinology | 145 | strain | mRNA | both |  adult | control | [GN334](http://gn1.genenetwork.org/webqtl/main.py?FormID=sharinginfo&GN_AccessionId=334) | 53 | Affy Gene 1.0ST | 241576 | transform | units | exon level | 7101 | 167.1 | QC by eQTL fine| Robert Williams <rwilliams@uthsc.edu> |

|14| Amygdala | INIA (Mar2011) | nervous system, brain |  101 | strain | mRNA | both | adult | control | [GN232](http://gn1.genenetwork.org/webqtl/main.py?FormID=sharinginfo&GN_AccessionId=232) | 50 | Affy Gene 1.0ST | 34790 | transform | units | gene level | 1658 | 158.6 | QC by eQTL fine | Robert Williams <rwilliams@uthsc.edu> |

|15| Amygdala | INIA (Nov2010) | nervous system, brain | 101 | strain | mRNA | both | adult | control | [GN280](http://gn1.genenetwork.org/webqtl/main.py?FormID=sharinginfo&GN_AccessionId=280) | 58 | Affy Gene 1.0ST | 34790 | transform | units | gene level | 1690 | 183.5 | QC by eQTL fine | Robert Williams <rwilliams@uthsc.edu> |

|16| Amygdala | INIA (Nov2010) | nervous system, brain | 101 | strain | mRNA | male | adult | control | [GN316](http://gn1.genenetwork.org/webqtl/main.py?FormID=sharinginfo&GN_AccessionId=316) | 56 | Affy Gene 1.0ST | 34790 | transform | units | gene level | 1118 | 159.0 | QC by eQTL fine | Robert Williams <rwilliams@uthsc.edu> |

|17| Amygdala | INIA (Nov2010) | nervous system, brain | 101 | strain | mRNA | female | adult | control | [GN315](http://gn1.genenetwork.org/webqtl/main.py?FormID=sharinginfo&GN_AccessionId=315) | 50 | Affy Gene 1.0ST | 34790 | transform | units | gene level | 1247 | 202.6 | QC by eQTL fine | Robert Williams <rwilliams@uthsc.edu> |

|18| Amygdala | INIA (Nov2010) | nervous system, brain | 101 | strain | mRNA | both | adult | control |[GN158](http://gn1.genenetwork.org/webqtl/main.py?FormID=sharinginfo&GN_AccessionId=158) |50| Affy Gene 1.0ST | 241576  | transform | units | exons level | 10094 | 233.0 | QC by eQTL fine | Robert Williams <rwilliams@uthsc.edu> |

|19| Bone Femur | UCLA (Jan2013) | musculoskeletal system, immune system | 101 | strain | mRNA | both | adult | control |[GN410](http://gn1.genenetwork.org/webqtl/main.py?FormID=sharinginfo&GN_AccessionId=410) | 97 | Illumina v1.1 | 46623 | transform | units | gene level | 673 | 123.0 | whole data includes HMDP n = 97 total, QC by eQTL fine| A Jake Lusis <jlusis@mednet.ucla.edu> |

|20| Bone Femur | Only BXD, UCLA (Jan2013) | musculoskeletal system, immune system | 101 | strain | mRNA | both | adult | control |[GN410](http://gn1.genenetwork.org/webqtl/main.py?FormID=sharinginfo&GN_AccessionId=410) | 32 | Illumina v1.1 | 46623 | transform | units | gene level | 673 | strain | 123.0 | please delete| A Jake Lusis <jlusis@mednet.ucla.edu> |

|21| Bone Femur | UTHSC (Oct2013) | musculoskeletal system, immune system | 183 | strain | mRNA | male | adult | control |[GN464](http://gn1.genenetwork.org/webqtl/main.py?FormID=sharinginfo&GN_AccessionId=464) | 40 | Affy Gene 2.0ST | 41345 | transform | units | gene level | NA | NA | QC problems, compute QTL REAPER| Weikuan Gu <wgu@uthsc.edu> |

|22| Bone Femur | UTHSC (Oct2013) | musculoskeletal system, immune system | 183 | strain | mRNA | male | adult | control |[GN465](http://gn1.genenetwork.org/webqtl/main.py?FormID=sharinginfo&GN_AccessionId=465) | 40 | Affy Gene 2.0ST | 269751 | transform | units | exon level | NA | NA | QC problems, compute QTL REAPER, no metadata, should add Study ID| Weikuan Gu <wgu@uthsc.edu> |

|23| Bone Femur | UTHSC (Oct2013) | musculoskeletal system, immune system | 183 | strain | mRNA | female | adult | control |[GN466](http://gn1.genenetwork.org/webqtl/main.py?FormID=sharinginfo&GN_AccessionId=466) | 40 | Affy Gene 2.0ST | 41345 | transform | units | gene level | NA | NA | QC problems, compute QTL REAPER, no metadata, should add Study ID | Weikuan Gu <wgu@uthsc.edu> |

|24| Bone Femur | UTHSC (Oct2013) | musculoskeletal system, immune system | 183 | strain | mRNA | female | adult | control |[GN467](http://gn1.genenetwork.org/webqtl/main.py?FormID=sharinginfo&GN_AccessionId=467) | 40 | Affy Gene 2.0ST | 269751 | transform | units | exon level | NA | NA | QC problems, compute QTL REAPER, no metadata, should add Study ID | Weikuan Gu <wgu@uthsc.edu> |

|25| Brain | UTHSC (Nov2012) | nervous system, brain | 157 | strain | RNA ribo-minus | both | adult | control |[GN164](http://gn1.genenetwork.org/webqtl/main.py?FormID=sharinginfo&GN_AccessionId=164) | 28 | RNAseq rRNA-depleted | 26408 | transform | units | gene level | 449 | 102.6 | SOLiD RPKM untrimmed, extensively error corrected | Robert Williams <rwilliams@uthsc.edu> |

|XX| Liver | UTHSC (Aug2018) | liver, metabolism, aging | XXXZ | case | mRNA polyA+ | female | older adults | CD and HFD |[GN843](http://gn1.genenetwork.org/webqtl/main.py?FormID=sharinginfo&GN_AccessionId=843) | 274 | RNAseq rRNA-depleted | 26408 | log2 RPKM | log2 | gene level | XXX | XXX.X | please run using GEMMA | Robert Williams <rwilliams@uthsc.edu> |

|XX| Hippocampus | UTHSC (May2015) | nervous system, brain | ADD | strain | mRNA | both | aged adult | control | [GN771](http://gn1.genenetwork.org/webqtl/main.py?FormID=sharinginfo&GN_AccessionId=711) | 57 | Affy Gene 1.0ST | 35556 | 8z+2 | log2 | gene level | 1931 | 206.6 | Likely uncorrected batch effect | Robert Williams <rwilliams@uthsc.edu> |


|XX| Hippocampus | UTHSC (Sep2012) | nervous system, brain | ADD | strain | mRNA | both | aged adult | control | [GN771](http://gn1.genenetwork.org/webqtl/main.py?FormID=sharinginfo&GN_AccessionId=711) | 57 | Affy Gene 1.0ST | 35556 | 8z+2 | log2 | gene level | 1931 | 206.6 | Likely uncorrected batch effect | Robert Williams <rwilliams@uthsc.edu> |
