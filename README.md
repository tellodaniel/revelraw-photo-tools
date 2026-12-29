# RevelRaw Photo Tools

[Setup and camera datasets](https://revelraw.com/agents) · [Browser tools](https://revelraw.com/tools)

An offline stdio MCP server for Node.js 22.12 or newer. Download the versioned MCPB from [GitHub Releases](https://github.com/tellodaniel/revelraw-photo-tools/releases) and verify its SHA-256 checksum. Alternatively, install the attached npm tarball locally with `npm install ./revelraw-photo-tools-1.1.1.tgz` and use `npx --offline revelraw-photo-tools`. To run the unpacked version, use `node server.cjs`.

Estimate RAW card capacity, check Mac camera support, calculate print size, recommend RevelRaw looks, build shoot searches and generate XMP text. The server includes the RevelRaw 4.13 catalog and editing playbook. It does not open photos, write sidecars, call a network service or collect telemetry. An agent using a cloud model sends previews it opens to that provider. For private shoots, keep previews closed or use a local model.
