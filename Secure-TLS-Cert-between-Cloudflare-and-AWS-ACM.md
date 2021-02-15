Ihsan Infrastructure uses AWS ACM to create certificates for communication between Cloudflare and AWS services by loading a [Cloudflare Origin Server Certificate](https://support.cloudflare.com/hc/en-us/articles/115000479507-Managing-Cloudflare-Origin-CA-certificates).

1. In AWS ACM, click Request a Certificate
1. Request a public certificate
1. Enter domain name with a wildcard. Ie. `*.khatmah.app`
1. Use DNS validation
1. After the request has been created, follow the instructions given to add a new CNAME in Cloudflare.
1. Wait for validation to complete