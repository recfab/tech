---
created: 2025-06-26T11:03:41-07:00
extracted_from: "[[2025-06-26 Tech & Architecture Meeting]]"
---
# `gcloud` CLI tool

- The command line tool for interacting with [[Google Cloud Platform]]
## Auth Commands

- `gcloud auth application-default login` is used by applications built with the SDK
- `gcloud auth login` is used by command line tools and maven
	- `gcloud auth login --refresh-adc` will also update the application default credentials
- You can set [[GOOGLE_APPLICATION_CREDENTIALS]] to impersonate service account
	- gcloud might have an impersonate flag