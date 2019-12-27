A simple job is a job without any priviledges or service. It has a simple livecycle.

```Makefile
.EXPORT_ALL_VARIABLES:
.ONESHELL:
SHELL = /bin/bash

define . =
	source .mkdkr
	$(eval JOB_NAME=$(shell bash -c 'source .mkdkr; .... $(@)'))
endef

job:
	@$(.)
	... job alpine
	.. echo "hello mkdkr!
	.
```