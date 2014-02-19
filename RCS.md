## RCS details

Valid key formats:

    <user>/<notebook-id>/<key>...
    <user>/system/<key>...
    .<domain>/<notebook-id>/<key>...
    .<domain>/system/<key>...

Usernames may not start with a dot (`.`) to not cause ambiguity between domains and usernames. At R level keys should be constructed using `usr.key()` function or application-specific sub-function such as `stash.key()`

Currently used keys:

 * `<user>/system/config.json` user configuration (contains interests, current notebook id etc.)

 * `.stash.<stash-name>/<notebook-id>/<version>.gist` stashed gist

 * `.stash.<stash-name>/<notebook-id>/<tag>.tag` tag - payload is the version hash associated with that tag. Typically `HEAD` tag is used to store the most recent version.

Invalid keys currently used - should be probably deprecated and replaced by 1.0 with conforming keys:

 *  `notebook/<notebook-id>/public` - set to `1`, if present the notebook is published
 *  `notebook/<notebook-id>/starcount` - star counter
 *  `notebook/<notebook-id>/stars/<user>` - user starred a notebook

