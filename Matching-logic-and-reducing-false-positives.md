# Matching logic and reducing false-positives

- Product and keyword matches are case-sensitive.
- Keyword lookups match words in CVE descriptions whereas product lookups look at the actual affected products, as listed by the CVEs. 
- Product lookups use 'startswith' and not an exact match, so a lookup for 'postgresql' returns hits for 'postgresql-<some version>', 'postgresql-libs-<some version>' etc.
    - This has the undesired side-effect, particularly in the case of very short product names, such as `ant`, which would trigger matches for `antivirus`, `antipathy`, and so on.
    - In such cases, instead of doing a product lookup on `ant`, a keyword search for 'Apache Ant' can be done, and it would result in highly relevant matches.
- Keyword lookups are both case-sensitive and 'space' sensitive. A keyword match for `Intel` would pick up a description that says "Vulnerability found in `Intel` chip..." but not "Vulnerability found in the `Intel`liSense'. 
- Excludes are done on exact matches, and not 'startswith', to prevent false-negatives. Note though that a single CVE can list multiple packages, and if you've asked to exclude 'rh-postgresql-7.3.9-2', you'll not see the alert for the same CVE which also lists 'postgresql-7.4.7-2.RHEL4.1' as an affected package. Use the `--exclude` option with care.
