# DLMF4-WFPMWV

Research notebooks for **Short-term forecasting of 3D wind fields based on multilevel water vapor and deep learning**.

## Forecasting setup

The experiments use hourly ERA5 fields from 2019 to 2023. The fusion model uses specific humidity and its temporal, latitudinal and longitudinal derivatives at seven pressure levels, together with surface evaporation and precipitation. Each lead-time model maps six hourly input fields to one wind field. The main comparison covers 1–6 h, and the extended evaluation covers 3–24 h at 3-h intervals.

## Notebook guide

The ANN notebooks cover the baseline and predictor experiments. The wind-field notebooks cover UNet, Transformer, CNN–Transformer and fusion configurations. File names identify the lead time and experiment.

| Figure | Notebook |
| --- | --- |
| 2 | [论文思路-导风折线图-new.ipynb](%E8%AE%BA%E6%96%87%E6%80%9D%E8%B7%AF-%E5%AF%BC%E9%A3%8E%E6%8A%98%E7%BA%BF%E5%9B%BE-new.ipynb) |
| 3 | [论文结果-马赛克图.ipynb](%E8%AE%BA%E6%96%87%E7%BB%93%E6%9E%9C-%E9%A9%AC%E8%B5%9B%E5%85%8B%E5%9B%BE.ipynb) |
| 5 | [导风论文-rmspe图.ipynb](%E5%AF%BC%E9%A3%8E%E8%AE%BA%E6%96%87-rmspe%E5%9B%BE.ipynb) |
| 6 | [论文思路-导风折线图-晴雨天.ipynb](%E8%AE%BA%E6%96%87%E6%80%9D%E8%B7%AF-%E5%AF%BC%E9%A3%8E%E6%8A%98%E7%BA%BF%E5%9B%BE-%E6%99%B4%E9%9B%A8%E5%A4%A9.ipynb) |
| 7, 8 | [水汽导风-预报时效图.ipynb](%E6%B0%B4%E6%B1%BD%E5%AF%BC%E9%A3%8E-%E9%A2%84%E6%8A%A5%E6%97%B6%E6%95%88%E5%9B%BE.ipynb) |
| 9, 10 | [导风站点重要性.ipynb](%E5%AF%BC%E9%A3%8E%E7%AB%99%E7%82%B9%E9%87%8D%E8%A6%81%E6%80%A7.ipynb) |
| 11 | [导风指标柱状图.ipynb](%E5%AF%BC%E9%A3%8E%E6%8C%87%E6%A0%87%E6%9F%B1%E7%8A%B6%E5%9B%BE.ipynb) |
| S5 | [水汽导风-EP对比.ipynb](%E6%B0%B4%E6%B1%BD%E5%AF%BC%E9%A3%8E-EP%E5%AF%B9%E6%AF%94.ipynb) |

## Plotting from saved results

Use the plotting notebooks independently of the training workflows. Some plots use metric arrays recorded from the experimental notebooks. Others require saved reference and prediction fields. Set EMS_RESULT_DIR to the folder containing the saved NetCDF files. The plotting notebooks use the existing Auto_paint_self utilities where indicated.

## Units and metrics

U and V are in m s⁻¹. W is pressure-coordinate vertical velocity in Pa s⁻¹, with negative values indicating ascent. Historical outputs stored as −0.1 times the native W field require a single multiplication by −10 before plotting signed values. Native ERA5 W fields require no conversion. Figure-specific display factors are identified in the captions.

NRMSE is RMSE divided by the range of the corresponding reference values. In the gridded evaluation, normalization precedes spatial averaging.

## Data and software

The experiments use ERA5 pressure-level and single-level data from the Copernicus Climate Data Store. The original model workflows use Python, Jupyter Notebook and TensorFlow 2.10. Model weights and experimental data are not included in this release.
