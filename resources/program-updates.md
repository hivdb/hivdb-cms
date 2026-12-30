This page lists the change logs of current and previous versions of Sierra program since December 2017. For algorithm change logs (scoring tables and comments) please access
[Algorithm Updates](/page/algorithm-updates/) page.

## Version 3.5.9 update 2026-12-30

- **Alignment**: Updated the alignment programs, post-align (0.2.1) and minimap2
  (2.30). Results are the same for almost all sequences.
- **HIV-2 subtyping**: Positions without data in a reference sequence no longer
  count as differences. The reported distance of some HIV-2 sequences changes
  slightly.
- **Web service**: A GraphQL request can now select at most 5 analysis fields and
  submit at most 120 sequences in total, and input types are checked more
  strictly. See the [release notes on
  GitHub](https://github.com/hivdb/sierra/releases/tag/v3.5.9) if you use the
  [web service](/page/webservice/) in your own program.

## Version 3.5.8 update 2026-12-28

- **Bugfix**: In sequence reads reports, a position with only a deletion or an
  insertion is displayed as `K70del` or `T69ins` again, instead of `K70/del` or
  `T69/ins`. Mixtures such as `K70A/del` are unchanged.
- **Sequence reads**: Reads at positions outside of a gene are now ignored. They
  no longer count toward the mixture rate and the cutoffs.
- **Web service**: Added limits on the size of GraphQL queries. Error responses
  no longer include technical details; unexpected errors now have an error ID
  that can be used to report a problem. See the [release notes on
  GitHub](https://github.com/hivdb/sierra/releases/tag/v3.5.8) if you use the
  [web service](/page/webservice/) in your own program.

## Version 3.5.7 update 2026-09-27

- **Subtyping**: Added a validation warning for sequences whose closest subtype
  reference is a pure subtype but whose distance exceeds the maximum distance
  expected within that subtype (while remaining below the "unknown" threshold).
  In this case Sierra continues to report the subtype, but now also returns a
  warning that the assignment is uncertain and that further analysis using a
  more sophisticated subtyping program is recommended.

## Version 3.5.6 update 2026-05-02

- **HIVDB Algorithm 10.2**: This version adds full resistance scoring and
  mutation commentary for islatravir (ISL). Visit
  [algorithm updates](/page/algorithm-updates/#version.10.2.update.2026-04-26)
  for more information.

## Version 3.5.5 update 2026-01-18

- **HIVDB Algorithm 10.1**: This version updates scores of IN:Q146. Visit
  [algorithm updates](/page/algorithm-updates/#version.10.1.update.2026-01-18)
  for more information.

## Version 3.5.4 update 2025-12-31
- **HIVDB algorithm 10.0**: This latest update includes major score and comment
  updates for all drug classes (NRTI, NNRTI, PI, INSTI and CAI/Lenacapavir).
  Visit [algorithm updates
  page](/page/algorithm-updates/#version.10.0.update.2025-12-31) for more
  information.

### Version 3.5.4-1 update 2025-12-31
- **HIVDB algorithm 10.0-1**: This is a bugfix version that added the missing
  L74I score for Cabotegravir (score=10). Visit [algorithm updates
  page](/page/algorithm-updates/#version.10.0-1.update.2025-12-31) for more
  information.

## Version 3.5.3 update 2025-01-05
- **HIVDB algorithm 9.8**: This latest update includes score and comment
  updates for Lenacapavir (LEN), the Capsid Inhibitor. In addition, we added
  score interpretation for Dapivirine (DPV), an NNRTI drug recommended by the
  WHO. Visit [algorithm updates
  page](/page/algorithm-updates/#version.9.8.update.2025-01-05) for more
  information.

## Version 3.5.2 update 2024-11-09
- **HIVDB algorithm 9.7**: This latest update incorporates minor modifications
  in the rules of NNRTI. All affected rules and patterns can be found in [this
  zip file][asi97changes].

## Version 3.5.1 update 2024-09-20
**Bugfixes**:

- Fixed a bug that failed to exclude low quality alignment from the final results.
- Fixed several bugs that related to genotyper/subtyper.
- Fixed an issue that missing DRPs are not reported by NGS program.

## Version 3.5.0 update 2024-03-21
- **HIVDB algorithm 9.6**: This latest algorithm update incorporates
  significant modifications and enhancements in the rules and comments for
  NRTI, NNRTI, INSTI, and PI drug classes. A detailed comparison between
  algorithm versions 9.3 and 9.6 can be found in this zip file:
  [algV9.6.zip](https://github.com/hivdb/sierra/files/14686931/algV9.6.zip).

## Version 3.4.13 update 2024-03-03

- **Bugfix**: Fix a bug that MINIMAP2 argument `-w 5` was accidentally removed
  by the previous version 3.4.12.

## Version 3.4.12 update 2024-02-19

- **Bugfix**: Previously, minimizer window size=5 (`-w 5`) was employed for
  aligning HIV-1 sequences by minimap2.  We changed this config to minimizer
  k-mer length=10 (`-k 10 -w 5`) for increase alignment sensitivity for super
  short sequences.

## Version 3.4.11 update 2024-01-20

- **Bugfix**: Address an issue that certain CRFs were incorrectly called due to
  an insufficient regional subtyping rule, or a misconfiguration of region
  subtype (X29).

## Version 3.4.10 update 2024-01-13

- **HIVDB-HIV2 algorithm 9.0**: Comments update since 2020.

## Version 3.4.9 update 2023-12-09

**Subtyping/genotyping updates**:

Subtype A is divided into A1/3/4/6/7. Two reference sequences of subtype A8 are
added (MW353966/MW353967). Subtypes of six reference sequences are changed from
A to X22 (CRF22\_01A1) after further re-analysis is performed: AH011123,
AY371167, EU743963, JN864048, KP109498, and KU168256.

## Version 3.4.8 update 2023-11-05

- **HIVDB algorithm 9.5.1**: Minor comments update.
- **Bugfix**: Certain mixtures with DRMs, for example RT:K70HN, was mistyped as
  "Other" mutations. This version fixed the bug.

## Version 3.4.7 update 2023-09-22

**Mutation types**: re-assess mutation types for non-DRM mutations. [See GitHub
update for
details](https://github.com/hivdb/hivfacts/commit/f7409d68edaeaade1c6b99dd7ebd5e3500c96a4a).

## Version 3.4.6 update 2023-09-01

**Bugfix**: Fixed a bug that prevented the program from creating a list of
ambiguous mutations by filtering.

**UI**: Add [CAI mutation scores](/dr-summary/mut-scores/CAI/) page.

## Version 3.4.5 update 2023-08-11

- **HIVDB algorithm 9.5.0**: New drug resistance scores for CAI mutations; minor
  comments update.
- Bugfix: The TSM and SDRM drug class of an ambiguous mutation containing a
  TSM/SDRM AA was null. This bug has been fixed.

## Version 3.4.4 update 2023-06-11

**Minor algorithm update HIVDB 9.4 => HIVDB 9.4.1**: There was a mistake in the
L33F comment: "L33F is a relatively non-polymorphic accessory mutation selected
by each of the PIs. In combination with other PI-resistance mutations, it is
associated with reduced susceptibility to LPV, ATV, and *DOR*." *DOR* should be
and is corrected to **DRV**.

**Bugfix**: Fixed a bug that crashed the program when an empty sequence was
submitted.


## Version 3.4.3 update 2023-04-26

This release fixes a problem reported by email that Sierra may crash when an
incorrectly concatenated sequence is submitted. Instead of crashing, Sierra can
now report the abnormality of the sequence with an updated version of PostAlign.

The dependency of PostAlign has been updated to
[hivdb/post-align@5ea22aa](https://github.com/hivdb/post-align/commit/5ea22aa50c7ccfcc06e2871daa2a6aeaeb17ae2d).


## Version 3.4.2 update 2022-12-14

Improvements and bugfixes:

1. Dangling code for sequence "shrinkage" is removed. This function has been
   disabled since NucAmino was replaced by PostAlign in version 3.2.
2. A frameshift deletion was mistakenly reported as a whole amino acid deletion
   in SequenceReads analysis. This error has been fixed.
3. DefaultVirus and default validators are introduced in sierra-core. This helps
   us add supports for new viruses (e.g.  https://github.com/hivdb/sierra-ebv)
   easier.
4. A new sequence analysis program for [Sudan Ebolavirus](/ebv/) is added.

## Version 3.4.1 update 2022-12-07

[HIVDB algorithm has been upgraded to
9.4](/page/algorithm-updates/#version.9.4.update.2022-12-07) which includes
important comments updates for CAI mutations.

## Version 3.4 update 2022-11-28

[HIVDB algorithm has been upgraded to
9.3](/page/algorithm-updates/#version.9.3.update.2022-11-20) which includes
important score updates for NRTI drugs ABC, AZT, TDF, and 3TC/FTC.

## Version 3.3.1 update 2022-10-26

HIVDB algorithm 9.2 with updated NRTI, NNRTI, INSTI, PI and new CAI comments (no
score changes).

## Version 3.3.0 update 2022-10-19

1. ANRS HIV-1 algorithm has been upgraded to version 33 (October 2022). Version
   31 (December 2020), and 32 (October 2021) are also added to our available
   algorithm list.
2. Fix a bug in NGS consensus assembly which may leave insertions untrimmed
   when applying the assembly trimming rules. ([hivdb/sierra-core@`fea7486`](https://github.com/hivdb/sierra-core/commit/fea7486f1dbe1b3eb99527161df60a9b5dc1c08d))
3. Upgrade [ASIInterpreter](https://github.com/hivdb/asi_interpreter) to
   version 1.6.1.
4. Upgrade the minimum Java SDK requirement to version 15.

## Version 3.2.12 update 2022-10-14
- Bugfix: Fix a `NullPointerException` bug which caused crashing.
- Improvement: Two AAs insertion (TN) is now anchored to position IN:255 (see
  https://pubmed.ncbi.nlm.nih.gov/34260070/).

## Version 3.2.11 update 2022-10-12

- Bugfix [#34](https://github.com/hivdb/sierra/issues/34): Fix missing genotype
  results prevents Capsid analysis results.
- The leading and trailing N's are now trimmed from the input sequence for
  better robustness.

## Version 3.2.10 update 2022-10-11

New feature: Users are now able to download RAW files (BAM, FASTQ, logs, etc.)
created by FASTQ =&gt; CodFreq pipeline.

Bugfix: In PostAlign, avoid penalizing gaps post/pre each end of input sequence.

## Version 3.2.9 update 2022-10-06

Bugfixes:

1. A regression bug that prevent `mutationsByTypes` reporting mixtures.
2. PostAlign caused a missing gene serious warning ("Alignment of gene XX is
discarded since the List of 'alignedSites' is empty or contains only gaps") by
not filtering out all empty genes. This behavior has been changed and this kind
of warnings will be no long reported.
3. An incorrectly concatenated (e.g. RT + PR) sequence would cause excess
number of artifact mutations being reported due to the way PostAlign dealing
with unaligned sequences. This issue has been resolved.

Improvement:

IUPAC simple nucleotide score is added to PostAlign's gap placement algorithm
for considering both NA and AA when doing placements. For certain extreme case
this hybrid score calculation generates better results than just use BLOSUM62.

## Version 3.2.8 update 2022-10-05

New feature:

New functions have been added to CodFreq (NGS) pipeline which converts FASTQ to
CodFreq files. It is now able to trim adapters, filter reads which are too short
or contain low phred scores using `fastp`. Optional primmer trimming is also
supported for both FASTA (`cutadapt`) and BED (`ivar`) format.

Bugfixes:

1. Earlier version of Sierra-HIV failed to report gene sequences that have been
   aligned but were dropped by Sierra due to quality reasons. We added this
   feature back.
2. We introduced a new concept "conditionally unsequenced regions" for flagging
   a mutation that closes to the boundary of a definitive unsequenced region, or
   belongs to a long-stretch (≥20 AAs) range deletion.  These "gray area"
   mutations are no longer reported by the program.  Instead, they are now
   reported as part of unsequenced regions.
3. An alignment extension algorithm is introduced to extend MiniMap2 alignment
   to include unaligned boundary nucleotides (hivdb/postalign).
4. MiniMap2 alignment options have been changed from "-w 5 -B 1" to "-w 5" to
   address certain misalignment issue. The "-B 1" was added to partially reduced
   the unaligned boundary nucleotides issue previously - we now have a more
   sophisticated algorithm doing it. 

## Version 3.2.7 update 2022-09-06

Bugfix:

- 3.2.6: Add back the `targetStrain` feature introduced in 3.1.0 which was
accidentally removed when we upgraded to 3.2.0.
- 3.2.7: Fix `StrainModifier` for chunking NA sequences.

## Version 3.2.5 update 2022-08-26

Bugfix: Updated PostAlign to fix a bug that led to frameshift when input
sequence doesn't start with the first basepair of a codon.


## Version 3.2.4 update 2022-08-08

Bugfix:

1. Fixed the pretty pair-wise view and subtyping distance for sequences that in
reverse compliment.
2. Added back the CSV output of algorithm comparison.


## Version 3.2.3 update 2022-07-21

Bugfix:

Previously, a default k-mer window size=10 was applied when aligning an HIV-1
sequence by minimap2. This default window size is changed to 5 to achieve higher
sensitivity for short sequences (e.g. PR only).


## Version 3.2.2 update 2022-07-13

Frontend changes:

1. For HIVDB sequence analysis and sequence reads analysis, a "raw JSON report"
   sub-option is added under output option "Machine-readable data" (previously
   named "Spreadsheets (CSV)").
2. AAVF parser has been fixed.

Backend/GraphQL changes:

The default behavior of includedGenes for HIV-1 is changed back to only query
results for PR, RT, and IN. Explict specification is required for querying other
genes.


## Version 3.2.1 update 2022-07-08

Bugfix:

Change sequence validation level for drug resistance positions so it never
triggers CRITICAL error.

## Version 3.2 update 2022-07-06

This version is a milestone update that we have successfully merged the
Sierra-SARS2 fork with the original Sierra-HIV code base.

**Backend major changes**:

1. Alignment program has been changed from NucAmino to [PostAlign][postalign].
   In addition to aligning FASTA sequences using [MiniMap2][minimap2], it
   introduces codon-aware alignment and positional gap score for fine-tuning the
   alignment result. PostAlign also supports extracting non-continuous genes
   from a sequence.
2. Sequence analysis has been added for Capsid (CA). In fact, the Sierra-HIV web
   service is now able to support whole genome alignment for HIV-1 and to
   generate mutation reports for PR, RT, IN, CA, gag, pol, vif, vpr, tat,
   rev, vpu, env and nef.
3. A [FASTQ-to-CodFreq pipeline][codfreq] is provided as we did for
   Sierra-SARS2.
4. For NGS sequence analysis, Sierra-HIV is now able to generate consensus
   sequence based on different threshold settings.
5. Updated validation messages.


**The frontend code** has been rewritten using the latest React library. Several
new features we created for Sierra-SARS2 has been ported to Sierra-HIV:

1. A new chart that plot mutations on genome map.
2. Mixture rate threshold and chart for NGS analysis.
3. Per-AA prevalence for NGS mutations.
4. Infinite loading view for multiple sequences.
5. New interface for running [FASTQ-to-CodFreq pipeline][codfreq] online.


[postalign]: https://github.com/hivdb/post-align
[minimap2]: https://github.com/lh3/minimap2
[codfreq]: https://github.com/hivdb/codfreq


## Version 3.1.3 update 2022-06-08

New [HIVDB algorithm 9.1](/page/algorithm-updates/#version.9.1.update.2022-06-02) is released with this version! We updated scores for Doravirine (DOR).


## Version 3.1.2 update 2021-03-21

Bugfix:

Fix a bug which causes pretty alignment outputs empty results for HIV2 Group B sequences.


## Version 3.1.1 update 2021-03-21

Bugfix:

Fix a bug which causes drug resistance interpretation crashed when a drug is not available by the current algorithm.


## Version 3.1.0 update 2021-03-01

New [HIVDB algorithm 9.0](/page/algorithm-updates/#version.9.0.update.2021-03-01) is released with this version! We added scores and comments for the newly FDA approved drug Cabotegravir (CAB).

Backend changes:

1. GraphQL interface of `AlignedGeneSequence` now supports a String argument `targetStrain` passed to node `adjustedAlignedAAs` and `adjustedAlignedNAs`. This allows to adjust sequence alignment to references other than HIV1B (HXB2 numbering), such as HIV2A and HIV2B.
2. GraphQL interface of `SequenceReadsAnalysis` now accepts a new Integer argument `minCodonCount` for specifying per-codon cutoff by number. The original argument `minPrevalence` is for specifying per-codon cutoff by percentage.
3. [hivfacts](https://github.com/hivdb/hivfacts) is updated to version 2021.3. Which includes latest lists of mutation types, DRMs, unusual mutations, signature APOBEC mutations, and APOBEC-context mutations.


## Version 3.0.7 update 2020-08-28

Bugfix:

Fix a bug in resistence interpretation results that the **mutation partial scores** of certain positions with multiple amino acids were incorrectly showed. For example, score of AZT for RTM184IV should be -10, but it was showed as -20. However, this bug didn't affect the final resisitance scores since they are calculated by program code not affected by this bug.

### Version 3.0.7-1 update 2020-10-22

No change was made in the Sierra-core package. We updated the rendering method of APOBEC validation messages in HIVFacts to display APOBEC mutations and DRMs properly.


## Version 3.0.6 update 2020-07-23

Bugfix:

Fix a bug that mixture mutations with more than 6 amino acids were incorrectly taken into account for drug resistance interpretation. These mutations should be ignored.

## Version 3.0.5 update 2020-06-24

Bugfix:

Fix (deprecated) GraphQL `Subtype` Enum: `DataFetchingException` was caused because this Enum's values were incorrectly referred to `Genotype` instances but not plain strings.


## Version 3.0.4 update 2020-05-21

Bugfixes:

1. [#27](https://github.com/hivdb/sierra/issues/27): Local NucAmino was referred to an old, incompatible version. This issue didn't affected HIVDB production website (hivdb.stanford.edu).
2. When drug resistance interpretation contains dosage (drug-level) comment(s), GraphQL querying "BoundComment/triggeredAAs" resulted a NullPointerException. Instead, Sierra should be able to handle this exception and returns a null value.

### Version 3.0.4-1 update 2020-05-27

Bugfix: We have fixed the TSV output option which was broken for retrieving algorithm comparison data.

## Version 3.0.3 update 2020-05-19

Bugfix: the subtyping distance was incorrectly calculated using a fixed denominator 2841 (the whole length of PR+RT+IN). We have changed the denominator back to the length of submitted sequence.

All subtyping **distance** results generated between 2020-05-11 and 2020-05-19 were affected. However, in most cases, the subtype calls were not affected since the order of reference distances were intact. Please refer to [HIV Subtyping Program](https://hivdb.stanford.edu/page/hiv-subtyper/) page for those uncommon cases that would be affected by the change of distance.

## Version 3.0.2 update 2020-05-12

Backward compatibility improvement: add back a deprecated GraphQL field `BoundMutationComment.triggeredAAs` since we acknowledged people are still using it. For new users, please use `BoundMutationComment.boundMutation.displayAAs` instead.


## Version 3.0.1 update 2020-05-11

Bugfix: fix a serious bug that causes CPR not working.


## Version 3.0.0 update 2020-05-10

Note: Version 3.0.0 was released on 2020-05-10 but deployed to production server on 2020-05-11.

### Major updates:

1. The whole Sierra software is refactored to separate HIV-related data from the core code.
   - Virus-independent code have been migrated to a new repository [`sierra-core`](https://github.com/hivdb/sierra-core).
   - HIV-depended code & data have been migrated to repository [`hivfacts`](https://github.com/hivdb/hivfacts).
   - [`hiv-genotyper`](https://github.com/hivdb/hiv-genotyper) is deprecated. All its code & data hav been migrated to `sierra-core` and `hivfacts`. 
2. Lists of HIV-1 Unusual mutations, APOBEC mutations, and APOBEC-context mutations have been updated according to latest HIVDB database. These lists are available at the repository of `hivfacts` version 2020.4p1:
   - List of HIV-1 all variants, their prevalence, and if they are unusual (1/10000): [CSV format](https://raw.githubusercontent.com/hivdb/hivfacts/2020.4p1/data/aapcnt/rx-all_subtype-all.csv) / [JSON format](https://raw.githubusercontent.com/hivdb/hivfacts/2020.4p1/data/aapcnt/rx-all_subtype-all.json)
   - List of 298 HIV-1 APOBEC mutations: [CSV format](https://raw.githubusercontent.com/hivdb/hivfacts/2020.4p1/data/apobecs/apobecs.csv) / [JSON format](https://raw.githubusercontent.com/hivdb/hivfacts/2020.4p1/data/apobecs/apobecs.json)
   - List of 17 HIV-1 APOBEC-context DRMs: [CSV format](https://github.com/hivdb/hivfacts/blob/2020.4p1/data/apobecs/apobec_drms.csv) / [JSON format](https://raw.githubusercontent.com/hivdb/hivfacts/2020.4p1/data/apobecs/apobec_drms.json)
3. backend of HIVdb-NGS (beta): New classes and functions are added for supporting `SequenceReads` analysis.
4. backend of HIVdb program for HIV-2 (beta): HIV-2 data are added to `hivfacts` for supporting HIV-2 analysis.
   - List of HIV-2 all variants, their prevalence and if they are unusual (1/200): [CSV format](https://raw.githubusercontent.com/hivdb/hivfacts/2020.4p1/data/aapcnt-hiv2/rx-all_subtype-all.csv) / [JSON format](https://raw.githubusercontent.com/hivdb/hivfacts/2020.4p1/data/aapcnt-hiv2/rx-all_subtype-all.json)
   - List of 265 HIV-2 APOBEC mutations: [CSV format](https://raw.githubusercontent.com/hivdb/hivfacts/2020.4p1/data/apobecs-hiv2/apobecs.csv) / [JSON format](https://raw.githubusercontent.com/hivdb/hivfacts/2020.4p1/data/apobecs-hiv2/apobecs.json)
   - List of 11 HIV-2 APOBEC-context DRMs: [CSV format](https://github.com/hivdb/hivfacts/blob/2020.4p1/data/apobecs-hiv2/apobec_drms.csv) / [JSON format](https://raw.githubusercontent.com/hivdb/hivfacts/2020.4p1/data/apobecs-hiv2/apobec_drms.json)
   - List of HIV-2 DRMs: [CSV format](https://raw.githubusercontent.com/hivdb/hivfacts/2020.4p1/data/drms_hiv2.csv) / [JSON format](https://raw.githubusercontent.com/hivdb/hivfacts/2020.4p1/data/drms_hiv2.json)
   - List of HIV-2 SDRMs: [CSV format](https://raw.githubusercontent.com/hivdb/hivfacts/2020.4p1/data/sdrms_hiv2.csv) / [JSON format](https://raw.githubusercontent.com/hivdb/hivfacts/2020.4p1/data/sdrms_hiv2.json)
   - List of typed mutations: [CSV format](https://raw.githubusercontent.com/hivdb/hivfacts/2020.4p1/data/mutation-type-pairs_hiv2.csv) / [JSON format](https://raw.githubusercontent.com/hivdb/hivfacts/2020.4p1/data/mutation-type-pairs_hiv2.json)
5. Allow to designate an ASI algorithm for drug resistance interpretation.

### Frontend updates:

1. HIVdb program:
   - Expose ASI algorithm selection. Use this link to access: [hivdb.stanford.edu/hivdb/by-sequences/?alg-opt](/hivdb/by-sequences/?alg-opt).
   - An easier way to select and upload example files.
2. HIVdb-NGS (beta):
   - A better AAVF parser which can handle insertions and deletions.
3. HIVdb program for HIV-2 (beta):
   - A web interface similar to HIVdb program for HIV-1.
   - Drug resistance interpretation is temporarily supressed before we finished composing the HIV-2 drug resistance scores.
4. HIVseq program:
   - Mutation prevalence data has been updated to the latest (HIVFacts 2020.4p1).
4. HIValg program:
   - Allow to select different version of HIVDB/ANRS/REGA algorithm.
   - New "non-available" description for a drug if it's not included in an algorithm.

### SierraPy updates:

A new version of SierraPy 0.3.0 has been release to support submitting `.codfreq` sequence reads files. 


## Version 2.5.1 update 2020-04-29

Bugfix:

1. Fix an issue that Sierra didn't return validation results for mutations analysis correctly.

## Version 2.5.0 update 2020-01-24

1. Upgrade Java dependency from 8 to 11.
2. Change threshold for allowed number of amino acids in a mixture from 4 to 6.

Update: In an early revision of 2.5.0 release notes, we made a mistake stating the threshold was changed "from 4 to 8". It should be "from 4 to 6".

## Version 2.4.2 update 2019-11-01

1. Replace HIVDB-implemented drug resistance score calculator by FrontierScience ASI Interpreter. The ASI Interpreter is 2 - 3 times slower than the original score calculator. However it provides us more flexibility through using the standard ASI files.
2. Upgrade ASI Interpreter to version 1.5.0.1 (HIVDB forked version [b446985](https://github.com/hivdb/asi_interpreter/commit/b446985221aa704a8b0184c33c5316ebc063de1a)).
3. Release [HIVDB Drug Resistance Algorithm Version 8.9-1](/page/algorithm-updates/#version.8.9-1.update.2019-11-01).  
   The version 8.9-1 requires ASI Interpreter >1.5.0.1. It has the same rules and mutation comments as version 8.9, but introduced "drug-level" comments through the new ASI syntax.

## Version 2.4.1 update 2019-10-28

This version fixed a bug that DRMs were not highlighted in sequence quality assessment graph of HIVdb, HIVseq and HIValg program.

## Version 2.4.0 update 2019-10-24

We included the first beta version of HIVDB program for NGS sequence reads in this release. Users can access [this link](/hivdb/by-reads/) to experience this new feature.

Please find the HIVdb-NGS (Beta) Release Notes [here](/page/hivdb-ngs-release-notes/).

## Version 2.3.5 update 2019-10-07

We upgraded the [HIVDB Drug Resistance Algorithm to V8.9](/page/algorithm-updates/#version.8.9.update.2019-10-07).

## Version 2.3.4 update 2019-09-13

In this bugfix release, we identified and fixed an issue: when a reverse complement of sequence was entered, the subtype and "pretty pairwise" output were incorrect.

As far as we know, the mutation list and drug resistance interpretation result are not affected by this bug.

## Version 2.3.3 update 2019-08-13

In this release, we updated the list of usual/unusual mutations, the list of signature APOBEC mutations, and the list of APOBEC context drug resistance mutations. The latest version of the three lists are included in the [HIVFacts](https://github.com/hivdb/hivfacts/releases/tag/2019.8) library (previously known as "HIV-AAPcnt") as version 2019.8.

This is the first time since 2016 we updated our APOBEC-related lists. The steps of identifying signature APOBEC mutations and APOBEC context DRMs were described in this document: [HIV-1 Signature APOBEC Mutations](/page/apobecs/).

## Version 2.3.2 update 2019-07-17

1. Upgrade ASI Interpreter to version 1.4.0.0 (HIVDB modified version [ee4481](https://github.com/hivdb/asi_interpreter/tree/ee4481).
2. Fix an issue that in certain circumstance, part of a mixture mutation is not included in "partialScores" explanation. Although the mutation is not included, we can confirm that the final drug resistance score is not affected at all.
3. (Frontend) Release new look of the home page.

### Version 2.3.2-1 update 2019-07-24

Frontend added [News & Updates](/pages/updates/) page.

## Version 2.3.1 update 2019-07-01

Follow changes was made in this release:
1. [A list of 24 INSTI SDRMs](/page/insti-sdrm-list/) has been added for our analyses.
2. GraphQL API is now accepting a custom list of mutations as a filter option for retrieving a list of mutations.
3. Upgrade CPR to version 8.0 (accepting IN sequences now).

## Version 2.3.0 update 2019-02-13

Three updates are introduced in this release:

1. [HIVDB Drug Resistance Algorithm V8.8](/page/algorithm-updates/#version.8.8.update.2019-02-13): INSTI rule and comment changes.
2. A new set of subtype & CRF sequences is created for determining the subtype for each input HIV-1 sequence. These subtype & CRF sequences and their description can be found in following study:
   Rhee SY and Shafer RW (2018). [Geographically-stratified HIV-1 group M pol subtype and circulating recombinant form sequences.](/pages/pdf/Rhee.2018.SData.pdf) *Scientific Data*. 2018 July 31.
3. Frontend interface improvement of [SGS database](/project/sgs/).

## Version 2.2.11 update 2019-01-10

ANRS Algorithm has been upgraded to v29 (Nov 2018): [XML][asiAnrs29], [PDF][ANRS_PDF_29]  
Rules were added for two new drugs: FTR (fostemsavir) and BIC (bictegravir). Three rules were changed for DOR (doravirine).

In addition, we changed the type of mutation RT:106I from "Other" to "NNRTI".

## Version 2.2.10 update 2018-11-26

In this release, we introduce a new version-controlled library [HIV-AAPcnt](https://github.com/hivdb/hiv-aapcnt) for the unusual mutations process. The HIV-AAPcnt version used by this release is 2018.11-2.

Correspondingly, we also updated our [Release Notes](/page/release-notes/) to reflect this change.

## Version 2.2.9 update 2018-10-19

Two upgrades are introduced in this release:

1. Released [HIVDB Algorithm V8.7][asi87].
2. Miscellaneous frontend improvements: e.g. 1) dependency upgrades; 2) rewrite sequence QA graph.

## Version 2.2.8 update 2018-09-13

Two major upgrades are introduced in this release:

1. Upgrade to [NucAmino 0.2.0-beta.2](https://github.com/hivdb/nucamino/releases/tag/0.2.0-beta.2).
2. Improve performance by adding an option to use AWS Lambda for sequence alignment (NucAmino). The detail can be found here: [README.md#nucamino-on-aws-lambda](https://github.com/hivdb/sierra/blob/94dc1f/README.md#nucamino-on-aws-lambda).

## Version 2.2.7 update 2018-07-12

Two major changes were made in this version:

1. Released [HIVDB Algorithm V8.6][asi86].
2. [Changed a post-alignment parameter](https://github.com/hivdb/sierra/commit/11ca00) so we don't remove too many sites from both sides of sequence alignment.

### Post-release 2.2.7-1

A post-release of HIVDB algV8.6.1 which updated comments for PIs and INSTIs.

## Version 2.2.6 update 2018-06-11

Two changes were made in this version:

1. ANRS Algorithm has been upgraded to v28 (Apr 2018): [XML][asiAnrs28], [PDF][ANRS_PDF_28]  
   Since v28, drug code DRV/r and DTG have been removed from the ASI file. Instead, we now use DRV/r\_QD, DRV/r\_BID, DTG\_QD and DTG\_BID to indicate the rules for low and high dose DRV/r and DTG, respectively.
2. [Resistance Notes for INSTI](/dr-summary/resistance-notes/INSTI/) has been updated in order to reflect the recent changes in HIVDB algorithm (8.4 to 8.5).

### Post-release 2.2.6-1

Fixed a mistake in the ASI file of ANRS v28 (doesn't affect scores).

## Version 2.2.5 update 2018-04-10

This version includes a bugfix of Sierra program, a new warning message and a compatible interface change to the Sierra GraphQL Web Service.

1. Fixed a bug which caused incomplete spreadsheet output. The bug was triggered when a reverse complement sequence was submitted.
2. A warning was added when the submitted sequence was a reverse complement.
3. A boolean value "isReverseComplement" was added to the GraphQL output "SequenceAnalysis" object.

### Post-release 2.2.5-1

HIVDB Drug Resistance Algorithm has been updated to version 8.5 in this release. Following one modification was made to reflect this upgrade.

1. A New ARV "BIC" was added to "INSTI" section in drug display options of [HIVDB Program](/hivdb/by-mutations/).

## Version 2.2.4 update 2018-03-29

This version includes a frontend update and a bugfix of Sierra Web Service.

1. Several important mutations were added to the mutations entering interface (e.g. [HIVDB Program](/hivdb/by-mutations/)): RT65E, RT68d, RT70d, PR73DV, IN74I, IN138T, IN143AGS, and IN148N.
2. Instead of returning an empty resistance result, mutations analysis and pattern analysis (GraphQL) are now able to return a totally sensitive report if all present gene positions are wild type amino acids.

## Version 2.2.3 update 2018-01-22

Limitations were applied to sequences analysis (GraphQL) in this update to prevent server out-of-resources issue.

The number of sequences that can be submitted per each HTTP request is now limited to 120 sequences. The maximum length of each sequence is now limited to 15,000 nucleotides.

This change will affected some third-party clients if they didn't split a large set of sequences into chunks before sending those sequences to HIVDB. To fix this issue, we suggest you to modify your client to send 20 sequences to HIVDB per each request. If you need assistance of this modification, please contact Philip Tzou &lt;philiptz[at]stanford.edu&gt;. This technique has been implemented in both SierraPy and our website for years. Users who are using SierraPy or our website are not affected.

## Version 2.2.2 update 2018-01-19

This update added a new field to GraphQL object `Mutation`:

<pre>
...
mutations {
  ...
  <strong>isSDRM</strong>  # indicate a mutation is a Surveillance Drug
          # Resistance Mutation (SDRM) or not
  ...
}
...
</pre>

## Version 2.2.1 update 2018-01-09

This update replaced the algorithms of ANRS and Rega to their latest versions.

1. ANRS Algorithm was upgraded to v27 (Sep 2017): [XML][asiAnrs27], [PDF][ANRS_PDF_27]
2. Rega Institute Algorithm was upgraded to 10.0.0 (May 2017): [XML][asiRega], [PDF][REGA_PDF]

### Post-release 2.2.1-1

The ANRS algorithm was updated to version 27 (see PDF) on January 9. We have since made two modifications to this update.

The ANRS algorithm has different scores for dolutegravir (DTG) 50mg QD and DTG 50mg BID as well as for darunavir/r (DRV/r) 600mg/100mg BID and DRV/r 800mg QD. We have modified the ASI implementation of the algorithm as follows. The rules for low and high dose DTG are indicated by DTGQD and DTGBID, respectively. The rules for low and high dose DRV/r are indicated by DRV/r\_QD and DRV/r\_BID, respectively.

For users of HIValg, DTG will contain the same rules as DTGQD and DRV/r will contain the same rules as those for DRV/r\_QD.

## Version 2.2.0 update 2017-12-18 (code name "NucAmino")

This is a major update to the HIVDB genotypic resistance interpretation program software Sierra. The main part of this update is a change from the alignment program [LAP (Local Alignment Program)](https://www.ncbi.nlm.nih.gov/pubmed/9021268) to an open source alignment program [NucAmino](https://github.com/hivdb/nucamino). This change has allowed us to open source the complete software pipeline for the HIVDB genotypic resistance interpretation program ([github.com/hivdb/sierra](https://github.com/hivdb/sierra)). The new version of Sierra which uses NucAmino is now called 2.2 and the older version of Sierra which used LAP is now called 2.1.

This change from Sierra 2.1 to Sierra 2.2 provides additional impetus for users of the old Sierra 1.1 SOAP web service to migrate to the Sierra 2 GraphQL web service. Although the interpretation system has not been changed, the change in alignment, quality control, and warnings will affect the interpretations of a small subset of sequences. Therefore, if you are still using the SOAP version of Sierra, please visit [this page](/page/webservice/). Feel free to [contact us](mailto:hivdbteam@lists.stanford.edu) if you need any help with migration.

The switch from LAP to NucAmino has been accompanied by several additional changes to the process of aligning submitted sequences to HIV-1 pol:

1. Each submitted sequence is aligned to the complete HIV-1 pol reference subtype B sequence rather than to PR, RT, and IN separately. This results in slightly different handling of the small number of sequences that previously exhibited alignment anomalies at the PR/RT and RT/IN boundaries.
2. We have also introduced stricter criteria for quality control at the beginning and end of sequences.
3. We have introduced a new set of warnings for sequences (i) containing very short regions of PR, RT, or IN; (ii) containing poor quality at its boundaries; and (iii) containing inappropriate concatenations of noncontiguous regions of pol.

As with any change to an alignment algorithm, there will be minor differences in the placement of frameshifts and unusual indels and in the handling low quality regions at sequence boundaries. To determine the effect of the change from LAP to NucAmino, we ran Sierra versions 2.1 and 2.2 on 115,118 HIV-1 pol-containing GenBank sequences. For each sequence we recorded the GenBank accession number, pol sequence coverage, the list of mutations (including indels) and frameshifts. We have created a spreadsheet that contains 5,501 sequences for which Sierra versions 2.1 and 2.2 yielded non-identical results:

1. For 3,639 sequences, Sierra 2.2 applied stricter filtering of amino acids found at the sequence’s 5’ and 3’ ends. For these sequences, the median number of filtered amino acids was 3 (range: 1 to 145). For 34 of these sequences, a DRM (defined as a mutation that receives a drug-resistance mutation penalty) was filtered. The filtered mutations included: PR10F (2), PR20T (2), PR82L (1), RT41L (1), RT108I\_115F\_138G (1), RT184I (1), RT188F (1), RT215A\_210R (1), RT215S\_227L (1), RT219Q (1), RT221Y (1), RT225H (1), RT227L (2), RT230I (3), RT238T (1), RT318F (3), RT348I (9), IN155H (1), IN263K (1). Each of these cases was reviewed manually to ensure that filtering was appropriate. Additionally, a warning is provided to indicate the number of amino acids filtered at sequence boundaries. For four sequences, Sierra 2.2 applied a less strict filter and a median of 2.5 addition amino acids (range: 1 to 4).
2. For 1,045 sequences, there was a difference in how frameshifts were handled. This occurs due to a largely unavoidable amount of stochasticity in the alignment process when frameshifts (which are usually technical artifacts) are present. This resulted in 11 sequences with different DRMs. For eight sequences, Sierra 2.1 detected DRMs not detected by Sierra 2.2 including RT41L (1), RT65R (1), RT100I (1), RT100I\_103N (1), RT103N (2), and RT215N (2). For three sequences, Sierra 2.2 detected DRMs not detected by Sierra 2.1 including RT65E (1), RT67N (1), and RT70R (1). In each of these examples, the version that did not detect the DRM placed the frameshift at the DRM position or detected a highly unusual mutation at the DRM position. In each of these cases, it could not be inferred which version produced the preferable alignment. Additionally, a warning is provided to indicate the presence of the frameshift.
3. There were 695 sequences containing a protease sequence concatenated to a section of RT that did not include the 5’ part of its sequence. For example, the RT sequence would often begin at about position 35. This was common in sequences generated by the TruGene Assay. Sierra 2.1 occasionally found that the end of PR could align to the beginning of RT resulting in an inappropriate sequence overlap. This has now been corrected. This change did results in any difference in detectable DRMs.
4. For 47 sequences, the placement of an indel (an insertion or deletion of one or more nucleotide triplets), differed between Sierra 2.1 and Sierra 2.2 largely as a result of  unavoidable stochasticity: (i) For 24 of these sequences, there was an insertion in the PR codon 33/41 loop region. In two cases this resulted in the detection of PR33F by Sierra 2.2 but not Sierra 2.1; (ii) For 20 of these sequences, there was an indel in either PR, RT, or IN. The changed placement of the indel did not result in a change in detectable DRMs; and (iii) For 3 sequences, Sierra 2.1 detected a deletion at RT codon 69, whereas Sierra 2.2 placed the deletion at RT codon 70. Each of these deletions receive a similar mutation penalty. Of note, Sierra 2.1 and 2.2 agreed on the placement of deletions in this region in the remaining 61 sequences containing a deletion at each of these positions. The two versions always agreed on the placement of insertions in this region (placing them at codon 69) as a result of post-processing performed after the alignment.
5. There were 38 sequences with (i) short gene fragments, which were generally of low quality; (ii) deletions or more than 30 bp; or (iii) an unusual concatenation of multiple partial genes were filtered by Sierra 2.2 but not Sierra 2.1.
6. There were 33 sequences containing concatenations of multiple partial genes, separated by ‘N’s. This resulted in some partial gene sequences being detected by Sierra 2.2 but not Sierra 2.1. Fifteen of these 33 sequences contained PI-resistance mutations. These sequences were accompanied by a warning indicating that the complete gene had not been sequenced.

The raw comparison result can be found in this Excel spreadsheet: [download][sierra21v22].

[sierra21v22]: $$CMS_PREFIX$$downloads/release-notes/sierra-comparison-v2_1-vs-v2_2.xlsx
[asiAnrs27]: $$CMS_PREFIX$$downloads/asi/ANRS_27-stanford2.xml
[asiAnrs28]: $$CMS_PREFIX$$downloads/asi/ANRS_28.xml
[asiAnrs29]: $$CMS_PREFIX$$downloads/asi/ANRS_29.xml
[asi86]: $$CMS_PREFIX$$downloads/asi/HIVDB_8.6.xml
[asi87]: $$CMS_PREFIX$$downloads/asi/HIVDB_8.7.xml
[asiRega]: $$CMS_PREFIX$$downloads/asi/Rega_10.0.xml
[ANRS_PDF_27]: http://www.hivfrenchresistance.org/2017/Algo2017-hiv1.pdf
[ANRS_PDF_28]: http://www.hivfrenchresistance.org/2018/Algo2018-hiv1.pdf
[ANRS_PDF_29]: http://www.hivfrenchresistance.org/2018b/Algo-nov2018-HIV1.pdf
[REGA_PDF]: https://rega.kuleuven.be/cev/avd/software/rega-hiv1-rules-v10.pdf
[asi97changes]: $$CMS_PREFIX$$downloads/hivdb-changes/HIVDB_9.7.changes.zip
