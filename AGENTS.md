## Cursor Cloud specific instructions

### Codebase Overview

This is a **UiPath RPA (Robotic Process Automation)** educational repository. The core workflows (`.xaml` files) require **Windows + UiPath Studio Pro** and **cannot run on Linux**. However, the repository includes 4 standalone Python helper scripts under `Python x UiPath/` and `TensorFlow2 x CRNN x UiPath/` that can be developed and tested on Linux.

### What Can Run on Linux

| Component | Path | Dependencies | Runnable on Linux |
|---|---|---|---|
| Calculate Growth Rate | `Python x UiPath/Calculate Growth Rate/Calculate_Growth_Rate.py` | pandas, openpyxl | Yes |
| Pivot Table | `Python x UiPath/Pivot Table/Pivot_Table.py` | pandas, numpy, openpyxl | Yes |
| Reshape Data | `Python x UiPath/Reshape the Data/Reshape_Data.py` | pandas, openpyxl | Yes |
| CRNN Captcha | `TensorFlow2 x CRNN x UiPath/CRNN.py` | tensorflow, numpy | Partially (requires a pre-trained `.h5` model not included in repo) |
| UiPath Workflows (`.xaml`) | Various directories | UiPath Studio Pro (Windows only) | No |

### Important Caveats

- **pandas version**: The Python scripts were written for Python 3.6 era pandas. Use `pandas<3.0` (2.x) for compatibility. pandas 3.0+ raises `TypeError` on `fillna('--')` with float64 columns in `Calculate_Growth_Rate.py`.
- **No test suite, no linter, no build system**: This repository has no `requirements.txt`, no CI/CD, no automated tests, and no build pipeline. Validation is done by importing and running the Python functions with the included sample `.xlsx` data in each project's `Input/` directory.
- Each Python script exposes a single function (not a `__main__` entrypoint). Import and call directly, e.g.: `from Calculate_Growth_Rate import Growth_Rate`.
- Sample input data is in each project's `Input/SampleData.xlsx`; expected output examples are in `Output/`.

### Running the Python Scripts

```python
# Example: Calculate Growth Rate
import sys
sys.path.insert(0, 'Python x UiPath/Calculate Growth Rate')
from Calculate_Growth_Rate import Growth_Rate
Growth_Rate('Python x UiPath/Calculate Growth Rate/Input/SampleData.xlsx', 'NAME,PRODUCT', 'PRICE', '/tmp/output.xlsx')
```
