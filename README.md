# DELINQUENCY-REPORT-
SQL + EXCEL
I. Summary:
I developed a delinquency report to track overdue loans (comparing 2022-2023, region, bank product, and customer income type), classifying them into loan categories as defined by the State Bank of Vietnam (SBV) through Circular No. 31/2025/CT-NHNN and classifying loans by bucket size based on DPD (Days Past Due) according to the internal ratings-based (IRB) regulations of the Basel II Accord. I also independently prepared specific provisions for the loan classification defined by the SBV under No. 86/2024/ND-CP and set aside provisions for general reserves. I also calculated risk-related indicators to monitor loans such as NPL (Non-Performing Loan), OD3+ Amount (total limit for loans in the bad debt category), total provisions (including specific and general provisions), and % Coverage Rate.

II. Detail:
My database is RISK_PORTFOLIO and has 2 tables:
- A FACT_LOAN_MANAGEMENT table contains monitoring information for loans (loan_account_number, disbursement_date, loan_amount, bucket, debt_group,...) after disbursement, and the data is updated to the database daily. 
- A DIM_CUSTOMER_PROFILE table contains basic information related to the loan application, such as the customer's basic information (customer_name, province, region, income_type, etc.) and data that is updated when the customer changes information on their loan application at the bank.

In this process while building the report, I will calculate by taking the sum outstanding principal at the end of each month for loans amount from 2022 to 2023 and will calculate basic information and indicators for the Portfolio to identify debt groups with high ENR (Ending Net Receivable) and increase provisions. This will provide early warning to relevant parties such as the debt collection department or business units to develop effective debt collection efforts. The basic indicators will reflect the overall credit quality of the portfolio.

III. Basic information and indicators:
- ENR (ending net receivable)
- B0 → B13+ : Debt group based on internal credit rating rules (according to the internal ratings-based (IRB) regulations of the Basel II Accord)
- Nhóm 1 - Nợ đủ tiêu chuẩn → Nhóm 5 - Nợ có khả năng mất vốn: The debt group is classified according to Circular No. 31/2025/CT-NHNN of the State Bank of Vietnam (SBV). 
- TLDP: Nhóm 2 - Nợ cần chú ý → TLDP: Nhóm 5 - Nợ có khả năng mất vốn: Specific provisions are to be made in accordance with Decree No. 86/2024/ND-CP of the State Bank of Vietnam (SBV).
- TLDP CHUNG:General provisioning levels according to No. 86/2024/ND-CP of the State Bank of Vietnam (SBV) (debt group 1 → 4).
- NPL (Non-performing loan)
- OD3+: Total ending net receivable for loans classification as non-performing loan (debt group 3 → 5)
- TỔNG TLDP: Total provision for specific debt (debt group 2 → 5)
- COVERAGE RATE: The ratio of bad debt coverage to credit risk provisions.
- 
SQL QUERY:
*Note: I have split the queries into separate SQL files for easier management when refreshing ExceL for tracking purposes in this report.

*Reference image in the project
<img width="3744" height="1747" alt="image" src="https://github.com/user-attachments/assets/1a8e3ccd-2f87-4b5f-a50f-754dd56a8b06" />
<img width="3831" height="2070" alt="image" src="https://github.com/user-attachments/assets/31b9520a-7ce9-46a5-af16-42226c92e200" />
