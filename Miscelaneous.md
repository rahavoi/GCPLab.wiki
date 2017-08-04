Useful tools:
Apache HTTP server benchmarking tool (comes pre-installed on Mac)
https://httpd.apache.org/docs/2.4/programs/ab.html

Usage:
ab -c 50 -n 1000 http://10.10.10.249:9080/
* c - concurrence, or number of users
* n - number of requests