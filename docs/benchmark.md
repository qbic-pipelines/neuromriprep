# Defacing benchmark workflow
This workflow applies defacing to a set of anatomical images, not functional images or field maps, using 4 different tools: PyDeface, MRI Deface, FSL Deface, and AFNI Refacer. The purpose of the workflow is to compare different defacing methods on a representative subset of a larger dataset that should be processed and anonymized to select the method that works best on the respective dataset.
![Synthetic diagrams of MRI images: cartoon sagittal and axial views before and after conceptual facial removal, with orange overlays. Not experimental data; not to scale.](docs/images/pydeface-example.png)

_Figure 1: Facial feature removal illustration. Panels **A–C** show a sagittal view and **D–F** an axial view. Columns show schematic anatomy before facial removal, after removal, and with the illustrative removal region highlighted in orange. These simplified, AI-generated cartoon diagrams explain the concept of defacing. The diagrams are not to scale._

[Figure caption, provenance and limitations](docs/images/synthetic-defacing-example.md).

`--mode benchmark_defacing` compares PyDeface, MRI Deface, FSL Deface, and AFNI Refacer on the same converted anatomical inputs. It performs its own DICOM conversion, postprocessing, merge, ignore handling, and validation, then selects original compressed `*_T1w.nii.gz` files from each subject/session `anat/` directory. It does not run MRIQC or fMRIPrep.

Unlike production, this mode does not invoke the BIDS QC gate or the optional output-patch subworkflow. The production stop flags, `deface_tool`, and production defacing participant list do not control its four-method comparison. Limit the input samplesheet to the intended benchmark cohort and inspect the task-local validator log yourself.

## Workflow diagram

![Thesis metro diagram comparing PyDeface, AFNI Refacer, MRI Deface, and FSL Deface, followed by QC rendering, metrics, and automated detection.](images/thesis-benchmark-metro.png)

_Böhme (2026), Figure 3.3, printed p. 49. This is the thesis diagram: its BIDS QC gate station is not executed by the current benchmark workflow. Validation runs, but gate enforcement is production-only. [Figure source details](images/README.md)._

## Setup and execution

### 1. Prepare benchmark inputs

Follow the common [environment setup](#1-check-prerequisites-and-clone-the-pipeline), [DICOM naming](#2-organize-the-input-dicom-data), [conversion configuration](#3-create-the-samplesheet-and-study-configuration), and [local policy-file setup](#4-create-the-local-validation-policies). Use a small representative subset from one study and create a samplesheet csv file that looks like this: 

1. Complete the common [technical setup](usage.md): samplesheet, conversion configuration, ignore files, compatible scratch storage, and Apptainer.
2. Configure all four defacer images and the rendering/metrics/detector environments. Their default SIF paths are institutional; put any site overrides in the parameter file (replace the paths):

```yaml
pydeface_container: /srv/containers/pydeface_3.0.sif
mri_deface_container: /srv/containers/mri_deface.sif
fsl_deface_container: /srv/containers/fsl_deface.sif
afni_refacer_container: /srv/containers/afni_refacer_pennlinc.sif
deface_qc_render_container: /srv/containers/deface_benchmark.sif
deface_metrics_container: /srv/containers/deface_benchmark.sif
deface_detector_container: /srv/containers/deface_detector.sif
merge_benchmark_container: /srv/containers/deface_benchmark.sif
```

MRI Deface requires its brain and face templates. The rendering/metrics image must satisfy imports in `assets/scripts/deface_qc_render.py` and `deface_metrics.py`; the detector needs Node.js and dependencies used by `mri_deface_detector.mjs`. The model files are included in `assets/mri-deface-detector/model_js/`. The `MERGE_BENCHMARK` container must provide Python 3 and pandas. See the [container parameter map](usage.md#5-configure-images-resources-and-reference-data) for the other process images used by benchmark mode.
```csv
project,dicom_dir
STUDY,/data/study/dicom/STUDY_001_S01
STUDY,/data/study/dicom/STUDY_002_S01
### 2. Configure the benchmark environment

Save `benchmark.config`, replacing the paths with compatible images available on your execution environment:

```groovy
process {
    withName: 'DCM2BIDS_CONFIG|DCM2BIDS_POSTPROC|MERGE_BIDS_DATASET|BIDSIGNORE' {
        ext.container = '/srv/containers/docker-curl-jq.sif'
    }
    withName: 'DCM2BIDS' {
        ext.container = '/srv/containers/dcm2bids_3.2.0.sif'
    }
    withName: 'BIDS_VALIDATOR' {
        ext.container = '/srv/containers/bidsvalidator_bash.sif'
    }
    withName: 'PYDEFACE' {
        ext.container = '/srv/containers/pydeface_3.0.sif'
    }
    withName: 'MRI_DEFACE' {
        ext.container = '/srv/containers/mri_deface.sif'
    }
    withName: 'FSL_DEFACE' {
        ext.container = '/srv/containers/fsl_deface.sif'
    }
    withName: 'AFNI_REFACER' {
        ext.container = '/srv/containers/afni_refacer_pennlinc.sif'
    }
    withName: 'DEFACE_QC_RENDER|DEFACE_METRICS' {
        ext.container = '/srv/containers/deface_benchmark.sif'
    }
    withName: 'DEFACE_DETECTOR' {
        ext.container = '/srv/containers/deface_detector.sif'
    }
    withName: 'PYDEFACE|MRI_DEFACE|FSL_DEFACE|AFNI_REFACER' {
        maxForks = 1
    }
}


The production example already overrides `PYDEFACE`. MRI Deface requires its brain and face templates. The rendering/metrics image must satisfy imports in `assets/scripts/deface_qc_render.py` and `deface_metrics.py`; the detector needs Node.js and dependencies used by `mri_deface_detector.mjs`. The model files are included in `assets/mri-deface-detector/model_js/`. `MERGE_BENCHMARK` has no container directive: Python 3 and pandas must be available on its execution host, or supply an appropriate process `container` override for that task.

3. Execute and resume

Save `benchmark_params.yaml`:

```yaml
mode: benchmark_defacing
input: /data/study/benchmark_samplesheet.csv
outdir: /data/study/benchmark-results
dcm2bids_config: /data/study/dcm2bids_config.json
## Review

Under `/data/study/benchmark-results`, inspect:

- `benchmark_defacing/qc/*.png`: compare original and defaced images for residual facial structure and unwanted tissue removal.
- `benchmark_defacing/metrics/benchmark_per_subject_method.csv`: check completeness and individual results before interpreting `benchmark_defacing/summary/benchmark_summary_by_method.csv`.
- `benchmark_defacedet/defacedet/<method>/*.deface_qc.json` and `*.deface_qc_pass.txt`: detector scores and decisions at the wrapper's threshold of **0.5**. The thesis's subsequent analysis used **0.85**, which is not the runtime default.

Böhme's thesis combined visual inspection, image-change metrics, and automated detection, finding disagreement between detector classifications and manual judgments. These findings concern the evaluated dataset and software environment. Visually inspect the defaced images rather than choosing a method solely from detector scores and other metrics. See [thesis notes](pipeline.md#thesis-and-source-notes) and [published outputs and publication caveats](output.md#benchmark-outputs).
