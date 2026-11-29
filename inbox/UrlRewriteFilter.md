---
website: https://tuckey.org/urlrewrite/
repo_url: https://github.com/paultuckey/urlrewritefilter/
---
- This is the filter that uses url-rewrite.xml
- There is a status page, available only when running in localhost: http://localhost:8080/crio/rewrite-status
- uses regex
- `<url><from/><to/></url>`
- reads from top to bottom, so order of rules matters
- At CRIO, we try to be specific about what we're matching
	- Sites have a permalink field, used in URLs
		- separate from display name
		- someone mentioned that if you change it, you lose the SEO

