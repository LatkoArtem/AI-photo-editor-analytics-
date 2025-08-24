# AI Photo Editor Analytics   

Analytical project for an AI photo editing app (photo retouching, avatar generation, stylization, animation, etc.).  
Data is stored in **BigQuery**, interactive dashboards are built in **Looker Studio**.  

---

**Team Members:**  
- [Artem Latko](https://github.com/LatkoArtem)
- [Nazar Latko](https://github.com/LatkoNazar)
- [Iryna Nalyvaiko](https://www.linkedin.com/in/iryna-nalyvaiko-8a4b2b30b)

---

## Dashboards (Looker Studio)  

You can view interactive analytical dashboards at the following links: 
- [AI Photo Editor Analytics Dashboard](https://lookerstudio.google.com/u/0/reporting/3c864f11-4846-4d09-97fe-b1b1aad36b20/page/kQ8UF)

## Project Structure  

### 1. A/B Tests (Tab 1)  
**Tasks:**  
- Visualize A/B tests in the dashboard  
- Add all possible metrics (conversion, clicks, DAU, etc.)  
- Calculate statistical significance of results  
- Build trend charts  
- Provide conclusions on the effectiveness of experiments  

### 2. Marketing Analytics (Tab 2)  
**Tasks:**  
- Visualize marketing data in the dashboard  
- Calculate campaign profitability (**ROAS, CPA**)  
- Build funnel: spend → conversions → revenue  
- Highlight the most effective channels  

### 3. Product Analytics (Tab 3)  
**Tasks:**  
- Build core product metrics:  
  - **DAU / WAU / MAU**  
  - **Retention 1/3/7/30**  
  - **Churn Rate**  
- Perform cohort analysis  
- Build trend charts for engagement  

### 4. Billing Analytics (Extra Tab)  
**Tasks:**  
- Analyze transactions: revenue, refunds, payment methods  
- Calculate:  
  - **Net Revenue**  
  - **Refund Rate**  
  - **LTV**  
- Build payment funnel  

---

## Data Sources  

### Marketing — `ai_photo_marketing_spend`  
Advertising spend data from ad platforms.  
- **date** — reporting date  
- **campaign_name** — campaign name  
- **channel_id** — marketing channel  
- **spend** — total budget spent  
- **clicks** — ad clicks  
- **impressions** — ad impressions  

**Keys:** `channel_id`, `campaign_id`  

---

### A/B Tests  
- **`ai_photo_dim_tests`** — test metadata (hypotheses, metrics, variants)  
- **`ai_photo_fact_user_tests_tiny`** — user assignments (who saw which variant)  

**Keys:**  
- `test_id`, `variant_id` ↔ test metadata  
- `user_id` ↔ product/billing activity  

---

### Product Analytics — `ai_photo_product_logins`  
User logins and session starts for DAU, retention, funnels.  
- **user_id**  
- **session_id**  
- **event_time**  
- **event_type** (`session_start` | `login`)  
- **platform, country, campaign_id**  

**Keys:** `user_id`, `campaign_id`  

---

### Billing — `ai_photo_billing_transactions`  
User transactions table.  
- **transaction_id**  
- **user_id**  
- **transaction_time**  
- **provider_id** (Apple / Google / Stripe / PayPal)  
- **amount_gross**, **currency**  
- **status** (`success | refund | chargeback`)  
- **is_refund, is_chargeback**  
- **parent_transaction_id** — link to original payment (for refunds/chargebacks)  

**Keys:**  
- `user_id` ↔ A/B, product, marketing  
- `campaign_id` ↔ marketing spend  
- `parent_transaction_id` ↔ `transaction_id` (self-join)  

---

## Tools  
- **BigQuery** — data storage and processing  
- **SQL** — queries, joins, aggregations  
- **Looker Studio** — dashboards and visualization  

---

## Outcomes  
The project provides a complete analytical overview of the product:  
- evaluates A/B test performance,  
- analyzes marketing ROI,  
- tracks product engagement metrics,  
- monitors billing and revenue streams.  

---

📌 **Note:** Datasets are hosted in BigQuery and are available only to participants of the educational project.
