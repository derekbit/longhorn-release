# Longhorn Release

This repository is for automating Longhorn releases through GitHub actions, including regular releases, preview releases, and sprint releases.
Additionally, it also supports some extra repository and CI operations.

* [Release Process](#release-process)
* [Create a Release](#create-a-release)
* [Mirror Images](#mirror-images)

## Release Process

To create a release, run a release workflow. The common steps for each workflow are outlined below, though they may vary slightly for different release types.
For the precise steps, please refer to the workflow file for each release type.

1. Set up the git environment.
2. Clone this repository.
3. Retrieve branch, tag, and milestone parameters of the planned release.
4. Update the version file in each branch-based repository.
5. Create and merge a release pull request for longhorn/longhorn and longhorn/chart repositories separately.
6. Gather artifacts, including charts.tar.gz and longhorn-images.txt.
7. Create a tag for each branch-based repository.
8. Generate a changelog.
9. Create a draft release note on longhorn/longhorn until branch-based images are successfully built.

*__How to do if a failure happens during the release?__*

If any step fails, rerun the process after resolving the failure.
For step 7, the tag of each repository branch will be recreated automatically,
eliminating the need for manual intervention before rerunning the workflow, except for deleting the already created draft release on longhorn/longhorn.

If any image build fails on https://drone-publish.longhorn.io/,
which is our build service for creating and publishing Longhorn container images to Docker Hub, resolve the issue or rerun the failed build if it's flaky.
Additionally, create a ticket for the flaky issue and share it with the team.

*__What is the next after the workflow is complete?__*

After the workflow is completed, the draft release is ready. Update it if necessary, and publish it as a preview or regular release if it's generally available.

## Create a Release

### Regular release

Run the `Release` workflow by providing the following parameters.

| Parameter                         | Example                           |
| --------------------------------- | --------------------------------- |
| Branch:Tag:Milestone:PreviousTag  | `v1.6.x:v1.6.0-rc1:v1.6.0:v1.5.0` |

Check [the workflow file](.github/workflows/release.yml) to understand the detailed steps.

### Preview release

Run the `Release - Preview` workflow by providing the following parameters.

| Parameter                         | Example                           |
| --------------------------------- | --------------------------------- |
| Branch:Tag:Milestone:PreviousTag  | `v1.6.x:v1.6.0-rc1:v1.6.0:v1.5.0` |

Check [the workflow file](.github/workflows/release-preview.yml) to understand the detailed steps.

### Sprint release

Run the `Release - Sprint` workflow by providing the following parameters. This will be set to automatically run on a (bi)weekly cadence.

Check [the workflow file](.github/workflows/release-sprint.yml) to understand the detailed steps.

## Mirror Images

Run the `Mirror images` workflow to mirror CSI sidecar and support-bundle-kit images to `docker.io/longhornio`. Fill in the tag of each image to mirror; an image whose tag is left empty is skipped.

| Parameter                   | Source                                                  | Destination                                      |
| --------------------------- | ------------------------------------------------------- | ------------------------------------------------ |
| `csi-attacher`              | `registry.k8s.io/sig-storage/csi-attacher`              | `docker.io/longhornio/csi-attacher`              |
| `csi-provisioner`           | `registry.k8s.io/sig-storage/csi-provisioner`           | `docker.io/longhornio/csi-provisioner`           |
| `csi-resizer`               | `registry.k8s.io/sig-storage/csi-resizer`               | `docker.io/longhornio/csi-resizer`               |
| `csi-snapshotter`           | `registry.k8s.io/sig-storage/csi-snapshotter`           | `docker.io/longhornio/csi-snapshotter`           |
| `csi-node-driver-registrar` | `registry.k8s.io/sig-storage/csi-node-driver-registrar` | `docker.io/longhornio/csi-node-driver-registrar` |
| `livenessprobe`             | `registry.k8s.io/sig-storage/livenessprobe`             | `docker.io/longhornio/livenessprobe`             |
| `support-bundle-kit`        | `docker.io/rancher/support-bundle-kit`                  | `docker.io/longhornio/support-bundle-kit`        |

Before mirroring, the workflow verifies the upstream signature of the source image: the `registry.k8s.io` images must be signed by `krel-trust@k8s-releng-prod.iam.gserviceaccount.com`, or they are not mirrored. `rancher/support-bundle-kit` is not signed upstream, so it is mirrored with a warning; if it becomes signed, it is not mirrored until its signer is configured in the workflow.

The workflow copies the whole multi-arch image index and keeps its digest. If the destination tag already points to the same digest, the copy is skipped; if it points to a different digest, the workflow fails unless `overwrite` is enabled.

Each mirrored image index is signed with [Cosign](https://docs.sigstore.dev/cosign/) keyless signing using the GitHub Actions OIDC identity of the workflow. Verify a mirrored image with cosign v3.1.0 or later:

```bash
cosign verify docker.io/longhornio/csi-attacher:${TAG} \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-identity "https://github.com/longhorn/release/.github/workflows/mirror-images.yml@refs/heads/main"
```

Check [the workflow file](.github/workflows/mirror-images.yml) to understand the detailed steps.
