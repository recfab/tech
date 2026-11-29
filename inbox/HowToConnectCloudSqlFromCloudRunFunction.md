---
created: 2025-01-13T12:54:07-08:00
title: How to connect to Cloud SQL from a Cloud Run function
---
# `=default(this.title, this.file.name)`

- [[Google Cloud Platform]]
- The Service Account for the Cloud Function Service must have the `Cloud SQL Client` role.
- Edit the Cloud Function Service that corresponds to your function
	- Click "Edit and Deploy New Revision"
	- In the container tab, near the bottom, there is a section for "Cloud SQL connections". 
	- Add any databases you wish this function to have access to
	- Click deploy
- This will setup socket files for each Cloud SQL Database under the path `/cloudsql/$INSTANCE_CONNECTION_NAME` where `INSTANCE_CONNECTION_NAME` is in the format `project:region:instance-id`
	- for example `crio-dev-267118:us-east1:dev-mysql`
- References
	- https://cloud.google.com/sql/docs/mysql/connect-functions?hl=en#configure