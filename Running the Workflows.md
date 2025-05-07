## Workflow Submission

The following script allows a user to submit GATK-SV cohort mode workflows. Help message is shown below.

```
$ bundle exec ruby script/submit_workflow.rb -h
Usage: script/submit_workflow.rb WORKFLOW_NAME

Workflow name:
  01-GatherSampleEvidence
  02-EvidenceQC
  03-TrainGCNV
  04-GatherBatchEvidence
  05-ClusterBatch
  06-GenerateBatchMetrics
  07-FilterBatchSites
  08-FilterBatchSamples
  09-MergeBatchSites
  10-GenotypeBatch
  11-RegenotypeCNVs
  12-CombineBatches
  13-ResolveComplexVariants
  14-GenotypeComplexVariants
  15-CleanVcf
  16-RefineComplexVariants
  17-JoinRawCalls
  18-SVConcordance
  19-FilterGenotypes
  20-AnnotateVcf

    -C, --disable-cache
    -f, --force-resubmit
```

To run a workflow, you should specify the workflow name as an argument. For example, if you want to run `01-GatherSampleEvidence`, run the following.

```
$ bundle exec ruby script/submit_workflow.rb 01-GatherSampleEvidence
```

Workflows need to be executed in order, from 01 to 20. (NOTE: you need a manual QC after `02-EvidenceQC` as explained later.)

## Workflow Monitoring

The status of the workflows can be monitored by the following.

```
$ bundle exec ruby script/workflow_status.rb
```

The example is shown below.

```
$ bundle exec ruby script/workflow_status.rb
GatherSampleEvidence	sample	HG00096	e69e7c1f-3ccc-48aa-bcc9-9245fb8feae3	Running
GatherSampleEvidence	sample	HG00129	8b4146c9-c310-4722-b2f2-dbd9a7ee16e6	Running
GatherSampleEvidence	sample	HG00140	307810a1-2061-419f-ae91-d651c875951c	Running
GatherSampleEvidence	sample	HG00150	e717bd86-fe45-4973-af84-5aef6edfa24f	Running
GatherSampleEvidence	sample	HG00187	957efd44-cabe-4443-a79f-15dad005c662	Running
GatherSampleEvidence	sample	HG00239	5b83d26f-7da3-467b-881f-95438da13673	Running
GatherSampleEvidence	sample	HG00277	3072fa8b-f20d-4d12-9d2b-87b566cf556f	Running
GatherSampleEvidence	sample	HG00288	cc5b46a0-15be-4d3a-9eae-f3b7726b5ad1	Running
GatherSampleEvidence	sample	HG00337	9f13a06c-9ddb-4df6-8f1d-f303754f4afd	Running
GatherSampleEvidence	sample	HG00349	16804548-861f-4a62-874e-3ac73adfc4a5	Running
GatherSampleEvidence	sample	HG00375	8e85f8cf-86ad-40c5-9a9a-979ebc2da839	Running
GatherSampleEvidence	sample	HG00410	9c0e001d-8601-43a2-95f3-41cc4b475122	Running
GatherSampleEvidence	sample	HG00457	f6c48d28-3587-40c7-95ed-a0323193b625	Running
```

The columns are the workflow ID, the unit of calculation, the calculation target ID, and workflow UUID assigned by Cromwell, from left to right.

Sometimes, the same workflow for the same target is submitted more than once (for example, to retry failed calculations). In such a case, the result from the last submission is employed in the subsequent workflows and only the last submission is shown in the output of this script.

## Updating Results

After a workflow finishes, the result is written to the TSV files under `workspace/data` by running the following script.

```
$ bundle exec ruby script/update_data.rb
```

Because workflows from 01 to 20 have dependencies, we need to reflect the previous results to the data files before running the workflows of the next step. In fact, `script/submit_workflow.rb` automatically updates the previous results to the data files before the submission of a new workflow. Therefore, you do not basically need to manually run `script/update_data.rb` except for the final step. After running the final `20-AnnotateVcf`, there is no subsequent workflow and you need to manually update the data files by running `script/update_data.rb`.

## Registering a Pedigree File

After running `02-EvidenceQC`, we manually perform [QC and batching](https://broadinstitute.github.io/gatk-sv/docs/modules/eqc#preliminary-sample-qc).

In this step, you are required to prepare a pedigree file (PED format). This can be registered to the data file by the following.

```
$ bundle exec ruby script/register_pedigree_file.rb <PED_FILE>
```


## Dependency

* Ruby (tested with 3.3.4)
