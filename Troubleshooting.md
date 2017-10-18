### I've installed RCloud locally, and it cycles endlessly between GitHub authorization and RCloud login

This may be because the cookie domain does not match up, so RCloud does not know where to find your authorization token. Try setting `Host:` in your [rcloud.conf](https://github.com/att/rcloud/wiki/rcloud.conf).