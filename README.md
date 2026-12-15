# atlantic-rn-workforce-dashboard

# How does PEI's nursing workforce compare with the rest of Atlantic Canada?

A two-page Power BI dashboard comparing registered nurse (RN) staffing, pay, hospital admissions, inflow and outflow in Prince Edward Island, Nova Scotia, New Brunswick, and Newfoundland and Labrador. It uses public data only.

![Page 1: workload and pay](images/page1.png)

![Page 2: RN supply, inflow and outflow](images/page2.png)

[View the full dashboard as a PDF](atlantic_rn_dashboard.pdf)

## Key findings

- **PEI lost its advantage in keeping RNs.** Outflow jumped from 6.2% in 2022 to 9.7% in 2023, catching up with Nova Scotia (9.5%) and New Brunswick (9.7%).
- **New registrations didn't make up for it.** PEI's inflow stayed near 10% from 2022 to 2024, while Nova Scotia's climbed to 16.9% and New Brunswick's to 13.0%.
- **PEI pays less than two of its neighbours.** Median RN income is about $4,000 to $5,000 lower than in New Brunswick and Newfoundland and Labrador.
- **PEI has the fewest hospital admissions per RN, but that doesn't prove a lighter workload.** PEI has about as many employed RNs per resident as Nova Scotia, but fewer hospital admissions per resident (73 per 1,000, compared with 82). The measure also omits much of the nursing work (see Limitations).
- **Few registered RNs in PEI are outside nursing.** Only 119 of 1,922 (6%) aren't employed in the profession.

| Province | Registered RNs | Employed in nursing | Not employed in nursing | Admissions per employed RN | Median RN income |
|---|---|---|---|---|---|
| New Brunswick | 8,275 | 7,511 | 9.2% | 9.6 | $87K |
| Nova Scotia | 11,574 | 10,801 | 6.7% | 8.3 | $81K |
| Newfoundland and Labrador | 6,315 | 6,208 | 1.7% | 7.6 | $86K |
| **Prince Edward Island** | **1,922** | **1,803** | **6.2%** | **7.3** | **$82K** |

*RN counts and income are for 2024. Admissions are for fiscal 2024-25.*

## What this suggests for PEI

1. **Find out why more RNs stopped renewing.** Exit data would show how many retired, moved to another province or left nursing. Each needs a different response.
2. **Measure workload with internal data before using it in pay decisions.** Nursing hours per patient day would be a much better measure than admissions.
3. **Don't count on re-engagement alone.** Even if all 119 RNs outside nursing returned, the workforce would grow by only about 7%.

## Method

| Measure | How it's calculated |
|---|---|
| Not employed in nursing | (Registered RNs - employed RNs) / registered RNs |
| Admissions per RN | Annual hospital admissions / RNs employed in nursing |
| Wage per admission | Median RN income / admissions per RN |
| Rent-adjusted wage per admission | (Median RN income - 12 months of average rent) / admissions per RN |

**Inflow** counts RNs who registered in a province where they weren't registered the year before. **Outflow** counts RNs who didn't renew in that province the following year. Outflow includes moves to other provinces, so it doesn't always mean leaving nursing.

The two rates are offset by a year: 2023 outflow describes RNs who were gone by 2024, so it lines up with 2024 inflow. Paired that way, PEI's inflow exceeded its outflow by about 3.6 percentage points going into 2023, but only 0.6 going into 2024.

Wage per admission is a comparison index, not what nurses earn per patient. PEI ranks second on it, with or without the rent adjustment. Because pay varies far less than admissions per RN, the index mostly reflects admissions.

**Tools:** Power BI, Excel, and Power Query
## Limitations

- **Admissions are an imperfect measure of workload.** They leave out emergency, outpatient, community and long-term care, and don't reflect how sick patients are or how long they stay.
- **The RN count covers every workplace, not just hospitals.** New Brunswick (62.7%) and Newfoundland and Labrador (60%) report the share working in hospitals, but PEI and Nova Scotia don't. PEI would still rank below Newfoundland and Labrador unless its hospital share were under about 58%.
- **Some flow data is missing.** There is no 2024 outflow for any province, no 2023 outflow for Newfoundland and Labrador, and no 2024 inflow for Newfoundland and Labrador.
- **The time periods don't match exactly.** RN counts and income are for calendar 2024, admissions are for fiscal 2024-25, and rent is for 2025.
- **PEI's numbers are small.** Its income figure comes from a survey with few PEI nurses in it, and one percentage point of inflow or outflow is only about 19 RNs.

## Data sources

- **Admissions:** Canadian Institute for Health Information (CIHI), [Hospital stays in Canada, 2024-2025](https://www.cihi.ca/en/hospital-stays-in-canada-2024-2025)
- **RN supply, workforce, inflow and outflow:** CIHI, Health Workforce in Canada, 2024
- **RN definitions:** CIHI, [Nursing in Canada, 2023: Methodology Notes](https://www.cihi.ca/sites/default/files/document/nursing-in-canada-2023-meth-notes-en.pdf)
- **Median RN income:** Statistics Canada, Labour Force Survey
- **Average rent:** Canada Mortgage and Housing Corporation, 2025

This is a personal project. It isn't affiliated with or endorsed by any of these organizations or any health authority. The calculations and conclusions are my own.
