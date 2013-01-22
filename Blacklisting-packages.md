Sometimes they will be things going into your VCS, with updated debian/changelogs, which you absolutely DO NOT want to build automatically.

We have a new table "Blacklist" with fields "field" and "regex". Blacklist is used internally by process_job() in controller to determine if certain packages are centrally blacklisted using regexes. If there is a match on the field in question , we will not build.  process_job() is called by both the WebGUI and the Hook.

For example "name" and "(.*-dev)" will mean we do not autobuild any development packages. The controller log will currently only look at the NAME and print "BLACKLISTED! - [regex] matches [field]" if a package is blacklisted.