A job with service needs to start a service, like a nginx or mysql before the container that will test againt service.

```Makefile
.EXPORT_ALL_VARIABLES:
.ONESHELL:
SHELL = /bin/bash

define . =
	source .mkdkr
	$(eval JOB_NAME=$(shell bash -c 'source .mkdkr; .... $(@)'))
endef

service:
	@$(.)
	... service nginx
	... job alpine --link service_$$JOB_NAME:nginx
	.. apk add curl
	.. curl -s nginx
	.
```

To link the service with other job you will have to pass the following parameter in job creation `--link service_$$JOB_NAME:nginx`

`$$JOB_NAME` is the name of target job. The main . function create it, and you have to concat with prefix `service_` to get the correct service.