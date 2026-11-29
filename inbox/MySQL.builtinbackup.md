---
created: 2024-10-02T09:12:18-07:00
extracted_from: "[[Vitess Backups Overview]]"
---
builtinbackup

- This is a built in mysql command
- Cold backup
- easier/faster to restore
- handled by the cron container 
- process
	- spin up a new pod
	- shut down the mysql container
	- take the backup
	- shut down the pod