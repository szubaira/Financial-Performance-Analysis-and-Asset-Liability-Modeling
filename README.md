## **Financial Performance Analysis and Asset-Liability Modeling for a Service-Based Startup**

### **Project Overview**
This project involved the development of a comprehensive financial tracking system to solve the problem of fragmented fiscal reporting for a growing service-based business. By utilizing a multi-layered transactional dataset covering the first quarter of 2021, I engineered a dynamic reporting model in Microsoft Excel that integrated individual business transactions into a formal Profit & Loss statement and a structured Balance Sheet. The modeling results provided a clear snapshot of the company’s liquidity, showing a net equity of $4,500 and a balanced debt-to-asset ratio following significant initial capital expenditures.

### **Business Understanding**
The primary stakeholders for this project are the business owners and potential creditors who require high-fidelity insights into the company’s operational efficiency and solvency. The core business problem was the lack of visibility into how individual service revenues were offset by high startup costs (equipment and vehicle acquisition). According to research by the Small Business Administration (SBA), approximately 20% of small businesses fail in their first year, often due to poor cash flow management and a failure to understand the relationship between assets and liabilities. This project addresses that risk by providing a standardized framework for monitoring fiscal health.

### **Data Understanding**
The analysis was performed using a proprietary dataset of business transactions recorded between **January 1, 2021, and March 31, 2021**. 
* **Data Scope:** The data captures three distinct streams: Revenue (Gardening Services), Operating Expenses (Salaries), and Capital Expenditures (Vehicle and Equipment purchases).
* **Timeframe:** Q1 2021.
* **Data Limitations:** The current dataset represents a limited three-month window, which may not account for seasonal fluctuations inherent in gardening services. Additionally, the data does not yet factor in asset depreciation or tax obligations, which are necessary for a long-term valuation.
* **Exploratory Insights:** Initial data review showed a significant increase in monthly revenue, growing from $1,500 in January to $4,000 in March, indicating strong market traction.

### **Modeling and Evaluation**
The project utilized **Double-Entry Accounting Logic** and **Relational Data Modeling** within Excel to ensure data integrity across three functional sheets:
* **The Transactional Model:** A categorized ledger that served as the "Single Source of Truth," using date-based filters to feed the subsequent statements.
* **The Profit & Loss (P&L) Model:** Aggregated monthly revenues and expenses to calculate Net Income.
* **The Balance Sheet Model:** A snapshot of fiscal position, categorizing items into Assets (Cash, Equipment, Vehicles) and Liabilities (Loans).
* **Evaluation Metrics:** The primary metric for success was the **"Balance Check" formula**, which verified that $\text{Assets} - \text{Liabilities} = \text{Owner's Equity}$. The model achieved a perfect variance of $0$, confirming the mathematical accuracy of the financial statements.

### **Conclusion**
The analysis reveals that while the business took on significant debt ($15,000 van loan) to begin operations, the rapid growth in service revenue ($7,500 total in Q1) has already established a positive retained earnings figure of $4,500. To solve the long-term business problem of debt management, I recommend implementing a "Debt Service Coverage Ratio" (DSCR) analysis in future reports to ensure that monthly service income comfortably covers loan interest.

**Future Steps:**
* **Forecasting Integration:** I plan to expand this project by adding a 12-month rolling forecast model to predict when the business will reach a debt-free status.
* **Automation:** I will implement Power Query to automate the import of bank statements directly into the Transactions page, reducing manual entry errors.
