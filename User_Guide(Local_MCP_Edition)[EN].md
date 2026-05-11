# User Guide (Local MCP Edition) [English]

> Network Sketcher Local MCP exposes the same engine through a local **Model Context Protocol** server, so AI agents (Cursor / Claude Code) can drive network design via tool calls.
> Introduced in Ver 3.1.0.

The full reference for this edition lives in the project [README](https://github.com/cisco-open/network-sketcher#network-sketcher-local-mcp). This page is a curated entry point; each link below jumps directly to the relevant README section.

## 0. Overview

- [What is Network Sketcher Local MCP?](https://github.com/cisco-open/network-sketcher#what-is-network-sketcher-local-mcp)
- [Architecture (Local MCP)](https://github.com/cisco-open/network-sketcher#architecture-local-mcp)

## 1. Requirements & Limitations

- [Requirement (Local MCP)](https://github.com/cisco-open/network-sketcher#requirement-local-mcp)
- [Limitations (Local MCP)](https://github.com/cisco-open/network-sketcher#limitations-local-mcp)

## 2. Installation & Configuration

- [Installation (Local MCP)](https://github.com/cisco-open/network-sketcher#installation-local-mcp)
- [Configuration (`mcp_config.json`)](https://github.com/cisco-open/network-sketcher#configuration-mcp_configjson)

## 3. Connecting an AI Client

- [Connection Examples (Cursor / Claude Code)](https://github.com/cisco-open/network-sketcher#connection-examples)
- [Master File Format: `.nsm` Only](https://github.com/cisco-open/network-sketcher#master-file-format-nsm-only)

## 4. What the Server Exposes

- [Exposed Tools](https://github.com/cisco-open/network-sketcher#exposed-tools)
- [Exposed Prompts](https://github.com/cisco-open/network-sketcher#exposed-prompts)
- [Exposed Resources](https://github.com/cisco-open/network-sketcher#exposed-resources)

## 5. Typical Workflow

- [Workspace Selection (Cross-Platform)](https://github.com/cisco-open/network-sketcher#workspace-selection-cross-platform)
- [Typical Usage Flow (Local MCP)](https://github.com/cisco-open/network-sketcher#typical-usage-flow-local-mcp)
- [Migrating Existing `.xlsx` Masters (Local MCP)](https://github.com/cisco-open/network-sketcher#migrating-existing-xlsx-masters-local-mcp)

## 6. Safety & Troubleshooting

- [Safety Mechanisms (Local MCP)](https://github.com/cisco-open/network-sketcher#safety-mechanisms-local-mcp)
- [Troubleshooting (Local MCP)](https://github.com/cisco-open/network-sketcher#troubleshooting-local-mcp)

## See also

- [Release notes](https://github.com/cisco-open/network-sketcher/releases)
- [Demo video](https://github.com/cisco-open/network-sketcher/tree/main#demo)
- [Online Edition User Guide](https://github.com/cisco-open/network-sketcher/wiki/User_Guide(Online_Edition)%5BEN%5D)
- [Offline Edition User Guide](https://github.com/cisco-open/network-sketcher/wiki/User_Guide(Offline_Edition)%5BEN%5D)
