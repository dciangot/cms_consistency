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

### Required: enable `use_lfn2pfn` in `config.yaml`

The lfn2pfn support is **off by default** (so CMS is unchanged) and the shipped/deployed `config.yaml` does not enable it.
On a deterministic RSE without it, the DB dump reads the DID name as a path, which never matches the scanner, so the
run reports **every file dark and nothing missing** (or the DB dump is empty and the check looks "fine" while being
meaningless). Every WP6 davs RSE needs:

```yaml
rses:
  LNL_USERDISK:   # likewise CNAF_USERDISK, NAPOLI_USERDISK, BARI_USERDISK
    dbdump:
      path_root: /
      use_lfn2pfn: true
      lfn2pfn_algorithm: identity   # WP6 RSEs do not use Rucio's default (hash)
```

Also note that `site.sh` copies `config.yaml` only if `/consistency/config.yaml` does not exist yet, so an existing
deployment must be edited (or the file removed) to pick up changes. The RSE key must match the RSE name exactly
(`BARI_USERDISK`, not `BARI_USER_DISK`).
