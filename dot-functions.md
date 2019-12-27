The public functions in mkdkr as called as dots. Just because it is dots.

ex . -> destroy containers

The reason why it uses dots is for better code syntax.

```
... job alpine  <- create a new docker instance
.. ls -la       <- execute a command inside previews image created
.. ps -ef       <- execute another command
.. apk add htop <- just another command
.               <- destroy all container in job
```