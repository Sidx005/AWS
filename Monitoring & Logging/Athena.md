# **Amazon Athena – Short Notes (DOP-C02)**

## **1. What is Amazon Athena?**

Amazon Athena is a **serverless, interactive SQL query service** used to analyze data directly from Amazon S3 without moving it.

- Uses standard SQL.
- Built on the Presto engine (with Trino-based engine options).
- No database infrastructure to provision.
- Pay based primarily on the amount of data scanned.

**Exam tip:** Serverless SQL queries on S3 → Think Amazon Athena.

## **2. Supported Data Formats**

- CSV
- JSON
- Apache Parquet
- ORC
- Avro

Athena is commonly used with Amazon QuickSight for business intelligence, dashboards, and reporting.

## **3. Common Use Cases**

- Ad hoc SQL queries
- Business intelligence and reporting
- Log analysis
- Analytics on S3 datasets
- Analyzing CloudTrail, VPC Flow Logs, and load balancer logs.

## **4. Athena Performance Optimization**

Since Athena charges based on data scanned, reducing scanned data improves both performance and cost.

| Technique        | Purpose                                                  |
| ---------------- | -------------------------------------------------------- |
| Columnar formats | Use Apache Parquet or ORC to scan only required columns. |
| Compression      | Reduce data size and scanning costs.                     |
| Partitioning     | Organize S3 data to scan only relevant folders.          |
| Larger files     | Reduce overhead caused by many small files.              |

### **Recommended formats**

- Apache Parquet
- ORC

Use **AWS Glue ETL** to convert CSV or JSON data into Parquet/ORC.

### **Partitioning Example**

Organize flight data in S3:

```
s3://my-bucket/flight-data/
    year=1991/
        month=01/
            day=01/
        month=02/
            day=01/
    year=1992/
        month=01/
            day=01/
```

Query:

```
SELECT *
FROM flights
WHERE year = '1991'
AND month = '01'
AND day = '01';
```

Athena can use partition pruning to avoid scanning unrelated partitions.

### **File Size Optimization**

- Avoid having thousands of tiny files.
- Prefer larger files, approximately 128 MB or more as a practical guideline.
- Larger files reduce file-management and query-planning overhead.

## **5. Athena Federated Query**

Athena can query data beyond S3 using **Data Source Connectors**.

These connectors use AWS Lambda functions to access external data sources.

Examples:

- DynamoDB
- CloudWatch Logs
- RDS
- Redshift
- ElastiCache
- DocumentDB
- On-premises databases

### **Architecture**

\#chatgpt-mermaid-\_r_3o6\_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(237, 237, 237);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-\_r_3o6\_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_3o6\_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_3o6\_ .error-icon{fill:rgb(48, 48, 48);}#chatgpt-mermaid-\_r_3o6\_ .error-text{fill:rgb(237, 237, 237);stroke:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_3o6\_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-\_r_3o6\_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-\_r_3o6\_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-\_r_3o6\_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-\_r_3o6\_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-\_r_3o6\_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-\_r_3o6\_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_3o6\_ .marker.cross{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_3o6\_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-\_r_3o6\_ p{margin:0;}#chatgpt-mermaid-\_r_3o6\_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_3o6\_ .cluster-label text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_3o6\_ .cluster-label span{color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_3o6\_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-\_r_3o6\_ .label text,#chatgpt-mermaid-\_r_3o6\_ span{fill:rgb(237, 237, 237);color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_3o6\_ .node rect,#chatgpt-mermaid-\_r_3o6\_ .node circle,#chatgpt-mermaid-\_r_3o6\_ .node ellipse,#chatgpt-mermaid-\_r_3o6\_ .node polygon,#chatgpt-mermaid-\_r_3o6\_ .node path{fill:rgb(9, 23, 44);stroke:rgb(31, 78, 148);stroke-width:1px;}#chatgpt-mermaid-\_r_3o6\_ .rough-node .label text,#chatgpt-mermaid-\_r_3o6\_ .node .label text,#chatgpt-mermaid-\_r_3o6\_ .image-shape .label,#chatgpt-mermaid-\_r_3o6\_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-\_r_3o6\_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-\_r_3o6\_ .rough-node .label,#chatgpt-mermaid-\_r_3o6\_ .node .label,#chatgpt-mermaid-\_r_3o6\_ .image-shape .label,#chatgpt-mermaid-\_r_3o6\_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-\_r_3o6\_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-\_r_3o6\_ .root .anchor path{fill:rgb(175, 175, 175)!important;stroke-width:0;stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_3o6\_ .arrowheadPath{fill:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_3o6\_ .edgePath .path{stroke:rgb(175, 175, 175);stroke-width:1px;}#chatgpt-mermaid-\_r_3o6\_ .flowchart-link{stroke:rgb(175, 175, 175);fill:none;}#chatgpt-mermaid-\_r_3o6\_ .edgeLabel{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-\_r_3o6\_ .edgeLabel p{background-color:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_3o6\_ .edgeLabel rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_3o6\_ .labelBkg{background-color:rgba(0, 0, 0, 0.5);}#chatgpt-mermaid-\_r_3o6\_ .cluster rect{fill:rgb(48, 48, 48);stroke:rgba(255, 255, 255, 0.15);stroke-width:1px;}#chatgpt-mermaid-\_r_3o6\_ .cluster text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_3o6\_ .cluster span{color:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_3o6\_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(48, 48, 48);border:1px solid rgba(255, 255, 255, 0.15);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-\_r_3o6\_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(237, 237, 237);}#chatgpt-mermaid-\_r_3o6\_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-\_r_3o6\_ .icon-shape,#chatgpt-mermaid-\_r_3o6\_ .image-shape{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-\_r_3o6\_ .icon-shape p,#chatgpt-mermaid-\_r_3o6\_ .image-shape p{background-color:rgb(0, 0, 0);padding:2px;}#chatgpt-mermaid-\_r_3o6\_ .icon-shape .label rect,#chatgpt-mermaid-\_r_3o6\_ .image-shape .label rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-\_r_3o6\_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-\_r_3o6\_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-\_r_3o6\_ .node .neo-node{stroke:rgb(31, 78, 148);}#chatgpt-mermaid-\_r_3o6\_ [data-look="neo"].node rect,#chatgpt-mermaid-\_r_3o6\_ [data-look="neo"].cluster rect,#chatgpt-mermaid-\_r_3o6\_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-\_r_3o6\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_3o6\_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-\_r_3o6\_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-\_r_3o6\_-gradient);stroke-width:1px;}#chatgpt-mermaid-\_r_3o6\_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_3o6\_ [data-look="neo"].node .neo-line path{stroke:rgb(31, 78, 148);filter:none;}#chatgpt-mermaid-\_r_3o6\_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-\_r_3o6\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_3o6\_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-\_r_3o6\_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-\_r_3o6\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_3o6\_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-\_r_3o6\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_3o6\_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(153, 206, 255);}#chatgpt-mermaid-\_r_3o6\_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(153, 206, 255);}#chatgpt-mermaid-\_r_3o6\_ .node tspan[font-weight="normal"],#chatgpt-mermaid-\_r_3o6\_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-\_r_3o6\_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-width:1px;}#chatgpt-mermaid-\_r_3o6\_ .node rect,#chatgpt-mermaid-\_r_3o6\_ .node circle,#chatgpt-mermaid-\_r_3o6\_ .node ellipse,#chatgpt-mermaid-\_r_3o6\_ .node polygon,#chatgpt-mermaid-\_r_3o6\_ .node path{fill:rgb(0, 40, 77);stroke:rgba(255, 255, 255, 0.1);stroke-width:1px;}#chatgpt-mermaid-\_r_3o6\_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-\_r_3o6\_ .mermaid-decision .label-container{fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-dasharray:2,2;}#chatgpt-mermaid-\_r_3o6\_ .edgePaths .flowchart-link{stroke:rgb(175, 175, 175);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-\_r_3o6\_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-\_r_3o6\_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}Amazon AthenaLambda Data SourceConnectorDynamoDBRDS / AuroraCloudWatch LogsOther Data SourcesAmazon S3Query Results in S3

You can perform queries and joins across different data sources. Query results can also be stored in S3.

**Remember:** Typically, each federated data source requires its own connector.

## **6. Quick Revision – DOP-C02**

| Requirement                          | AWS Service / Technique       |
| ------------------------------------ | ----------------------------- |
| Serverless SQL queries on S3         | Amazon Athena                 |
| Dashboards and BI                    | Amazon QuickSight             |
| Convert CSV to Parquet               | AWS Glue ETL                  |
| Reduce scanned columns               | Parquet / ORC                 |
| Reduce scanned data                  | Compression and partitioning  |
| Query DynamoDB or RDS through Athena | Federated Query               |
| Access external data sources         | Lambda Data Source Connectors |
| Reduce small-file overhead           | Larger files                  |

## **7. Exam Takeaways**

1. Athena is serverless and queries data directly in S3.
2. You pay primarily for the amount of data scanned.
3. Parquet and ORC improve query performance and reduce scanning costs.
4. Partitioning helps Athena scan only relevant S3 folders.
5. Compression reduces the amount of data scanned.
6. AWS Glue can convert data into optimized formats.
7. Federated Query uses Lambda-based connectors to query external data sources.

**One-line summary:** Amazon Athena is a serverless SQL query engine for analyzing S3 data and external data sources without managing database infrastructure.
