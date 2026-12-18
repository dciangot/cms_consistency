The images are automatically built by the github action .github/workflow/release-images.yml
on creating a tag of the form release-<major_version>.<minor_version>.<patch_version> (e.g. release-1.0.0)

This will create and upload the image with name `rucio-consistency:<major_version>.<minor_version>.<patch_version>` to the container repository.


To manually build the images, you can run the following commands:
1. Modify the `CONSISTENCY_VERSION` in the build_image.sh script to the desired version
2. Set the container repository url ( we use a harbour registry, `HARBOR`)   
3. Login to registry
    ```
    docker login <registry_url>
    ```
    or similarly for podman
    ```
    podman login <registry_url>
    ```
4. Run the `build_image.sh` script from the docker directory
    ```
    ./build_image.sh
    ```

## Deterministic RSEs (non-CMS): physical path vs. DID name

The consistency check compares the paths found on storage with the replicas in the Rucio DB. For CMS the DID name
is the path (`/store/...`), but on deterministic RSEs the path is `lfn2pfn(scope, name)`, e.g. `user.foo:bar` ->
`/user/foo/bar` with the `identity` algorithm. Without translation every file is reported dark *and* missing.

Per RSE in `config.yaml`:

```yaml
rses:
  CNAF_USERDISK:
    dbdump:
      path_root: /
      use_lfn2pfn: true            # compute the physical path with Rucio's lfn2pfn
      lfn2pfn_algorithm: identity  # same as the RSE's lfn2pfn_algorithm attribute (default: "hash" via Rucio policy)
```

`rce_db_dump -M <file>` also writes `<path> <scope> <name>`, which `declare_missing.py -M` uses to declare the right
DID (scope included). `declare_dark.py` no longer sends a scope (dark files are unknown to Rucio).

`DRY_RUN=1 site.sh <RSE>` passes `-d` to the three actions (missing, dark, empty dirs): everything is computed and
listed, nothing is declared, quarantined or removed.
