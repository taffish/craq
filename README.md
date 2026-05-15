# taf-craq

TAFFISH wrapper for [CRAQ](https://github.com/JiaoLaboratory/CRAQ),
Clipping Reveals Assembly Quality, a reference-free genome assembly assessment
tool that uses clipped read alignment signals to report CRE/CSE breakpoints,
heterozygous regions, AQI metrics, and optional corrected contig fragments.

This repository packages CRAQ 1.10 as a TAFFISH tool app. It installs the
official CRAQ source release with the runtime tools used by the upstream
pipeline: Perl, Bash, SAMtools, Minimap2, bc, Python, matplotlib, pycircos, and
related Python libraries.

## Installation

Install from the public TAFFISH Hub index:

```sh
taf update
taf install craq
```

Install the exact release:

```sh
taf install craq 1.10-r1
```

For local testing before the app is published to the public index:

```sh
taf install --from .
```

## Usage

Show TAFFISH app help:

```sh
taf-craq --help
```

Show the TAFFISH package version:

```sh
taf-craq --version
```

Show upstream CRAQ help:

```sh
taf-craq craq -h
taf-craq -- -h
```

Run CRAQ with pre-mapped, sorted, and indexed BAM files:

```sh
taf-craq -g assembly.fa -sms SMS_sort.bam -ngs NGS_sort.bam -D Output
```

Run CRAQ and let it map SMS and NGS read files with Minimap2:

```sh
taf-craq -g assembly.fa -sms SMS.fa.gz -ngs NGS_R1.fa.gz,NGS_R2.fa.gz -x map-hifi -D Output
```

Use only long-read SMS evidence:

```sh
taf-craq -g assembly.fa -sms SMS_sort.bam -D Output
```

Use only NGS evidence:

```sh
taf-craq -g assembly.fa -ngs NGS_sort.bam -D Output
```

Enable plotting:

```sh
taf-craq -g assembly.fa -sms SMS_sort.bam -ngs NGS_sort.bam -pl T -D Output
```

Request chimera-fragment breaking:

```sh
taf-craq -g assembly.fa -sms SMS_sort.bam -ngs NGS_sort.bam -b T -D Output
```

Because this is a command-mode TAFFISH tool, the first non-option argument is
treated as an executable inside the container. Normal CRAQ calls work well in
the short form because CRAQ options begin with `-`:

```sh
taf-craq -g assembly.fa -sms SMS_sort.bam -ngs NGS_sort.bam -D Output
```

Use the explicit form when you want the command line to visibly match the
upstream executable:

```sh
taf-craq craq -g assembly.fa -sms SMS_sort.bam -ngs NGS_sort.bam -D Output
```

## Inputs

Required input:

```text
-g, --genome      Assembly FASTA file; must be uncompressed
```

At least one evidence source is required:

```text
-sms, --sms_input  SMS long-read sorted BAM or FASTA/FASTQ, optionally .gz
-ngs, --ngs_input  NGS sorted BAM or FASTA/FASTQ, optionally paired as R1,R2
```

When BAM input is used, CRAQ expects the corresponding `.bam.bai` index next to
the BAM file. The upstream documentation recommends pre-mapped sorted BAM files
for large analyses because mapping is usually the most expensive step.

For read-file input, CRAQ uses Minimap2 internally. The long-read mapping preset
is selected with `-x`:

```text
map-hifi   PacBio HiFi, default
map-pb     PacBio CLR
map-ont    Oxford Nanopore
```

## Output

CRAQ writes results under the directory specified with `-D` / `--output_dir`.
The default upstream output directory is `./Output`, and CRAQ refuses to reuse
an existing output directory.

Important outputs include:

```text
runAQI_out/out_final.Report
runAQI_out/out_regional.Report
runAQI_out/out_circos.pdf              if -pl T
runAQI_out/out_correct.fa              if -b T
runAQI_out/locER_out/out_final.CRE.bed
runAQI_out/locER_out/out_final.CRH.bed
runAQI_out/strER_out/out_final.CSE.bed
runAQI_out/strER_out/out_final.CSH.bed
LRout/LR_sort.bam
SRout/SR_sort.bam
```

## Stepwise Mode

CRAQ also documents a stepwise mode for running the core scripts separately.
Those upstream scripts are kept under `/opt/craq/src`. In TAFFISH, run them
through Bash inside the same container:

```sh
taf-craq bash /opt/craq/src/runLR.sh -g Genome.fa -z Genome.fa.size -1 SMS_sort.bam
taf-craq bash /opt/craq/src/runSR.sh -g Genome.fa -z Genome.fa.size -1 NGS_sort.bam
taf-craq bash /opt/craq/src/runAQI.sh -g Genome.fa -z Genome.fa.size -e LRout/LR_eff.size -c SRout/SR_putative.RE.RH -C LRout/LR_putative.SE.SH -d SRout/SR_sort.depth -D LRout/LR_sort.depth
```

Generate `Genome.fa.size` with:

```sh
taf-craq perl /opt/craq/src/fetch_size.pl Genome.fa > Genome.fa.size
```

## Package

```text
name: craq
command: taf-craq
version: 1.10-r1
kind: tool
image: ghcr.io/taffish/craq:1.10-r1
```

## Container

The container image is built from `docker/Dockerfile`. It starts from
`python:3.11-slim-bookworm`, downloads the official `v1.10` source archive,
keeps the CRAQ source layout under `/opt/craq`, and exposes `craq` through a
small launcher in `/usr/local/bin` so that CRAQ can still locate its sibling
`src/` scripts by the original install path.

The image includes:

```text
craq
perl
bash
samtools
minimap2
bc
python
matplotlib
pycircos
```

The official example input data are retained under:

```text
/opt/craq/Example
```

The image is built and validated for:

```text
linux/amd64
linux/arm64
```

## Smoke Checks

The TAFFISH metadata declares a Docker smoke check:

```text
exist: craq, perl, bash, samtools, minimap2, bc, python
test:  the packaged source version marker is 1.10
test:  upstream help is available
test:  SAMtools and Minimap2 are available
test:  matplotlib, pycircos, Bio, and requests import successfully
test:  official example input files are present
test:  the official example runs with plotting enabled and creates reports/PDF
```

The upstream `craq -h` text still reports `CRAQ Version: 1.0.9-alpha` even in
the `v1.10` release. The TAFFISH package version and `/opt/craq/VERSION` marker
are the version-binding checks for this app. Upstream help also exits with
status 1 after printing the help text; this is the upstream `Pod::Usage`
behavior and does not indicate a missing command.

## Upstream

- Project: CRAQ
- Repository: <https://github.com/JiaoLaboratory/CRAQ>
- Release: <https://github.com/JiaoLaboratory/CRAQ/releases/tag/v1.10>
- Upstream license: MIT
- Primary citation: Li et al. 2023, doi:10.1038/s41467-023-42336-w
- Software DOI shown by upstream README: doi:10.5281/zenodo.8404831

## Maintainer Notes

Useful checks before publishing:

```sh
taf check
taf publish --release --dry-run
docker build -t ghcr.io/taffish/craq:1.10-r1 -f docker/Dockerfile .
docker build --platform linux/amd64 -t ghcr.io/taffish/craq:1.10-r1-amd64-test -f docker/Dockerfile .
docker build --platform linux/arm64 -t ghcr.io/taffish/craq:1.10-r1-arm64-test -f docker/Dockerfile .
docker run --rm ghcr.io/taffish/craq:1.10-r1 craq -h
```

If you run `taf build` during local checks, remove generated files under
`target/` before handing the app back or publishing; `taf publish --build`
should generate the release artifact.

The repository wrapper files are licensed under Apache-2.0. Upstream CRAQ is
distributed under MIT, and third-party runtime components are distributed under
their own upstream licenses.
