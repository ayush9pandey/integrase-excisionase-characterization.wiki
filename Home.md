Welcome to the integrase-excisionase-characterization wiki!

Here you will find the supporting information for the paper:



# Cell-free resource parameters

| Parameter      | Description           | Value  | Unit   |
|----------------|-----------------------|--------|--------|
| $P_{\text{tot}}$  | Total RNAP in cell-free mixture | 200    | nM     |
| $R_{\text{tot}}$  | Total ribosomes in cell-free mixture | 400    | nM     |
| $E_{\text{tot}}$  | Total endonucleases in cell-free mixture | 30     | nM     |

# Parameters for Bxb1 integrase expression and action in cell-free

| Parameter      | Description                                                   | Value  | Unit                 |
|----------------|---------------------------------------------------------------|--------|----------------------|
| $a_{i}$        | Binding rate of integrase to attP-attB site on DNA            | 10     | $nM^{-n_i}hour^{-1}$ |
| $d_{i}$        | Unbinding rate of integrase from the DNA                      | 1      | $hour^{-1}$           |
| $k_{int}$      | Flipping rate of integrase                                    | 0.1    | $hour^{-1}$           |
| $a_{r}$        | Unbinding rate of integrase and attL-attR complex            | 0.033  | $hour^{-1}$           |
| $d_{r}$        | Binding rate of integrase and attL-attR site on DNA          | 0.5    | $nM^{-n_i}hour^{-1}$ |
| $k_{bp_i}$     | Binding rate of RNAP to transcribe integrase-mRNA           | 100    | $nM^{-1}hour^{-1}$  |
| $k_{up_i}$     | Unbinding rate of RNAP from the integrase DNA                | 1      | $hour^{-1}$           |
| $k_{tx_i}$     | Transcription rate of integrase expressing mRNA              | 0.25   | $hour^{-1}$           |
| $k_{br_i}$     | Binding rate of ribosome to the integrase mRNA               | 100    | $nM^{-1}hour^{-1}$  |
| $k_{ur_i}$     | Unbinding rate of ribosome from the integrase mRNA           | 1      | $hour^{-1}$           |
| $k_{tl_i}$     | Translation rate of integrase-CFP expression                  | 0.013  | $hour^{-1}$           |
| $n_i$          | Cooperativity of integrase action                             | 3      | --                   |
| $k_{\text{int}}$ | Integrase flipping rate                                     | 0.1    | $hour^{-1}$           |
| $k_{bp}$       | Binding rate of RNAP to transcribe reporter mRNA             | 80     | $nM^{-1}hour^{-1}$  |
| $k_{up}$       | Unbinding rate of RNAP from the reporter DNA                 | 2      | $hour^{-1}$           |
| $k_{tx}$       | Transcription rate of the reporter mRNA                      | 0.3    | $hour^{-1}$           |
| $k_{br}$       | Binding rate of ribosome to the reporter mRNA                | 80     | $nM^{-1}hour^{-1}$  |
| $k_{ur}$       | Unbinding rate of ribosome from the reporter mRNA            | 2      | $hour^{-1}$
| $k_{tl}$       | Translation rate of the reporter                              | 0.03   | $hour^{-1}$           |
| $d_{bT_i}$     | Binding rate of RNAase to the integrase mRNA                  | 20     | $nM^{-1}hour^{-1}$  |
| $d_{uT_i}$     | Unbinding rate of RNAase from the integrase mRNA              | 2      | $hour^{-1}$           |
| $d_{T_i}$      | RNAase mediated degradation rate of integrase mRNA           | 0.005  | $hour^{-1}$           |
| $d_{bRT_i}$    | Binding rate of RNAase to the ribosome bound integrase mRNA  | 20     | $nM^{-1}hour^{-1}$  |
| $d_{uRT_i}$    | Unbinding rate of RNAase from ribosome bound integrase mRNA  | 2      | $hour^{-1}$           |
| $d_{RT_i}$     | RNAase mediated degradation rate of ribosome bound integrase mRNA | 0.005 | $hour^{-1}$           |
| $d_{bT}$     | Binding rate of RNAase to the reporter mRNA                  | 10     | $nM^{-1}hour^{-1}$  |
| $d_{uT}$     | Unbinding rate of RNAase from the reporter mRNA              | 2      | $hour^{-1}$           |
| $d_{T}$      | RNAase mediated degradation rate of reporter mRNA            | 0.001  | $hour^{-1}$           |
| $d_{bRT}$    | Binding rate of RNAase to ribosome bound reporter mRNA | 10 | $nM^{-1}hour^{-1}$           |
| $d_{uRT}$    | Unbinding rate of RNAase from ribosome bound reporter mRNA    | 2      | $hour^{-1}$           |
| $d_{RT}$    | Unbinding rate of RNAase from ribosome bound reporter mRNA    | 0.005      | $hour^{-1}$           |

# Parameters for Bxb1 excisionase expression and action in cell-free

Parameter | Description | Value | Unit
-- | -- | -- | --
$a_{e_1}$ | Binding rate of excisionase to integrase bound attL-attR site on the DNA | 2 | $nM^{-n_e}hour^{-1}$
$d_{e_1}$ | Unbinding rate of excisionase from integrase bound attL-attR site on the DNA | 0.01 | $hour^{-1}$
$a_{s_1}$ | Binding rate of integrase to excisionase | 0.02 | $nM^{-1}hour^{-1}$
$d_{s_1}$ | Unbinding rate of integrase from excisionase | 1 | $hour^{-1}$
$a_{e_2}$ | Binding rate of integrase-excisionase complex to attL-attR site on the DNA | 1 | $nM^{-n_e}hour^{-1}$
$d_{e_2}$ | Unbinding rate of integrase-excisionase complex from attL-attR site on the DNA | 0.02 | $hour^{-1}$
$a_{s_2}$ | Binding rate of excisionase to integrase bound attP-attB site on the DNA | 0.02 | $nM^{-n_e}hour^{-1}$
$d_{s_2}$ | Unbinding rate of excisionase from integrase bound attP-attB site on the DNA | 0.05 | $hour^{-1}$
$a_{r_1}$ | Unbinding rate of integrase, excisionase, and attP-attB site on the DNA from their complex | 0.02 | $hour^{-1}$
$d_{r_1}$ | Binding rate of integrase, excisionase, and attP-attB site on the DNA to form a complex | 0.01 | $nM^{-(n_e + n_i)}hour^{-1}$
$a_{r_2}$ | Binding rate of integrase-excisionase complex to attP-attB site on the DNA | 0.02 | $nM^{-n_e}hour^{-1}$
$d_{r_2}$ | Unbinding rate of integrase-excisionase complex and attP-attB site on the DNA from their complex | 0.01 | $hour^{-1}$
$k_{bp_e}$ | Binding rate of RNAP to transcribe excisionase mRNA | 100 | $nM^{-1}hour^{-1}$
$k_{up_e}$ | Unbinding rate of RNAP from the excisionase DNA | 1 | $hour^{-1}$
$k_{tx_e}$ | Transcription rate of excisionase expressing mRNA | 0.292 | $hour^{-1}$
$k_{br_e}$ | Binding rate of ribosome to the excisionase mRNA | 100 | $nM^{-1}hour^{-1}$
$a_{e_1}$ | Binding rate of excisionase to integrase bound attL-attR site on the DNA | 2 | $nM^{-n_e}hour^{-1}$
$d_{e_1}$ | Unbinding rate of excisionase from integrase bound attL-attR site on the DNA | 0.01 | $hour^{-1}$
$a_{s_1}$ | Binding rate of integrase to excisionase | 0.02 | $nM^{-1}hour^{-1}$
$d_{s_1}$ | Unbinding rate of integrase from excisionase | 1 | $hour^{-1}$
$a_{e_2}$ | Binding rate of integrase-excisionase complex to attL-attR site on the DNA| 1 | $nM^{-n_e}hour^{-1}$
$d_{e_2}$ | Unbinding rate of integrase-excisionase complex from attL-attR site on the DNA| 0.02 | $hour^{-1}$
$a_{s_2}$ | Binding rate of excisionase to integrase bound attP-attB site on the DNA | 0.02 | $nM^{-n_e}hour^{-1}$
$d_{s_2}$ | Unbinding rate of excisionase from integrase bound attP-attB site on the DNA | 0.05 | $hour^{-1}$
$a_{r_1}$ | Unbinding rate of integrase, excisionase, and attP-attB site on the DNA from their complex | 0.02 | $hour^{-1}$
$d_{r_1}$ | Binding rate of integrase, excisionase, and attP-attB site on the DNA to form a complex| 0.01 | $nM^{-(n_e + n_i)}hour^{-1}$
$a_{r_2}$ | Binding rate of integrase-excisionase complex to attP-attB site on the DNA| 0.02 | $nM^{-n_e}hour^{-1}$
$d_{r_2}$ | Unbinding rate of integrase-excisionase complex and attP-attB site on the DNA | 0.01 | $hour^{-1}$

# Fluorescent protein calibration parameters:

| Measurement | Slope  | Offset   |
|-------------|--------|----------|
| CFP         | 12796.23 | -6248.64 |
| mScarlet    | 9886.58  | 166.59   |
| YFP         | 44451.55 | 294      |

