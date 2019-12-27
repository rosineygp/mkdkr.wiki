The Makefile needs a header that load the .mkdkr script. It contains the dot functions and others internal functions.

In all Makefile target (or job) you will have to call the global define. It creates the Job name (Target Name + Timestamp) and load the .mkdir for current job session.

The hearder in Makefile

```Makefile
.EXPORT_ALL_VARIABLES:
.ONESHELL:
SHELL = /bin/bash

define . =
	source .mkdkr
	$(eval JOB_NAME=$(shell bash -c 'source .mkdkr; .... $(@)'))
endef
```

The target (job)

```Makefile
job:
    @$(.)
```

After target loaded you can use the dot functions