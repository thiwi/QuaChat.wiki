**2025-07-07**
## New release.
* Version 1 was released.

**2025-07-04**
## Bugfixes and stabilized the rule execution.
* Some bugs in the Kubernetes deployment were fixed and also the execution of rules was stabilized. 
* The Chart code was optimized to be more robust.


**2025-05-23**
## Switched to Kubernetes
In this update, I migrated the testing and runtime infrastructure from Docker Compose to Kubernetes. Key improvements include:
* Argo Workflows Integration: I integrated Argo Workflows to automate the execution of data quality rules, ensuring reliable scheduling, monitoring, and scaling.
* Rule Execution Service (rule-runner): I implemented a dedicated Python-based service (rule-runner) to securely execute data validation rules within sandboxed environments, managed via Kubernetes Deployments and Services.
* Scheduled Rule Evaluation: I created a CronWorkflow that triggers rule evaluations at regular intervals (minutely, hourly, daily, weekly), allowing dynamic and precise execution control.
* List Due Rules Script: I developed a Python script (list_due_rules.py) to query the database for rules due for evaluation, grouping them efficiently by database connection to optimize execution.
* Seed Data Corrections: I adjusted and corrected the seed data SQL script to align with the updated schema, ensuring initial data integrity and smooth database initialization.

These enhancements significantly improve the scalability, robustness, and maintainability of the Valiax data quality governance platform.


**2025-05-19**
## Kubernetes ready
This [commit series](https://github.com/thiwi/valiax/commit/2fe7429522d35d0e32bc40b75bfe32f6c28dbda7) introduces the foundational Kubernetes setup for running automated tests in isolated Jobs. It replaces the previous Docker-Compose-based test infrastructure with Kubernetes-native workflows using test-backend and test-frontend Jobs. Shared volumes and ConfigMaps are used for initialization scripts and test result storage.

This migration lays the groundwork for a scalable, containerized architecture where multiple worker instances can be orchestrated in parallel — an essential capability for running large numbers of complex validation rules efficiently in the future.