taf-craq 1.10-r1

TAFFISH wrapper for CRAQ, Clipping Reveals Assembly Quality, a reference-free
genome assembly assessment and correction tool based on clipped read alignment
signals.

Usage:
  taf-craq [TAF-APP-OPTION]
  taf-craq [COMMAND] [ARGS...]
  taf-craq -- [CRAQ-OPTION] [CRAQ-ARGS...]

TAF app options:
  -h, --help       Show this help text
  -v, --version    Show package and command version
  --compile        Print generated shell code instead of running it
  --               Stop parsing TAFFISH wrapper options

Upstream CRAQ:
  taf-craq craq -h
  taf-craq -- -h
  taf-craq -g assembly.fa -sms SMS_sort.bam -ngs NGS_sort.bam -D Output
  taf-craq -g assembly.fa -sms SMS.fa.gz -ngs NGS_R1.fa.gz,NGS_R2.fa.gz -x map-hifi -D Output
  taf-craq -g assembly.fa -sms SMS_sort.bam -D Output
  taf-craq -g assembly.fa -ngs NGS_sort.bam -D Output
  taf-craq -g assembly.fa -sms SMS_sort.bam -ngs NGS_sort.bam -pl T -D Output

Bundled commands:
  taf-craq samtools --version
  taf-craq minimap2 --version
  taf-craq perl -v
  taf-craq python -c 'import matplotlib, pycircos'

Common CRAQ options:
  -g, --genome FILE       Assembly FASTA file; must be uncompressed
  -sms FILE               SMS long-read BAM or FASTA/FASTQ input
  -ngs FILE[,FILE]        NGS BAM or FASTA/FASTQ input; paired reads use comma
  -x PRESET               Long-read mapping preset: map-hifi, map-pb, map-ont
  -q INT                  Minimum mapping quality; default 20
  -t INT                  Alignment threads; default 10
  -rw INT                 Regional quality benchmarking window; default 500000
  -pl T|F                 Plot CRAQ metrics; default F
  -b T|F                  Break chimera fragments; default F
  -D DIR                  Output directory; default ./Output

Input notes:
  - CRAQ requires an assembly FASTA plus at least one evidence source from
    SMS long reads or NGS short reads.
  - BAM inputs must be sorted and accompanied by a .bam.bai index.
  - Pre-mapped BAM input is recommended for large datasets because read mapping
    is usually the slowest step.
  - CRAQ refuses to reuse an existing output directory.

Output:
  CRAQ writes results under the directory selected with -D.

  Important files:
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

Stepwise CRAQ scripts:
  taf-craq perl /opt/craq/src/fetch_size.pl Genome.fa > Genome.fa.size
  taf-craq bash /opt/craq/src/runLR.sh -g Genome.fa -z Genome.fa.size -1 SMS_sort.bam
  taf-craq bash /opt/craq/src/runSR.sh -g Genome.fa -z Genome.fa.size -1 NGS_sort.bam
  taf-craq bash /opt/craq/src/runAQI.sh -g Genome.fa -z Genome.fa.size -e LRout/LR_eff.size -c SRout/SR_putative.RE.RH -C LRout/LR_putative.SE.SH -d SRout/SR_sort.depth -D LRout/LR_sort.depth

Notes:
  - This command runs CRAQ inside the TAFFISH container image.
  - The default taf-craq body runs the upstream craq command, so option-leading
    calls such as taf-craq -g assembly.fa -sms SMS_sort.bam are valid.
  - Because this is a command-mode TAFFISH tool, a first non-option argument is
    treated as an executable inside the container. Use taf-craq craq ... when
    you want the explicit upstream executable form.
  - taf-craq --help and taf-craq --version are handled by the TAFFISH wrapper.
    The upstream help text still says CRAQ Version: 1.0.9-alpha in the v1.10
    source release. Upstream craq -h prints help and exits with status 1; this
    is normal upstream Pod::Usage behavior.
  - The official example input data are available inside the image at
    /opt/craq/Example.

Container:
  image: ghcr.io/taffish/craq:1.10-r1
  supported backends: apptainer, podman, docker
  supported platforms: linux/amd64, linux/arm64

Upstream:
  project: CRAQ
  repo:    https://github.com/JiaoLaboratory/CRAQ
  release: https://github.com/JiaoLaboratory/CRAQ/releases/tag/v1.10
  citation: Li et al. 2023, doi:10.1038/s41467-023-42336-w
