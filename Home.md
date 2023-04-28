# Airflow Maintenance DAGs

Welcome to the airflow-maintenance-dags wiki!

This repository is home to several Airflow DAGs designed to perform routine maintenance in an Airflow environment.

See the default values for the DAGs [here](https://github.com/oneaudience/airflow-maintenance-dags/blob/master/src/settings.py).

## DAGs

### airflow_db_cleanup

Periodically clean out the DagRun, TaskInstance, Log, XCom, Job DB, and SlaMiss entries to avoid having too much data in your Airflow MetaStore.

### airflow_clear_missing_dags

Periodically clean out entries in the DAG table for which there is no longer a corresponding Python File for it. This ensures that the DAG table doesn't have needless items in it and that the Airflow Web Server displays only those available DAGs.

### airflow_kill_halted_tasks

Periodically kill off tasks that are running in the background that don't correspond to a running task in the DB.
This is useful because when you kill off a DAG Run or Task through the Airflow Web Server, the task still runs in the background on one of the executors until the task is complete.

### airflow_log_cleanup

Periodically clean out the task logs to avoid those getting too big.

