# Creating the power_genome_settings.yaml

## 1. model_regions and region_aggregations
- [The PowerGenome wiki page](https://github.com/PowerGenome/PowerGenome/wiki/Creating-Model-Regions) does not list the options for model_regions, which (as of 24.11.03) are:
```python
['CN_AB', 'CN_BC', 'CN_MB', 'CN_NB', 'CN_NF', 'CN_NL', 'CN_NS', 'CN_ON', 'CN_PE', 'CN_PQ', 'CN_SK',
'ERC_FRNT', 'ERC_GWAY', 'ERC_PHDL', 'ERC_REST', 'ERC_WEST', 'FRCC', 'MIS_AMSO', 'MIS_AR',
'MIS_D_MS', 'MIS_IA', 'MIS_IL', 'MIS_INKY', 'MIS_LA', 'MIS_LMI', 'MIS_MAPP', 'MIS_MIDA', 'MIS_MNWI',
'MIS_MO', 'MIS_WOTA', 'MIS_WUMS', 'NENGREST', 'NENG_CT', 'NENG_ME', 'NY_Z_A', 'NY_Z_B', 'NY_Z_C&E',
'NY_Z_D', 'NY_Z_F', 'NY_Z_G-I', 'NY_Z_J', 'NY_Z_K', 'PJM_AP', 'PJM_ATSI', 'PJM_COMD', 'PJM_Dom',
'PJM_EMAC', 'PJM_PENE', 'PJM_SMAC', 'PJM_WMAC', 'PJM_West', 'SPP_KIAM', 'SPP_N', 'SPP_NEBR',
'SPP_SPS', 'SPP_WAUE', 'SPP_WEST', 'S_C_KY', 'S_C_TVA', 'S_D_AECI', 'S_SOU', 'S_VACA', 'WECC_AZ',
'WECC_CO', 'WECC_ID', 'WECC_IID', 'WECC_MT', 'WECC_NM', 'WECC_NNV', 'WECC_PNW', 'WECC_SCE',
'WECC_SNV', 'WECC_UT', 'WECC_WY', 'WEC_BANC', 'WEC_CALN', 'WEC_LADW', 'WEC_SDGE']
```
It's not clear from the documentation if `region_aggregations` are required and what purpose they serve.