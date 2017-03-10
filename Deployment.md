Just odd notes on obscure issues encountered during deployment

## PAM and SKS

On some systems PAM using `pam_unix.so` will fail to authenticate users due to a restriction in `unix_chkpwd`. The error message will be cryptic:

    unix_chkpwd[1444]: check pass; user unknown 

despite the fact that the user is actually correct and known. The full explanation is in [this post](http://jenkins-ci.361315.n4.nabble.com/Using-UNIX-PAM-authentication-from-a-non-root-user-td378559.html). The most practical fix is to add the user running SKS into the `shadow` group (or whatever group owns `/etc/shadow`), e.g. for our Ubuntu cloud images that would be

    sudo usermod -a -G shadow ubuntu

