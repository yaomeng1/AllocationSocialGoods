# AllocationSocialGoods

This repository contains code for paper "Strategic allocation of social goods in the evolution of cooperation".

The code includes MATLAB implementations of (i) exact optimization for single-recipient donation structures, (ii) exact optimization for multi-recipient donation structures, and (iii) calculation of critical benefit-to-cost ratios for asymmetric interaction networks. It also includes Python scripts for evolutionary simulations.

## Repository contents

### Main MATLAB scripts and functions

| File | Purpose |
|---|---|
| `opt_bcr_exact_single_recipient.mlx` | Exact optimization solution for the single-recipient case under the DB update rule (applied in the main text). |
| `opt_bcr_exact_single_recipient_pc.mlx` | Exact optimization solution for the single-recipient case under the PC update rule. |
| `opt_bcr_exact_single_recipient_im.mlx` | Exact optimization solution for the single-recipient case under the IM update rule. |
| `opt_bcr_exact_single_test.mlx` | Demo script that loads an example network, calculates remeeting times, and calls `opt_bcr_exact_single_recipient`. |
| `opt_bcr_exact_multiple_recipient.mlx` | Exact optimization solution for the multiple-recipient case (applied in the main text). |
| `opt_bcr_exact_multiple_test.mlx` | Demo script that loads an example network, calculates remeeting times, and calls `opt_bcr_exact_multiple_test.mlx`. |
| `getBCratioAsymInteract.m` | Calculates the critical benefit-to-cost ratio for a replacement graph with strategic allocations of social goods. |
| `findRemeetingTimes.m` | Calculates random-walk remeeting times from the replacement-network adjacency matrix (supplied files for the above programs). |
| `cartProd.m` | product graph used by `findRemeetingTimes.m`.                |
| `normalizedLaplacian.m` | Calculates the normalized graph Laplacian used in the remeeting-time and threshold calculations. |

Some `.mlx` files define functions called by other scripts; they are not necessarily intended to be run directly.

### Data files

| File | Contents |
|---|---|
| `BA_n20_k6_idx2.mat` | Example network adjacency matrix, stored in variable `mAdj` (`20 × 20`). |
| `BA_n100_k6_idx0.mat` | Example network adjacency matrix, stored in variable `mAdj` (`100 × 100`). |
| `BA_single_recipient_to_rand_n20_k6_idx2_1.mat` | Additional input required by `ba_fix_prob_donate_2rand.py`; contains the random single-recipient donation matrix `mInt_rand`. |

### Python simulation scripts

| File                                 | Purpose                                                      |
| ------------------------------------ | ------------------------------------------------------------ |
| `ba_fix_prob_donate_2allneighbor.py` | Simulates evolutionary dynamics on a BA network for the donation-to-all-neighbors strategy and estimates the fixation probability over a range of benefit values. |
| `ba_fix_prob_donate_2rand.py`        | Simulates evolutionary dynamics on a BA network for the random single-recipient donation strategy and estimates the fixation probability over a range of benefit values. |

The Python scripts import helper functions from `utils`. The two BA scripts use MATLAB (`.mat`) input files directly; their specific input files are described below. 

## Software requirements

### MATLAB

- **MATLAB:** Use a MATLAB release that supports Live Scripts (`.mlx`) and the syntax used in the code. 
- **Operating system:** MATLAB-compatible operating systems should be suitable.

### Python simulations

The Python scripts use Python and the following packages:

- NumPy
- NetworkX
- Matplotlib
- Numba
- SciPy

They also import project-specific helper functions from `utils` (`rand_pick_list`, `nbr_dict_mat`, and `edge_list_array`). 

**Compatibility note:** The scripts use Numba-compiled functions and multiprocessing.

## Setup

1. Clone or download the repository.
2. For MATLAB analyses, open MATLAB and set the repository directory as the Current Folder, or add it to the MATLAB path.
3. Ensure the relevant `.mat` file is in the current working directory when running a script that loads it by filename.

## Reproducing selected results

### 1. Exact single-recipient optimization

The demo `opt_bcr_exact_single_test.mlx` provides an example of how to calculate an exact single-recipient solution.

1. Open `opt_bcr_exact_single_test.mlx` in MATLAB.
2. Make sure `BA_n20_k6_idx2.mat` is in the current working directory.
3. Run the Live Script.

The main calculation follows this pattern:

```matlab
load('BA_n20_k6_idx2.mat')
Rem = findRemeetingTimes(mAdj);
[opt_bcr, opt_mInt, alpha_i, gamma_ij] = ...
    opt_bcr_exact_single_recipient(mAdj, Rem);
```

The returned variables are:

- `opt_bcr`: critical benefit-to-cost ratio for the exact solution;
- `opt_mInt`: optimized single-recipient donation structure;
- `alpha_i` and `gamma_ij`: intermediate quantities used by the calculation.

The results in Fig. 3a and b then can be reproduced. Note that the exact optimization results(Fig. 3d and Fig.4c,d) can be reproduced using `opt_bcr_exact_single_recipient`. 

### 2.  Exact multiple-recipient optimization

The demo `opt_bcr_exact_multiple_test.mlx` provides an example of how to calculate an exact multiple-recipient solution.

1. Open `opt_bcr_exact_multiple_test.mlx` in MATLAB.
2. Make sure `BA_n100_k6_idx0.mat` is in the current working directory.
3. Run the Live Script.

The main calculation follows this pattern:

```matlab
load('BA_n100_k6_idx0.mat')
Rem = findRemeetingTimes(mAdj);
[opt_bcr_array,opt_mInt] = opt_bcr_exact_multiple_recipient(mAdj,Rem);
opt_bcr = opt_bcr_array(end);
```

The returned variables are:

- `opt_bcr`: critical benefit-to-cost ratio for the exact solution;
- `opt_mInt`: optimized single-recipient donation structure;
- `opt_bcr_array`: critical benefit-to-cost ratio during the iteration.

The results in Fig. 6a-c then can be reproduced. 

### 3. Critical benefit-to-cost ratio for strategic allocation of social goods

The function `getBCratioAsymInteract.m` calculates the critical benefit-to-cost ratio when the replacement graph and interaction graph may differ. Its first input is the adjacency matrix of the replacement graph. The interaction graph and a precomputed remeeting-time matrix can be supplied as optional inputs.

Function signature:

```matlab
bcr = getBCratioAsymInteract(mAdj)
bcr = getBCratioAsymInteract(mAdj, mInt)
bcr = getBCratioAsymInteract(mAdj, mInt, Rem)
```

Arguments:

- `mAdj`: adjacency matrix of the replacement graph;
- `mInt` (optional): adjacency matrix of the interaction graph. If omitted, the function uses `mAdj` as the interaction graph;
- `Rem` (optional): precomputed remeeting-time matrix. If omitted, the function calculates it from `mAdj` using `findRemeetingTimes`.

The function returns `bcr`, the calculated critical benefit-to-cost ratio. 

Example:

```matlab
load('BA_n20_k6_idx2.mat')
bcr = getBCratioAsymInteract(mAdj);
```

This minimal example uses the same adjacency matrix for replacement and interaction. To reproduce Fig. 2c and Fig. 4e, use the replacement matrix, interaction matrix, and parameter settings used for those panels in the manuscript.

### 4. Python fixation-probability simulations

The Python files are simulation entry points. They require `utils.py` and the input data specified below.

#### BA networks

Both BA scripts load `BA_n20_k6_idx2.mat`, which contains the replacement-network adjacency matrix `mAdj`.

- `ba_fix_prob_donate_2allneighbor.py` uses the edges of `mAdj` as the donation/interactions edges, corresponding to donation to all neighbors. It does not require a separate interaction-matrix file.
- `ba_fix_prob_donate_2rand.py` additionally loads `BA_single_recipient_to_rand_n20_k6_idx2_1.mat` and reads the variable `mInt_rand` as the random single-recipient donation structure. This additional `.mat` file must be placed in the working directory.

## Input-data notes

The MATLAB `.mat` files contain an adjacency matrix named `mAdj`. For the example files, its dimensions are `20 × 20` or `100 × 100`. The helper function `normalizedLaplacian.m` symmetrizes its input using `max(mAdj, mAdj')`, so the replacement graph is treated as undirected by these calculations.

## Outputs 

- The exact-solution demo leaves its returned variables in the MATLAB workspace.
- `getBCratioAsymInteract` returns a scalar critical benefit-to-cost ratio.

## Mapping code to manuscript results

| Manuscript result | Main code | Notes |
|---|---|---|
| Fig. 2b | `ba_fix_prob_donate_2rand.py`  `ba_fix_prob_donate_2allneighbor.py` | Fixation probability numerical simulations. |
| Fig. 2c | `getBCratioAsymInteract.m` | Critical benefit-to-cost ratio for asymmetric interaction structure. |
| Fig. 3a,b | `opt_bcr_exact_test.mlx`, `opt_bcr_exact_single_recipient.mlx` | Exact single-recipient optimization. |
| Fig. 3d and Fig. 4c,d | `opt_bcr_exact_single_recipient.mlx` | Exact single-recipient solution. |
| Fig. 4e | `getBCratioAsymInteract.m` | Critical benefit-to-cost ratio for strategic allocations of social goods. |
| Fig. 6a–c | `opt_bcr_exact_multiple_test.mlx`, `opt_bcr_exact_multiple_recipient.mlx` | Exact multiple-recipient optimization. |



## License

This project is licensed under the MIT License.
See the [LICENSE](LICENSE) file for details.

## Contact

For questions about the code or reproducing the computational results, please contact the corresponding author listed in the associated manuscript.
