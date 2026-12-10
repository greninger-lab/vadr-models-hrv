# <a name="documentation"></a>Human rhinovirus genome annotation

## [How to annotate HRV sequences with VADR](#howto)

## [HRV VADR model libraries](#hrvmodels)

## [Additional VADR documentation](#docs)

## [References](#reference)


---
## <a name="howto"></a>How to annotate HRV genomes with VADR

Steps for using VADR for HRV annotation:

1. Download and install VADR version 1.8 or later, following the
   instructions on this
   [page](https://github.com/ncbi/vadr/tree/master). Earlier versions
   do not have the `--ncf` option used in step 4. Versions before
   1.7.1, including 1.6.4 and 1.7, also reject the hrvA and hrvC model
   files, do not support the serotype classification used by these
   models, and do not have the `--r_file` option.
 
2. Clone the latest HRV VADR model library from this repository. <!-- (current release v1.0)<br/>-->
   `git clone git@github.com:greninger-lab/vadr-models-hrv.git`<br/>
   <!--or download the current release from [here](https://github.com/greninger-lab/vadr-models-hpiv/releases/tag/v1.0).</br>-->
   Note the path to the directory name created plus the "hrvA", "hrvB" or "hrvC"
   subdirectory (e.g. /path/to/vadr-models-hrv/hrvA) as `<hrv-models-dir-path>`
   for step 4.

3. Remove terminal ambiguous nucleotides from your
   input fasta sequence file using the `fasta-trim-terminal-ambigs.pl`
   script in `$VADRSCRIPTSDIR/miniscripts/`.

   To remove terminal ambiguous nucleotides from your sequence file
   `<input-fasta-file>` and to remove short and long sequences to create a new trimmed file
   `<trimmed-fasta-file>`, execute:

```
$VADRSCRIPTSDIR/miniscripts/fasta-trim-terminal-ambigs.pl --minlen 50 --maxlen 8000 <input-fasta-file> > <trimmed-fasta-file>
```        

4. Run the `v-annotate.pl` program on an input trimmed fasta file with
   HRV sequences using the recommended command below. In addition, you
   must indicate the HRV species hrvA, hrvB or hrvC as \<hrv-key\>.

```
v-annotate.pl -r --r_file <hrv-models-dir-path>/<hrv-key>.rpn.fa --ncf drop --nn_lowidclass 0.85 --mkey <hrv-key> --mdir <hrv-models-dir-path> <fasta-file-to-annotate> <output-directory-to-create>
```

   `--ncf drop` sets the policy for non-coding features (in these models the
   5' and 3' UTRs) that have a fatal alert: the feature is dropped from the
   output instead of the sequence failing. The default is `fail`, under which
   a complete genome whose UTR ends are incomplete or divergent fails on a
   LOW_FEATURE_SIMILARITY_START or LOW_FEATURE_SIMILARITY_END alert in a UTR
   even though its coding regions annotate correctly.

   `--nn_lowidclass 0.85` reports the LOW_ID_CLASSIFICATION_NN alert when a
   sequence is less than 85% identical to its most similar typed sequence
   (the default is 75%), which marks most sequences of another HRV species
   and of types not represented in the model.

   Notes on the results:
   * Each species has its own model library, and VADR does not check
     that a sequence belongs to the species you chose: short sequences
     of another species often pass. Choose \<hrv-key\> from your own
     species assignment, for example by BLAST against reference genomes.
   * The serotype (the subgroup in the output) is taken from the most
     similar typed sequence in the model's classification alignment
     (`<hrv-key>.stk`), compared over VP1. For a sequence that does not
     cover enough of VP1 (for example a VP4/VP2 or 5' UTR amplicon),
     VADR compares over the region the sequence does cover and reports
     the ALT_REGION_CLASSIFICATION_NN alert. Serotypes reported with
     that alert, especially together with INDEFINITE_CLASSIFICATION_NN,
     are less reliable.

5. After running the `v-annotate.pl` command in step 4, there will be a number of files
   generated in the `<output-directory-to-create>`. Among these files, there are 5-column
   tab-delimited feature table files that end with the suffix `.tbl`. There is a separate
   file for passing (`XXXXX.vadr.pass.tbl`) and failing (`XXXXX.vadr.fail.tbl`) sequences.
   The format of the `.tbl` files is described here:
   https://www.ncbi.nlm.nih.gov/genbank/feature_table/

   More information about understanding failures and error alerts can be found in the VADR
   documentation here: https://github.com/ncbi/vadr/blob/master/documentation/annotate.md

---
## <a name="hrvmodels"></a>HRV VADR model library
* Each HRV model was built from a multiple sequence alignment of rhinovirus
  genomes (99 for hrvA, 33 for hrvB and 59 for hrvC), and its reference
  sequence (`<hrv-key>.fa`) is the consensus sequence of that model, not a
  GenBank sequence. The feature coordinates were transferred from earlier
  single-sequence models of the RefSeq sequences NC_001617 (A), NC_001490 (B)
  and NC_009996 (C), so features follow those RefSeqs' annotation, but model
  coordinates are not RefSeq coordinates.

* All 3 of the model genomes have been modified slightly on the 3' end to have polyA tails of consistent length and facilitate consistent behavior across the models. 

* Nine classification references in `hrvA.stk` and `hrvC.stk` carried a serotype
  label that their own VP1 sequence does not support, and have been relabeled.
  Each reference's VP1 was compared with the prototype strain of every assigned
  type, and relabeled to the type whose prototype it falls within the published
  VP1 nucleotide divergence threshold of (13% for species A and C, 12% for
  species B; McIntyre et al., 2013). Three of the nine are types that have since
  been abolished and merged into another type (A44, A95 and A98, into A29, A8
  and A54).

* Five references were added. A104 and A108 in hrvA, and C58 and C59 in hrvC, are
  serotypes the libraries did not previously cover. The fifth, A16 in hrvA, replaces
  the reference that the relabeling above moved to A81, so that A16 keeps a
  reference. Adding them changes each model's consensus sequence, so `hrvA.fa`,
  `hrvC.fa` and the `#=GC RF` annotation of both alignments were regenerated to
  match; the model lengths and all feature coordinates are unchanged.

* One classification reference was removed from `hrvC.stk`: `PP194068.1`, labeled C25. Its VP1 falls within the 13% divergence threshold of the A7 prototype, and the rest of its genome is also most similar to species A, so it could give a species A sequence a C25 classification. C25 remains covered by `JF317013.1`. `hrvC.fa` and the `#=GC RF` annotation were regenerated to the new consensus, as above.
---

## <a name="docs"> Additional VADR documentation

* [VADR README](https://github.com/ncbi/vadr/blob/master/README.md#top)
* [VADR installation instructions](https://github.com/ncbi/vadr/blob/master/documentation/install.md#top)
  * [Installation using `vadr-install.sh`](https://github.com/ncbi/vadr/blob/master/documentation/install.md#install)
  * [Setting environment variables](https://github.com/ncbi/vadr/blob/master/documentation/install.md#environment)
  * [Verifying successful installation](https://github.com/ncbi/vadr/blob/master/documentation/install.md#tests)
  * [Further information](https://github.com/ncbi/vadr/blob/master/documentation/install.md#further)
* [`v-build.pl` example usage and command-line options](https://github.com/ncbi/vadr/blob/master/documentation/build.md#top)
  * [`v-build.pl` example usage](https://github.com/ncbi/vadr/blob/master/documentation/build.md#exampleusage)
  * [`v-build.pl` command-line options](https://github.com/ncbi/vadr/blob/master/documentation/build.md#options)
  * [Building a VADR model library](https://github.com/ncbi/vadr/blob/master/documentation/build.md#library)
  * [How the VADR 1.0 model library was constructed](https://github.com/ncbi/vadr/blob/master/documentation/build.md#1.0library)
* [`v-annotate.pl` example usage, command-line options and alert information](https://github.com/ncbi/vadr/blob/master/documentation/annotate.md#top)
  * [`v-annotate.pl` example usage](https://github.com/ncbi/vadr/blob/master/documentation/annotate.md#exampleusage)
  * [`v-annotate.pl` command-line options](https://github.com/ncbi/vadr/blob/master/documentation/annotate.md#options)
  * [Basic Information on `v-annotate.pl` alerts](https://github.com/ncbi/vadr/blob/master/documentation/annotate.md#alerts)
  * [Additional information on `v-annotate.pl` alerts](https://github.com/ncbi/vadr/blob/master/documentation/annotate.md#alerts2)
* [Explanations and examples of `v-annotate.pl` detailed alert and error messages](https://github.com/ncbi/vadr/blob/master/documentation/alerts.md#top)
  * [Output fields with detailed alert and error messages](https://github.com/ncbi/vadr/blob/master/documentation/alerts.md#files)
  * [Explanation of sequence and model coordinate fields in `.alt` files](https://github.com/ncbi/vadr/blob/master/documentation/alerts.md#coords)
  * [`toy50` toy model used in examples of alert messages](https://github.com/ncbi/vadr/blob/master/documentation/alerts.md#toy)
  * [Examples of different alert types and corresponding `.alt` output](https://github.com/ncbi/vadr/blob/master/documentation/alerts.md#examples)
  * [Posterior probability annotation in VADR output Stockholm alignments](https://github.com/ncbi/vadr/blob/master/documentation/alerts.md#pp)
* [VADR output file formats](https://github.com/ncbi/vadr/blob/master/documentation/formats.md#top)
  * [VADR output files created by all VADR scripts](https://github.com/ncbi/vadr/blob/master/documentation/formats.md#generic)
  * [`v-build.pl` output files](https://github.com/ncbi/vadr/blob/master/documentation/formats.md#build)
  * [`v-annotate.pl` output files](https://github.com/ncbi/vadr/blob/master/documentation/formats.md#annotate)
  * [VADR `coords` coordinate string format](https://github.com/ncbi/vadr/blob/master/documentation/formats.md#coords)
  * [VADR sequence naming conventions](https://github.com/ncbi/vadr/blob/master/documentation/formats.md#seqnames)


## Reference <a name="reference"></a>
* The recommended citation for using VADR is:
  Alejandro A Schäffer, Eneida L Hatcher, Linda Yankie, Lara Shonkwiler,
  J Rodney Brister, Ilene Karsch-Mizrachi, Eric P Nawrocki; *VADR:
  validation and annotation of virus sequence submissions to
  GenBank.* BMC Bioinformatics 21, 211
  (2020). https://doi.org/10.1186/s12859-020-3537-3

* The serotype assignment criterion and the prototype strains used for the
  classification references are from:
  Chloe L McIntyre, Nick J Knowles, Peter Simmonds; *Proposals for the
  classification of human rhinovirus species A, B and C into genotypically
  assigned types.* J Gen Virol 94, 1791-1806
  (2013). https://doi.org/10.1099/vir.0.053686-0
  and the Picornaviridae Study Group type tables at
  https://www.picornastudygroup.com/

* This page was adapted for HRV from [Mpox virus annotation](https://github.com/ncbi/vadr/wiki/Mpox-virus-annotation)

---
