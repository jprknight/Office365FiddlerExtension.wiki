**Response Time** -- 'Client Done Response' minus 'Client Begin Request' in rounded milliseconds.

**Response Server** -- The type of server which responded. Typically Exchange servers are going to be Microsoft-IIS/x.x - so Windows IIS servers. If you are seeing other things such as the brand of a web proxy or apache (Linux) for examples then maybe this explains the behaviour you are troubleshooting.

**Exchange Type** -- The type of request made after analysing the request headers, hostname, url, response body etc.