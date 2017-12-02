### I've installed RCloud locally, and it cycles endlessly between GitHub authorization and RCloud login

This may be because the cookie domain does not match up, so RCloud does not know where to find your authorization token. Try setting `Host:` in your [rcloud.conf](https://github.com/att/rcloud/wiki/rcloud.conf).

### Error in unixtools::set.user(exec.usr) : failed to set gid (65534) from passwd for user nobody

If you're using user switching, you need to start RCloud with `sudo conf/start`

(`scripts/shutdown.sh` will detect user switching and invoke sudo automatically, so it's not necessary to prefix with sudo.)