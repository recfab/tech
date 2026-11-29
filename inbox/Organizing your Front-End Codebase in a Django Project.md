---
created: 2025-02-09T23:04:34-08:00
day: "[[2025-01-02]]"
extracted_from: "[[2025-01-02]]"
url: https://www.saaspegasus.com/guides/modern-javascript-for-django-developers/client-server-architectures/
---
- Apparently (per random HN post that i didn't save the link for) this something people have Feelings™ about 
- Server first arch
	- Organic
	- usually ends up a tangle of spaghetti code
		- Python
		- Templates
		- Javascript
- client first arch
	- Django rest framework 
	- SPA
	- lost much of what Django provides 
- hybrid 
	- Server first vs client first at page level 
	- server first pages are common 
	- client page: let Django render the entry point html for the js framework 
	- Most pages are a mix
		- [2] caution: avoid spaghetti