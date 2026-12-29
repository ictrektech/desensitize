# desensitize VOS package

## Immediate VOS publication

The release administrator configures `VOS_DISPATCH_TOKEN` in the restricted `vos-appstore` environment. Store credentials stay exclusively in `ictrektech/vos-publisher`.

The release workflow submits the release digest to the central publisher and waits for the stable download to match the packaged bytes. Check the appstore job for the delivery link. If it fails, retry the failed job for the same release. Developers need no local dispatch credentials or central repository access.

### VOS dependency lookup

Packaging reads [verified stable versions](https://github.com/ictrektech/vos-publisher/tree/catalog/versions)
without a source repository token. If a record is missing or invalid, check the
publisher's delivery result and run `catalog-sync` before retrying.
