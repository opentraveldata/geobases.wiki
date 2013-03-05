Currently you will see that version numbers update quickly, thanks to all the feedback we are getting at the moment! Thanks!

You can check out the latest news on the [twitter account](https://twitter.com/GeoBasesDev).

There is a _develop_ branch containing the next release of GeoBases, otherwise use the _public_ branch for the stable version.

# Version 5 (new!)

## Summary

The version 5 of GeoBases is in beta. You can check the (rather complete...) release notes [here](https://github.com/opentraveldata/geobases/blob/public/RELEASE_NOTES.rst). 

A few highlights of this new version: 
 - sub-indexes 
 - join clauses 
 - better zsh autocomplete 
 - sources admin mode 
 - beginner's mode 
 - phonetic search 
 - graph display 

## Upgrade guide

There are some backward incompatible changes. Most of them concern some methods who changed names for better consistency accross the API:
* methods named get_something are simple data fetching in the main structure
* methods named find_something are methods iterating over the strucutre to find something having vertain properties (or using an index, geographical or not)

With this rule:
* fuzzyGet was renamed fuzzyFind
* getKeysWhere was renamed findWith

That's about it for the backward incompatible stuff for the [Python API](https://geobases.readthedocs.org).
There are some internal changes who should not affect end users (specially if you play with the [file defining all data sources](https://github.com/opentraveldata/geobases/blob/public/GeoBases/DataSources/Sources.yaml)).

For the command line interface, here is a list of things that might nreak existing stuff:
* -w/--warnings is now -v/--verbose
* -v/--version is now -V/--version
* -g/--gridless is now -d/--disable-grid
* -A/--any is now -O/--or
* -E/--exact-property is now -E/--exact-field
* -F/--fuzzy-property is now -F/--fuzzy-field
* -P/--phonetic-property is now -P/--phonetic-field

## New stuff

New methods have appeared too:
* addIndex, dropIndex, updateIndex, hasIndex to play with indexes
* addGrid, dropGrid, updateGrid, hasGrid to play with the geographical indexation
* phonemes, phoneticFind to perform phonetic searches
* hasJoin, getJoinBase, new ext_field parameter for get, to play with join clauses

For the configuration file, some new options:
* skip to skip the first lines of a file
* limit to limit the number of loaded lines
* url are allowed, zip archives too (temporary files are put in a cache directory)

For the command line interface, here are the notables changes:
* new -g/--graph display, configurable with -G/--graph-fields, -W/--graph-weight, -w/--with-types
* enhance -i/--indexation possibilities to define join clauses and subdelimiters
* to display join fields from external base, use the --show field:external_field syntax
* new -S/--show-additional to add new fields to the default display
* new admin mode with -A/--admin to configure sources (persistent changes)
* new learning mode with -a/--ask to learn of the CLI works


