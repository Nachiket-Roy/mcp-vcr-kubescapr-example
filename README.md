# mcp-vcr-kubescapr-example

Example repository demonstrating [MCP-VCR](https://github.com/MCP-VCR/mcp-vcr) contract testing against [Kubescape](https://github.com/kubescape/kubescape) (`kubescape mcpserver`).

## Baseline Snapshot (Schema Contract)

- **File**: `snapshots/kubescape-master.yaml`
- **Kubescape commit**: `2405636` (`master`)
- **Transport**: `stdio`
- **Tools discovered**: 51 (up from 47 in an earlier `master` snapshot—caught automatically by `drift-check`; the Kubescape docs list 37)

Generated with:

```bash
mcp-vcr generate --no-call --yes -o snapshots/kubescape-master.yaml -- kubescape mcpserver
```

## Live `kind` Cluster Session

- **Recorded session**: `sessions/kind-cluster-session.yaml`
- **Normalized golden snapshot**: `snapshots/kind-cluster-session_golden.yaml`
- **Operator**: `kubescape-operator` `1.42.0` on `kind` (`v1.30.0`)
- **Tools recorded**:
  - `list_frameworks`
  - `list_configuration_security_scan_summaries`
  - `run_framework_security_scan` (`nsa`, `kubescape` namespace)

## Quick Start

Replay the baseline snapshot against a Kubescape binary:

```bash
mcp-vcr replay snapshots/kubescape-master.yaml -- kubescape mcpserver
```

## CI Workflow

[.github/workflows/mcp-vcr.yml](.github/workflows/mcp-vcr.yml) runs two jobs:

- **`replay`** (on `push` and `pull_request`): replays `snapshots/kubescape-master.yaml` against `kubescape mcpserver`.
- **`drift-check`** (nightly and `workflow_dispatch`): builds Kubescape `master`, regenerates the snapshot, and runs `mcp-vcr diff` against `snapshots/kubescape-master.yaml`.
