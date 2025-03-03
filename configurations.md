### **3. Tax Account, Sales/Purchase Tax, and Item Tax Template Configuration**

- Tax Templates are automatically generated during the E Invoicing Setup:  
  - *EFRIS Sales Tax* - Sales Taxes & Charges template. Will be defaulted during sales  
  - *EFRIS Purchase Tax* - Purchase Taxes & Charges template. Will be defaulted during Purchases.  
  - *EFRIS Standard Rated (18%)* - Item Tax Template for Standard-rated goods.  
  - *EFRIS Zero Rated (0%)* - Item Tax Template for Zero-rated goods.  
  - *EFRIS Exempt (-)* - Item Tax Template for Exempt goods.  
- Each item tax template is mapped to specific **EFRIS** Commodity Codes.  
- During Item Creation, the Item Tax Template is auto-selected based on **EFRIS** Commodity Code.  
- If a company already has appropriate Tax Templates, they can be manually configured for use.  
