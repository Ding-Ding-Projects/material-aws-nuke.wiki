There are a number of new features with this version these features range from usability to debugging purposes.

Some of the new features include:

- [Global Filters](Features-Global-Filters)
- [Run Against All Enabled Regions](Features-Enabled-Regions)
- [Bypass Alias Check - Allow the skip of an alias on an account](Features-Bypass-Alias-Check)
- [Signed Binaries](Features-Signed-Binaries)
- [Filter Groups (Experimental)](Features-Filter-Groups)
- [Name Expansion](Features-Name-Expansion)

Additionally, there are a few new sub commands to the tool to help with setup and debugging purposes:

First, there is a new `explain-account` command that will attempt to perform basic authentication against AWS with
whatever information is has available to it, and print it out to screen, this is useful for seeing which account is
actually being targeted and what credentials the tool and AWS sees as being used.
[more information](CLI-Usage#aws-nuke-explain-account)

Second, there is a new `explain-config` command that will attempt to parse the config file and print out the information
for the configuration file, such as total resource types, filtered resources types, number of includes or excludes with
optional flags to describe in detail all the resource types that fit the various categories.
[more information](CLI-Usage#aws-nuke-explain-config)
