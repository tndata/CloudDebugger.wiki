# Metrics Tools

The Cloud Debugger provides tools designed for exploring and understanding OpenTelemetry metrics. These tools generate sample metrics data, allowing you to experiment with how metrics are handled in OpenTelemetry and observe the process of exporting this data to external systems for further analysis. 

The tools include **counters** and **histograms**, each offering two variations for flexible exploration.

---

## **Counters**

Counters are used to track cumulative totals, providing a simple way to explore metrics related to event counts or usage patterns in your application.

### **Available Counters**

1. **Simple Counter**  
   - Increments by one each time the button is clicked.
   - Includes sample tags like `user.id` and `operation.name` to provide context about each recorded action.  

2. **Advanced Counter**  
   - Similar to the simple counter but adds a dynamic `country` tag, randomly selected from predefined countries such as Sweden, Denmark, Norway, and Finland.  

---

## **Histograms**

Histograms measure and group numeric data into predefined ranges, enabling you to explore the distribution of values in performance metrics or other datasets.

## **Available Histograms**

1. **Standard Histogram**  
   - Uses default bucket boundaries to group recorded values.  

2. **Advanced Histogram**  
   - Uses custom bucket boundaries ranging from 0 to 1000.  
   - Records the same data pattern as the standard histogram but this time with a custom bucked range.


### **How to Use Histograms**

Histograms allow you to experiment with how OpenTelemetry aggregates numeric data into buckets. Use these tools to record sample data and explore how distributions appear in external systems, such as metrics dashboards.

---
