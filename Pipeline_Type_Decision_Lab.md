Data Flows to Design

Data Flow 1: Transaction Fraud Detection
Pipeline type: Streaming
Architecture:ETL
Latency target:Sub-second (Temps réel strict)
Failure strategy:Fail-Open or Fail-Close
Target System: Both (Real-time ML Model + Data Lake for audit)

Data Flow 2: Daily Financial Reporting
Pipeline type: batch
Architecture:ELT 
Latency target:Daily
Target System: Data Warehouse
Failure strategy:retry and alerting

Data Flow 3: Customer 360 Profile
Pipeline type: hybrid
Architecture:ELT 
Latency target:Near real-time to hourly
Failure strategy:partial Update and logging 
Target System: Both (Data Lake for logs, Warehouse for profiles)

Data Flow 4: Application Logs
Pipeline type: Streaming
Architecture:ETL 
Latency target:Near real-time
Target System: Data Lake (Indexing engine)
Failure strategy:Buffering / Drop

Data Flow 5: Partner Data Ingestion
Pipeline type: batch
Architecture:ELT 
Latency target:weekly
Target System: Data Warehouse
Failure strategy:Validation & Manual Review




