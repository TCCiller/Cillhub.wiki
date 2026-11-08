# Federation & Linked Mode

Cillhub servers can operate as standalone islands or participate in the federated **Cillhub Network**.

---

## Standalone vs. Connected Mode

### Standalone Mode
* Completely isolated server instance.
* All user accounts, credentials, and servers are stored locally in your node's database.
* No communication with the central Cillhub hub.

### Connected (Linked) Mode
* Your node connects cryptographically to the central **Cillhub Network Hub** (`https://cillhub.cillerian.org`).
* **Hub Single Sign-On (SSO)**: Users who already have an account on the hub can sign into your node with a single click.
* **Public Discovery**: Your node can publish selected public channels or servers to the global Cillhub directory.
* **Direct Messaging Routing**: Users on different linked nodes can exchange end-to-end encrypted direct messages routed through the hub.
* **Decentralized Control**: You remain the sole owner of your server and retain full administrative rights over who joins, permissions, and moderation.

---

## Linking Your Node to the Hub

1. Log into your node as an **Instance Administrator**.
2. Navigate to **Server Settings &rarr; Federation & Updates** (or `/admin/federation`).
3. Obtain a **Link Code** from the Cillhub Hub:
   * Go to `https://cillhub.cillerian.org/settings/links` (or contact the hub administrator).
   * Generate a one-time Link Code.
4. Paste the Link Code into your node's federation panel and click **Link to Hub**.

### How Cryptographic Handshake Works:
```
Node                                                    Hub
  |                                                      |
  |--- POST /federation/link {code, node_url, pubkey} -->|
  |                                                      |
  |<-- GET /.well-known/cillhub (verifies signature) ----|
  |                                                      |
  |<-- 200 OK {node_id, status: "linked"} ---------------|
```

1. Your node generates an Ed25519 cryptographic keypair stored locally in `/data/federation.key` (with restricted permissions `0600`).
2. When submitting the link request, the Hub performs an inbound challenge back to your node's `/.well-known/cillhub` endpoint to verify that your domain authoritatively controls the public key.
3. Once validated, all subsequent communications (heartbeats, user directory sync, telemetry) are signed with your node's private key.

---

## Security & Data Isolation Guarantees

* **Zero Password Sharing**: The hub never sends master user passwords or hashes to nodes. Authentication uses OIDC standard token exchange with PKCE (`code_verifier`).
* **Node Sovereignty**: Node operators cannot read master hub passwords or access private data of other nodes.
* **Revocation & Unlinking**: An administrator can unlink their node at any time from the administration panel, instantly terminating the federation trust relationship.
