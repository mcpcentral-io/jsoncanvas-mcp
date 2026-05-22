# Security Policy

## Reporting a vulnerability

Please report security vulnerabilities **privately** — do not open public GitHub issues for
security reports.

- Preferred: open a [GitHub Security Advisory](https://github.com/mcpcentral-io/jsoncanvas-mcp/security/advisories/new)
  on this repository.
- Or email **security@mcpcentral.io** with details and reproduction steps.

We aim to acknowledge reports within 3 business days and to provide a remediation timeline after
triage. Please give us a reasonable window to address the issue before any public disclosure.

## Scope

This repository hosts the public registry listing and documentation for the hosted JSON Canvas MCP
server at `https://jsoncanvas.mcpcentral.io/mcp`. Relevant concerns include authentication/
authorization (Microsoft Entra OAuth via the MCPCentral gateway), per-user data isolation, input
validation, and the PNG-export rendering path.

## Good to know

- The endpoint requires a valid Entra-issued bearer token; canvases are isolated per authenticated user.
- Tool inputs are schema-validated with strict size/count caps; search is bounded.
- The PNG exporter renders untrusted canvas content under a network-blocking Content-Security-Policy
  with subrequests aborted, to prevent server-side request forgery.
