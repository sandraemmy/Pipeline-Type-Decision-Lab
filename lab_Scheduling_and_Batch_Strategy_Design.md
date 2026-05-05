Cron Expression Answers
 
Part 1:
	Requirement	Cron Expression	Explanation
1	Daily at 2 am	0 2 * * *	Minute 0,Hour 2, everyday
2	Hourly at :15	15 * * * *	The 15th Mminutes of each hour
3	Monday 6AM	0 6 * *  1 	Minute 0,  hour 6, the day 1 of the week(Monday)
4	1st of month midnight	0 0 1 * *	Minute 0, hour 0,first day of the month
5	Every 15 min	*15  * * * *	*/ this means „evry x“
6	Weekdays 8AM	0 8 * * 1-5 	Minutes 0, hour 8, from day1(monday) to 5(friday)

Part 2:
For each pipeline, decide: time-based (cron), event-based, or dependency-aware, and justify.
Pipeline 1: Nightly Warehouse Refresh:
Scheduling strategy :time-based(cron)
Justification: because we know that the backup ended at 1AM.and because the consumer will need it  6AM , so if it fails, it will reload before 6AM.

Pipeline 2: Hourly Clickstream Aggregation:
Scheduling strategy: Event-based
Justification: since the files arrive at a moment (not exact ). Event based makes sure that the script doesn’t run when the file is not there

Pipeline 3: Financial Close Pipeline:
Scheduling strategy: Dependency-aware(workflow orchestrator)
Schedule/Trigger:
•	 Séquentiel run (Step 1 → Step 2 → Step 3 → Step 4).
•	Start of cycle 0 0 1 * * (Le 1er du mois à minuit).
Justification: the process have to wait the success of step B 

Pipeline 4:  Partner File Ingestion
Scheduling strategy: event -based
Schedule/Trigger:File arrival
Justification: the partner files are imprevisable

Pipeline 5: ML Feature Pipeline
Scheduling strategy: Dependency-aware
Schedule/Trigger: Success de Pipeline 1
Justification: the ML model needs fresh data from warehouse.I has to wait till the pipeline 1 is finish
Pipeline 6: Data Quality Checks
Scheduling strategy: Dependency aware
Schedule/Trigger: After each successful load (Pipeline 1, 2, 3, 4, 5).
Justification: We want to validate the data immediately after it is created so that engineers are alerted before users see any errors.

Part 3: Anti-Pattern Identification
Setup 1:
What's wrong: We use fixed Cron jobs (1h, 2h, 3h) to simulate a dependency. This is known as ‘scheduling by guesswork’.
Risk: If the extraction (Pipeline A) exceptionally takes 1 hour 5 minutes due to a slow network, Pipeline B will start even though the data is not ready. This will cause a crash or, worse, a calculation based on incomplete data.
Fix: Use a dependency-aware approach (an orchestrator such as Airflow). Pipeline B should only start upon receiving a success signal from Pipeline A.

Setup 2:
What's wrong: We're running a job every 5 minutes for an event that only occurs once a week.
Risk: Unnecessary waste of resources (CPU, logs, cloud costs). This also creates ‘noise’ in the monitoring systems: you'll end up with thousands of ‘empty’ success events for no reason.
Fix: Switch to an event-based approach. Use a trigger that only activates when the file is uploaded to the SFTP, or alternatively, a weekly Cron job if the partner’s schedule is fixed.

Setup 3:
What's wrong: The data pipeline runs at exactly the same time as a resource-intensive task on the source (the backup).
Risk: 1. Performance: The database will slow down for everyone. 2. Failure: The backup may lock certain tables, preventing Python from reading the data. 3. Inconsistency: If the backup modifies files whilst you are reading them, you risk read errors.
Fix: Reschedule the pipeline’s Cron job to 2:00 am to ensure the backup has finished, or trigger the pipeline via a “Backup Complete” event.

Part4:
[Pipeline 2: Clickstream] ───→ [Pipeline 6: DQ Checks]
[Pipeline 4: Partner Ingestion] ─→ [Pipeline 6: DQ Checks]

[Pipeline 1: Warehouse Refresh]
        │
        ├──▶ [Pipeline 5: ML Features] ──▶ [ML Scoring Job]
        │
        └──▶ [Pipeline 6: Data Quality Checks]

[Pipeline 3: Financial Close]
    (Extract) ──▶ (Validate) ──▶ (Calculate) ──▶ (Report) ──▶ (Email)
        │
        └──▶ [Pipeline 6: Data Quality Checks]



