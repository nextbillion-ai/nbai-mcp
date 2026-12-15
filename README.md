# NextBillion.ai MCP Server

> [!WARNING]
> **This project is deprecated and no longer maintained.** The `@nbai/mcp` npm package will not
> receive further releases.
>
> Use the hosted NextBillion.ai MCP server at **https://mcp.nextbillion.io** instead: add the URL to
> your MCP client and sign in with your NextBillion.ai API key. Nothing needs to be installed locally.
> Client setup instructions are in [nextbillion-ai/nextbillion-mcp](https://github.com/nextbillion-ai/nextbillion-mcp).

A Model Context Protocol (MCP) server that provides geolocation, routing, and navigation tools powered by NextBillion.ai APIs.

## Installation

```bash
npx @nbai/mcp
```

## Usage

### With Claude Desktop

Add to your Claude Desktop configuration:

```json
{
  "mcpServers": {
    "nbai": {
      "command": "npx",
      "args": ["@nbai/mcp"],
      "env": {
        "NBAI_API_KEY": "your-api-key-here"
      }
    }
  }
}
```

### Environment Variables

- `NBAI_API_KEY` - Your NextBillion.ai API key (required)

## Available Tools

- **geocode** - Convert addresses to coordinates
- **reverse_geocode** - Convert coordinates to addresses
- **search_places** - Search for places by query
- **place_details** - Get detailed information about a place
- **distance_matrix** - Calculate distances between multiple points
- **directions** - Get routing directions between points
- **navigation** - Get turn-by-turn navigation instructions

## API Key

Get your API key at [NextBillion.ai](https://nextbillion.ai)

## License

MIT