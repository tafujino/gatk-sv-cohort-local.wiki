Before running the workflows, you should describe the target data in tables. The format is same as that used in Terra platform.

The followings are the table files needed to be described. They are hierarchically organized in three levels: sample, sample_set, and sample_set_set.

* `sample.tv`
* `sample_set_entity.tsv`, `sample_set_membership.tsv`
* `sample_set_set_entity.tsv`, `sample_set_set_membership.tsv`

During running the workflows, the tables are updated and the results are added as new columns. In the following, we explain the columns required for the initial setup.

## sample

We need to describe two columns in `sample.tsv` like the following. The first line is the header.

```sample.tsv
entity:sample_id        bam_or_cram_file
HG00096 HG00096.cram
HG00129 HG00129.cram
.
.
.
```
