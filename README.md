# Super Store Sales Dashboard 📊

![Dashboard Preview](Super_Store_Data_Dashboard.png)

An interactive Excel dashboard providing comprehensive sales analytics for a retail superstore. This project demonstrates advanced Excel skills including data modeling, pivot tables, dynamic visualizations, and business intelligence reporting.

## 🎯 Project Overview

This dashboard transforms raw sales data into actionable business insights through interactive visualizations and KPI tracking. It enables stakeholders to monitor performance across multiple dimensions including geography, time, products, and customer segments.

## 📈 Key Features

### **Executive KPIs**
- **Total Customers:** 793
- **Quantity Sold:** 37,873 units
- **Average Processing Days:** 3 days
- **Total Sales:** $2,297,201
- **Total Profit:** $286,397
- **Profit Margin:** 12%
- **Cost of Goods Sold:** $2,007,578
- **Total Orders:** 9,994

### **Interactive Filters**
- ✅ Year selector (2014-2017)
- ✅ Quarter filter (Q1-Q4)
- ✅ Month selector
- ✅ Shipping status (On-Time vs Delayed)
- ✅ Customer segment (Consumer, Corporate, Home Office)
- ✅ Region filter (Central, East, South, West)
- ✅ Category selection (Furniture, Office Supplies, Technology)
- ✅ State-level filtering (All 50 states available)

### **Visualizations Included**

1. **Geographic Analysis**
   - Interactive US map showing sales by state
   - California leading with $457,687.63 in sales
   - State-by-state performance breakdown

2. **Regional Performance**
   - Bar chart comparing sales and profit by region
   - West region: $725,458 sales
   - East region: $678,781 sales
   - Central region: $501,240 sales
   - South region: $391,722 sales

3. **Customer Segmentation**
   - Pie chart showing distribution:
     - Consumer: 52%
     - Corporate: 31%
     - Home Office: 17%

4. **Trend Analysis**
   - 4-year sales and profit trend line (2014-2017)
   - Quarterly performance tracking
   - Peak sales in Q4 2017

5. **Product Performance**
   - Top 5 products by sub-category:
     - Phones: Leading category
     - Chairs: Strong performer
     - Storage: Consistent sales
     - Tables: Good margins
     - Binders: High volume

6. **Profitability Analysis**
   - Discount vs Profit scatter plot by category
   - Category-wise profitability breakdown
   - Loss leaders identification (Tables showing negative profit)

7. **Top Performers**
   - Best customer: Sean Miller
   - Top category: Technology
   - Best product: Phones
   - Leading region: West
   - Top city: New York City

## 🛠️ Technical Implementation

### **Advanced Data Engineering**

**Star Schema Design:**
```
                    ┌─────────────┐
                    │    TIME     │
                    │  1,237 dates│
                    └──────┬──────┘
                           │
    ┌─────────────┐   ┌───┴────────┐   ┌──────────────┐
    │  CUSTOMERS  │──│   ORDERS   │──│ GEOGRAPHICAL │
    │  793 unique │   │ 9,994 rows │   │ 631 locations│
    └─────────────┘   └───┬────────┘   └──────────────┘
                           │
                    ┌──────┴──────┐
                    │  PRODUCTS   │
                    │ 1,862 items │
                    └─────────────┘
```

**Calculated Metrics Engineered:**
- `Net Sales` = Sales - Discount Amount
- `COGS` (Cost of Goods Sold) = calculated from costs
- `Processing Duration` = Ship Date - Order Date (in days)
- `Cost Per Unit` = COGS / Quantity
- `Gross Margin` = (Sales - COGS) / Sales
- `Profit per Unit` = Profit / Quantity
- `Shipping Status` = On-Time vs Late classification
- `Discount Amount` = Sales × Discount %

### **Excel Techniques Used**
- ✅ Pivot Tables for data aggregation
- ✅ Pivot Charts for dynamic visualizations
- ✅ Slicers for interactive filtering
- ✅ Data Model with relationships
- ✅ DAX formulas for calculated measures
- ✅ Conditional formatting
- ✅ Advanced charting (Maps, combos, scatter plots)
- ✅ Dashboard design and layout
- ✅ Professional color scheme and branding

### **Data Architecture (Star Schema)**
This project implements **enterprise-level data modeling** with a star schema design:

**Fact Table:**
- **Orders** (9,994 transactions) - Central fact table with all transactions

**Dimension Tables:**
- **Customers** (793 records) - Customer demographics and segments
- **Products** (1,862 products) - Product hierarchy with categories and sub-categories
- **Geographical** (631 locations) - 530 cities across 49 states and 4 regions
- **Time** (1,237 dates) - Date dimension from 2014-2017

**Analysis Sheets:**
- **Dashboard** - Interactive executive visualization
- **Report Page** - Detailed analytical reports
- **Data Model** - Relationship diagram
- **Pivot Tables** - Multiple pivot analysis tables

## 📊 Key Business Insights

### **Revenue Analysis**
- Total revenue of **$2.3M** with **12% profit margin**
- Technology category drives highest revenue
- West region outperforms all others ($725K sales)

### **Customer Behavior**
- Consumer segment represents over **half of all sales** (52%)
- Corporate clients provide steady revenue (31%)
- Home office segment shows growth potential (17%)

### **Geographic Patterns**
- **California** is the top-performing state
- East region shows strong profit margins
- Central region has optimization opportunities

### **Product Insights**
- **Phones** are the best-selling product
- **Tables** category requires pricing review (negative profits)
- Technology products have highest margins

### **Operational Metrics**
- Average **3-day processing time** shows efficiency
- **9,994 orders** from **793 customers** = high repeat purchase rate
- On-time shipping performance tracked

## 🎯 Dashboard Use Cases

### **For Executives**
- Quick overview of business health
- KPI monitoring at a glance
- Strategic decision support

### **For Sales Teams**
- Regional performance tracking
- Customer segment insights
- Product category analysis

### **For Operations**
- Order processing metrics
- Shipping performance
- Inventory planning data

### **For Marketing**
- Customer segmentation data
- Geographic targeting insights
- Product promotion opportunities

## 📁 Files Included

```
superstore-sales-dashboard/
│
├── Super_Store_Data.xlsx              # Interactive Excel dashboard
├── Super_Store_Data_Dashboard.png     # Dashboard preview image
└── README.md                          # Project documentation
└── LICENSE                            # MIT License
```

## 💡 How to Use

1. **Download the Excel file** (`Super_Store_Data.xlsx`)
2. **Enable editing** if prompted by Excel
3. **Use the slicers** on the right panel to filter data:
   - Select year, quarter, or month
   - Choose customer segment
   - Filter by region or state
   - Select product category
4. **Explore visualizations** - All charts update automatically based on filters
5. **Navigate sheets** using the tabs at the bottom:
   - Dashboard: Main view
   - Report Page: Detailed reports
   - Data Model: Review data structure
   - Pivot Tables: Analysis tables
   - Data Tables: Source data

## 🔧 Requirements

- **Microsoft Excel 2016 or later** (recommended)
- **Excel 2013** with Power Pivot add-in (minimum)
- **Excel for Microsoft 365** (optimal experience)

### **Features Used**
- Pivot Tables and Pivot Charts
- Slicers and Timelines
- Data Model (Power Pivot)
- Map charts (requires Excel 2016+)
- Advanced charting

## 📊 Data Overview

### **Dataset Scope**
- **Transaction Period:** January 2014 - December 2017 (4 years)
- **Total Records:** 9,994 order line items
- **Unique Customers:** 793
- **Product Catalog:** 1,862 unique products
- **Geographic Coverage:** 530 cities across 49 states

### **Data Granularity**
- **Temporal:** Daily transactions with year, quarter, month, day breakdowns
- **Geographic:** State → City → Postal Code hierarchy
- **Product:** Category → Sub-Category → Product hierarchy
- **Customer:** Segment-level classification (Consumer, Corporate, Home Office)

### **Product Categories**
- **Office Supplies** (1,083 products): Paper, Binders, Art, Labels, etc.
- **Technology** (404 products): Phones, Copiers, Machines, Accessories
- **Furniture** (375 products): Chairs, Tables, Furnishings, Bookcases

### **Customer Segments**
- **Consumer**: 409 customers (51.6%) - Individual buyers
- **Corporate**: 236 customers (29.8%) - Business accounts
- **Home Office**: 148 customers (18.7%) - Small business/remote workers

### **Financial Metrics**
- **Total Revenue:** $2,297,200.86
- **Total Profit:** $286,397.02
- **Overall Profit Margin:** 12.5%
- **Total Units Sold:** 37,873
- **Average Order Value:** $229.86
- **Average Profit per Order:** $28.66

### **Operational Metrics**
- **Average Processing Time:** 3 days
- **Date Range:** 2014-2017 (4 complete years)
- **Geographic Regions:** Central, East, South, West

## 🎨 Design Features

- **Professional color scheme:** Black, gold, and gray palette
- **Clean layout:** Organized for easy scanning
- **Icon integration:** Visual KPI indicators
- **Responsive filters:** All connected for seamless interaction
- **Data labels:** Clear value annotations
- **Branded header:** Professional title and logo area

## 💼 Business Value

This dashboard enables:
- ✅ **Real-time decision making** through interactive filters
- ✅ **Performance monitoring** across all business dimensions
- ✅ **Trend identification** for forecasting and planning
- ✅ **Problem detection** (e.g., unprofitable product lines)
- ✅ **Opportunity discovery** (e.g., high-performing regions)
- ✅ **Stakeholder communication** through clear visualizations

## 🚀 Skills Demonstrated

### **Data Engineering**
- ✅ Star schema design and implementation
- ✅ Dimensional modeling (fact and dimension tables)
- ✅ Data normalization and relationships
- ✅ Calculated field engineering
- ✅ Data integrity and validation

### **Technical Skills**
- ✅ Advanced Excel proficiency
- ✅ Data modeling with Power Pivot
- ✅ Pivot table mastery
- ✅ Dynamic visualization creation
- ✅ Dashboard design and UX
- ✅ DAX formula writing
- ✅ Relationship management

### **Business Intelligence**
- ✅ KPI identification and tracking
- ✅ Sales analytics
- ✅ Geographic analysis
- ✅ Customer segmentation
- ✅ Profitability analysis
- ✅ Executive reporting
- ✅ Interactive filtering and slicing

### **Design Skills**
- Information architecture
- Visual hierarchy
- Color theory application
- User interface design
- Professional presentation

## 📈 Potential Enhancements

### **Future Improvements**
- [ ] Add year-over-year comparison metrics
- [ ] Include customer lifetime value calculations
- [ ] Integrate inventory turnover analysis
- [ ] Add sales forecasting models
- [ ] Create drill-down capabilities for detailed analysis
- [ ] Include market basket analysis
- [ ] Add customer retention metrics
- [ ] Implement ABC analysis for products

## 🎓 Learning Outcomes

This project demonstrates proficiency in:
- Building executive dashboards
- Creating interactive reports
- Data visualization best practices
- Business metrics and KPIs
- Excel power user techniques
- Professional presentation design

## 👤 Author

**Miracle Nmegwa**

- GitHub: [@miracle-nmegwa](https://github.com/miracle-nmegwa)
- LinkedIn: [Miracle Nmegwa](https://linkedin.com/in/miracle-nmegwa)
- Email: nmegwamiracle@gmail.com

## 📄 License

This project is available under the MIT License - see the LICENSE file for details.

## 🙏 Acknowledgments

- Dashboard design inspired by modern BI best practices
- Data modeling techniques from Microsoft Excel training
- Color scheme following professional dashboard standards

---

⭐ **If you find this dashboard useful, please give it a star!**

## 📧 Questions or Feedback?

Feel free to open an issue or reach out directly. I'm always happy to discuss Excel dashboard design and data visualization!

---

**Built with:** 💪 Excel | 📊 Pivot Tables | 🎨 Professional Design | 📈 Business Intelligence
