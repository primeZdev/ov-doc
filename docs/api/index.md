# 🔌 OVPanel API Documentation

Use these REST APIs for scripts and management tools.

## Base URL

```text
https://example.com
```

The default API path is:

```text
https://example.com/api
```

## Authentication

All protected endpoints require a JWT token. Sign in to an admin account first:

<details>
<summary>Login request and response</summary>

```http
POST /api/login
Content-Type: application/x-www-form-urlencoded

username=admin&password=YOUR_PASSWORD
```

```bash
curl -X POST "https://example.com/api/login" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=admin&password=YOUR_PASSWORD"
```

```json
{
  "access_token": "eyJ...",
  "token_type": "bearer"
}
```

</details>

Send the token in every protected request:

<details>
<summary>Authorization example</summary>

```http
Authorization: Bearer eyJ...
```

```bash
curl "https://example.com/api/users/" \
  -H "Authorization: Bearer eyJ..."
```

</details>


## General Response Format

<details>
<summary>Response structure</summary>

```json
{
  "success": true,
  "msg": "Result description",
  "data": {}
}
```

</details>

A failed operation usually has `success=false` and an error message. Authentication errors normally use HTTP status `401`.

---

## Login

| Method | Path | Description |
|---|---|---|
| `POST` | `/api/login` | Sign in as an admin and receive a JWT token |

The login form must use `application/x-www-form-urlencoded`; JSON is not accepted.

<details>
<summary>Response example</summary>

```json
{
  "access_token": "eyJ...",
  "token_type": "bearer"
}
```

</details>

---

## Users

All paths in this section correspond to `/api/users` and usually require the token header.

### Get All Users

```http
GET /api/users/
Authorization: Bearer TOKEN
```

The main admin can see all users, while a regular admin can see only their own users.

<details>
<summary>Response example</summary>

```json
{
  "success": true,
  "msg": "Users retrieved successfully",
  "data": [
    {
      "name": "customer-1001",
      "is_active": true,
      "is_online": false,
      "total": 10,
      "used": 2.5,
      "expiry_date": "2026-12-31",
      "owner": "owner",
      "uuid": "550e8400-e29b-41d4-a716-446655440000"
    }
  ]
}
```

</details>

### Create User

```http
POST /api/users/
Authorization: Bearer TOKEN
Content-Type: application/json
```

<details>
<summary>Request body and response example</summary>

```json
{
  "name": "customer-1001",
  "total": 10,
  "used": 0,
  "expiry_date": "2026-12-31"
}
```

Important rules:

- `name` must be between 3 to 10 characters long.
- `expiry_date` must be in ISO date format, like `2026-12-31`.
- `total` is the traffic limit; currently, it has a numeric value.
- If the name already exists, the request will return with `success=false`.

```json
{
  "success": true,
  "msg": "User created successfully",
  "data": "customer-1001"
}
```

</details>

The `data` value in the create response may be `null` for regular admins; the `uuid` identifier can be obtained from the user list.

### Edit User

```http
PUT /api/users/{uuid}
Authorization: Bearer TOKEN
Content-Type: application/json
```

<details>
<summary>Request body example</summary>

```json
{
  "name": "customer-1001",
  "total": 20,
  "used": 2.5,
  "expiry_date": "2027-01-31",
  "status": true
}
```

</details>

`expiry_date` is optional but must be in ISO format if provided. The user status on the Nodes will also be updated when editing.

### Change User Status

```http
PUT /api/users/{uuid}/status
Authorization: Bearer TOKEN
Content-Type: application/json
```

<details>
<summary>Request body example</summary>

```json
{
  "name": "customer-1001",
  "status": false,
  "expiry_date": "2027-01-31",
  "total": 20,
  "used": 2.5
}
```

</details>

### Delete User

```http
DELETE /api/users/{uuid}
Authorization: Bearer TOKEN
```

Deletion only occurs if the user is successfully removed from all Nodes.

### Reset User Usage

```http
GET /api/users/{uuid}
```

This endpoint resets the user’s usage to zero. In the current implementation, `Authorization` is not required to call it.

<details>
<summary>Response example</summary>

```json
{
  "success": true,
  "msg": "User usage reset successfully",
  "data": null
}
```

</details>

!!! warning "Shared Sample Paths"
    The `uuid` name in the samples may match the actual user ID. Never replace the API `name` with the user UUID.

---

## Subscription and Config Download

### Subscription Page

```http
GET /sub/{uuid}
```

This endpoint returns the HTML subscription page for the user. The default path is controlled by the `SUBSCRIPTION_PATH` setting; it may vary.

### Download OVPN Config

```http
GET /sub/download/{uuid}/{node_name}
```

This endpoint returns the config file for a specific Node.

---

## Nodes

### List Nodes

```http
GET /api/nodes/
Authorization: Bearer TOKEN
```

The exact fields in the Node output depend on the connected Nodes' status; they usually include name, address, status, and integration information.

### Add Node

```http
POST /api/nodes/
Authorization: Bearer TOKEN
Content-Type: application/json
```

```json
{
  "name": "iran-1",
  "address": "203.0.113.10",
  "tunnel_address": "10.8.0.1",
  "protocol": "tcp",
  "ovpn_port": 1194,
  "port": 8080,
  "key": "minimum-10-and-max-40-char",
  "status": true,
  "set_new_setting": false
}
```

### Edit Node

```http
PUT /api/nodes/{node_id}
Authorization: Bearer TOKEN
Content-Type: application/json
```

The request body is similar to the `POST` method.

### Node Status

```http
GET /api/nodes/{node_id}/status/
Authorization: Bearer TOKEN
```

### Node Logs

```http
GET /api/nodes/{node_id}/logs/?lines=100&follow=false&level=
Authorization: Bearer TOKEN
```

Query parameters:

| Parameter | Type | Default | Description |
|---|---:|---:|---|
| `lines` | number | `100` | Number of log lines |
| `follow` | boolean | `false` | Continue following the log |
| `level` | string | empty | Filter by log level |

### Delete Node

```http
DELETE /api/nodes/{node_id}
Authorization: Bearer TOKEN
```

### Download Config from Node

```http
GET /api/nodes/ovpn/{uuid}/{node_id}
Authorization: Bearer TOKEN
```

---

## Admins

These endpoints are only for the main admin unless specified otherwise with separate permissions.

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/admin/` | List admins and the number of users for each |
| `POST` | `/api/admin/` | Create an admin |
| `PUT` | `/api/admin/` | Edit an admin by Username |
| `DELETE` | `/api/admin/{username}` | Delete an admin |

<details>
<summary>Admin creation example</summary>

```json
{
  "username": "seller1",
  "password": "strong-password"
}
```

</details>

Admin names must be 3 to 10 characters, and passwords 6 to 20 characters long.

---

## Server Information and Settings

| Method | Path | Token Required | Description |
|---|---|---|---|
| `GET` | `/api/server/settings` | Yes | Subscription settings and public address |
| `GET` | `/api/server/info` | Yes | CPU, RAM, Disk, and uptime |
| `GET` | `/api/server/check-update` | Yes | Check for new version on GitHub |
| `GET` | `/api/server/backup` | Yes | Create SQLite backup |
| `GET` | `/api/server/backups` | Yes | List backups |
| `GET` | `/api/server/backup/download/{filename}` | Yes | Download backup |
| `DELETE` | `/api/server/backup/{filename}` | Yes | Delete backup |
| `POST` | `/api/server/backup/restore` | Yes | Restore backup by uploading a file |

Backups and restoration are only allowed for the main admin.

<details>
<summary>Backup restore example</summary>

```bash
curl -X POST "https://example.com/api/server/backup/restore" \
  -H "Authorization: Bearer eyJ..." \
  -F "file=@ov-panel_backup_20261213_120000.db"
```

</details>

---

## API Integration

The API can be used from bots and automation scripts in Python, Node.js, shell scripts, or any HTTP-capable application.

- Store authentication tokens in environment variables or a secret manager.
- Limit access by using a separate regular admin account for bots and integrations.
- Validate subscription names, payment state, traffic limits, and expiry dates before creating users.
- Use timeouts and retries, and handle HTTP errors and API `success=false` responses.
- Use HTTPS in production. Backup files and tokens contain sensitive data.
- To create a subscription link, use:

<details>
<summary>Subscription link format</summary>

```text
https://example.com/sub/{uuid}
```

Retrieve the UUID from the user list and match it to the user's name.

</details>
