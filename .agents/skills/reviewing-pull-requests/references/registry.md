# Inspecting images and OCI charts

In Kritika, use `fetch_oci` to resolve a tag, list tags, or inspect the
digest, platform, config, labels and annotations. Outside Kritika, the following commands require a separately installed
`crane`. This repository does not install it. If it is unavailable, use
an available registry client or release metadata and record which artifact
properties you could not verify.

- `crane ls <registry>/<repo>` lists tags. Tags named after a SHA are
  often signatures or attestations. Compare release tags or pinned digests.
- `crane digest <image>:<tag>` resolves the digest.
- `crane manifest <image>:<tag>` shows a multi-platform image's platforms.
  Check that the image supports the architecture the workload targets.
- `crane config --platform <os/arch> <image>@<digest>` prints the creation
  date, the `org.opencontainers.image.source` label and the
  `org.opencontainers.image.revision` label. Compare both digests for a
  rebuild. The source can be a packaging repository, such as
  `home-operations/containers`. Read its changes at the recorded revision
  alongside the application release notes.
- `crane config <chart>:<version>` prints the chart metadata, including
  `version`, `appVersion` and `sources`. Compare both published versions.

Registry metadata identifies the artifact and what it was built from.
Check compatibility against upstream source and the resources this repo
deploys. Use flate to render the chart.
