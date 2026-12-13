# Rendering a HelmRelease with flate

Run from the repository root. Use the owning Flux Kustomization's
`spec.path`, typically `kubernetes/apps/<namespace>/<app>/app`.

In a checkout without Git history, build the head at that path:

```sh
flate build hr <name> --path <app-path> --no-progress
```

If a dependency is missing from the app directory, try the full tree.

```sh
flate build hr <name> -n <namespace> --path kubernetes/apps --no-progress
```

With Git history, try comparing the rendered resources against the base:

```sh
flate diff hr <name> -n <namespace> --base origin/main --path kubernetes/apps --no-progress -o diff
```

If the Git base diff cannot discover the release, build the app in separate
base and head checkouts and compare the outputs. A direct build can omit the
owning Kustomization's components and substitutions. Record any missing
Flux inputs in the review.

Use `--only-kinds <kind>` with `flate build hr` to include specific kinds.
Use `--skip-kinds <kind>` with `flate diff hr` to exclude kinds. Read the
errors and name the affected HelmRelease and input. An error introduced by
the update in the target release is a finding. A source-fetch failure or an
error already present on the base leaves a verification gap.

A render approximates what Flux applies. It omits Secrets and CRDs, can
miss patches on a parent Kustomization, and uses flate's bundled
Kubernetes version. Use the rendered resource names, labels and ports
to search for consumers. If only the head renders, read the old chart
at its exact version and compare with the names and values this
repository uses. Compare both versions before reporting a default
change. A GitHub comparison can include unrelated history when release
refs diverge.
