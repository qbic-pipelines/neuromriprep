# Technical setup and usage

## 1. Prepare the execution environment

Use a Linux machine or HPC environment with Nextflow >=25.04.0, compatible Java, and an enabled container runtime. The IRTG clinical deployment uses `-profile irtg` with locally approved SIF images and Apptainer. The generic `-profile apptainer` remains available as a compatible alias. The `docker` profile is an alternative for sites using Docker; see image configuration below.

Check the installed tools:

```bash
java -version
nextflow -version
apptainer --version
```

Plan resources before a full run. The current overrides request 16 CPUs and 30 GB for the MRIQC participant task, and 16 CPUs and 60 GB per fMRIPrep task (up to three concurrent tasks). Other branches can run at the same time. Reduce concurrency to fit the host or scheduler; published results and task staging can occupy substantial space. No general disk or runtime estimate has been established.

The merge task uses GNU `cp --reflink=auto`: it prefers copy-on-write cloning when supported and falls back to ordinary copies. Ensure the work filesystem has sufficient free space for the fallback, especially when processing large datasets. A small disposable copy can confirm that the filesystem is writable:

```bash
mkdir -p /scratch/neuromriprep-work
printf 'reflink check\n' > /scratch/neuromriprep-work/reflink-source.txt
cp --reflink=auto /scratch/neuromriprep-work/reflink-source.txt /scratch/neuromriprep-work/reflink-copy.txt
```

## 2. Clone the code

```bash
git clone --branch dev https://github.com/luiskuhn/neuromriprep.git
cd neuromriprep
git rev-parse HEAD
```

Record the commit, parameters, site configuration, and image checksums with your study. Run the following examples from the repository root because the ignore-list paths are resolved relative to the launch directory. Do not use `-profile test` or `test_full` as validation of an MRI installation: these are inherited template configurations.

## 3. Prepare the samplesheet and conversion mapping

Create `samplesheet.csv` (one row per DICOM participant/session directory):

```csv
project,dicom_dir
STUDY,/data/dicom/STUDY_001_S01
STUDY,/data/dicom/STUDY_002_S01
```

| Field       | Meaning                                                                                                                                        |
| ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| `project`   | Study label carried in metadata. Rows are merged into one dataset, not separated into project outputs.                                         |
| `dicom_dir` | Absolute path to an existing directory containing that acquisition's DICOM files. Use paths without whitespace for the current shell wrappers. |

The parser splits the **basename** on `_`: the second component is the subject; the third is searched for `S` followed by digits. `STUDY_001_S01` becomes `sub-001/ses-01`. Missing subject becomes `unknown`; missing/unrecognized session falls back to `01`. These fallbacks can silently mislabel data, so validate names before running. Do not prefix the subject component with `sub-`, and avoid underscores inside the study prefix. The two-component name `IRTG01_S01` is not equivalent: it would be parsed with subject `S01`.

Use a study-specific dcm2bids JSON file mapping your scanner series to BIDS datatypes, suffixes, entities, and field-map associations. A generic config cannot safely infer those choices. The workflow expects a `descriptions` array and modifies `B0FieldIdentifier`/`B0FieldSource` values containing `_fmap` with session suffixes. Review the exact [acquisition-specific conversion edits and postprocessing](pipeline.md#acquisition-specific-conversion-and-postprocessing) against your acquisition protocol.

Run a small representative participant/session first. For repeated sessions of one subject, resolve the [fMRIPrep duplicate-task limitation](pipeline.md#current-development-limitations) before launching full preprocessing.

## 4. Create required local policy files

These files are not shipped and their directory is Git-ignored. Create empty files for a new checkout, then add only study-reviewed exceptions (do not overwrite an existing study policy):

```bash
mkdir -p assets/input_pipeline
touch assets/input_pipeline/bidsignore_list.txt
touch assets/input_pipeline/bidsignore_remove.txt
touch assets/input_pipeline/bidsval_allowlist.txt
```

- `bidsignore_list.txt`: one BIDS ignore pattern per line to add to `.bidsignore`.
- `bidsignore_remove.txt`: one exact existing entry per line to remove.
- `bidsval_allowlist.txt`: one accepted validator warning code per line. An empty file accepts no warnings; errors cannot be allowlisted.

Ignoring a path prevents its validation; allowlisting a warning accepts a reported finding. Neither repairs the data. Inspect the validator log before adding exceptions.

For optional participant selection, use one subject label per line, such as `001` or `sub-001`. Use plain labels with no comments to work across all three selectors. MRIQC alone additionally supports comments and whitespace-separated labels. The historic `vpn` parameter name means a participant list, not a network VPN.

## 5. Configure images, resources, and reference data

Container choices are configured by pipeline parameters and mapped centrally to Nextflow processes in `conf/modules.config`. The IRTG SIF paths below are defaults. To use different images, save only the needed overrides in a parameter file, such as `site-containers.yaml`, and pass it with `-params-file`. Replace `/srv` paths with images available on every execution node.

```yaml
dcm2bids_config_container: /srv/containers/docker-curl-jq.sif
dcm2bids_container: /srv/containers/dcm2bids_3.2.0.sif
dcm2bids_output_patch_container: /srv/containers/dcm2bids_3.2.0.sif
dcm2bids_postproc_container: /srv/containers/docker-curl-jq.sif
merge_bids_dataset_container: /srv/containers/docker-curl-jq.sif
bidsignore_container: /srv/containers/docker-curl-jq.sif
bidsvalidator_container: /srv/containers/bidsvalidator_bash.sif
bids_qc_gate_container: /srv/containers/python_3.11.14-trixie.sif
mriqc_participant_container: /srv/containers/mriqc_25.0.0rc0.sif
mriqc_group_container: /srv/containers/mriqc_25.0.0rc0.sif
fmriprep_container: /srv/containers/fmriprep_24.1.1.sif
pydeface_container: /srv/containers/pydeface_3.0.sif
mri_deface_container: /srv/containers/mri_deface.sif
fsl_deface_container: /srv/containers/fsl_deface.sif
afni_refacer_container: /srv/containers/afni_refacer_pennlinc.sif
deepdefacer_container: /srv/containers/deepdefacer.sif
deface_qc_render_container: /srv/containers/deface_benchmark.sif
deface_metrics_container: /srv/containers/deface_benchmark.sif
deface_detector_container: /srv/containers/deface_detector.sif
merge_benchmark_container: /srv/containers/deface_benchmark.sif
```

The complete process-to-parameter mapping is:

| Process                 | Parameter                         | IRTG default                |
| ----------------------- | --------------------------------- | --------------------------- |
| `DCM2BIDS_CONFIG`       | `dcm2bids_config_container`       | `docker-curl-jq.sif`        |
| `DCM2BIDS`              | `dcm2bids_container`              | `dcm2bids_3.2.0.sif`        |
| `DCM2BIDS_OUTPUT_PATCH` | `dcm2bids_output_patch_container` | `dcm2bids_3.2.0.sif`        |
| `DCM2BIDS_POSTPROC`     | `dcm2bids_postproc_container`     | `docker-curl-jq.sif`        |
| `MERGE_BIDS_DATASET`    | `merge_bids_dataset_container`    | `docker-curl-jq.sif`        |
| `BIDSIGNORE`            | `bidsignore_container`            | `docker-curl-jq.sif`        |
| `BIDS_VALIDATOR`        | `bidsvalidator_container`         | `bidsvalidator_bash.sif`    |
| `BIDS_QC_GATE`          | `bids_qc_gate_container`          | `python_3.11.14-trixie.sif` |
| `MRIQC_PARTICIPANT`     | `mriqc_participant_container`     | `mriqc_25.0.0rc0.sif`       |
| `MRIQC_GROUP`           | `mriqc_group_container`           | `mriqc_25.0.0rc0.sif`       |
| `FMRIPREP`              | `fmriprep_container`              | `fmriprep_24.1.1.sif`       |
| `PYDEFACE`              | `pydeface_container`              | `pydeface_3.0.sif`          |
| `MRI_DEFACE`            | `mri_deface_container`            | `mri_deface.sif`            |
| `FSL_DEFACE`            | `fsl_deface_container`            | `fsl_deface.sif`            |
| `AFNI_REFACER`          | `afni_refacer_container`          | `afni_refacer_pennlinc.sif` |
| `DEEPDEFACER`           | `deepdefacer_container`           | Site-specific SIF path      |
| `DEFACE_QC_RENDER`      | `deface_qc_render_container`      | `deface_benchmark.sif`      |
| `DEFACE_METRICS`        | `deface_metrics_container`        | `deface_benchmark.sif`      |
| `DEFACE_DETECTOR`       | `deface_detector_container`       | `deface_detector.sif`       |
| `MERGE_BENCHMARK`       | `merge_benchmark_container`       | `deface_benchmark.sif`      |

The optional shared `mriqc_container` overrides both MRIQC-specific parameters when set. The defaults shown in the table correspond to the full paths in `nextflow.config` and are also documented in `nextflow_schema.json`.

MRIQC group processing requests 4 CPUs and 12 GB by default. Override these process resources in `site.config` if your cohort size or execution environment requires different allocations; the wrapper passes the allocated memory to MRIQC as `--mem_gb`. The Docker profile pins the tested Linux x86-64 MRIQC image digest. The fMRIPrep Docker image is also pinned to its Linux x86-64 digest, but that stage was not executed in the Solidfox run because no FreeSurfer license was available.

For resources, references, and scheduler settings, use `site.config`; container selection no longer needs a `process.ext.container` override. For example:

```groovy
process {
    withName: 'FMRIPREP' {
        ext.templateflow_host = '/srv/templateflow'
        cpus = 16
        memory = '60 GB'
        maxForks = 1
    }
    withName: 'PYDEFACE' { maxForks = 1 }
}
```

With `-profile docker`, MRIQC and fMRIPrep default to Docker image tags. MRIQC participant/group and the other enabled production stages completed in a single-subset Solidfox integration run; fMRIPrep was skipped because a FreeSurfer license was unavailable. The remaining processes retain their IRTG SIF defaults; for a Docker run at another site, override each image parameter for every process that the selected mode will execute. Those images must contain the executables, scripts, libraries and resources expected by the corresponding module. Keep site-specific overrides private and do not put credentials in the pipeline repository.

For a scheduler, additionally configure the executor, queue/account, and storage mounts in `site.config`. Without an executor override, tasks run locally. Verify absolute input, scratch, image, and reference paths are accessible on compute nodes.

All containerized modules now receive their images through Nextflow's process `container` setting. The existing institutional SIF locations remain the defaults, with a legacy site-specific DeepDefacer path; each process has a documented `*_container` parameter. The `docker` profile changes the runtime and provides Docker image defaults for MRIQC and fMRIPrep. For other modules, provide site-built or otherwise compatible Docker images through the corresponding parameters. Docker images must be available locally or from a registry accessible to Docker. The `docker` profile uses Docker Hub (`docker.io`) for image references without an explicit registry. Configure `docker.registry` in a site config when using a mirror or private registry.

For example, use the institutional deployment with `-profile irtg` and its approved local SIF images; use Docker as an alternative with `-profile docker`. Nextflow stages task inputs and outputs into each task container. fMRIPrep's TemplateFlow cache is mounted read-only using Docker bind syntax under Docker and Apptainer bind syntax otherwise. Set `ext.templateflow_host` in `site.config` if the cache is not at the institutional default. Docker image defaults do not make the restricted clinical network internet-accessible; prepare approved images through the site's normal process.

fMRIPrep requires a valid FreeSurfer license and a populated TemplateFlow cache accessible at `ext.templateflow_host` (bound to `/templateflow`). Obtain the license through FreeSurfer and prepare the references required by the selected output spaces. The default license and TemplateFlow paths are institutional. `ses01`/`ses02` filter aliases also resolve to institutional paths: provide your own JSON filter instead.

### Container preparation and checks

For dcm2bids, the current default still uses 3.2.0; its [versioned upstream documentation](https://unfmontreal.github.io/Dcm2Bids/3.2.0/how-to/container/) provides this pull pattern:

```bash
mkdir -p /data/study/containers
apptainer pull /data/study/containers/dcm2bids_3.2.0.sif docker://unfmontreal/dcm2bids:3.2.0
apptainer exec /data/study/containers/dcm2bids_3.2.0.sif dcm2bids --help
```

Set `dcm2bids_container` in the site parameter file. This prepares the conversion image only; helper, QC, preprocessing, and defacing images each have their own parameter.

The current validator executes a Bash task script and calls `bids-validator` directly. Do not assume the historical `validator_1.14.13.sif` image is interchangeable with `bidsvalidator_bash.sif`. Check a candidate image before using it:

```bash
apptainer exec /srv/containers/bidsvalidator_bash.sif bash -c 'command -v bids-validator && bids-validator --version'
```

Also inspect a representative validation log: [bids_gate.py](../assets/scripts/bids_gate.py) recognizes textual `[ERROR] CODE` and `[WARNING] CODE` entries. A version check alone does not verify compatibility with that parser. Record image checksums and actual tool versions; the MRIQC wrappers now query the executable version at runtime, while SIF filenames alone are not authoritative version records. These examples were checked against documentation/source, not executed with containers here.

## 6. Create a parameter file

The optional `fmriprep_bids_filter` selects which BIDS files fMRIPrep queries for each participant, using its JSON/PyBIDS filter format. It can restrict acquisitions by entities such as task or suffix; it does not change the assembled BIDS dataset or replace the separate participant allowlist. With the default `null` value, the pipeline uses the shipped empty filter at `assets/input_pipeline/empty_bids_filter.json` (`{}`), which leaves fMRIPrep's BIDS queries unrestricted. Set the parameter to a study-reviewed JSON file to restrict those queries. The legacy `ses01` and `ses02` values resolve to institutional filter paths and should only be used where those files exist. See the [fMRIPrep BIDS filter documentation](https://fmriprep.org/en/stable/usage.html#options-for-filtering-bids-queries).

Create `params.yaml`, replacing all example paths:

```yaml
mode: production
input: /data/study/samplesheet.csv
outdir: /data/study/results
dcm2bids_config: /data/study/dcm2bids_config.json
bids_qc_allowlist: assets/input_pipeline/bidsval_allowlist.txt
enforce_bidsqc_gate: true
stop_bidsval: true
stop_mriqc: true
stop_fmriprep: true
skip_mriqc: false
skip_fmriprep: false
mriqc_vpn_file: null
fmriprep_vpn_file: null
pydeface_vpn_file: null
fmriprep_fs_license: /data/study/license.txt
fmriprep_bids_filter: /data/study/bids_filter.json
ignore_fmriprep_fail: false
deface_tool: pydeface
```

Null participant lists select all available participants for that branch. They also override missing repository defaults. The FreeSurfer license and filter are needed when fMRIPrep is enabled. The default defacer is `pydeface`; other production choices are `mri_deface`, `fsl_deface`, and `afni_refacer`, each requiring its own process image override. `mri_deface` additionally requires its brain/face template files inside the image or an accessible bind mount.

Use `-params-file` or `--parameter value` for pipeline parameters and `-c` for process/executor configuration. Nextflow options use a single hyphen. Do not treat the old sequencing schema as a current parameter reference.

## 7. Validate configuration and run in stages

```bash
nextflow -c site.config config . -profile irtg -flat > resolved.config.txt
```

Inspect resolved process overrides. This checks configuration resolution, not availability of images, correctness of input data, or success of the pipeline. Follow the [production workflow guide](production_workflow_guide.md) for the actual commands and review checkpoints.

## Operational parameter reference

| Parameter                                                  | Default / effect                                                                                                                        |
| ---------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| `mode`                                                     | `production` or `benchmark_defacing`.                                                                                                   |
| `input`, `dcm2bids_config`, `outdir`                       | Provide explicit study paths; repository defaults are not usable study examples.                                                        |
| `stop_bidsval`, `stop_mriqc`, `stop_fmriprep`              | All default to `true`; see the checkpoint truth table.                                                                                  |
| `skip_mriqc`, `skip_fmriprep`                              | Default `false`; skipping can bypass a stop condition.                                                                                  |
| `enforce_bidsqc_gate`                                      | Default `true`; false reports the gate but lets production branches proceed.                                                            |
| `bids_qc_allowlist`, `bids_qc_helpers`                     | Warning policy and optional helper text for the gate.                                                                                   |
| `force_dcm2bids`                                           | Default `false`; enables the converter's force option, not a global Nextflow cache reset.                                               |
| `dcm2bids_output_patch_vpn`                                | Optional production-only participant list activating the predefined field-map patch; inspect `bin/dcm2bids_output_patch.py` before use. |
| `mriqc_vpn_file`, `fmriprep_vpn_file`, `pydeface_vpn_file` | Separate branch participant selectors; do not restrict initial conversion.                                                              |
| `fmriprep_bids_filter`, `fmriprep_fs_license`              | Explicit filter JSON and license paths.                                                                                                 |
| `ignore_fmriprep_fail`                                     | Default `true` retries once then ignores failures; use `false` to terminate on failure.                                                 |
| `deface_tool`                                              | Production defacer; does not select benchmark methods.                                                                                  |

## Troubleshooting and reproducibility

| Symptom                                               | Check / action                                                                                                 |
| ----------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| Missing `assets/input_pipeline` file                  | Create the required policies and explicitly set participant list paths or nulls.                               |
| Missing image or `apptainer: command not found`       | Verify the selected `*_container` parameter, image availability, and runtime on compute nodes.                 |
| Insufficient space during dataset assembly            | The merge falls back to ordinary copies when reflinks are unavailable; verify free scratch capacity.           |
| No downstream tasks despite successful exit           | Inspect `bids_qc_summary.txt`, validator log, stop/skip flags, and selection lists.                            |
| Missing fMRIPrep filter/license/templates             | Supply explicit paths; do not use institutional aliases on another site.                                       |
| Missing participant outputs                           | Check `.nextflow.log`, trace and task logs; ignored fMRIPrep failures can leave incomplete results.            |
| No defaced images                                     | Confirm the parsed subject/session and `anat/*.nii.gz` exist, the selector matches, and the branch is enabled. |
| Duplicate fMRIPrep jobs or overwritten configurations | See the multi-session and publication limitations in [pipeline architecture](pipeline.md).                     |

### Validation and field-map troubleshooting

Common validation and field-map findings:

| Finding                                              | Investigate before changing the dataset                                                                                                                                                                                   |
| ---------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `BOLD_NOT_4D` or `NIFTI_PIXDIM4`                     | Compare acquisition records, source-series completeness, conversion logs, and NIfTI dimensions/time spacing. An interrupted acquisition is one possibility; do not automatically delete the scan.                         |
| Inconsistent subjects/parameters or missing sessions | Compare against the study design, samplesheet names, and conversion mapping. Decide whether data are missing or variation is expected before allowlisting the actual warning code.                                        |
| Non-BIDS logs or temporary files                     | Inspect the reported path and the effective lowercase `.bidsignore`. The current postprocessor already handles ADC files, DWI SBRef gradients, and temporary conversion files. Avoid applying broad exclusions wholesale. |
| Field-map references after excluding/remapping a run | Check `IntendedFor` targets and consistency of `B0FieldIdentifier`/`B0FieldSource`. Correct the conversion configuration and validate the regenerated dataset before resuming fMRIPrep.                                   |

Validate the **dataset root**, not only a `sub-*` directory. Issue names/severity can vary with validator versions; use the actual log rather than historical numeric codes. See [current implementation limitations](pipeline.md#current-development-limitations).

Keep `.nextflow/` and the work directory until review is complete. Resume from the same launch directory with the same work directory; changed inputs or task definitions may invalidate caches. Do not edit published results expecting resumed upstream tasks to consume those edits: correct the source data/configuration and rerun. Archive parameters, configuration, commit, container identities and reports alongside the outputs. See [output documentation](output.md) for enabling execution reports and locating unpublished logs.
