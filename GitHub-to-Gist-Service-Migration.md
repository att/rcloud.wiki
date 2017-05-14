Since RCloud 1.8 we support three back-ends for notebooks: GitHub (and GitHub Enterprise), gitgist (local git repositories) and RCloud Gist Service (centralized server on top of git repositories). This page describes the process of migrating from GitHub back-end to RCloud Gist Service.

The main difference is that GitHub uses its own user management and authentication mechanism, whereas RCloud Gist Service plugs into the RCloud authentication (SessionKeyServer). The benefit is that there is now only a single authentication authority and a single token that governs both execution and notebook access.

Typical GH setup in an enterprise setting:

    GitHub <=> RCloud compute instances <-> SessionKeyServer

after migration

    RCloud compute instances <====> RCloud Gist Service
                |                          |
                +==> Session Key Server <--+

which means that SKS has to be accessible both from the compute nodes as well as the gist service. Moreover if multiple RCloud instances uses the same Gist Service, they have to be registered with the Service such that it knows which SKS to authenticate against, .e.g:

    RCloud Instance 1 <-->|  Gist   |<--> RCloud Instance 2
      SKS 1 <-------------| Service |----> SKS 2

## Migration

When migrating an existing GitHub Enterprise installation, use the following process:

 1. upgrade to RCloud 1.8
 2. install github_0.9.9 package
 3. install Java and RCloud Gist Service JAR on the machine/VM that you will be using for the service. The default port is 13020 so make sure it is accessible from RCloud compute nodes. Unlike GH installations it doesn't need to be client-visible as it only provides API access. Finally, make sure it can reach the SessionKeyServer instances you have (typically on port 4301).
 4. set GitHub into mainenance mode
 5. create a backup using GHE backup utilities, preferably from the Gist Service machine
 6. create destination directory for the Gist Service. A typical choice is `/data/rcloud/data/gist-service` for standard RCloud installations, but it can be any directory.
 7. use migration script `scripts/migrate-ghe2gists.pl` to copy gists from GHE backup into the Gist Service directory, e.g.
    ```perl scripts/migrate-ghe2gists.pl /shared/ghe/backup/current /data/rcloud/data/gist-service```
    Note that this step can take quite a while depending on the disk speed and number of gists that need to be migrated (~30k notebooks at 4Gb take ~45min on a fast RAID array).
 8. if you have users using private keys you will have to migrate them between authentication methods, because SKS stores keys separate for each method. Note that this can be done at any point as it is independent of the Gist back-end.
    1. update to latest SKS sources and run `make CopyKeys.jar` in the `SessionKeyServer` directory to create key migration tool
    2. stop SessionKeyServer. All actions below have to be performed as the same used that is normally running SKS.
    3. determine which RCloud execution authentication method is used in your installation, e.g. `auth/pam` if you use PAM
    4. run `java -jar CopyKeys.jar -d key.db stored auth/pam` where the last argument is your RCloud execution authentication method
    5. start SessionKeyServer
 9. 