# SpliceWeave 0.1.8

## Manuscript

Integrating short- and long-read RNA sequencing for isoform reconstruction and splicing analysis with SpliceWeave

Download the [SpliceWeave 0.1.8 source archive](SpliceWeave-0.1.8-public-source.zip) for implementation revision `solver.1`. Extract the archive before running the installation and replay commands below. Local paths in this README are relative to the extracted directory.

- Source archive SHA-256: `f03a474ff0db84b134e5d1592df3f3efe90aaf2a39f2bf6c12d29a3325d8c26f`
- Included wheel SHA-256: `0e8e40d90965455c32da87dfb690531e410f3578aad3d2c981e8c2be96e8a78a`

The included frozen wheel is the original manuscript artifact. Source distributions and wheels built from the licensed source carry MIT metadata.

SpliceWeave integrates short-read RNA-seq and long-read transcript sequencing evidence for splice-junction correction, complete intron-chain reconstruction, transcript quantification, and differential splice-branch usage analysis.

The current freeze is **SpliceWeave 0.1.8**, dated **2026-12-04**, with internal implementation revision `solver.1` (previous experiment label: `0.1.8+solver.1`). See `current_release.json` and `FREEZE.txt` for provenance. Historical experiment labels refer to their original snapshots.

## License

SpliceWeave source code and software documentation are available under the [MIT License](LICENSE). Copyright (c) 2026 Guojun Liu, Inner Mongolia University of Science and Technology. Third-party dependencies and data remain subject to their respective terms.

## Installation

Python **3.10 or newer** is required. Run installation commands from this directory. A virtual environment is recommended:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install '.[correction,assembly,quantification,bam,rescue]'
spliceweave --help
python -c "import spliceweave; print(spliceweave.__version__, spliceweave.__revision__)"
```

Alternatively, install the frozen wheel:

```bash
python -m pip install --force-reinstall --no-deps dist/SpliceWeave-0.1.8-py3-none-any.whl
python -m pip install 'numpy>=1.23' 'scipy>=1.10' 'pysam>=0.22' 'biopython>=1.83' 'pandas>=1.5'
```

The wheel path above applies to this local release directory; consult `current_release.json` when using a redistributed archive. Force reinstall when replacing an older build with the same public version number.

| Dependency group | Purpose |
|---|---|
| Base (`numpy`) | BED12 correction and count-table analysis |
| `assembly` (`pysam`) | BAM-based chain reconstruction |
| `quantification` (`scipy`, `pysam`) | Joint abundance estimation |
| `bam` (`pysam`) | Event counting directly from BAM files |
| `correction` (`biopython`, `pysam`) | Optional correction-related workflows; not required by the basic BED12 `correct` command |
| `rescue` (`pandas`) | Experimental coverage rescue |

Read alignment, FASTA indexing, and generation of the initial event catalogue are upstream steps. The commands below use prepared alignments and catalogues; SpliceWeave does not run STAR or a long-read aligner internally.

## Modules at a glance

| Command | Purpose | Main inputs | Main outputs |
|---|---|---|---|
| `correct` | Correct nearby splice-junction coordinates using trusted intron pairs | Long-read BED12; annotation and/or junction evidence | `corrected.bed`, `confident.bed`, `unresolved.bed`, junction audit |
| `assemble-chains` | Reconstruct complete intron chains using original and corrected evidence | SR/LR BAM, indexed FASTA, GTF, all-read corrected BED | `models.gtf`, chain and read decisions |
| `quantify` | Estimate transcript abundance from SR/LR evidence | Fixed transcript GTF and SR/LR BAM, or saved geometry | `abundance.tsv`, `geometry.json.gz`, `summary.json` |
| `event-psi` | Project transcript abundance onto two fixed event branches | Event catalogue, transcript GTF, sample abundance table | Event usage estimates; no significance test |
| `diff-splicing` | Test observed branch fractions by permutation | Sample design and counts, or SR BAM plus events/GTF | `differential_events.tsv`, `sample_usage.tsv` |
| `diff-splicing-counts` | Test observed branch fractions using a replicate-aware bootstrap model | Sample design and integer branch counts | `count_differential_events.tsv`, `sample_usage.tsv` |
| `diff-splicing-joint` | Test both platforms jointly and assess platform disagreement | Matched SR/LR sample counts, or BAMs plus events/GTF | `joint_differential_events.tsv`, platform-specific results |
| `review-junctions` | Experimental evidence review | Shared-window evidence JSONL and optional configuration | Review records; no BAM/GTF edits |

A **complete intron chain** is the ordered set of introns in a transcript model. Exact chain agreement does not establish accurate transcript start/end positions or prove that a short chain originates from an independent full-length transcript.

## Input preparation

- Use one genome assembly and consistent chromosome names throughout FASTA, BAM, GTF, BED, and event files. Joint BAM workflows require compatible reference dictionaries; assembly and quantification require the same reference names, lengths, and order.
- Use coordinate-sorted BAMs. Index BAMs for event-counting workflows. Assembly streams BAMs and does not require a BAM index, but its reference FASTA must be indexed.
- Long-read records should represent consensus/FLNC molecules rather than repeated raw subreads. Preserve read identifiers between the original BAM and the BED12 supplied to correction.
- BED12 strand must describe the **transcript strand**, which is not always the BAM alignment strand. Convert alignments with a transcript-strand-aware procedure. Unknown strand remains unresolved in `correct`.
- GTF exon records require `gene_id` and `transcript_id`. Use an inference annotation appropriate for the task. In a discovery benchmark, withheld truth must not be supplied as inference annotation.
- Treat biological replicates as separate samples. Technical replicates do not provide additional biological replication.
- Use a new output directory for each run. Commands that refuse existing output directories protect completed results from accidental replacement.

### Coordinate conventions

| Input | Convention |
|---|---|
| BED12 reads and BED6 intron guidance | 0-based, half-open |
| GTF exons and STAR `SJ.out.tab` intron endpoints | 1-based, inclusive |
| Event TSV windows and `branch_*_introns_1based` | 1-based, inclusive |

Event TSVs for BAM counting use `event_id`, `Unit`, `chrom`, `strand`, `start`, `end`, `branch_A_introns_1based`, and `branch_B_introns_1based`. List introns in genomic order, for example `101-180;241-330`. An empty branch can represent retention. A/B definitions must remain identical across samples and platforms. Two local paths must be validated against the inference GTF. Multi-branch events and alternative transcript ends are excluded from the two-branch event tests.

## Quick start with bundled data

The following example uses included branch-count tables and requires no FASTQ or BAM downloads. Run from this directory:

```bash
spliceweave diff-splicing-counts \
  --samples replay/full3/samples.tsv \
  --counts replay/full3/short_counts.tsv \
  --catalog replay/canonical_events.tsv \
  --reference Mix_A --comparison Mix_B \
  --out-dir results/quickstart_counts
```

Inspect `results/quickstart_counts/count_differential_events.tsv`, `sample_usage.tsv`, and `summary.json`. This demonstrates the standard count model. The separate archived replay includes experimental coverage rescue and can be reproduced with the installed package and rescue dependency:

```bash
python replay/verify.py
```

The replay script checks the archived `full3`, `n2`, and `depth25` outputs. Reproduction of archived results is not independent biological validation.

## 1. Splice-junction correction

```bash
spliceweave correct \
  --query inputs/long_reads.bed \
  --gtf inputs/annotation.gtf \
  --junction-tab inputs/sample.SJ.out.tab \
  --window 10 --min-support 1 --end-anchor 8 \
  --out-dir results/correct
```

Provide annotation and/or independent junction evidence. Use `--junction-bed inputs/junctions.bed` instead of `--junction-tab` for BED6 introns; its score is supporting-fragment count. These two junction options are mutually exclusive. STAR support uses unique-read counts.

| Option | Default | Meaning |
|---|---:|---|
| `--window` | 10 | Maximum displacement of each intron boundary, in bases |
| `--min-support` | 1 | Minimum junction-evidence support |
| `--end-anchor` | 8 | Minimum terminal genomic span for a proposed move |

Candidates are complete trusted intron pairs on the same chromosome and strand. The command selects a unique minimum-distance candidate subject to boundary and geometry checks; ties and unsupported cases remain unresolved. Evidence support admits candidates and does not force a lower-abundance site to the most abundant alternative.

This command changes BED12 junction coordinates. It does not perform sequence-level realignment, rewrite BAM CIGARs, add a missing microexon, or change the number of junctions. The retired `--original-support` option is not supported.

Outputs:

- `corrected.bed`: all reads, with accepted corrections and original coordinates for unresolved junctions.
- `confident.bed` and `unresolved.bed`: complementary output categories. Confidence denotes trusted-coordinate support, not a calibrated probability.
- `junction_decisions.tsv.gz`: original/final junctions, candidates, actions, and reasons.
- `read_status.tsv` and `summary.json`: read-level decisions and run provenance.

Detailed rules and limitations: `src/spliceweave/CORRECT.md`.

### Sequence-aware veto evaluated for junction correction

The frozen 0.1.8 release (internal revision `solver.1`) runs the catalogue-based `correct` command documented above. A separate research implementation evaluated a sequence-aware veto on proposed junction moves. The results below describe that implementation. Running the frozen wheel reproduces the baseline correction workflow.

For each proposed intron move, the implementation scores only the boundaries that move. It extracts reference sequence in transcript orientation, averages the raw site probabilities from the five pretrained SpliceAI models, and compares donor with donor or acceptor with acceptor. Repeated observations at the same reference coordinate and strand can reuse a score. See the [SpliceAI paper](https://doi.org/10.1016/j.cell.2018.12.015) and the [upstream model documentation and licensing terms](https://github.com/Illumina/SpliceAI#license).

SpliceWeave vetoes the entire proposed move when **both** conditions hold:

- Every moved boundary has a higher score at its original coordinate than at its proposed coordinate.
- At least one moved boundary has an original score of **0.50 or higher** and an original-minus-proposed difference of **0.25 or more**.

These thresholds belong to the SpliceWeave decision rule. The implementation checks the resulting intron-chain geometry and logs the evidence for rejected moves. In the source-labelled mouse benchmark (Fig. 2b), the veto prevented 1,867 damaged read observations at a single acceptor while preserving all 99 repairs. In the external mouse chr9 benchmark (Fig. 2h), repairs fell from 29 to 27 of 100 initially incorrect windows. These counts describe the benefit and cost observed on the respective benchmarks.

## 2. Complete intron-chain reconstruction

```bash
spliceweave assemble-chains \
  --long-bam inputs/long.bam --short-bam inputs/short.bam \
  --reference inputs/genome.fa --gtf inputs/annotation.gtf \
  --corrected-bed results/correct/corrected.bed \
  --mode joint --out-dir results/chains
```

Supply the **all-read `corrected.bed`**. The original long-read BAM remains necessary because the module compares original and proposed chain geometries. Read names must be unique per contig, including across read groups. BED endpoints, strand, and intron count must correspond to the original alignments.

The default `joint` policy combines chain support, short-read junction evidence, exact sequence witnesses, local sequence comparisons, and strand evidence. Alternative modes (`baseline`, `sequence_only`, `direction_only`, `no_sequence_gate`, `no_family_gate`) are diagnostic controls.

Principal outputs are `models.gtf`, `chain_decisions.tsv`, `read_evidence.tsv.gz`, `baseline_decisions.tsv.gz`, `geometry_decisions.tsv.gz`, `direction_decisions.tsv.gz`, `witnesses.json`, and `summary.json`. Nested candidates withheld as `fragment_or_short_isoform` require additional evidence before being interpreted as independent transcripts.

Detailed workflow: `src/spliceweave/ASSEMBLY.md`.

## 3. Transcript abundance estimation

Use a common inference catalogue across samples:

```bash
spliceweave quantify \
  --gtf inputs/transcripts.gtf \
  --short-bam inputs/sample1.short.bam \
  --long-bam inputs/sample1.long.bam \
  --sample sample1 --max-iterations 16000 \
  --out-dir results/quant/sample1
```

The joint BAM workflow uses both platforms. `abundance.tsv` includes joint `TPM`, the matched short-read control `SR_TPM`, and `has_input_support`. A compatible observation establishes input support, not unique transcript identifiability. Unsupported models have zero TPM.

The CLI default iteration budget is **4000**. The Figure 5 protocol explicitly uses **16000**. Set the budget consistently for a comparison and record it with the results. The solver revision exposes the budget, scales the function-evaluation limit for larger budgets, and records optimization diagnostics; it does not change the statistical objective or convergence tolerances.

Inspect the fit results in `summary.json`, including convergence status, iterations, function evaluations, and diagnostic messages. A failed fit does not publish a completed output directory. Raising the budget can address a budget limit but cannot by itself resolve incompatible inputs or poorly identified transcript models.

Replay saved geometry without extracting BAM observations again:

```bash
spliceweave quantify \
  --geometry results/quant/sample1/geometry.json.gz \
  --sample sample1 --max-iterations 16000 \
  --out-dir results/quant_replay/sample1
```

Detailed model and input filters: `src/spliceweave/QUANTIFICATION.md`. Its historical release notes describe earlier validation; the current budget is recorded in `configs/quantification_freeze_20261204.json`.

## 4. Event-level molecular usage

Concatenate per-sample `abundance.tsv` files into one table with a single header. It must contain `sample`, `transcript_id`, and the chosen nonnegative abundance column.

```bash
spliceweave event-psi \
  --events inputs/events.tsv --gtf inputs/transcripts.gtf \
  --abundance inputs/all_samples_abundance.tsv \
  --value-column TPM --out-dir results/event_usage
```

Use `TPM` for the joint estimate or `SR_TPM` for its short-read control. Usage is the abundance assigned to branch B divided by the abundance assigned to A plus B. Other local paths and denominator coverage are audited. Missing transcript abundance is not automatically zero.

For descriptive molecular changes, subtract the reference-group mean sample usage from the comparison-group mean, weighting biological samples equally. This adapter does **not** calculate a P value. TPM and estimated PSI must not be submitted as integer molecule counts to the tests below. External validation of this adapter remains experimental. See `src/spliceweave/EVENT_ABUNDANCE.md`.

## 5. Differential splicing: choosing a command

| Analysis goal | Command |
|---|---|
| Permutation test of one platform's observed branch fractions, including paired subjects | `diff-splicing` |
| Replicate-aware bootstrap test of observed branch counts in independent groups | `diff-splicing-counts` |
| Joint SR/LR association, directional agreement, and platform interaction | `diff-splicing-joint` |
| Molecular PSI or descriptive molecular DeltaPSI from abundance | `event-psi`, followed by sample-level group summaries |

Effects use **comparison minus reference**. A fraction difference of `0.10` is **10 percentage points**. Statistical tests here concern observed branch fractions; they do not establish capture-corrected molecular significance.

### Sample and count tables

Use tab-separated files. A basic sample table contains:

```text
sample_id	condition
control_1	control
control_2	control
treated_1	treated
treated_2	treated
```

Count-table columns are `event_id`, `sample_id`, `Unit`, `A_only_fragments`, and `B_only_fragments`. Counts must be mutually exclusive integer fragment/molecule assignments to fixed branches. Use the event catalogue's `Unit` consistently. The bootstrap count model also requires one unambiguous gene assignment through `gene_names` or `ensembl_gene_ids`, supplied in counts or catalogue annotations. Preserve missing observations as missing rather than inventing zero counts.

At least two biological samples per condition are required. More replication may be necessary for adequate power and permutation resolution. For matched subjects, add a subject ID column and use a permutation command with `--pair-column subject_id`; the bootstrap count command does not support paired designs.

### A. Single-platform permutation test

```bash
spliceweave diff-splicing \
  --samples inputs/samples.tsv --counts inputs/short_counts.tsv \
  --reference control --comparison treated \
  --min-informative 20 --out-dir results/differential
```

For counting directly from SR BAMs, replace `--counts` with `--events inputs/events.tsv --gtf inputs/transcripts.gtf`. Add `sr_bam` and `sr_strandedness` to the sample table. BAM paths resolve relative to the table. Strandedness choices are `unstranded`, `forward_stranded`, and `reverse_stranded`.

Defaults: 20 informative fragments in every sample; exact enumeration up to 10,000 allocations, otherwise 10,000 random permutations; seed 1; BH threshold 0.05, with IR and non-IR tested families handled separately. Outputs include `differential_events.tsv`, `sample_usage.tsv`, and `summary.json`; BAM mode additionally produces branch-count audit outputs.

Details: `src/spliceweave/DIFFERENTIAL.md`.

### B. Replicate-aware bootstrap count test

```bash
spliceweave diff-splicing-counts \
  --samples inputs/samples.tsv --counts inputs/short_counts.tsv \
  --catalog inputs/events.tsv \
  --reference control --comparison treated \
  --min-informative 20 --bootstrap-draws 9999 \
  --fdr 0.05 --min-effect 0.10 --out-dir results/count_test
```

The model estimates biological overdispersion and uses cross-gene dispersion information. Events lacking coverage, observability, gene assignment, or eligible prior information remain explicitly untested. Outputs include `count_differential_events.tsv` (`delta_B_fraction`, `p_value`, `BH_q`, eligibility and dispersion information), `sample_usage.tsv`, and `summary.json`.

Optional `--coverage-rescue results/event_usage/event_usage.tsv` enables experimental abundance-based ranking. Confirm the actual event-usage output path from your run. Rescue is off by default and changes the default minimum count threshold to 1 unless explicitly overridden. Its additional `coverage_rescue.tsv` is exploratory; its ranking score must not be interpreted as independently calibrated FDR. Use the standard count result for count-test P and q values.

Details: `src/spliceweave/COUNT_DIFFERENTIAL.md`.

### C. Joint SR/LR differential analysis

Count-table mode:

```bash
spliceweave diff-splicing-joint \
  --samples inputs/samples.tsv \
  --short-counts inputs/short_counts.tsv --long-counts inputs/long_counts.tsv \
  --catalog inputs/events.tsv --reference control --comparison treated \
  --min-short 20 --min-long 5 --adjustment BY \
  --out-dir results/joint_test
```

BAM mode:

```bash
spliceweave diff-splicing-joint \
  --samples inputs/bam_samples.tsv \
  --events inputs/events.tsv --gtf inputs/transcripts.gtf \
  --reference control --comparison treated --out-dir results/joint_bam
```

The BAM sample table additionally requires `sr_bam`, `sr_strandedness`, `lr_bam`, and `lr_strand_rule`. Long-read strand rules are `forward`, `reverse`, or `tag`; choose according to the library/alignment protocol.

Both platforms must correspond to the **same biological sample** in each row. Matching condition labels alone does not demonstrate this pairing. `--pair-column` instead describes paired subjects across conditions.

The command reports SR and LR effects, their equal-weight joint average, directional conjunction, and platform interaction. Defaults require 20 SR and 5 LR informative observations in every sample for joint testing and use BY adjustment. A significant joint average does not establish independent agreement between platforms. Inspect `joint_differential_events.tsv`, `short/`, `long/`, and `summary.json`; BAM mode also saves generated counts and event exclusions.

Details: `src/spliceweave/JOINT_DIFFERENTIAL.md`.

## Recommended workflows

**Structure analysis:** prepare aligned reads and transcript-strand BED12 → `correct` → `assemble-chains` → inspect accepted and withheld models.

**Abundance and molecular event usage:** select a common transcript catalogue → run `quantify` separately per biological sample → combine abundance tables → `event-psi` → summarize condition differences.

**Differential testing:** define a common two-branch event catalogue → prepare biological sample metadata and branch counts, or indexed BAMs → choose the statistical command above → inspect eligibility, effect sizes, adjusted P values, and platform conflicts.

These modules are separate commands. Assembly does not automatically rerun abundance estimation or differential tests. If transcript models change, explicitly rebuild dependent catalogues and rerun the affected analysis.

## Output interpretation and troubleshooting

| Situation | Interpretation or action |
|---|---|
| Existing output directory | Choose a fresh directory for the next run |
| Many unresolved corrections | Inspect candidate availability, transcript strand, distance ties, and trusted guidance |
| Low IR coverage | Retention requires the whole intron plus flanking sequence in one observed read/mate; a gap between mates is not retention evidence |
| Missing or untestable events | Inspect eligibility/observability fields; missing evidence does not mean no biological change |
| Quantification reaches its budget | Inspect optimizer diagnostics; rerun with an explicitly recorded larger `--max-iterations` if appropriate |
| SR and LR effects disagree | Inspect platform-specific counts, strand settings, coverage, and interaction results |
| Too few significant permutation results | Small replicate designs have limited attainable P-value resolution |
| An exact chain matches annotation | This supports chain consistency, not transcript-end accuracy or molecular origin |

The basic correction policy can modify true sites if the supplied guidance is unsuitable. Chain reconstruction and joint quantification also depend on alignment quality, observability, and catalogue completeness. Whole-transcriptome quantification scale and long-read capture/truncation correction are not established by targeted-catalogue benchmarks. Choose thresholds before inspecting differential outcomes.

## Reproducibility

Record the package build, implementation revision, input references, command line, sample pairing, and output `summary.json`. Public version `0.1.8` alone does not distinguish all historical builds.

- `current_release.json`: current implementation and wheel hash.
- `FREEZE.txt`: frozen release and replay instructions.
- `SHA256SUMS.txt`: file checksums.
- `verification.json`: recorded verification results.

```bash
shasum -a 256 -c SHA256SUMS.txt
```

The 2026-12-04 code freeze passed 83 regression tests and installed-wheel replay of the archived outputs. This README update is documentation only. Module-specific documents retain historical release and benchmark details; current command availability and parameter defaults are defined by `spliceweave <command> --help`.

## Changelog

- **2026-12-04 — SpliceWeave 0.1.8:** Fixed solver iteration issues.

- **2026-12-06:** Added SpliceAI documentation.
