# mcp-vcr-kubescapr-example

Example repository demonstrating [MCP-VCR](https://github.com/MCP-VCR/mcp-vcr) contract testing against [Kubescape](https://github.com/kubescape/kubescape) (`kubescape mcpserver`).

## Baseline Snapshot

- **File**: `snapshots/kubescape-master.yaml`
- **Kubescape commit**: `2405636` (`master`)
- **Transport**: `stdio`
- **Tools discovered**: 51 (up from 47 in an earlier `master` snapshot—caught automatically by `drift-check`)

Generated with:

```bash
mcp-vcr generate --no-call --yes -o snapshots/kubescape-master.yaml -- kubescape mcpserver
```

## Quick Start

Replay and diff against a Kubescape binary:

```bash
mcp-vcr replay snapshots/kubescape-master.yaml -- kubescape mcpserver
```
