## Out of memory error:

If slurm runs out of memory, it might give an error similar to this:

`slurmstepd: error: Detected 2 oom_kill events in StepId=12475604.batch. Some of the step tasks have been OOM Killed.`

If this is the case, you can edit the corresponding rule in either
* `snakemake/<specific_pipeline>.smk`
* `snakemake/rules/<specific_rule>.smk`

You will see a `resources` block with `mem`.  You can increase the values in that if you need to.

