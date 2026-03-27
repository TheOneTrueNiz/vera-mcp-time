# VERA MCP Time

Standalone MCP server extracted from the Vera monorepo.

## What It Does

A dependency-free MCP time server that returns current time, date, timezone, ISO timestamp, unix epoch, and formatted output.

## Run



The server speaks stdio JSON-RPC / MCP and is intended to be launched by an MCP host.

## Notes

- No secrets or local runtime memory are bundled in this repository.
- This repo is a standalone distribution copy; Vera keeps its integrated copy in the main monorepo.
