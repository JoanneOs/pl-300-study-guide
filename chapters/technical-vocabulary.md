# Power BI Vocabulary — English and Arabic

Practical definitions and examples for teaching and exam review. Arabic translations are learning aids, not necessarily the exact product-interface localization.

| Term | Simple English | العربية | TriWay example |
| --- | --- | --- | --- |
| Aggregation | Summarizing several values into one | التجميع | Total revenue for a month |
| Anomaly | An unusually different observation | قيمة شاذة | An unusually high fuel expense |
| Append | Stack rows from compatible tables | إلحاق الصفوف | Combine January and February loads |
| Applied Steps | Recorded Power Query transformations | الخطوات المطبقة | Review the step that changed Miles to a number |
| App | Curated package of published Power BI content | تطبيق | Distribute operations reports to managers |
| Bookmark | Saved report state for navigation or storytelling | إشارة مرجعية | Toggle between revenue and expense views |
| Build permission | Permission to create content from a semantic model | إذن الإنشاء | Analysts create reports from the shared load model |
| Calculated column | Model column calculated for each row | عمود محسوب | Classify loads by mileage band |
| Calculation group | Reusable calculation transformations for measures | مجموعة حسابية | Apply YTD to revenue and expenses |
| Capacity | Compute resources available to run content | السعة الحاسوبية | Support report workload for multiple managers |
| Cardinality | Relationship multiplicity or count of distinct values, depending on context | التعددية / عدد القيم المميزة | One tractor relates to many loads |
| Composite model | Model combining supported storage modes or sources | نموذج مركب | Imported budget with DirectQuery transactions |
| Conditional formatting | Change visual styling based on a rule | التنسيق الشرطي | Highlight negative contribution |
| Connector | Method for accessing a data source | موصل البيانات | Excel workbook connector |
| Context transition | Converting row context to filter context through CALCULATE | انتقال السياق | Evaluate a measure for the current tractor row |
| Cross-filter | A filter propagated through relationships or visual interactions | تصفية متقاطعة | Tractor selection filters load totals |
| Dashboard | Single Power BI Service canvas of tiles | لوحة معلومات | Live management overview |
| Data gateway | Bridge for supported data connections | بوابة البيانات | Reach the internal SQL database |
| Data granularity | Level of detail represented by a row | مستوى تفصيل البيانات | One row per load |
| Data lineage | How data flows among sources and dependent items | تتبع مسار البيانات | Trace a report back to its load model |
| Data profiling | Inspect quality, distribution, and characteristics | استكشاف خصائص البيانات | Detect null tractor IDs |
| DAX | Data Analysis Expressions calculation language | تعبيرات تحليل البيانات | Calculate revenue per mile |
| Dimension table | Descriptive table used to group or filter facts | جدول الأبعاد | Tractor, customer or calendar |
| Direct Lake | Storage mode for supported Fabric OneLake data | الوصول المباشر إلى البحيرة | Analyze Fabric Delta tables |
| DirectQuery | Query supported source data when needed | الاستعلام المباشر | Query current inventory |
| Drilldown | Navigate levels in a hierarchy | التنقل إلى مستويات التفاصيل | Year → month → day |
| Drillthrough | Open a destination report page filtered by a selected value | الانتقال إلى صفحة التفاصيل | Open individual loads for one tractor |
| Dual | Storage mode that can use cached or source data | وضع التخزين المزدوج | Shared dimension in a composite model |
| Endorsement | Promotion or certification of trusted content | اعتماد المحتوى | Identify approved reporting models |
| Fact table | Business events and numeric observations | جدول الحقائق | Load transactions and revenue |
| Field parameter | User-switchable fields or measures in a visual | معلمة الحقل | Switch chart between revenue and miles |
| Filter context | Filters active when a DAX expression is evaluated | سياق التصفية | Revenue for February and TR-01 |
| Foreign key | Column referencing a key in another table | مفتاح خارجي | TractorID in FactLoads |
| Hierarchy | Ordered levels for analysis | تسلسل هرمي | Year, quarter, month |
| Import | Copy data into the semantic model | الاستيراد | Load historical CSV files |
| Incremental refresh | Refresh selected date partitions instead of all history | التحديث التزايدي | Refresh recent load records |
| KPI | Key performance indicator | مؤشر أداء رئيسي | Revenue per mile |
| Lakehouse | Data platform combining lake storage and table access | مستودع بحيرة البيانات | Store curated load tables in Fabric |
| Measure | Calculation evaluated in its current filter context | مقياس | Total revenue |
| Merge | Join related query tables using matching fields | دمج الجداول | Add vehicle information to each load |
| M language | Power Query transformation language | لغة M | Remove whitespace from identifiers |
| Model relationship | Connection that defines filter propagation between tables | علاقة النموذج | DimTractor filters FactLoads |
| Null | Missing or unknown data value | قيمة فارغة أو غير معروفة | Mileage not provided |
| On-premises | Hosted within an organization's environment | محلي داخل المؤسسة | Internal SQL Server |
| Parameter | Configurable value used by a query or report feature | معلمة | Source folder path |
| Power Query | Tool for connecting, cleaning and transforming data | أداة استعلام الطاقة | Standardize CSV data before loading |
| Primary key | Unique row identifier | مفتاح أساسي | Unique tractor ID within DimTractor |
| Privacy level | Power Query classification governing source combination | مستوى الخصوصية | Confidential employee file |
| Query folding | Push supported transformation work to the source | طي الاستعلام | Filter SQL rows at the database |
| Refresh | Update data or content as applicable | تحديث | Import today's new loads |
| Report | Interactive pages connected to a semantic model | تقرير | Revenue, costs and load analysis |
| Row context | Current row in a DAX evaluation | سياق الصف | Compute a mileage category per load |
| Row-level security (RLS) | Restrict visible rows for roles/users | أمان على مستوى الصف | Manager sees assigned tractors |
| Semantic model | Reusable tables, relationships, and calculations | النموذج الدلالي | Shared operations metrics |
| Slicer | Visual control for filtering report data | أداة تصفية | Select a month |
| Star schema | Fact tables connected to descriptive dimensions | المخطط النجمي | Loads with dates and tractors |
| Tenant | Organization's Power BI/Fabric environment | بيئة المؤسسة | Company-wide administrative configuration |
| Time intelligence | Date-aware analytical calculations | التحليل الزمني | Prior-year revenue |
| Tooltip | Information shown when hovering on a visual | تلميح معلومات | Load count and mileage details |
| Unpivot | Turn repeated attribute columns into rows | إلغاء تحويل المحور | Convert monthly budget columns to month rows |
| Visual calculation | DAX-based calculation evaluated in a visual | حساب مرئي | Running total across displayed months |
| Workspace | Collaborative Power BI content environment | مساحة العمل | Operations reporting development |

[Back to the study guide](../README.md)
