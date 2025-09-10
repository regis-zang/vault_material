```mermaid
gantt
  dateFormat  YYYY-MM-DD
  title Financial Planning Cycle - Master Timeline

  section Preparation
  Guidelines and Assumptions :ga1, 2025-10-01, 5d
  Historical Data             :hd1, 2025-10-06, 10d

  section Modeling & Integration
  ETL and Data Quality        :etl1, 2025-10-10, 10d
  SAC Model Adjustments       :sac1, 2025-10-12, 7d

  section Plan Development
  Driver Based Forecast       :dbf1, 2025-10-17, 7d
  Budget Preparation          :bud1, 2025-10-24, 14d

  section Governance
  Consolidation and Approval  :cap1, 2025-11-07, 7d

  section Go Live
  Publication SAC             :pub1, 2025-11-14, 3d

  section Continuous Operation
  Monitoring and Rolling Forecast :mon1, 2025-11-17, 120d
  Variance Analysis cycle 1       :var1, 2025-11-20, 5d
  Variance Analysis cycle 2       :var2, 2025-12-20, 5d
  Variance Analysis cycle 3       :var3, 2026-01-20, 5d
  Variance Analysis cycle 4       :var4, 2026-02-20, 5d

```
