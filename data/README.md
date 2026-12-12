# Data

The notebook uses the module's course dataset, `Oil Data.xlsx` (December 1994 to June 2024). It is **not included** in this repository because it contains licensed market data.

To run the notebook, put the file in the repository root as `Oil Data.xlsx`. It is listed in `.gitignore`, so it won't be committed by accident.

## What the notebook reads

| Sheet | Columns used | Used for |
|---|---|---|
| `Industry_M` (monthly) | `Date`, `CL1`, `CL2`, `Inventories` | Main model: spread and inventory growth |
| `Macro_M` (monthly) | `Date`, `IndustrialProduction Index` | Screening industrial production growth as a candidate predictor |
| `Industry_W` (weekly) | `Date`, `Weekly change in Crude Stock` | Checking whether the inventory series includes the Strategic Petroleum Reserve, and the commercial stocks robustness check |
| `Industry_D` (daily) | `Date`, `CL1`, `CL2` | Splitting each month's spread change around contract expiry |

- **CL1 / CL2:** front-month and second-month WTI crude oil futures prices ($/bbl).
- **Inventories:** monthly US crude oil inventories (thousand barrels), including the Strategic Petroleum Reserve.

Equivalent public sources: WTI futures prices from CME, and inventory data from the U.S. Energy Information Administration ([Petroleum Supply Monthly](https://www.eia.gov/petroleum/supply/monthly/) and the [Weekly Petroleum Status Report](https://www.eia.gov/petroleum/supply/weekly/)).
