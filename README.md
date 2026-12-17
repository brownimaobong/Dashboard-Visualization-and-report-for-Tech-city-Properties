# Tech Properties: August 2023 Sales Performance Analysis

Analysis of August 2023 leads and paid sales for Tech Properties, a company selling land and property in Nigeria.

## Problem Statement

The company was concerned about a decline in property and land sales in August 2023. The dataset records no sales for June or July, so it cannot confirm a decline.

## Objectives

Assess how each of these relates to the conversion rate (paid sales ÷ leads):

- Date (week of the month)
- Location
- Product type
- Client gender
- Property inspection

## Data and Tools

- **Source:** `sales_dataset.xlsx`, 1–31 August 2023
- **Tools:** Microsoft Excel and Power Query

### Data Preparation

- Added the missing sales status and week-of-month columns.
- Removed the client phone number column, which was incorrect and not needed.
- Standardised "PH" to "Port Harcourt" in the state column.

## Key Results

**Overall:** 225 leads, 100 paid sales, 44.44% conversion.

| Factor | Group | Leads | Paid sales | Conversion |
|---|---|---|---|---|
| Inspection | Attended | 171 | 94 | 54.97% |
| | Did not attend | 54 | 6 | 11.11% |
| Gender | Male | 101 | 73 | 72.28% |
| | Female | 124 | 27 | 21.77% |
| State | Lagos | 132 | 67 | 50.76% |
| | Port Harcourt | 93 | 33 | 35.48% |
| Product | Residential | 99 | 64 | 64.65% |
| | Commercial | 104 | 36 | 34.62% |
| | Industrial | 22 | 0 | 0.00% |

| Salesperson | Leads | Paid sales | Conversion |
|---|---|---|---|
| Ngozi | 21 | 15 | 71.4% |
| Funmi | 49 | 28 | 57.1% |
| Chukwudi | 43 | 18 | 41.9% |
| Chioma | 48 | 20 | 41.7% |
| Olumide | 42 | 14 | 33.3% |
| Ahmed | 22 | 5 | 22.7% |

| Week | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| Conversion | 51.7% | 43.4% | 46.2% | 43.2% | 40.4% |

## Recommendations

1. Confirm whether the June and July data is complete.
2. Generate more qualified leads.
3. Encourage more clients to attend inspections.
4. Research why female clients convert less often.
5. Study what works in Lagos and test it in Port Harcourt.
6. Keep the focus on residential property, and review the commercial and industrial offers.
7. Coach lower-converting salespeople and share top performers' methods.

## Limitations

- No usable comparison with June or July.
- No price data, so revenue was assumed to be one unit per paid sale.
- No information on marketing campaigns, competitors or economic conditions.
- The results show associations, not proof of cause. For example, clients already keen to buy may be more likely to attend inspections.
