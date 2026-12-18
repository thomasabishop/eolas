---
tags: [AI]
---

# MCP protocol

In essence, an agreed standard for creating wrapper libraries that enable agents
to call APIs. Instead of writing custom glue code that enables the API to
authenticate and query resources, you use the structure of the protocol that
multiple providers and agents can understand.

It was created by Anthropic but handed over for management by a foundation.

There are SDKs for TypeScript and Python.

## An example

You have an API that you want your agent to be able to access (for instance, the
public Meteo weather API). You write a server like so:

```ts
// weather-server.ts
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import { z } from "zod";

const server = new McpServer({ name: "weather", version: "1.0.0" });

server.registerTool(
  "get_current_temperature",
  {
    description: "Get the current temperature in °C for a latitude/longitude",
    inputSchema: { latitude: z.number(), longitude: z.number() },
  },
  async ({ latitude, longitude }) => {
    // Ordinary API call: MCP just wraps it
    const res = await fetch(
      `https://api.open-meteo.com/v1/forecast?latitude=${latitude}&longitude=${longitude}&current=temperature_2m`,
    );
    const data = await res.json();
    return {
      content: [{ type: "text", text: `${data.current.temperature_2m}°C` }],
    };
  },
);

await server.connect(new StdioServerTransport());
```

Then when you an agent, "what is the temperature in New York", Claude Code (for
example) would cleck its tools, find `get_current_temperature` and, based on the
description, choose to use it. The API call etc is abstracted and you would just
get back "the temperature in New York is X".

> For me, the relevance of this is that, whilst it removes friction, it also
> provides a way of controlling or _steering_ which resources are consulted
> which provides additional oversight when the agent is working autonomously.
