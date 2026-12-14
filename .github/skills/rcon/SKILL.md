---
name: rcon
description: Configure and use Minecraft Java Edition RCON for remote server administration, command execution, and response parsing.
---

# Minecraft RCON

Use this skill when a task involves remotely administering a Minecraft Java Edition server through RCON.

## Security rules

- Never expose RCON directly to the public internet. RCON is unencrypted and vulnerable to interception and man-in-the-middle attacks.
- Prefer a private network, firewall allowlist, VPN, or an SSH tunnel.
- Use a strong, unique password and keep it in a secret manager or environment variable.
- Never print, commit, or log the RCON password.
- Disable RCON when it is not needed.
- Treat commands received from users or external systems as untrusted input; allowlist commands where possible.

## Server configuration

Edit `server.properties`, then restart or reload the server as required by the server software:

```properties
enable-rcon=true
rcon.password=<strong-secret>
rcon.port=25575
broadcast-rcon-to-ops=false
```

The documented default port is `25575`. Bind and firewall the port so only trusted clients can reach it.

## Protocol

Minecraft Java Edition implements the Source RCON protocol over TCP. Integers are little-endian.

Each packet contains:

| Field | Type | Notes |
| --- | --- | --- |
| Length | int32 | Number of bytes remaining in the packet |
| Request ID | int32 | Client-generated correlation ID |
| Type | int32 | `3` login, `2` command, `0` response |
| Payload | bytes | NULL-terminated text |
| Padding | byte | NULL |

Encode and decode packet lengths carefully. Read exactly the declared packet length; never assume one TCP read equals one RCON packet.

## Login and commands

1. Connect to the configured TCP host and port.
2. Send a type `3` login packet whose payload is the password.
3. Confirm the response has the same request ID. A request ID of `-1` means authentication failed.
4. Send type `2` packets containing server commands, without the leading `/`.
5. Match responses by request ID and close the connection when finished.

Example command payload:

```text
time set 0
```

Many commands return an empty response. RCON does not reliably distinguish an unknown command from a command with no output.

## Response fragmentation

Command output can span multiple response packets. Minecraft commonly sends response payloads up to 4096 bytes, with a shorter final packet, but packet boundaries alone are not a fully reliable end-of-response signal.

Use an RCON library that handles fragmentation, or use a documented completion strategy such as a follow-up command that produces a small response. Apply read timeouts and bound accumulated output to avoid hangs or memory exhaustion.

Some servers include color codes using byte `0xA7` followed by a formatting byte. Decode according to the server/library requirements, or remove formatting codes before displaying plain text.

## Operational handling

- Use connection and read timeouts.
- Retry only transient connection failures, with bounded exponential backoff.
- Do not blindly retry commands that may have side effects.
- Correlate responses with request IDs.
- Redact credentials and sensitive command output in logs.
- Return authentication, timeout, protocol, and command errors explicitly.

## Source

Protocol notes, configuration examples, and security warnings are adapted from the [Minecraft Wiki: RCON](https://minecraft.wiki/w/RCON), licensed under [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/). Server implementations and protocol edge cases can vary; verify behavior against the target software.
