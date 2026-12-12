# Zena Repo 泽娜源

iOS 15 rootless (Dopamine) jailbreak repo. Architecture: `iphoneos-arm64`.

## Add to Sileo / Zebra

```
https://Nuozena.github.io/zena-repo/
```

## Packages

- 泽娜整合 2.0 (`com.novenazha.nzn`)
- X手势 1.1 (`com.novenazha.xgesture`) - 为旧设备提供 X 手势功能

## Update

Drop new `.deb` into `debs/`, then regenerate indexes:

```bash
dpkg-scanpackages debs /dev/null > Packages
bzip2 -c9k Packages > Packages.bz2
gzip -c9k Packages > Packages.gz
xz -c9k Packages > Packages.xz
# regenerate Release hashes, then commit & push
```
