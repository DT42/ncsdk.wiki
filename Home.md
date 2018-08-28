Both amd64 and armel are supported:

```
# Build ncsdk package
$ cd ncsdk-<arch>
$ dpkg-buildpackage -b -us -uc

# Build Python wrapper package
$ cd api
$ dpkg-buildpackage -b -us -uc
```