------------------------------------------------------------------------

title: “Tutoriel DADA2 - Analyse 16S PRJNA656591” subtitle: “Bactéries
endophytes de *Cuscuta campestris* (cuscute) et *Helianthus annuus*
(tournesol)” author: “Sana Mehri - UBO - Master MFA” date: “01/12/2026”
output: html\_document: keep\_md: true toc: true toc\_depth: 2
toc\_float: collapsed: false number\_sections: true theme: flatly
highlight: tango code\_folding: show df\_print: paged —

<style type="text/css">
/* Style de la page */
h1, h2 { color: #2E8B57; }
.title { color: #1b4d3e; }
blockquote { border-left: 5px solid #2E8B57; background: #eef7f1; padding: 10px 15px; }
pre { border-radius: 8px; }
table { margin: auto; }
/* Encadrés */
.article  { border-left: 6px solid #E69F00; background: #fff7e6; padding: 10px 15px; margin: 12px 0; border-radius: 4px; }
.pourquoi { border-left: 6px solid #2E8B57; background: #eef7f1; padding: 10px 15px; margin: 12px 0; border-radius: 4px; }
.lecture  { border-left: 6px solid #56B4E9; background: #eaf5fc; padding: 10px 15px; margin: 12px 0; border-radius: 4px; }
</style>

# L’article et son jeu de données

**Article analysé** : Avila AT, Van Laar TA, Constable JVH, Waselkov K.
2020. *16S rRNA gene diversity of bacterial endophytes in parasitic
Cuscuta campestris and its Helianthus annuus host.* Microbiology
Resource Announcements 9(43) : e00968-20. doi : 10.1128/MRA.00968-20.
Données : BioProject **PRJNA656591** (SRA).

## Question biologique

Les **endophytes** sont des bactéries qui vivent à l’**intérieur** des
tissus d’une plante sans (en général) la rendre malade. Ils influencent
la croissance, la physiologie et la santé de leur hôte.

La **cuscute** (*Cuscuta campestris*, « dodder » en anglais) est une
plante **parasite** sans racines : elle s’enroule autour de son hôte et
le pénètre avec des **suçoirs (haustoria)**. Par ces suçoirs, elle
prélève de l’eau et des nutriments, mais aussi, sans le vouloir, des
gènes, des ARNm, des signaux et même des virus.

La question de l’article : *quelles bactéries vivent dans la cuscute et
dans le tournesol, et le parasitisme change-t-il la communauté
d’endophytes du tournesol ?* On ne sait pas encore comment les
endophytes influencent les interactions parasite-hôte.

## Échantillonnage

- **Lieu et date** : bord d’une route à Huron (comté de Fresno,
  Californie), le 12 août 2017.
- **Matériel** : des tiges de tournesol, avec ou sans cuscute, et des
  tiges de cuscute.
- **39 échantillons** au total, répartis en 3 groupes :

<table>
<colgroup>
<col style="width: 33%" />
<col style="width: 33%" />
<col style="width: 33%" />
</colgroup>
<thead>
<tr>
<th>Groupe</th>
<th>Échantillons</th>
<th>n</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Parasite</strong> : cuscute</td>
<td>DodderB1 à B8</td>
<td>8</td>
</tr>
<tr>
<td><strong>Tournesol parasité</strong> (au-dessus du suçoir :
<em>Above</em>, au niveau du suçoir : <em>Down</em>)</td>
<td>InfectedAbove1-11, InfectedDown1-11</td>
<td>10 + 10</td>
</tr>
<tr>
<td><strong>Tournesol non parasité</strong> (zone équivalente au niveau
où serait le suçoir)</td>
<td>UninfectedDown1-13</td>
<td>11</td>
</tr>
</tbody>
</table>

## Méthode de laboratoire (résumé)

1.  **Stérilisation de surface** des tissus (PBS, éthanol 70 %, eau
    oxygénée) pour ne garder que les bactéries **internes** (on contrôle
    sur boîtes de Pétri que l’extérieur est bien stérile).
2.  **Extraction d’ADN**, puis **PCR nichée** (en deux temps) :
    - 1<sup>re</sup> PCR avec les amorces **799f / 1492r**, conçues pour
      **exclure les chloroplastes** ; on découpe sur gel la bande
      bactérienne (~750 pb) ;
    - 2<sup>e</sup> PCR avec **799f / 1115r** (amorces avec
      codes-barres) : bande de 300 à 400 pb, ce qui correspond aux
      régions variables **V5-V6** du gène de l’ARNr 16S.
3.  **Séquençage Illumina MiSeq 2 × 250 pb** (reads Forward et Reverse
    qui se chevauchent).

**Pourquoi une PCR si compliquée ?** Dans un tissu de plante, la
quantité d’ADN **de la plante elle-même** (noyau, chloroplastes,
mitochondries) est énorme par rapport à celle des bactéries. Sans
précaution, presque tous les reads viendraient de la plante. Les amorces
799f/1492r évitent les chloroplastes, mais **pas les mitochondries**
(origine bactérienne ancestrale) : on s’attend donc à retrouver des
reads « Mitochondria » à retirer, ce que tu as déjà vu dans ton
`head(taxa)`.

## Analyse de l’article et la nôtre

L’article a utilisé **QIIME2 (plugin DADA2)** : 10 pb retirées au début
des reads, reads coupés à 220 pb, taxonomie **SILVA v138**, puis
**phyloseq**, **vegan** et **ggplot2** pour les figures. Ici on refait
l’analyse **directement avec le package R DADA2** (le même algorithme),
avec **SILVA 138.2**. Les nombres de reads ne seront donc pas identiques
à ceux de la Table 1 de l’article (paramètres un peu différents), mais
les conclusions doivent être les mêmes. On le vérifie à l’étape 8.

**Résultats de l’article à retrouver** :

- Phyla dominants dans tous les échantillons : *Proteobacteria*,
  *Firmicutes*, *Bacteroidota*, *Actinobacteria*.
- Les communautés (distance de Bray-Curtis) diffèrent entre **tournesols
  parasités et non parasités** (PERMANOVA, P = 0,001) et entre **cuscute
  et tournesol** (PERMANOVA, P = 0,001).

# Packages

    library(dada2)         # pipeline de débruitage (coeur de l'analyse)
    library(phyloseq)      # objet et graphes de microbiome
    library(Biostrings)    # séquences ADN
    library(ggplot2)       # graphiques
    library(RColorBrewer)  # palettes de couleurs
    library(vegan)         # PERMANOVA (adonis2)

    theme_set(theme_bw())  # fond blanc avec quadrillage léger
    packageVersion("dada2")

    ## [1] '1.42.0'

# Fichiers de séquençage

Chaque échantillon a **deux fichiers** : `_1.fastq.gz` (reads Forward)
et `_2.fastq.gz` (reads Reverse).

    path <- "/home/rstudio/ADM_cc_2026/ADM_article"
    list.files(path)

    ##  [1] "article_dada.Rmd"                                                 
    ##  [2] "attendus.txt"                                                     
    ##  [3] "ena-file-download-read_run-PRJNA656591-fastq_ftp-20261007-0655.sh"
    ##  [4] "filtered"                                                         
    ##  [5] "presents.txt"                                                     
    ##  [6] "SRR12442257_1.fastq.gz"                                           
    ##  [7] "SRR12442257_2.fastq.gz"                                           
    ##  [8] "SRR12442258_1.fastq.gz"                                           
    ##  [9] "SRR12442258_2.fastq.gz"                                           
    ## [10] "SRR12442259_1.fastq.gz"                                           
    ## [11] "SRR12442259_2.fastq.gz"                                           
    ## [12] "SRR12442260_1.fastq.gz"                                           
    ## [13] "SRR12442260_2.fastq.gz"                                           
    ## [14] "SRR12442261_1.fastq.gz"                                           
    ## [15] "SRR12442261_2.fastq.gz"                                           
    ## [16] "SRR12442262_1.fastq.gz"                                           
    ## [17] "SRR12442262_2.fastq.gz"                                           
    ## [18] "SRR12442263_1.fastq.gz"                                           
    ## [19] "SRR12442263_2.fastq.gz"                                           
    ## [20] "SRR12442264_1.fastq.gz"                                           
    ## [21] "SRR12442264_2.fastq.gz"                                           
    ## [22] "SRR12442265_1.fastq.gz"                                           
    ## [23] "SRR12442265_2.fastq.gz"                                           
    ## [24] "SRR12442266_1.fastq.gz"                                           
    ## [25] "SRR12442266_2.fastq.gz"                                           
    ## [26] "SRR12442267_1.fastq.gz"                                           
    ## [27] "SRR12442267_2.fastq.gz"                                           
    ## [28] "SRR12442268_1.fastq.gz"                                           
    ## [29] "SRR12442268_2.fastq.gz"                                           
    ## [30] "SRR12442269_1.fastq.gz"                                           
    ## [31] "SRR12442269_2.fastq.gz"                                           
    ## [32] "SRR12442270_1.fastq.gz"                                           
    ## [33] "SRR12442270_2.fastq.gz"                                           
    ## [34] "SRR12442271_1.fastq.gz"                                           
    ## [35] "SRR12442271_2.fastq.gz"                                           
    ## [36] "SRR12442272_1.fastq.gz"                                           
    ## [37] "SRR12442272_2.fastq.gz"                                           
    ## [38] "SRR12442273_1.fastq.gz"                                           
    ## [39] "SRR12442273_2.fastq.gz"                                           
    ## [40] "SRR12442274_1.fastq.gz"                                           
    ## [41] "SRR12442274_2.fastq.gz"                                           
    ## [42] "SRR12442275_1.fastq.gz"                                           
    ## [43] "SRR12442275_2.fastq.gz"                                           
    ## [44] "SRR12442276_1.fastq.gz"                                           
    ## [45] "SRR12442276_2.fastq.gz"                                           
    ## [46] "SRR12442277_1.fastq.gz"                                           
    ## [47] "SRR12442277_2.fastq.gz"                                           
    ## [48] "SRR12442278_1.fastq.gz"                                           
    ## [49] "SRR12442278_2.fastq.gz"                                           
    ## [50] "SRR12442279_1.fastq.gz"                                           
    ## [51] "SRR12442279_2.fastq.gz"                                           
    ## [52] "SRR12442280_1.fastq.gz"                                           
    ## [53] "SRR12442280_2.fastq.gz"                                           
    ## [54] "SRR12442281_1.fastq.gz"                                           
    ## [55] "SRR12442281_2.fastq.gz"                                           
    ## [56] "SRR12442282_1.fastq.gz"                                           
    ## [57] "SRR12442282_2.fastq.gz"                                           
    ## [58] "SRR12442283_1.fastq.gz"                                           
    ## [59] "SRR12442283_2.fastq.gz"                                           
    ## [60] "SRR12442284_1.fastq.gz"                                           
    ## [61] "SRR12442284_2.fastq.gz"                                           
    ## [62] "SRR12442285_1.fastq.gz"                                           
    ## [63] "SRR12442285_2.fastq.gz"                                           
    ## [64] "SRR12442286_1.fastq.gz"                                           
    ## [65] "SRR12442286_2.fastq.gz"                                           
    ## [66] "SRR12442287_1.fastq.gz"                                           
    ## [67] "SRR12442287_2.fastq.gz"                                           
    ## [68] "SRR12442288_1.fastq.gz"                                           
    ## [69] "SRR12442288_2.fastq.gz"                                           
    ## [70] "SRR12442289_1.fastq.gz"                                           
    ## [71] "SRR12442289_2.fastq.gz"                                           
    ## [72] "SRR12442290_1.fastq.gz"                                           
    ## [73] "SRR12442290_2.fastq.gz"                                           
    ## [74] "SRR12442291_1.fastq.gz"                                           
    ## [75] "SRR12442291_2.fastq.gz"                                           
    ## [76] "SRR12442292_1.fastq.gz"                                           
    ## [77] "SRR12442292_2.fastq.gz"                                           
    ## [78] "SRR12442293_1.fastq.gz"                                           
    ## [79] "SRR12442293_2.fastq.gz"                                           
    ## [80] "SRR12442294_1.fastq.gz"                                           
    ## [81] "SRR12442294_2.fastq.gz"                                           
    ## [82] "SRR12442295_1.fastq.gz"                                           
    ## [83] "SRR12442295_2.fastq.gz"

    # sort() garantit que Forward et Reverse restent dans le même ordre (appariés)
    fnFs <- sort(list.files(path, pattern = "_1.fastq.gz", full.names = TRUE))
    fnRs <- sort(list.files(path, pattern = "_2.fastq.gz", full.names = TRUE))

    # Identifiant SRR = partie du nom de fichier avant le "_"
    sample.names <- sapply(strsplit(basename(fnFs), "_"), function(x) x[1])
    head(sample.names)

    ## [1] "SRR12442257" "SRR12442258" "SRR12442259" "SRR12442260" "SRR12442261"
    ## [6] "SRR12442262"

    length(sample.names)   # 39 échantillons, comme dans l'article

    ## [1] 39

# Qualité des reads

**Comment lire ce graphe** : l’axe x est la position dans le read, l’axe
y le score de qualité (Q30 = 1 erreur pour 1000 bases). La ligne verte
est la médiane. On coupe là où la qualité chute. Le **Reverse** est
presque toujours de moins bonne qualité que le Forward : c’est pourquoi
on le coupe plus court (200 pb contre 240 pb).

    plotQualityProfile(fnFs[1:2])

<img src="PRJNA656591_dada2_v4_files/figure-markdown_strict/unnamed-chunk-5-1.png" alt="" style="display: block; margin: auto;" />

    plotQualityProfile(fnRs[1:2])

<img src="PRJNA656591_dada2_v4_files/figure-markdown_strict/unnamed-chunk-5-2.png" alt="" style="display: block; margin: auto;" />

# Filtrage et découpe

    filtFs <- file.path(path, "filtered", paste0(sample.names, "_F_filt.fastq.gz"))
    filtRs <- file.path(path, "filtered", paste0(sample.names, "_R_filt.fastq.gz"))
    names(filtFs) <- sample.names
    names(filtRs) <- sample.names

    # truncLen    : longueur de coupe (Forward, Reverse)
    # maxN = 0    : aucun N accepté (exigence de DADA2)
    # maxEE       : nombre max d'erreurs attendues par read
    # truncQ = 2  : coupe au premier score de qualité <= 2
    # rm.phix     : retire le PhiX (contrôle ajouté dans le séquenceur Illumina)
    out <- filterAndTrim(fnFs, filtFs, fnRs, filtRs,
                          truncLen = c(240, 200),
                          maxN = 0, maxEE = c(2, 2), truncQ = 2,
                          rm.phix = TRUE, compress = TRUE, multithread = FALSE)

    knitr::kable(head(out), caption = "Reads avant (reads.in) et après (reads.out) filtrage")

<table>
<caption>Reads avant (reads.in) et après (reads.out) filtrage</caption>
<thead>
<tr>
<th style="text-align: left;"></th>
<th style="text-align: right;">reads.in</th>
<th style="text-align: right;">reads.out</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;">SRR12442257_1.fastq.gz</td>
<td style="text-align: right;">6336</td>
<td style="text-align: right;">5938</td>
</tr>
<tr>
<td style="text-align: left;">SRR12442258_1.fastq.gz</td>
<td style="text-align: right;">7577</td>
<td style="text-align: right;">7039</td>
</tr>
<tr>
<td style="text-align: left;">SRR12442259_1.fastq.gz</td>
<td style="text-align: right;">1059</td>
<td style="text-align: right;">993</td>
</tr>
<tr>
<td style="text-align: left;">SRR12442260_1.fastq.gz</td>
<td style="text-align: right;">6369</td>
<td style="text-align: right;">6042</td>
</tr>
<tr>
<td style="text-align: left;">SRR12442261_1.fastq.gz</td>
<td style="text-align: right;">780</td>
<td style="text-align: right;">731</td>
</tr>
<tr>
<td style="text-align: left;">SRR12442262_1.fastq.gz</td>
<td style="text-align: right;">4580</td>
<td style="text-align: right;">4269</td>
</tr>
</tbody>
</table>

**Comparaison avec l’article** : ils ont retiré 10 pb au début de chaque
read et coupé à 220 pb (`trimLeft = 10`, `truncLen = c(220, 220)` en
DADA2 « pur »). Nos paramètres sont un peu différents (240/200, sans
`trimLeft`) : on garde donc plus de reads Forward, ce qui explique en
partie les écarts de la Table 1.

# Modèle d’erreurs

DADA2 **apprend les erreurs de séquençage propres à ce jeu de données**
(une fois pour le Forward, une fois pour le Reverse), puis s’en sert
pour distinguer une vraie variation biologique d’une erreur.

    errF <- learnErrors(filtFs, multithread = TRUE)

    ## 88288800 total bases in 367870 reads from 39 samples will be used for learning the error rates.

    errR <- learnErrors(filtRs, multithread = TRUE)

    ## 73574000 total bases in 367870 reads from 39 samples will be used for learning the error rates.

    # Points = erreurs observées ; ligne noire = modèle appris ; ligne rouge = attendu théorique.
    # Le modèle (noir) doit bien suivre les points, et l'erreur doit baisser quand la qualité monte.
    plotErrors(errF, nominalQ = TRUE)

<img src="PRJNA656591_dada2_v4_files/figure-markdown_strict/unnamed-chunk-7-1.png" alt="" style="display: block; margin: auto;" />

    plotErrors(errR, nominalQ = TRUE)

<img src="PRJNA656591_dada2_v4_files/figure-markdown_strict/unnamed-chunk-7-2.png" alt="" style="display: block; margin: auto;" />

Dans notre analyse, 39 échantillons (environ 368 000 reads) ont servi à
apprendre le modèle.

# Débruitage

    # Retrouve les vraies séquences (ASV) en corrigeant les erreurs de séquençage
    dadaFs <- dada(filtFs, err = errF, multithread = TRUE)

    ## Sample 1 - 5938 reads in 3131 unique sequences.
    ## Sample 2 - 7039 reads in 4575 unique sequences.
    ## Sample 3 - 993 reads in 731 unique sequences.
    ## Sample 4 - 6042 reads in 3601 unique sequences.
    ## Sample 5 - 731 reads in 569 unique sequences.
    ## Sample 6 - 4269 reads in 3154 unique sequences.
    ## Sample 7 - 9142 reads in 6354 unique sequences.
    ## Sample 8 - 8053 reads in 5653 unique sequences.
    ## Sample 9 - 15932 reads in 10842 unique sequences.
    ## Sample 10 - 27932 reads in 12487 unique sequences.
    ## Sample 11 - 18465 reads in 8934 unique sequences.
    ## Sample 12 - 22068 reads in 9693 unique sequences.
    ## Sample 13 - 11325 reads in 7717 unique sequences.
    ## Sample 14 - 9813 reads in 6630 unique sequences.
    ## Sample 15 - 23700 reads in 13857 unique sequences.
    ## Sample 16 - 10130 reads in 6530 unique sequences.
    ## Sample 17 - 13637 reads in 9197 unique sequences.
    ## Sample 18 - 21561 reads in 10115 unique sequences.
    ## Sample 19 - 19545 reads in 13568 unique sequences.
    ## Sample 20 - 922 reads in 739 unique sequences.
    ## Sample 21 - 305 reads in 263 unique sequences.
    ## Sample 22 - 374 reads in 318 unique sequences.
    ## Sample 23 - 210 reads in 180 unique sequences.
    ## Sample 24 - 270 reads in 224 unique sequences.
    ## Sample 25 - 385 reads in 331 unique sequences.
    ## Sample 26 - 263 reads in 218 unique sequences.
    ## Sample 27 - 5652 reads in 3603 unique sequences.
    ## Sample 28 - 21613 reads in 13237 unique sequences.
    ## Sample 29 - 196 reads in 179 unique sequences.
    ## Sample 30 - 8499 reads in 5715 unique sequences.
    ## Sample 31 - 7079 reads in 4132 unique sequences.
    ## Sample 32 - 9056 reads in 5759 unique sequences.
    ## Sample 33 - 19418 reads in 11466 unique sequences.
    ## Sample 34 - 13239 reads in 8188 unique sequences.
    ## Sample 35 - 11967 reads in 8125 unique sequences.
    ## Sample 36 - 13696 reads in 8439 unique sequences.
    ## Sample 37 - 8099 reads in 5085 unique sequences.
    ## Sample 38 - 4366 reads in 2791 unique sequences.
    ## Sample 39 - 5946 reads in 3852 unique sequences.

    dadaRs <- dada(filtRs, err = errR, multithread = TRUE)

    ## Sample 1 - 5938 reads in 2370 unique sequences.
    ## Sample 2 - 7039 reads in 3442 unique sequences.
    ## Sample 3 - 993 reads in 569 unique sequences.
    ## Sample 4 - 6042 reads in 2674 unique sequences.
    ## Sample 5 - 731 reads in 463 unique sequences.
    ## Sample 6 - 4269 reads in 2466 unique sequences.
    ## Sample 7 - 9142 reads in 4723 unique sequences.
    ## Sample 8 - 8053 reads in 4167 unique sequences.
    ## Sample 9 - 15932 reads in 8309 unique sequences.
    ## Sample 10 - 27932 reads in 8961 unique sequences.
    ## Sample 11 - 18465 reads in 6516 unique sequences.
    ## Sample 12 - 22068 reads in 7435 unique sequences.
    ## Sample 13 - 11325 reads in 5546 unique sequences.
    ## Sample 14 - 9813 reads in 4907 unique sequences.
    ## Sample 15 - 23700 reads in 9261 unique sequences.
    ## Sample 16 - 10130 reads in 4944 unique sequences.
    ## Sample 17 - 13637 reads in 6754 unique sequences.
    ## Sample 18 - 21561 reads in 7347 unique sequences.
    ## Sample 19 - 19545 reads in 10249 unique sequences.
    ## Sample 20 - 922 reads in 580 unique sequences.
    ## Sample 21 - 305 reads in 233 unique sequences.
    ## Sample 22 - 374 reads in 282 unique sequences.
    ## Sample 23 - 210 reads in 158 unique sequences.
    ## Sample 24 - 270 reads in 203 unique sequences.
    ## Sample 25 - 385 reads in 295 unique sequences.
    ## Sample 26 - 263 reads in 193 unique sequences.
    ## Sample 27 - 5652 reads in 2733 unique sequences.
    ## Sample 28 - 21613 reads in 9690 unique sequences.
    ## Sample 29 - 196 reads in 158 unique sequences.
    ## Sample 30 - 8499 reads in 4410 unique sequences.
    ## Sample 31 - 7079 reads in 3095 unique sequences.
    ## Sample 32 - 9056 reads in 4783 unique sequences.
    ## Sample 33 - 19418 reads in 10512 unique sequences.
    ## Sample 34 - 13239 reads in 6775 unique sequences.
    ## Sample 35 - 11967 reads in 6963 unique sequences.
    ## Sample 36 - 13696 reads in 6412 unique sequences.
    ## Sample 37 - 8099 reads in 3898 unique sequences.
    ## Sample 38 - 4366 reads in 2213 unique sequences.
    ## Sample 39 - 5946 reads in 3147 unique sequences.

    # Résultat du premier échantillon
    dadaFs[[1]]

    ## dada-class: object describing DADA2 denoising results
    ## 38 sequence variants were inferred from 3131 input unique sequences.
    ## Key parameters: OMEGA_A = 1e-40, OMEGA_C = 1e-40, BAND_SIZE = 16

**ASV ou OTU ?** Les OTU regroupent des séquences à 97 % de similarité.
Les **ASV** (*Amplicon Sequence Variants*) sont des séquences
**exactes**, résolues à 1 nucléotide près : plus précises et comparables
d’une étude à l’autre. Pour le premier échantillon, DADA2 a retrouvé
**38 ASV** à partir de 3131 séquences uniques : la plupart des séquences
uniques n’étaient que des erreurs de séquençage.

# Fusion F + R, table d’ASV et chimères

    # 1. Fusion des brins Forward et Reverse (ils se chevauchent)
    mergers <- mergePairs(dadaFs, filtFs, dadaRs, filtRs, verbose = TRUE)

    # 2. Table d'ASV : lignes = échantillons, colonnes = séquences
    seqtab <- makeSequenceTable(mergers)
    dim(seqtab)

    ## [1]   39 1723

    # 3. Suppression des chimères (artefacts de PCR formés de 2 séquences "collées")
    seqtab.nochim <- removeBimeraDenovo(seqtab, method = "consensus", multithread = TRUE, verbose = TRUE)

    # 4. Proportion de reads conservés après suppression des chimères
    sum(seqtab.nochim) / sum(seqtab)

    ## [1] 0.854136

**À retenir** : 884 séquences sur 1723 (environ 51 % des ASV) sont des
chimères, mais elles ne représentent que **environ 15 % des reads** (on
garde 85,4 %). Les chimères sont nombreuses en variétés mais **rares en
nombre de reads**. Ici la PCR nichée (deux PCR à la suite) favorise leur
formation.

# Suivi des reads à chaque étape

    getN <- function(x) sum(getUniques(x))
    track <- cbind(out, sapply(dadaFs, getN), sapply(dadaRs, getN), sapply(mergers, getN), rowSums(seqtab.nochim))
    colnames(track) <- c("input", "filtered", "denoisedF", "denoisedR", "merged", "nonchim")
    rownames(track) <- sample.names
    knitr::kable(head(track), caption = "Reads conservés à chaque étape (6 premiers échantillons)")

<table>
<caption>Reads conservés à chaque étape (6 premiers
échantillons)</caption>
<thead>
<tr>
<th style="text-align: left;"></th>
<th style="text-align: right;">input</th>
<th style="text-align: right;">filtered</th>
<th style="text-align: right;">denoisedF</th>
<th style="text-align: right;">denoisedR</th>
<th style="text-align: right;">merged</th>
<th style="text-align: right;">nonchim</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;">SRR12442257</td>
<td style="text-align: right;">6336</td>
<td style="text-align: right;">5938</td>
<td style="text-align: right;">5730</td>
<td style="text-align: right;">5880</td>
<td style="text-align: right;">5080</td>
<td style="text-align: right;">4793</td>
</tr>
<tr>
<td style="text-align: left;">SRR12442258</td>
<td style="text-align: right;">7577</td>
<td style="text-align: right;">7039</td>
<td style="text-align: right;">6409</td>
<td style="text-align: right;">6986</td>
<td style="text-align: right;">5373</td>
<td style="text-align: right;">4791</td>
</tr>
<tr>
<td style="text-align: left;">SRR12442259</td>
<td style="text-align: right;">1059</td>
<td style="text-align: right;">993</td>
<td style="text-align: right;">784</td>
<td style="text-align: right;">928</td>
<td style="text-align: right;">610</td>
<td style="text-align: right;">591</td>
</tr>
<tr>
<td style="text-align: left;">SRR12442260</td>
<td style="text-align: right;">6369</td>
<td style="text-align: right;">6042</td>
<td style="text-align: right;">5501</td>
<td style="text-align: right;">5897</td>
<td style="text-align: right;">4727</td>
<td style="text-align: right;">4326</td>
</tr>
<tr>
<td style="text-align: left;">SRR12442261</td>
<td style="text-align: right;">780</td>
<td style="text-align: right;">731</td>
<td style="text-align: right;">572</td>
<td style="text-align: right;">653</td>
<td style="text-align: right;">415</td>
<td style="text-align: right;">415</td>
</tr>
<tr>
<td style="text-align: left;">SRR12442262</td>
<td style="text-align: right;">4580</td>
<td style="text-align: right;">4269</td>
<td style="text-align: right;">3617</td>
<td style="text-align: right;">4214</td>
<td style="text-align: right;">2546</td>
<td style="text-align: right;">2414</td>
</tr>
</tbody>
</table>

    # Graphe en couleurs : reads restants à chaque étape, pour les 39 échantillons
    etapes <- colnames(track)
    suivi <- data.frame(Etape = factor(rep(etapes, each = nrow(track)), levels = etapes),
                        Reads = as.vector(track))

    ggplot(suivi, aes(x = Etape, y = Reads, fill = Etape)) +
      geom_boxplot(alpha = 0.8) +
      scale_y_log10() +                       # échelle log : grands écarts entre échantillons
      scale_fill_brewer(palette = "Blues") +
      labs(title = "Reads conservés à chaque étape du pipeline", y = "Nombre de reads (log)", x = NULL) +
      theme(legend.position = "none")

<img src="PRJNA656591_dada2_v4_files/figure-markdown_strict/unnamed-chunk-11-1.png" alt="" style="display: block; margin: auto;" />

# Métadonnées de l’article (Table 1)

Pour colorer les graphes par groupe biologique, on reprend la **Table 1
de l’article** : elle relie chaque identifiant SRR à son nom
d’échantillon, son espèce et son statut. On y ajoute les nombres de
reads publiés pour comparer avec notre analyse.

    meta <- data.frame(
      Echantillon = c("DodderB1", "DodderB2", "DodderB3", "DodderB4", "DodderB5", "DodderB6", "DodderB7", "DodderB8",
                      "InfectedAbove1", "InfectedAbove10", "InfectedAbove11", "InfectedAbove2", "InfectedAbove3",
                      "InfectedAbove4", "InfectedAbove6", "InfectedAbove7", "InfectedAbove8", "InfectedAbove9",
                      "InfectedDown1", "InfectedDown10", "InfectedDown11", "InfectedDown2", "InfectedDown3",
                      "InfectedDown4", "InfectedDown6", "InfectedDown7", "InfectedDown8", "InfectedDown9",
                      "UninfectedDown1", "UninfectedDown10", "UninfectedDown11", "UninfectedDown12",
                      "UninfectedDown13", "UninfectedDown2", "UninfectedDown3", "UninfectedDown4",
                      "UninfectedDown6", "UninfectedDown7", "UninfectedDown8"),
      SRR = paste0("SRR124422", c(95, 94, 83, 72, 62, 61, 60, 59,
                                  58, 57, 93, 92, 91, 90, 89, 88, 87, 86,
                                  85, 84, 82, 81, 80, 79, 78, 77, 76, 75,
                                  74, 73, 71, 70, 69, 68, 67, 66, 65, 64, 63)),
      # Nombres de reads publiés dans la Table 1 de l'article
      Reads_bruts_article = c(6309, 4605, 5973, 10660, 4580, 780, 6369, 1059,
                              7577, 6336, 8562, 15006, 13149, 14382, 21060, 9685, 7644, 9195,
                              209, 22916, 287, 420, 287, 246, 395, 333, 971, 20661,
                              23047, 14840, 25432, 10675, 12185, 23781, 19725, 29750, 17491, 8759, 10046),
      Reads_filtres_article = c(3775, 3358, 3763, 6479, 2291, 419, 4421, 637,
                                4932, 5024, 5338, 8254, 7045, 7793, 11832, 5773, 5098, 5537,
                                87, 13033, 129, 168, 134, 117, 182, 174, 517, 11716,
                                18520, 6883, 16125, 5634, 6183, 19594, 14828, 22466, 8438, 4875, 5408),
      stringsAsFactors = FALSE
    )
    stopifnot(nrow(meta) == 39)

    # Groupes biologiques déduits du nom de l'échantillon
    meta$Espece <- ifelse(grepl("^Dodder", meta$Echantillon), "Cuscuta campestris", "Helianthus annuus")
    meta$Statut <- ifelse(grepl("^Dodder", meta$Echantillon), "Parasite (cuscute)",
                   ifelse(grepl("^Infected", meta$Echantillon), "Tournesol parasité", "Tournesol non parasité"))
    meta$Statut <- factor(meta$Statut,
                          levels = c("Parasite (cuscute)", "Tournesol parasité", "Tournesol non parasité"))
    meta$Site <- ifelse(grepl("Above", meta$Echantillon), "Au-dessus du suçoir",
                 ifelse(grepl("Down", meta$Echantillon), "Au niveau du suçoir", "Sans objet"))

    # Une couleur fixe par groupe, réutilisée dans TOUS les graphes
    couleurs_statut <- c("Parasite (cuscute)"       = "#E69F00",   # orange
                         "Tournesol parasité"        = "#D55E00",   # rouge-orangé
                         "Tournesol non parasité"    = "#009E73")   # vert

    table(meta$Statut)

    ## 
    ##     Parasite (cuscute)     Tournesol parasité Tournesol non parasité 
    ##                      8                     20                     11

    # Vérification : nos reads bruts sont-ils ceux de la Table 1 ?
    verif <- data.frame(SRR = rownames(track), nos_reads_bruts = track[, "input"])
    verif <- merge(verif, meta[, c("SRR", "Echantillon", "Statut", "Reads_bruts_article", "Reads_filtres_article")], by = "SRR")
    cat("Reads bruts identiques à l'article pour", sum(verif$nos_reads_bruts == verif$Reads_bruts_article),
        "échantillons sur", nrow(verif), "\n")

    ## Reads bruts identiques à l'article pour 39 échantillons sur 39

    # Nos reads finaux (après chimères) vs reads "filtrés" de l'article
    verif$nos_reads_finaux <- track[verif$SRR, "nonchim"]

    ggplot(verif, aes(x = Reads_filtres_article, y = nos_reads_finaux, color = Statut)) +
      geom_abline(slope = 1, intercept = 0, linetype = 2, color = "grey50") +   # y = x
      geom_point(size = 3.5, alpha = 0.85) +
      scale_x_log10() + scale_y_log10() +
      scale_color_manual(values = couleurs_statut) +
      labs(title = "Reads finaux : notre analyse vs Table 1 de l'article",
           x = "Reads filtrés (article, QIIME2)", y = "Reads finaux (nous, DADA2 sous R)")

<img src="PRJNA656591_dada2_v4_files/figure-markdown_strict/unnamed-chunk-14-1.png" alt="" style="display: block; margin: auto;" />

Les points sont alignés près de la diagonale : notre pipeline et celui
de l’article **donnent des profondeurs de séquençage comparables**. On
voit aussi que les tournesols parasités prélevés **au niveau du suçoir**
ont presque tous très peu de reads (quelques centaines au plus, voir
`InfectedDown`), ce qui rend leur profil peu fiable.

# Taxonomie (SILVA 138.2)

    # Du règne au genre (comparaison avec la base de référence SILVA)
    taxa <- assignTaxonomy(seqtab.nochim,
                           "/home/rstudio/ADM_cc_2026/silva_nr99_v138.2_toGenus_trainset.fa.gz",
                           multithread = TRUE)

    # Ajout de l'espèce (seulement quand la correspondance est exacte)
    taxa <- addSpecies(taxa,
                       "/home/rstudio/ADM_cc_2026/silva_v138.2_assignSpecies.fa.gz")

    # On retire les noms de lignes (séquences ADN très longues) pour l'affichage
    taxa.print <- taxa
    rownames(taxa.print) <- NULL
    knitr::kable(head(taxa.print), caption = "Taxonomie des 6 premières ASV")

<table>
<caption>Taxonomie des 6 premières ASV</caption>
<colgroup>
<col style="width: 8%" />
<col style="width: 13%" />
<col style="width: 18%" />
<col style="width: 15%" />
<col style="width: 17%" />
<col style="width: 19%" />
<col style="width: 7%" />
</colgroup>
<thead>
<tr>
<th style="text-align: left;">Kingdom</th>
<th style="text-align: left;">Phylum</th>
<th style="text-align: left;">Class</th>
<th style="text-align: left;">Order</th>
<th style="text-align: left;">Family</th>
<th style="text-align: left;">Genus</th>
<th style="text-align: left;">Species</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;">Bacteria</td>
<td style="text-align: left;">Pseudomonadota</td>
<td style="text-align: left;">Gammaproteobacteria</td>
<td style="text-align: left;">Enterobacterales</td>
<td style="text-align: left;">Enterobacteriaceae</td>
<td style="text-align: left;">Escherichia-Shigella</td>
<td style="text-align: left;">NA</td>
</tr>
<tr>
<td style="text-align: left;">Bacteria</td>
<td style="text-align: left;">Pseudomonadota</td>
<td style="text-align: left;">Gammaproteobacteria</td>
<td style="text-align: left;">Enterobacterales</td>
<td style="text-align: left;">Enterobacteriaceae</td>
<td style="text-align: left;">NA</td>
<td style="text-align: left;">NA</td>
</tr>
<tr>
<td style="text-align: left;">Bacteria</td>
<td style="text-align: left;">Pseudomonadota</td>
<td style="text-align: left;">Gammaproteobacteria</td>
<td style="text-align: left;">Enterobacterales</td>
<td style="text-align: left;">Enterobacteriaceae</td>
<td style="text-align: left;">Escherichia-Shigella</td>
<td style="text-align: left;">NA</td>
</tr>
<tr>
<td style="text-align: left;">Bacteria</td>
<td style="text-align: left;">Pseudomonadota</td>
<td style="text-align: left;">Alphaproteobacteria</td>
<td style="text-align: left;">Rickettsiales</td>
<td style="text-align: left;">Mitochondria</td>
<td style="text-align: left;">NA</td>
<td style="text-align: left;">NA</td>
</tr>
<tr>
<td style="text-align: left;">Bacteria</td>
<td style="text-align: left;">Pseudomonadota</td>
<td style="text-align: left;">Gammaproteobacteria</td>
<td style="text-align: left;">Enterobacterales</td>
<td style="text-align: left;">Enterobacteriaceae</td>
<td style="text-align: left;">Escherichia-Shigella</td>
<td style="text-align: left;">NA</td>
</tr>
<tr>
<td style="text-align: left;">Bacteria</td>
<td style="text-align: left;">Pseudomonadota</td>
<td style="text-align: left;">Gammaproteobacteria</td>
<td style="text-align: left;">Enterobacterales</td>
<td style="text-align: left;">Enterobacteriaceae</td>
<td style="text-align: left;">NA</td>
<td style="text-align: left;">NA</td>
</tr>
</tbody>
</table>

**Attention aux noms de phyla.** SILVA 138.2 utilise les **nouveaux
noms** : *Pseudomonadota* (= *Proteobacteria*), *Bacillota* (=
*Firmicutes*), *Actinomycetota* (= *Actinobacteria*), *Bacteroidota*
(inchangé). L’article, avec SILVA v138, emploie les anciens noms. Ce
sont les **mêmes groupes**.

Dans les premières lignes, une ASV est classée dans la famille
**Mitochondria** (ordre Rickettsiales) : c’est de l’ADN **mitochondrial
de la plante**, à retirer. Beaucoup d’ASV n’ont pas de genre (`NA`) :
c’est normal pour des endophytes mal représentés dans les bases de
référence.

# Objet phyloseq

    # 1. Métadonnées SRA du projet
    samdf <- read.csv("/home/rstudio/ADM_cc_2026/SraRunTable.csv", header = TRUE, row.names = "Run")

    # 2. Même ordre que la table d'ASV (indispensable)
    samdf <- samdf[rownames(seqtab.nochim), ]

    # 3. On ajoute les groupes de l'article (Table 1), en reliant par l'identifiant SRR
    idx <- match(rownames(samdf), meta$SRR)
    stopifnot(!anyNA(idx))        # tous les SRR doivent être retrouvés
    samdf$Echantillon <- meta$Echantillon[idx]
    samdf$Espece      <- meta$Espece[idx]
    samdf$Statut      <- meta$Statut[idx]
    samdf$Site        <- meta$Site[idx]

    # 4. Objet phyloseq complet
    ps <- phyloseq(otu_table(seqtab.nochim, taxa_are_rows = FALSE),
                   sample_data(samdf),
                   tax_table(taxa))

    # 5. Séquences ADN de référence + renommage des ASV (ASV1, ASV2...)
    dna <- Biostrings::DNAStringSet(taxa_names(ps))
    names(dna) <- taxa_names(ps)
    ps <- merge_phyloseq(ps, dna)
    taxa_names(ps) <- paste0("ASV", seq(ntaxa(ps)))

    ps

    ## phyloseq-class experiment-level object
    ## otu_table()   OTU Table:         [ 839 taxa and 39 samples ]
    ## sample_data() Sample Data:       [ 39 samples by 41 sample variables ]
    ## tax_table()   Taxonomy Table:    [ 839 taxa by 7 taxonomic ranks ]
    ## refseq()      DNAStringSet:      [ 839 reference sequences ]

**Un objet phyloseq** regroupe en un seul objet : la table d’abondance
des ASV (`otu_table`), la taxonomie (`tax_table`), les métadonnées des
échantillons (`sample_data`) et les séquences (`refseq`). Toutes les
analyses suivantes partent de lui.

# Reads de l’hôte (mitochondries et chloroplastes)

    # Origine de chaque ASV : bactérie endophyte ou organite de la plante ?
    tx <- as.data.frame(tax_table(ps))
    reads_asv <- taxa_sums(ps)

    type <- ifelse(!is.na(tx$Family) & tx$Family == "Mitochondria", "Mitochondries (hôte)",
            ifelse(!is.na(tx$Order) & tx$Order == "Chloroplast", "Chloroplastes (hôte)",
            ifelse(!is.na(tx$Kingdom) & tx$Kingdom == "Bacteria", "Bactéries endophytes",
                   "Autres / non classés")))

    part <- data.frame(Origine = names(tapply(reads_asv, type, sum)),
                       Reads = as.numeric(tapply(reads_asv, type, sum)))
    part$Pourcentage <- round(100 * part$Reads / sum(part$Reads), 1)
    knitr::kable(part, caption = "Origine des reads avant nettoyage")

<table>
<caption>Origine des reads avant nettoyage</caption>
<thead>
<tr>
<th style="text-align: left;">Origine</th>
<th style="text-align: right;">Reads</th>
<th style="text-align: right;">Pourcentage</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: left;">Autres / non classés</td>
<td style="text-align: right;">3</td>
<td style="text-align: right;">0.0</td>
</tr>
<tr>
<td style="text-align: left;">Bactéries endophytes</td>
<td style="text-align: right;">222323</td>
<td style="text-align: right;">89.2</td>
</tr>
<tr>
<td style="text-align: left;">Chloroplastes (hôte)</td>
<td style="text-align: right;">1018</td>
<td style="text-align: right;">0.4</td>
</tr>
<tr>
<td style="text-align: left;">Mitochondries (hôte)</td>
<td style="text-align: right;">25986</td>
<td style="text-align: right;">10.4</td>
</tr>
</tbody>
</table>

    couleurs_origine <- c("Bactéries endophytes"  = "#2E8B57",
                          "Mitochondries (hôte)"  = "#E69F00",
                          "Chloroplastes (hôte)"  = "#56B4E9",
                          "Autres / non classés"  = "grey70")

    ggplot(part, aes(x = Origine, y = Pourcentage, fill = Origine)) +
      geom_col() +
      geom_text(aes(label = paste0(Pourcentage, " %")), vjust = -0.3) +
      scale_fill_manual(values = couleurs_origine) +
      labs(title = "Origine des reads avant nettoyage", x = NULL, y = "% des reads") +
      theme(legend.position = "none", axis.text.x = element_text(angle = 20, hjust = 1))

<img src="PRJNA656591_dada2_v4_files/figure-markdown_strict/unnamed-chunk-19-1.png" alt="" style="display: block; margin: auto;" />

Comme les amorces excluent les chloroplastes, ils doivent être **rares**
; les mitochondries peuvent rester visibles. On retire ces deux
catégories avant d’interpréter la communauté d’**endophytes
bactériens**.

# Nettoyage

    # Garder uniquement les Bactéries et exclure Mitochondries/Chloroplastes (ADN de l'hôte)
    ps.clean <- subset_taxa(ps, Kingdom == "Bacteria" &
                                (Family != "Mitochondria" | is.na(Family)) &
                                (Order != "Chloroplast" | is.na(Order)))

    # Un échantillon sans aucun read restant ferait échouer les proportions : on l'écarte
    ps.clean <- prune_samples(sample_sums(ps.clean) > 0, ps.clean)

    ps.clean   # 839 ASV avant nettoyage, 792 après dans notre analyse

    ## phyloseq-class experiment-level object
    ## otu_table()   OTU Table:         [ 792 taxa and 39 samples ]
    ## sample_data() Sample Data:       [ 39 samples by 41 sample variables ]
    ## tax_table()   Taxonomy Table:    [ 792 taxa by 7 taxonomic ranks ]
    ## refseq()      DNAStringSet:      [ 792 reference sequences ]

    # Reads restants par échantillon : les plus faibles donnent des profils peu fiables
    sort(sample_sums(ps.clean))

    ## SRR12442285 SRR12442279 SRR12442282 SRR12442280 SRR12442278 SRR12442281 
    ##          48          56          58          94         102         116 
    ## SRR12442277 SRR12442261 SRR12442276 SRR12442259 SRR12442262 SRR12442294 
    ##         124         394         469         566        2223        2644 
    ## SRR12442295 SRR12442283 SRR12442260 SRR12442264 SRR12442257 SRR12442286 
    ##        3418        3642        4208        4258        4464        4485 
    ## SRR12442288 SRR12442258 SRR12442293 SRR12442287 SRR12442263 SRR12442270 
    ##        4487        4590        4718        4942        5248        5679 
    ## SRR12442290 SRR12442269 SRR12442272 SRR12442273 SRR12442291 SRR12442292 
    ##        5797        5877        5985        6527        7160        7334 
    ## SRR12442265 SRR12442289 SRR12442284 SRR12442275 SRR12442267 SRR12442271 
    ##        7963        8578        9888       12120       13663       15118 
    ## SRR12442274 SRR12442268 SRR12442266 
    ##       16497       18370       20413

# Diversité alpha (complément)

L’article ne rapporte pas la diversité alpha ; on la calcule ici en
complément.

- **Observed** : nombre d’ASV (richesse)
- **Shannon** : richesse + régularité (plus c’est haut, plus la
  communauté est diverse)
- **Simpson** : proche de 1 = communauté très diverse

<!-- -->

    plot_richness(ps.clean, x = "Statut", color = "Statut",
                  measures = c("Observed", "Shannon", "Simpson")) +
      geom_boxplot(aes(fill = Statut), alpha = 0.3, outlier.shape = NA) +
      scale_color_manual(values = couleurs_statut) +
      scale_fill_manual(values = couleurs_statut) +
      labs(title = "Diversité alpha par groupe", x = NULL) +
      theme(axis.text.x = element_text(angle = 30, hjust = 1), legend.position = "none")

<img src="PRJNA656591_dada2_v4_files/figure-markdown_strict/unnamed-chunk-22-1.png" alt="" style="display: block; margin: auto;" />

Les échantillons avec très peu de reads (quelques dizaines à centaines)
ont mécaniquement peu d’ASV observées : une richesse faible peut
refléter un **manque de reads** plutôt qu’une vraie faible diversité. À
garder en tête avant de conclure.

# Composition taxonomique (comme la Fig. 1B de l’article)

L’article présente l’abondance relative des phyla chez la cuscute, le
tournesol parasité et le tournesol non parasité, en regroupant dans une
même catégorie les phyla **&lt; 1 %** et les ASV non classées. On refait
le même graphe.

    # Abondances relatives (somme = 1 par échantillon)
    ps.prop <- transform_sample_counts(ps.clean, function(otu) otu / sum(otu))

    df <- psmelt(ps.prop)   # 1 ligne = 1 ASV dans 1 échantillon
    df$Phylum <- as.character(df$Phylum)
    df$Phylum[is.na(df$Phylum)] <- "Non classé"

    # Abondance relative moyenne de chaque phylum sur l'ensemble des échantillons
    moy_phylum <- tapply(df$Abundance, df$Phylum, sum) / nsamples(ps.prop)
    rares <- names(moy_phylum)[moy_phylum < 0.01]

    df$Phylum_graphe <- ifelse(df$Phylum %in% rares | df$Phylum == "Non classé",
                               "< 1 % ou non classé", df$Phylum)

    # Ordre : du plus abondant au moins abondant, la catégorie "< 1 %" à la fin
    principaux <- setdiff(names(moy_phylum), c(rares, "Non classé"))
    ordre <- names(sort(moy_phylum[principaux], decreasing = TRUE))
    df$Phylum_graphe <- factor(df$Phylum_graphe, levels = c(ordre, "< 1 % ou non classé"))

    couleurs_phylum <- setNames(c(colorRampPalette(brewer.pal(9, "Set1"))(length(ordre)), "grey70"),
                                c(ordre, "< 1 % ou non classé"))
    round(sort(moy_phylum, decreasing = TRUE)[1:6], 3)   # phyla les plus abondants

    ##  Pseudomonadota  Actinomycetota       Bacillota    Bacteroidota 
    ##           0.694           0.154           0.089           0.042 
    ##    Deinococcota Acidobacteriota 
    ##           0.013           0.002

    # A. Par échantillon, séparé par groupe
    df$Echantillon <- factor(df$Echantillon, levels = meta$Echantillon)

    ggplot(df, aes(x = Echantillon, y = Abundance, fill = Phylum_graphe)) +
      geom_col(color = NA) +
      facet_grid(~ Statut, scales = "free_x", space = "free_x") +
      scale_fill_manual(values = couleurs_phylum) +
      labs(title = "Composition par phylum, échantillon par échantillon",
           x = NULL, y = "Abondance relative", fill = "Phylum") +
      theme(axis.text.x = element_text(angle = 90, vjust = 0.5, hjust = 1, size = 7),
            strip.background = element_rect(fill = "grey90"))

<img src="PRJNA656591_dada2_v4_files/figure-markdown_strict/unnamed-chunk-24-1.png" alt="" style="display: block; margin: auto;" />

    # B. Moyenne par groupe (une barre par groupe, comme dans la Fig. 1B)
    par_echant <- aggregate(Abundance ~ Statut + Phylum_graphe + Sample, data = df, FUN = sum)
    par_groupe <- aggregate(Abundance ~ Statut + Phylum_graphe, data = par_echant, FUN = mean)

    ggplot(par_groupe, aes(x = Statut, y = Abundance, fill = Phylum_graphe)) +
      geom_col(color = "white", width = 0.7) +
      scale_fill_manual(values = couleurs_phylum) +
      labs(title = "Abondance relative moyenne des phyla par groupe",
           x = NULL, y = "Abondance relative moyenne", fill = "Phylum") +
      theme(axis.text.x = element_text(angle = 15, hjust = 1))

<img src="PRJNA656591_dada2_v4_files/figure-markdown_strict/unnamed-chunk-25-1.png" alt="" style="display: block; margin: auto;" />

**À comparer avec l’article** : les phyla dominants doivent être
*Pseudomonadota* (*Proteobacteria*), *Bacillota* (*Firmicutes*),
*Bacteroidota* et *Actinomycetota* (*Actinobacteria*), dans tous les
groupes.

## Les 15 genres les plus abondants (complément)

    # On regroupe les ASV d'un même genre (les ASV sans genre sont écartées ici)
    ps.genre <- tax_glom(ps.prop, taxrank = "Genus", NArm = TRUE)
    top15 <- names(sort(taxa_sums(ps.genre), decreasing = TRUE))[1:15]
    ps.top <- prune_taxa(top15, ps.genre)

    dfg <- psmelt(ps.top)
    dfg$Genus <- as.character(dfg$Genus)
    dfg$Genus <- factor(dfg$Genus, levels = unique(dfg$Genus[order(-dfg$Abundance)]))
    dfg$Echantillon <- factor(dfg$Echantillon, levels = meta$Echantillon)

    couleurs_genre <- setNames(colorRampPalette(brewer.pal(12, "Paired"))(nlevels(dfg$Genus)),
                               levels(dfg$Genus))

    ggplot(dfg, aes(x = Echantillon, y = Abundance, fill = Genus)) +
      geom_col(color = NA) +
      facet_grid(~ Statut, scales = "free_x", space = "free_x") +
      scale_fill_manual(values = couleurs_genre) +
      labs(title = "15 genres les plus abondants", x = NULL, y = "Abondance relative") +
      theme(axis.text.x = element_text(angle = 90, vjust = 0.5, hjust = 1, size = 7),
            legend.text = element_text(face = "italic", size = 8),
            strip.background = element_rect(fill = "grey90"))

<img src="PRJNA656591_dada2_v4_files/figure-markdown_strict/unnamed-chunk-26-1.png" alt="" style="display: block; margin: auto;" />

# Diversité bêta (comme la Fig. 1A de l’article)

**Principe** : la distance de **Bray-Curtis** compare deux échantillons
selon les ASV présentes et leurs abondances (0 = communautés identiques
; 1 = aucune ASV en commun). Le **NMDS** représente ces distances sur un
plan : deux points proches ont des communautés semblables. Un **stress**
inférieur à 0,2 indique une représentation correcte.

    set.seed(123)   # le NMDS part d'une position aléatoire : on fixe pour reproduire le résultat
    ord <- ordinate(ps.prop, method = "NMDS", distance = "bray")

    ## Run 0 stress 0.1818374 
    ## Run 1 stress 0.2284266 
    ## Run 2 stress 0.1990997 
    ## Run 3 stress 0.1816057 
    ## ... New best solution
    ## ... Procrustes: rmse 0.02409797  max resid 0.1006443 
    ## Run 4 stress 0.1880478 
    ## Run 5 stress 0.1818371 
    ## ... Procrustes: rmse 0.02420351  max resid 0.1012012 
    ## Run 6 stress 0.1877415 
    ## Run 7 stress 0.1818378 
    ## ... Procrustes: rmse 0.02402818  max resid 0.1011785 
    ## Run 8 stress 0.1876002 
    ## Run 9 stress 0.1879984 
    ## Run 10 stress 0.1866926 
    ## Run 11 stress 0.1878483 
    ## Run 12 stress 0.1908391 
    ## Run 13 stress 0.1911708 
    ## Run 14 stress 0.1875992 
    ## Run 15 stress 0.2424283 
    ## Run 16 stress 0.1898157 
    ## Run 17 stress 0.1818375 
    ## ... Procrustes: rmse 0.02405546  max resid 0.1011835 
    ## Run 18 stress 0.2132528 
    ## Run 19 stress 0.192836 
    ## Run 20 stress 0.1815299 
    ## ... New best solution
    ## ... Procrustes: rmse 0.01580425  max resid 0.07891358 
    ## *** Best solution was not repeated -- monoMDS stopping criteria:
    ##     20: stress ratio > sratmax

    cat("Stress du NMDS :", round(ord$stress, 3), "\n")

    ## Stress du NMDS : 0.182

    # Comme dans l'article : forme = espèce, couleur = statut
    plot_ordination(ps.prop, ord, color = "Statut", shape = "Espece") +
      geom_point(size = 4.5, alpha = 0.85) +
      stat_ellipse(aes(group = Statut), linetype = 2, show.legend = FALSE) +
      scale_color_manual(values = couleurs_statut) +
      scale_shape_manual(values = c("Cuscuta campestris" = 17, "Helianthus annuus" = 16)) +
      labs(title = "NMDS - distance de Bray-Curtis",
           subtitle = paste("Stress =", round(ord$stress, 3)),
           color = "Statut", shape = "Espèce")

<img src="PRJNA656591_dada2_v4_files/figure-markdown_strict/unnamed-chunk-27-1.png" alt="" style="display: block; margin: auto;" />

## Tests statistiques (PERMANOVA)

La **PERMANOVA** teste si la composition des communautés diffère entre
groupes, en comparant la distance **entre** groupes à la distance **à
l’intérieur** des groupes (valeur de P obtenue par permutations).

    set.seed(123)

    # 1. Cuscute vs tournesol (tous les échantillons)
    dist_tous <- phyloseq::distance(ps.prop, method = "bray")
    meta_tous <- data.frame(sample_data(ps.prop))
    adonis2(dist_tous ~ Espece, data = meta_tous, permutations = 999)

    ## Permutation test for adonis under reduced model
    ## Permutation: free
    ## Number of permutations: 999
    ## 
    ## adonis2(formula = dist_tous ~ Espece, data = meta_tous, permutations = 999)
    ##          Df SumOfSqs      R2      F Pr(>F)    
    ## Model     1   1.4088 0.09685 3.9677  0.001 ***
    ## Residual 37  13.1372 0.90315                  
    ## Total    38  14.5459 1.00000                  
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

    # 2. Tournesols parasités vs non parasités (cuscute exclue)
    ps.tournesol <- subset_samples(ps.prop, Espece == "Helianthus annuus")
    dist_tournesol <- phyloseq::distance(ps.tournesol, method = "bray")
    meta_tournesol <- data.frame(sample_data(ps.tournesol))
    adonis2(dist_tournesol ~ Statut, data = meta_tournesol, permutations = 999)

    ## Permutation test for adonis under reduced model
    ## Permutation: free
    ## Number of permutations: 999
    ## 
    ## adonis2(formula = dist_tournesol ~ Statut, data = meta_tournesol, permutations = 999)
    ##          Df SumOfSqs      R2      F Pr(>F)    
    ## Model     1   1.4205 0.12517 4.1492  0.001 ***
    ## Residual 29   9.9283 0.87483                  
    ## Total    30  11.3488 1.00000                  
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

**Résultat de l’article** : différences significatives entre tournesols
parasités et non parasités (P = 0,001) et entre cuscute et tournesol (P
= 0,001).

Avec 999 permutations, **la plus petite valeur de P possible est 0,001**
(1 sur 1000) : cela veut dire qu’aucune permutation n’a donné un
résultat aussi extrême que les données réelles.

**Comment lire la sortie de `adonis2`** : `R2` = part de la variation
expliquée par le groupe ; `F` = rapport de variation entre/intra groupes
; `Pr(>F)` = valeur de P. Un P &lt; 0,05 indique des communautés
**significativement différentes**. Une PERMANOVA peut aussi être
significative si les groupes ont des **dispersions** différentes ;
`betadisper()` du package vegan permet de le vérifier.

# Conclusion

- Le pipeline DADA2 (filtrage, erreurs, débruitage, fusion, chimères) a
  été appliqué aux 39 échantillons du projet PRJNA656591.
- Les reads de **mitochondries** de l’hôte ont été retirés pour ne
  garder que les **bactéries endophytes**.
- À comparer avec l’article : phyla dominants (*Pseudomonadota*,
  *Bacillota*, *Bacteroidota*, *Actinomycetota*) et différences
  significatives entre groupes en Bray-Curtis (PERMANOVA).
- Limite : plusieurs échantillons (surtout les tournesols parasités **au
  niveau du suçoir**) ont très peu de reads, ce qui les rend peu
  fiables.

<!-- -->

    # Informations de session (versions des packages, pour la reproductibilité)
    sessionInfo()

    ## R version 4.6.2 (2026-10-29)
    ## Platform: x86_64-pc-linux-gnu
    ## Running under: Ubuntu 26.04.1 LTS
    ## 
    ## Matrix products: default
    ## BLAS:   /usr/lib/x86_64-linux-gnu/openblas-pthread/libblas.so.3 
    ## LAPACK: /usr/lib/x86_64-linux-gnu/openblas-pthread/libopenblasp-r0.3.32.so;  LAPACK version 3.12.0
    ## 
    ## locale:
    ##  [1] LC_CTYPE=en_US.UTF-8       LC_NUMERIC=C              
    ##  [3] LC_TIME=en_US.UTF-8        LC_COLLATE=en_US.UTF-8    
    ##  [5] LC_MONETARY=en_US.UTF-8    LC_MESSAGES=en_US.UTF-8   
    ##  [7] LC_PAPER=en_US.UTF-8       LC_NAME=C                 
    ##  [9] LC_ADDRESS=C               LC_TELEPHONE=C            
    ## [11] LC_MEASUREMENT=en_US.UTF-8 LC_IDENTIFICATION=C       
    ## 
    ## time zone: Etc/UTC
    ## tzcode source: system (glibc)
    ## 
    ## attached base packages:
    ## [1] stats4    stats     graphics  grDevices utils     datasets  methods  
    ## [8] base     
    ## 
    ## other attached packages:
    ##  [1] vegan_2.7-8         permute_0.10-1      RColorBrewer_1.1-3 
    ##  [4] ggplot2_4.0.4       phyloseq_1.58.0     DECIPHER_3.10.0    
    ##  [7] Biostrings_2.82.0   Seqinfo_1.4.0       XVector_0.54.0     
    ## [10] IRanges_2.48.0      S4Vectors_0.52.0    BiocGenerics_0.60.0
    ## [13] generics_0.1.4      dada2_1.42.0        Rcpp_1.1.2         
    ## 
    ## loaded via a namespace (and not attached):
    ##  [1] ade4_1.7-24              tidyselect_1.2.1        
    ##  [3] dplyr_1.2.1              farver_2.1.2            
    ##  [5] S7_1.0.0                 bitops_1.1-0            
    ##  [7] fastmap_1.2.0            GenomicAlignments_1.50.0
    ##  [9] digest_0.6.39            lifecycle_1.0.5         
    ## [11] pwalign_1.10.0           cluster_2.1.8.3         
    ## [13] survival_3.8-13          magrittr_2.0.5          
    ## [15] compiler_4.6.2           rlang_1.3.0             
    ## [17] tools_4.6.2              yaml_2.3.12             
    ## [19] igraph_2.3.4             data.table_1.18.6.1     
    ## [21] knitr_1.52               labeling_0.4.3          
    ## [23] interp_1.1-6             plyr_1.8.9              
    ## [25] ShortRead_1.72.0         BiocParallel_1.48.0     
    ## [27] withr_3.0.3              hwriter_1.3.2.1         
    ## [29] grid_4.6.2               latticeExtra_0.6-31     
    ## [31] multtest_2.70.0          biomformat_1.42.0       
    ## [33] gitcreds_0.1.2           scales_1.4.0            
    ## [35] iterators_1.0.14         MASS_7.3-66             
    ## [37] cli_3.6.6                rmarkdown_2.32          
    ## [39] crayon_1.5.3             otel_0.3.0              
    ## [41] RcppParallel_6.2.1       rstudioapi_0.19.0       
    ## [43] reshape2_1.4.5           DBI_1.3.0               
    ## [45] ape_5.8-1                stringr_1.6.0           
    ## [47] splines_4.6.2            parallel_4.6.2          
    ## [49] BiocManager_1.30.27      vctrs_0.7.3             
    ## [51] Matrix_1.7-6             jsonlite_2.0.0          
    ## [53] jpeg_0.1-11              foreach_1.5.2           
    ## [55] glue_1.8.1               codetools_0.2-20        
    ## [57] stringi_1.8.9            gtable_0.3.6            
    ## [59] deldir_2.0-4             GenomicRanges_1.66.0    
    ## [61] tibble_3.3.1             pillar_1.11.1           
    ## [63] htmltools_0.5.9          R6_2.6.1                
    ## [65] evaluate_1.0.5           lattice_0.23-1          
    ## [67] Biobase_2.74.0           png_0.1-9               
    ## [69] Rsamtools_2.30.0         cigarillo_1.4.0         
    ## [71] nlme_3.1-172             mgcv_1.9-5              
    ## [73] xfun_0.62                pkgconfig_2.0.3
