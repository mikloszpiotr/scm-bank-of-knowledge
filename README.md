# 50 Supply Chain KPIs

A structured reference list of 50 Supply Chain KPIs that can be used in analytics projects, dashboards, business reviews, and portfolio repositories.  
This README groups KPIs by category and provides a definition, formula logic, and business meaning for each.

---

## 1. Service Level & Customer Fulfillment KPIs

### 1. On-Time Delivery (OTD)
- Definition: Percentage of orders delivered on or before the promised date.  
- Formula: (On-time deliveries / Total deliveries) × 100  
- Why it matters: Measures delivery reliability and customer service quality.

### 2. In-Full Delivery (IF)
- Definition: Percentage of deliveries shipped with complete quantities requested by the customer.  
- Formula: (Orders delivered in full / Total orders) × 100  
- Why it matters: Shows how well supply meets customer demand without shortages.

### 3. OTIF (On-Time In-Full)
- Definition: Percentage of orders delivered both on time and in full.  
- Formula: (Orders delivered on time and in full / Total orders) × 100  
- Why it matters: One of the most important end-to-end service KPIs.

### 4. Order Fill Rate
- Definition: Percentage of customer demand fulfilled immediately from available stock.  
- Formula: (Units shipped immediately / Units ordered) × 100  
- Why it matters: Reflects product availability and service responsiveness.

### 5. Perfect Order Rate
- Definition: Percentage of orders delivered without any issue: on time, in full, damage-free, and with correct documentation.  
- Formula: (Perfect orders / Total orders) × 100  
- Why it matters: Captures end-to-end execution quality.

### 6. Backorder Rate
- Definition: Percentage of order lines or units that could not be fulfilled on the requested date.  
- Formula: (Backordered units or lines / Total ordered units or lines) × 100  
- Why it matters: Highlights stock shortages and planning issues.

### 7. Stockout Rate
- Definition: Frequency at which inventory is unavailable when needed.  
- Formula: (Stockout events / Total demand events) × 100  
- Why it matters: Measures product unavailability and lost sales risk.

### 8. Case Fill Rate
- Definition: Percentage of cases shipped compared with cases ordered.  
- Formula: (Cases shipped / Cases ordered) × 100  
- Why it matters: Common KPI in FMCG and warehouse distribution.

### 9. Customer Order Cycle Time
- Definition: Average time from customer order placement to delivery.  
- Formula: Delivery date - Order date  
- Why it matters: Measures speed of customer fulfillment.

### 10. Returns Rate
- Definition: Percentage of shipped orders or units returned by customers.  
- Formula: (Returned units or orders / Delivered units or orders) × 100  
- Why it matters: Indicates quality, fulfillment, or product fit issues.

---

## 2. Inventory KPIs

### 11. Inventory Turnover
- Definition: Number of times inventory is sold or used over a period.  
- Formula: Cost of Goods Sold / Average Inventory  
- Why it matters: Measures inventory efficiency and working capital use.

### 12. Days Inventory Outstanding (DIO)
- Definition: Average number of days inventory stays in stock before being sold or used.  
- Formula: (Average Inventory / Cost of Goods Sold) × Number of days  
- Why it matters: Shows how long cash is tied up in inventory.

### 13. Inventory Accuracy
- Definition: Degree to which system inventory matches physical inventory.  
- Formula: (Correct inventory records / Total inventory records checked) × 100  
- Why it matters: Critical for planning, fulfillment, and warehouse control.

### 14. Cycle Count Accuracy
- Definition: Accuracy observed during regular cycle count checks.  
- Formula: (Accurate counted items / Total counted items) × 100  
- Why it matters: Helps maintain high inventory record reliability.

### 15. Safety Stock Coverage
- Definition: Number of days or periods that safety stock can cover expected demand.  
- Formula: Safety stock / Average demand per day  
- Why it matters: Shows buffer protection against variability.

### 16. Inventory Days of Supply
- Definition: Number of days current inventory can support forecast demand.  
- Formula: Current inventory / Average daily demand  
- Why it matters: Useful for replenishment and short-term planning.

### 17. Slow-Moving Inventory Rate
- Definition: Percentage of inventory that moves below an expected threshold.  
- Formula: (Slow-moving inventory value / Total inventory value) × 100  
- Why it matters: Identifies inefficient stock holding.

### 18. Obsolete Inventory Rate
- Definition: Percentage of inventory that can no longer be sold or used.  
- Formula: (Obsolete inventory value / Total inventory value) × 100  
- Why it matters: Highlights waste and write-off exposure.

### 19. Inventory Carrying Cost
- Definition: Total cost of holding inventory over a period.  
- Formula: Storage + Capital + Insurance + Obsolescence + Handling costs  
- Why it matters: Makes inventory trade-offs visible in financial terms.

### 20. Forecast Bias
- Definition: Systematic tendency of forecast to be consistently above or below actual demand.  
- Formula: (Forecast - Actual) aggregated over time  
- Why it matters: Detects directional error in demand planning.

---

## 3. Forecasting & Planning KPIs

### 21. Forecast Accuracy
- Definition: Measures how close forecast values are to actual demand.  
- Formula: Commonly tracked using 1 - MAPE, WAPE, or other error measures  
- Why it matters: Core KPI for demand planning performance.

### 22. Mean Absolute Percentage Error (MAPE)
- Definition: Average percentage error between forecast and actual values.  
- Formula: Average of |(Actual - Forecast) / Actual| × 100  
- Why it matters: Common forecasting accuracy metric.

### 23. Weighted Absolute Percentage Error (WAPE)
- Definition: Absolute forecast error weighted by actual volume.  
- Formula: (Sum of absolute errors / Sum of actual demand) × 100  
- Why it matters: More stable than MAPE for business reporting.

### 24. Mean Absolute Error (MAE)
- Definition: Average absolute difference between forecast and actual demand.  
- Formula: Average of |Actual - Forecast|  
- Why it matters: Gives error in actual volume units.

### 25. Root Mean Squared Error (RMSE)
- Definition: Forecast error metric that penalizes large misses more strongly.  
- Formula: Square root of average squared error  
- Why it matters: Useful when large forecast errors are especially costly.

### 26. Demand Plan Attainment
- Definition: Degree to which actual demand aligns with the demand plan.  
- Formula: (Actual demand / Planned demand) × 100  
- Why it matters: Shows planning realism and execution alignment.

### 27. Supply Plan Attainment
- Definition: Degree to which actual supply execution meets the agreed supply plan.  
- Formula: (Actual supply / Planned supply) × 100  
- Why it matters: Tracks planning discipline and operational consistency.

### 28. Production Plan Adherence
- Definition: Percentage of production completed as originally scheduled.  
- Formula: (Planned production executed as scheduled / Total planned production) × 100  
- Why it matters: Reveals scheduling stability and execution quality.

### 29. Replenishment Lead Time
- Definition: Average time between placing a replenishment order and receiving stock.  
- Formula: Receipt date - Replenishment order date  
- Why it matters: Essential for reorder point and inventory planning.

### 30. Planning Cycle Time
- Definition: Time required to complete a planning cycle such as demand planning or S&OP.  
- Formula: Planning completion date - Planning start date  
- Why it matters: Shows efficiency of planning processes.

---

## 4. Procurement & Supplier KPIs

### 31. Supplier On-Time Delivery
- Definition: Percentage of supplier deliveries arriving on or before expected date.  
- Formula: (On-time supplier deliveries / Total supplier deliveries) × 100  
- Why it matters: Measures supplier reliability.

### 32. Supplier In-Full Delivery
- Definition: Percentage of supplier deliveries received in full quantity.  
- Formula: (Supplier deliveries in full / Total supplier deliveries) × 100  
- Why it matters: Tracks upstream service consistency.

### 33. Supplier OTIF
- Definition: Percentage of supplier deliveries received both on time and in full.  
- Formula: (Supplier deliveries on time and in full / Total supplier deliveries) × 100  
- Why it matters: Best single KPI for supplier execution performance.

### 34. Purchase Price Variance (PPV)
- Definition: Difference between standard or expected purchase cost and actual purchase cost.  
- Formula: (Actual purchase price - Standard price) × Quantity purchased  
- Why it matters: Measures procurement cost control.

### 35. Supplier Defect Rate
- Definition: Percentage of supplier units received with defects or quality issues.  
- Formula: (Defective received units / Total received units) × 100  
- Why it matters: Links supplier quality to operational performance.

### 36. Supplier Lead Time
- Definition: Average time from purchase order issuance to supplier delivery.  
- Formula: Goods receipt date - Purchase order date  
- Why it matters: Critical for procurement planning and service.

### 37. Purchase Order Cycle Time
- Definition: Time required to create, approve, issue, and receive a purchase order.  
- Formula: PO completion date - PO initiation date  
- Why it matters: Indicates procurement process efficiency.

### 38. Contract Compliance Rate
- Definition: Percentage of spend or purchase volume made according to negotiated contracts.  
- Formula: (Contract-compliant spend / Total spend) × 100  
- Why it matters: Shows procurement discipline and savings capture.

### 39. Spend Under Management
- Definition: Percentage of total spend controlled through procurement processes or contracts.  
- Formula: (Managed spend / Total spend) × 100  
- Why it matters: Measures procurement influence and governance.

### 40. Supplier Concentration Risk
- Definition: Share of spend concentrated in top suppliers.  
- Formula: (Spend with top suppliers / Total spend) × 100  
- Why it matters: Reveals supply risk and dependency.

---

## 5. Warehouse & Logistics KPIs

### 41. Warehouse Picking Accuracy
- Definition: Percentage of order lines picked correctly without error.  
- Formula: (Correctly picked lines / Total picked lines) × 100  
- Why it matters: Directly impacts service, returns, and customer satisfaction.

### 42. Dock-to-Stock Time
- Definition: Time from inbound receipt at dock to stock availability in system/location.  
- Formula: Stock availability timestamp - Receipt timestamp  
- Why it matters: Measures inbound warehouse efficiency.

### 43. Warehouse Capacity Utilization
- Definition: Percentage of warehouse space or storage positions currently used.  
- Formula: (Used capacity / Total available capacity) × 100  
- Why it matters: Helps balance congestion risk versus asset efficiency.

### 44. Labor Productivity
- Definition: Output per labor hour in warehouse or logistics operations.  
- Formula: Units handled / Labor hours  
- Why it matters: Tracks workforce efficiency.

### 45. Transportation Cost per Unit
- Definition: Logistics transportation cost per shipped unit, case, pallet, or kilogram.  
- Formula: Total transportation cost / Total shipped units  
- Why it matters: Makes transport efficiency easy to compare over time.

### 46. Freight Cost as % of Sales
- Definition: Share of revenue consumed by freight spending.  
- Formula: (Freight cost / Net sales) × 100  
- Why it matters: Connects logistics cost to commercial performance.

### 47. Truck Fill Rate
- Definition: Percentage of vehicle capacity utilized in shipments.  
- Formula: (Loaded volume or weight / Total truck capacity) × 100  
- Why it matters: Reflects transport asset utilization.

### 48. Average Delivery Lead Time
- Definition: Average transit time from shipment dispatch to customer delivery.  
- Formula: Delivery date - Shipment date  
- Why it matters: Shows transportation speed and consistency.

### 49. Damage Rate in Transit
- Definition: Percentage of shipments or units damaged during transport.  
- Formula: (Damaged shipped units / Total shipped units) × 100  
- Why it matters: Measures handling and transportation quality.

### 50. Logistics Cost to Serve
- Definition: Total logistics cost required to serve a customer, product, channel, or region.  
- Formula: Transportation + Warehousing + Handling + Delivery-related costs  
- Why it matters: Supports profitability analysis and network decisions.
