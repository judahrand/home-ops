# Rendering a HelmRelease with flate

Run from the repository root. Render the HelmRelease with the values
and source this repository gives Flux.

When Git history is available, compare against the base revision:

```sh
flate diff hr <name> --base origin/main --path kubernetes/apps/<namespace> --no-progress -o diff
```

For a checkout without history, render the head:

```sh
flate build hr <name> --path kubernetes/apps/<namespace> --no-progress
```

If a cross-namespace Flux dependency blocks the render, use the full
application tree and select the HelmRelease by namespace:

```sh
flate build hr <name> -n <namespace> --path kubernetes/apps --no-progress
```

If flate cannot discover an ExternalArtifact-backed release from the
namespace, read the owning Flux Kustomization's `spec.path` and render
that directory directly. For example:

```sh
flate build hr omada-controller --path kubernetes/apps/selfhosted/omada-controller/app --no-progress
```

A direct build can omit the owning Flux Kustomization's substitutions
and components. If `flate diff hr --base` also fails to find the release,
run the same direct build in separate base and head checkouts and
compare the output. Record any missing Flux inputs in the review.

When the output is large, limit it with `--only-kinds <kind>`. Read the
errors and name the affected HelmRelease and input. An error introduced
by the update in the target release is a finding. A source-fetch failure or an error
already present on the base leaves a verification gap.

A render approximates what Flux applies. It omits Secrets and CRDs, can
miss patches on a parent Kustomization, and uses flate's bundled
Kubernetes version. Use the rendered resource names, labels and ports
to search for consumers. If only the head renders, read the old chart
at its exact version and compare with the names and values this
repository uses. Compare both versions before reporting a default
change. A GitHub comparison can include unrelated history when release
refs diverge.
