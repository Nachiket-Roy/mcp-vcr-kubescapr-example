# mcp-vcr-kubescapr-example

Example repository demonstrating [MCP-VCR](https://github.com/Nachiket-Roy/mcp-vcr) contract testing against [Kubescape](https://github.com/kubescape/kubescape) (`kubescape mcpserver`).

## Baseline Snapshot

- **File**: `snapshots/kubescape-master.yaml`
- **Kubescape commit**: `24056367` (`master`)
- **Transport**: `stdio`
- **Tools discovered**: 47

Generated with:

```bash
mcp-vcr generate --no-call --yes -o snapshots/kubescape-master.yaml -- kubescape mcpserver
```

## Quick Start

Replay and diff against a Kubescape binary:

```bash
mcp-vcr replay snapshots/kubescape-master.yaml -- kubescape mcpserver
```
