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
GatherSampleEvidence  sample          NA20764      5783ac5a-c405-4374-bdc8-84559a10a01d  Succeeded
GatherSampleEvidence  sample          NA20802      4c197412-9430-4ef0-babd-fcad28e189a3  Succeeded
GatherSampleEvidence  sample          NA20845      89aba914-7c4c-49f1-bee7-377f80beb98e  Succeeded
GatherSampleEvidence  sample          NA20869      57d3fb03-0125-42a1-b9a9-c2d0a12700ba  Succeeded
GatherSampleEvidence  sample          NA20895      570536d6-ae4c-433e-82d2-710ba9579146  Succeeded
GatherSampleEvidence  sample          NA21102      eb3d4f6c-3438-4457-840b-0621f1bbde26  Succeeded
GatherSampleEvidence  sample          NA21122      cd053045-b785-43fa-9136-e4451eff04a5  Succeeded
GatherSampleEvidence  sample          NA21133      178b2783-46b1-4d89-b0c2-8e0223d317b6  Succeeded
EvidenceQC            sample_set      all_samples  bd42d7c4-d9e0-40ee-aaf7-97771c3b85f5  Succeeded
TrainGCNV             sample_set      all_samples  9339e23b-b803-4a68-af11-3330ddc55703  Succeeded
GatherBatchEvidence   sample_set      all_samples  5eca9703-ad16-428c-919d-202ad8e0fbd0  Succeeded
ClusterBatch          sample_set      all_samples  fddc7402-4cac-4fc6-8d84-52adb98f1897  Succeeded
GenerateBatchMetrics  sample_set      all_samples  e67dc4fc-193c-4025-9735-14d6e3fc526c  Succeeded
FilterBatchSites      sample_set      all_samples  c81caf73-8a5c-4776-8f2f-be736853b7f6  Succeeded
FilterBatchSamples    sample_set      all_samples  0c6a5efa-bd60-44c1-91ba-0d101fd1784d  Succeeded
MergeBatchSites       sample_set_set  all_batches  f5198c75-fa37-4333-9bf0-e4324239a800  Succeeded
GenotypeBatch         sample_set      all_samples  66baade3-43ef-4a1c-9bed-109e4fabff29  Succeeded
RegenotypeCNVs        sample_set_set  all_batches  0802c0a4-54b1-4aac-b1b4-ad175bc90c81  Succeeded
```

The columns are the workflow ID, the unit of calculation, the calculation target ID, workflow UUID assigned by Cromwell, and workflow status from left to right.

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
