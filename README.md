# mfc

Analysis code for

Biswas R, Wickrama Senevirathne H, Wang Y, Zhang J, Mukherjee S, Abbasi-Asl R.
State-Dependent Organization of Microscale Functional Circuitry in Visual Cortex.
bioRxiv (2026). https://doi.org/10.64898/2026.03.31.715474

We infer functional circuitry with CITS in each imaging field of the MICrONS dataset, separately for low and high
pupil-linked arousal. We then compare it with the EM connectome of the same tissue and compare the two states.

## Pipeline

    01_data_access/             functional data, active units, movie-content features, EM tables
    02_states/                  arousal index, low and high arousal labels, matched blocks
    03_graphs/                  CITS graphs and edge weights per field and state
    04_aggregate_stats/         aggregation by area, layer and cell type, statistics, robustness checks
    05_em_comparison/           comparison with EM synaptic connectivity
    06_method_comparison/       lagged correlation and Granger causality on the same data
    07_predictive_correlation/  predictive similarity of neuron pairs (Figure 4)
    08_figures_tables/          Figures 1-4, Supplementary Figure S1, Supplementary Tables S1 and S2

Run the stages in order. Only the skeleton step of stage 3 needs a GPU. Stages 4 to 8 can also be run from the
deposited intermediate data, without a GPU, database access or a CAVE token.

## Data

Functional data (deconvolved activity, fluorescence, pupil, treadmill and stimulus) come from the MICrONS functional
database. EM data come from CAVE (minnie65_public, materialization 1718). See https://www.microns-explorer.org/.
Only stage 1 needs a CAVE token. caveclient reads it from its secrets file.

The intermediate data (graphs, edge weights and tables for both states) will be deposited with a DOI (to be added).

## Setup

    conda env create -f environment.yml
    conda activate mfc

The mixed models in stage 4 need R with the packages in r_packages.txt. The skeleton step of stage 3 uses CITS
(https://github.com/abbasilab/cits) and its cuPC kernel, installed separately.

Data and output locations are set in config/paths.yaml. Each one can be overridden with the environment variable
listed next to it.

## License

See LICENSE. If you use this code, please cite the article above.
