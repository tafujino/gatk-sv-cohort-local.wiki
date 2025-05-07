Before running the workflows, you should describe the target data in tables. The format is same as that used in Terra platform.

The followings are the table files needed to be described. They are hierarchically organized in three levels: sample, sample_set, and sample_set_set.

* `sample.tsv`
* `sample_set_entity.tsv`, `sample_set_membership.tsv`
* `sample_set_set_entity.tsv`, `sample_set_set_membership.tsv`

During the workflow run, the tables are updated and the results are added as new columns. In the following, we explain the columns required for the initial setup.

## sample

We need to describe two columns, sample ID and BAM/CRAM path, in `sample.tsv` like the following. The first line is the header (do not modify it).

```sample.tsv
entity:sample_id  bam_or_cram_file
HG00096           HG00096.cram
HG00129           HG00129.cram
.
.
.
```

## sample_set

The sample set IDs are described in `sample_set_entity.tsv`.

```sample_set_entity.tsv
entity:sample_set_id
all_but_hg00096
all_samples
.
.
.
```

The correspondences between sample set and its member samples are described in `sample_set_membership.tsv`.

```sample_set_membership.tsv
membership:sample_set_id  sample
all_but_hg00096           HG00129
all_but_hg00096           HG00140
.
.
.
all_samples               HG00096
all_samples               NA18956
.
.
.
```

## sample_set_set

In a similar fashion, sample set set IDs are described in `sample_set_set_entity.tsv`.

```sample_set_set_entity.tsv
entity:sample_set_set_id
all_batches
.
.
.
```

The correspondences between sample set set and its member sample sets are described in `sample_set_set_membership.tsv`.

```sample_set_set_membership.tsv
membership:sample_set_set_id  sample_set
all_batches                   all_samples
.
.
.
```
