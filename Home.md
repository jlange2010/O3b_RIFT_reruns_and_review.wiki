# O3b RIFT Reruns and Review: https://git.ligo.org/pe/O3

## Reruns and location:
S200129a: 

1st half of grid on CIT at /home/jacob.lange/unixhome/Projects/O3b-analysis/S200129a/S200129a-O3b-rerun-for-lnL-tail-my-samples-queue-15-neff-3-fixed-GPU-venv-SEOBNRv4PHM-Lmax4-fmin-20-extrinsic-2-first-half - Running

2st half of grid on UWM at /home/jacob.lange/unixhome/Projects/O3b-analysis/S200129a/S200129a-O3b-rerun-for-lnL-tail-my-samples-queue-15-neff-3-fixed-GPU-venv-SEOBNRv4PHM-Lmax4-fmin-20-extrinsic-2-second-half - Running

S200208a: 

on Cardiff: /home/jacob.lange/unixhome/Projects/O3b-analysis/S200208a/S200208a-O3b-rerun-for-lnL-tail-neff-10-queue-5-Lmax4-fmin-20-extrinsic - Running

S200224a:

on Cardiff: /home/hectorluis.iglesias/projects/o3b/S200224a/S200224a-O3b-rerun-for-lnL-tail-Lmax4-fmin-20-extrinsic - Done

S191216a:

on IUCCA: /home/hectorluis.iglesias/projects/o3b/GW191216/GW191216-manual-run-O3b-C01-cleaned-60Hz-Lmax4-fmin-20-extrinsic_fixed_GPUs -Running

## Review: (Reviewer Richard Udall)

### Run settings:

S200129a:

* n-eff - 3
* queue # = 15
* adapt-adapt enabled
* no-adapt-after-first disabled
* no-adapt-distance disabled

### Concatenation code Review: 
/home/jacob.lange/unixhome/Projects/O3b-analysis/cat-multi-ILE-extrinsic.py:
for i in `ls CME*.xml.gz | sed s/-[0-9].xml_0_.xml.gz//g | sort | uniq `; do ligolw_add ${i}-*.xml.gz  --output=${i}_merged.x\
ml.gz ; done

Motivation: To decrease the convergence time of the, one can decrease the targeted effective samples required for convergence but increase the number of instances of running ILE at a giving parameter point. Then by concatenating all the extrinsic information from all the different instances of ILE for a giving point, one can acquire an equivalent effective sample limit as a standard RIFT run.

Use: Loop through all the extrinsic xml files; cat all the different instances of a particular point into one xml file (so it's in the standard RIFT output for postprocessing by Asimov)


### Other action items:
* from DW: Potentially want to rerun other events for more samples reweighting procedure; waiting for DW for list of events needed
* Jake to give Daniel a list of the events being rerun and their current status
* Daniel to cross-reference said list with the list of events needing more extrinsic samples, provide list of events needing more samples which aren't already getting attention if applicable
* Jake to look into whether it's possible to use the O4 RIFT code either as a cross-check or indeed for the samples themselves with appropriate consultation with review team
* Jake to ensure review team aware of new config files & manual steps for these events

Action Items 2022/0818:
* Review script to merge different instances of intrinsic point
* Jake: upload run settings to each event repo
* Daniel: Find out if any other events need extra samples for the reweighting procedure
* Jake: Email Kate about running some of the events with O4 RIFT configuration