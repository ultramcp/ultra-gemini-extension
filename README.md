# Ultra for Gemini CLI

Extension for [Gemini CLI](https://geminicli.com/docs/extensions/reference/). It adds the remote MCP server `UltraMCP` at `https://www.ultramcp.com/mcp`. OAuth is enabled in `gemini-extension.json`. The file contains no API key or client secret. Ultra registers the client with dynamic client registration.

This repository is the dedicated public install source. `gemini-extension.json` is at the repository root. The Gemini CLI extension gallery crawls repositories that have the `gemini-cli-extension` topic, about once a day, and does not take a separate submission. The source package also lives in [ultramcp/ultra-plugins](https://github.com/ultramcp/ultra-plugins/tree/main/clients/gemini).

## Install

```text
gemini extensions install https://github.com/ultramcp/ultra-gemini-extension
```

From a checkout of this repository:

```text
gemini extensions validate .
gemini extensions install . --consent
```

The install command still asks you to trust the folder. `--consent` skips the third-party warning, not that question. `gemini extensions link .` points the CLI at this directory while you are editing it.

The installed extension name is `ultra`. Restart Gemini CLI after installing. In the session, `/extensions list` shows it, and `/mcp auth UltraMCP` starts sign-in.

## Authentication

The server answers an unauthenticated request with `401` and a `WWW-Authenticate` challenge for `https://www.ultramcp.com/.well-known/oauth-protected-resource/mcp`. Gemini CLI discovers the authorization server, registers a public client, and opens a browser on `http://localhost:<port>/oauth/callback`. Sign in at ultramcp.com. Access follows that person's workspace permissions.

The current CLI schema still accepts `httpUrl` for Streamable HTTP and `oauth.enabled` to turn OAuth on. `httpUrl` is deprecated in favor of `url` with `type` set to `http`; this package keeps `httpUrl` because that field still selects Streamable HTTP. Do not put a client id or client secret in the manifest.

Tokens are stored in `~/.gemini/mcp-oauth-tokens.json`. Run `/mcp auth UltraMCP` again when a token expires. Headless and remote sessions cannot finish the browser redirect.

## Revoke

Run `gemini extensions uninstall ultra`, then delete the `UltraMCP` entry in `~/.gemini/mcp-oauth-tokens.json` if it is still there. That stops this CLI from using the grant. Ultra's authorization server publishes `https://www.ultramcp.com/api/auth/oauth2/revoke` for a client that implements token revocation. This package does not document a connected-apps page.

## Supported versions

Gemini CLI 0.68.0 (the November 2026 release that added the stricter `extensions validate` checks). `oauth.enabled` is the OAuth switch. `httpUrl` still selects Streamable HTTP. Validate prints a deprecation warning and exits 0. Older releases that only document `httpUrl` can load the same manifest. Confirm the copy you install with `gemini extensions validate .`.
