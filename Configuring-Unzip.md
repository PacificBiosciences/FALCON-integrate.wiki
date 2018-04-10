#### `job.step.unzip.track_reads`
```
python -m falcon_unzip.mains.rr_ctg_track --base-dir={params.topdir} --output={output.rawread_to_contigs}
python -m falcon_unzip.mains.pr_ctg_track --base-dir={params.topdir} --output={output.pread_to_contigs}
# Those outputs are used only by fetch_reads.
python -m falcon_unzip.mains.fetch_reads --base-dir={params.topdir} --fofn={input.fofn} --ctg-list={output.ctg_list_file}
```
And also, part of 4-quiver:
```
python -m falcon_unzip.mains.get_read_hctg_map
fc_rr_hctg_track.py
fc_rr_hctg_track2.exe
```
And
```
python -m falcon_unzip.mains.get_read2ctg
```
And
```
python -m falcon_unzip.mains.bam_partition_and_merge
```
And
```
python -m falcon_unzip.mains.bam_segregate
```
#### `job.step.unzip.blasr_aln`
```
blasr
samtools sort/index
python -m falcon_unzip.mains.phasing_make_het_call
python -m falcon_unzip.mains.phasing_generate_association_table
python -m falcon_unzip.mains.phasing_get_phased_blocks
python -m falcon_unzip.mains.phasing_get_phased_reads
python -m falcon_unzip.mains.phasing_readmap
python -m falcon_unzip.proto.extract_phased_preads
python -m falcon_unzip.proto.main_augment_pb
```
And also
```
python -m falcon_unzip.mains.graphs_to_h_tigs_2 apply
```

#### `job.step.unzip.hasm`
```
python -m falcon_unzip.mains.ovlp_filter_with_phase_strict
python -m falcon_unzip.mains.phased_ovlp_to_graph
python -m falcon_kit.mains.graph_to_contig
```
And also
```
# GFA generation
```

#### `job.step.unzip.quiver`
```
samtools faidx
pbalign
variantCaller
```