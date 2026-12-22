# 🛡️ AgentShield

**A local-first security layer for AI agents.**

AgentShield sits between your AI agent and its tools. Every tool call passes through a pipeline that:

1. **Scans for secrets** — API keys, tokens, passwords, connection strings are redacted before they leak
2. **Assesses risk** — each tool call gets a score (0–100) based on configurable rules and heuristics
3. **Blocks dangerous patterns** — recursive deletes, piped shell downloads, fork bombs, and more
4. **Gates on human approval** — medium/high-risk calls pause and wait for an operator to approve or reject
5. **Logs everything** — immutable, queryable audit trail in a local SQLite database

```
AI Agent ──► POST /inspect ──► AgentShield ──► allow / block / require_approval
                                    │
                              Audit Log (SQLite)
                              Approval Queue (SQLite)
```

---

## Quick Start

```bash
# 1. Copy env config
cp .env.example .env

# 2. Install
npm install

# 3. Build
npm run build

# 4. Start
npm start
```

The server starts on `http://localhost:3000` by default.

---

## API Reference

All routes (except `/health`) require an `Authorization: Bearer <key>` header when `AGENTSHIELD_API_KEY` is set in `.env`.

### `POST /inspect`

Submit a tool call for inspection.

```json
{
  "tool": "execute_pwsh",
  "args": { "command": "Get-ChildItem" },
  "agentId": "my-agent",
  "sessionId": "session-abc"
}
```

**Response `200`** — allowed automatically  
**Response `202`** — queued for human approval (check `approvalRequestId`)  
**Response `403`** — blocked

```json
{
  "toolCallId": "uuid",
  "decision": "require_approval",
  "riskScore": 90,
  "riskLevel": "critical",
  "riskFindings": [{ "rule": "...", "reason": "...", "score": 30 }],
  "secretsDetected": false,
  "approvalRequestId": "uuid",
  "message": "Tool call queued for human approval (risk score: 90)"
}
```

---

### `GET /approvals?status=pending`

List approval requests. Filter by `status`: `pending | approved | rejected | timeout | auto_approved | auto_blocked`.

### `POST /approvals/:id/approve`

```json
{ "resolvedBy": "alice" }
```

### `POST /approvals/:id/reject`

```json
{ "resolvedBy": "alice", "rejectionReason": "Not safe in production" }
```

---

### `GET /audit`

Query the audit log.

| Param      | Description            |
|------------|------------------------|
| `tool`     | Filter by tool name    |
| `decision` | `allow/block/require_approval` |
| `agentId`  | Filter by agent ID     |
| `since`    | ISO 8601 date cutoff   |
| `limit`    | Max rows (default 50)  |
| `offset`   | Pagination offset      |

### `GET /audit/stats`

Returns counts by decision and risk level.

### `DELETE /audit/prune`

Removes entries older than `audit.retention_days` from config.

---

### `GET /config`

Returns the currently active config.

### `POST /config/reload`

Hot-reloads `agentshield.config.yaml` from disk.

---

### `GET /health`

```json
{ "status": "ok", "service": "AgentShield", "version": "1.0.0" }
```

---

## Configuration

Edit `agentshield.config.yaml`:

```yaml
risk:
  block_threshold: 80    # score >= this → auto-block
  review_threshold: 50   # score >= this → require human approval

tools:
  - name: "execute_pwsh"
    risk_score: 90
    require_approval: true

  - name: "delete_file"
    risk_score: 85
    require_approval: true

  - name: "read_file"
    risk_score: 10

  - name: "*"           # default fallback
    risk_score: 30
```

### Approval Modes

Set `APPROVAL_MODE` in `.env`:

| Mode     | Behaviour                                           |
|----------|-----------------------------------------------------|
| `auto`   | Use risk thresholds from config *(default)*         |
| `strict` | Every single tool call goes to the approval queue   |
| `audit`  | Allow everything, log everything (no blocking)      |

---

## Secrets Protection

AgentShield scans all tool-call arguments for:

- AWS Access Keys / Secret Keys
- JWT tokens
- GitHub / Slack tokens
- Private key blocks (PEM)
- Generic `api_key`, `password`, `token` fields
- Database connection strings

Matches are **redacted** in logs and audit entries. The actual secret value is never stored.

---

## Architecture

```
src/
├── index.ts           — entry point (bootstrap)
├── app.ts             — Express app setup
├── config.ts          — YAML config loader
├── types.ts           — all TypeScript types
├── logger.ts          — coloured console logger
├── interceptor.ts     — main inspection pipeline
├── riskDetector.ts    — risk scoring engine
├── secretsScanner.ts  — secret redaction
├── approvalGate.ts    — approval queue (SQLite)
├── auditLogger.ts     — audit log (SQLite)
├── middleware/
│   ├── auth.ts        — API key authentication
│   └── errorHandler.ts
└── routes/
    ├── inspect.ts
    ├── approvals.ts
    ├── audit.ts
    └── config.ts
```

---

## Environment Variables

| Variable               | Default                | Description                      |
|------------------------|------------------------|----------------------------------|
| `PORT`                 | `3000`                 | HTTP port                        |
| `HOST`                 | `localhost`            | Bind address                     |
| `AGENTSHIELD_API_KEY`  | *(unset = disabled)*   | API key for authentication       |
| `APPROVAL_MODE`        | `auto`                 | `auto / strict / audit`          |
| `DB_PATH`              | `./data/agentshield.db`| SQLite database path             |
| `CONFIG_PATH`          | `./agentshield.config.yaml` | YAML config file path       |
| `LOG_LEVEL`            | `info`                 | `debug / info / warn / error`    |
