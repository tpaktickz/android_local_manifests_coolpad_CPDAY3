# CPDAY3 local manifests

Add the Coolpad CPDAY3 device, vendor tree, kernel and patch series to a
LineageOS checkout:

```sh
mkdir -p .repo/local_manifests
cp cpday3.xml .repo/local_manifests/
repo sync -j8
```

The device tree branch must match the LineageOS branch (`lineage-18.1` or
`lineage-24`).  The kernel repository is only used when building the kernel
in-tree; prebuilt `Image.gz` works for the first bring-up.
