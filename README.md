# followupboss-mcp

MCP server connecting AI agents to the Follow Up Boss CRM — built for real estate teams.

---

## What It Does

This is a **Model Context Protocol (MCP) server** that bridges AI agents (like Claude) with the Follow Up Boss CRM. It exposes FUB's API as a set of MCP tools, so an AI agent can read contacts, create leads, update deal stages, send follow-ups, and more — all through natural language instructions.

## Why I Built It

Real estate teams spend huge amounts of time doing data entry in their CRM. I wanted to give agents a way to just *talk* to their pipeline — ask questions, update records, and trigger follow-ups without ever touching the CRM UI. This server is the bridge that makes that possible.

## Tech Stack

- **Node.js** — Runtime environment
- - **Model Context Protocol (MCP)** — Anthropic's open protocol for AI agent tool use
  - - **Follow Up Boss API** — CRM data layer
    - - **npm** — Package management
     
      - ## Setup
     
      - ```bash
        npm install
        ```

        Add your Follow Up Boss API key to your environment or `.env` file, then connect it to your MCP-compatible AI client (e.g., Claude Desktop).

        ---

        Built by [travisanderson206-beep](https://github.com/travisanderson206-beep) — AI Architect · Seattle, WA
