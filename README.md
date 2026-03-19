# First Purchase Experience: Retention and Economic Impact in Digital Marketplaces

This project investigates how a buyer's **first purchase experience** shapes their future behavior and financial outcomes in a digital marketplace environment.

Using an anonymized transactional dataset, the analysis combines behavioral modeling and economic analysis to answer a core business question: **does the way a customer first engages with a platform predict whether they will stay, return, and generate value?**

---

## Motivation

In marketplace businesses, acquiring a new buyer is costly — but the real value lies in what happens next. This project explores whether signals present at the moment of the first purchase (such as the presence of affiliates, co-creators, coupons, payment method, or product format) can predict:

- Whether the buyer will return within 30 days
- Whether a subscriber will continue their plan
- Whether the transaction generates net economic value or merely redistributes revenue through commissions

The goal is to move beyond descriptive metrics and model the **causal and economic structure** behind buyer engagement.

---

## Project Scope

The analysis is organized around two core questions:

1. **Retention:** Does the first purchase experience influence future behavior?
   - 30-day repurchase rate (transactional products)
   - Subscription continuation (recurring products)

2. **Economic value:** Do affiliates and co-creators generate incremental revenue — or do they primarily redistribute it through commissions?

---

## Dataset

The analysis was conducted on a proprietary anonymized dataset that cannot be shared publicly due to its size and confidentiality constraints.

To allow partial reproducibility, a sample of 2,000 rows is available as `purchases_sample.csv` in this repository. The full notebook was developed and validated on the complete dataset.

**Expected schema:**

| Column | Description |
|---|---|
| `buyer_id` | Unique buyer identifier |
| `purchase_date` | Date of the transaction |
| `product_format` | Format of the purchased product (e.g., course, subscription) |
| `niche` | Product category/niche |
| `country` | Buyer's country |
| `payment_method` | Payment method used |
| `gmv` | Gross merchandise value of the transaction |
| `commission_affiliate` | Affiliate commission amount |
| `commission_cocreator` | Co-creator commission amount |
| `has_coupon` | Whether a coupon was applied |
| `has_affiliate` | Whether an affiliate was involved |
| `has_cocreator` | Whether a co-creator was involved |

> Column names are illustrative — refer to the notebook for the exact schema used in the analysis.

---

## Repository Structure
```
├── purchase_data_analysis.ipynb    # Main analytical notebook (fully reproducible)
├── purchases_sample.csv            # Sample dataset (2,000 rows)
├── requirements.txt                # Python dependencies
├── README.md                       # Project documentation
└── retention_gmv_analysis.pdf      # Summary presentation slides
```

---

## Requirements

- **Python 3.11.9** (recommended)
- pip

---

## Environment Setup

### 1. Create and activate a virtual environment

Windows (PowerShell):
```
python -m venv .venv
.venv\Scripts\Activate.ps1
```

macOS/Linux:
```
python -m venv .venv
source .venv/bin/activate
```

### 2. Install dependencies
```
pip install -r requirements.txt
```

---

## How to Run

1. Ensure `purchases_sample.csv` (or the full dataset) is in the project root.
2. Open `purchase_data_analysis.ipynb`.
3. Run all cells sequentially (Kernel → Restart & Run All).

---

## Analytical Approach

### Data Preparation

- Date conversion and cleaning
- Identification of first subscriptions within recurring purchase sequences
- Construction of a buyer-level dataset with:
  - First purchase attributes (affiliate, co-creator, coupon, payment method, product format, niche, country, GMV)
  - Behavioral outcomes (`repurchase_30d`, `continued_sub`)

### Retention Modeling

- Logistic regression models, separated by business mechanism:
  - Transactional products → 30-day repurchase
  - Subscription products → plan continuation
- Results interpreted through average marginal effects (changes in probability)

### Economic Analysis (Standardized GMV)

- GMV and commissions are independently standardized (Z-score) to enable comparison across niches and formats
- OLS regression models control for niche, format, and country
- A proxy net GMV metric is constructed as:
```
creator_net_gmv_proxy = gmv - commission_affiliate - commission_cocreator
```

> Because GMV and commissions are independently standardized, this metric reflects **relative economic performance** rather than absolute monetary margin.

---

## Expected Outputs

Running the notebook produces:

- Buyer-level analytical datasets
- Retention model estimates and marginal effects
- OLS results for gross and net GMV (proxy)
- Interpretive tables connecting statistical findings to business decisions

---

## Important Notes

- All GMV metrics are standardized; results should be interpreted in relative terms (above/below average, in standard deviations).
- The dataset is anonymized; identifier collisions may exist and are handled through integrity checks in the analysis.