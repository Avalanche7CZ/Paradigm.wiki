# WebEditor

The WebEditor is separate from the embedded Local Dashboard. It creates a temporary browser session through Paradigm's external editor service and uses a live socket for applying configuration changes.

## Open the editor

The normal command is:

```text
/editor
```

The same editor branch is available under `/paradigm editor`. Both require `paradigm.editor`; the console is allowed.

Useful trust commands are:

```text
/paradigm editor trust <nonce>
/paradigm editor untrust [key-hash|all]
/paradigm editor trusted
```

The browser connection presents a nonce before a public key is trusted. Trust only a browser/editor you control. Trusted keys can be removed with `untrust`.

## External service and security

The editor uses the configured Paradigm Bytebin/Bytesocks service, not the local dashboard port. It is intended for editing supported configuration data remotely. A failed upload is retried, and payloads are validated before upload.

Private files and secrets are rejected at the upload boundary. In particular, storage credentials/passwords, dashboard/session data, permission/private state, and tokens must not be sent to the external editor service. The editor does not provide unrestricted filesystem editing.

Use the Local Dashboard instead when you want the browser to connect directly to the Minecraft server and keep the workflow entirely local/private.

## Local test endpoint

`webEditorTestUrl` in `config/paradigm/main.json` switches the editor link to the local test endpoint `http://localhost:8083`. Leave it `false` for the production editor service.

WebEditor sessions and configuration applications are audited. Never post session URLs, nonces, trusted-key hashes, SQL passwords, or browser cookies in public support requests.
