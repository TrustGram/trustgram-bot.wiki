# CLI Auth Generator

The **CLI Auth Generator** is a utility script designed for developers to generate valid Telegram `initData` strings. These strings are required for the `X-Init-Data` header when testing the TrustGram API via Swagger UI, `curl`, or other HTTP clients.

Since the `DEBUG` mode (which previously bypassed authentication) has been removed, this tool is the standard way to simulate a logged-in user during local development.

---

## Usage

The script is located at `scripts/gen_auth.py`. It requires the `BOT_TOKEN` to be present in your `.env` file.

### Basic Command

```bash
python scripts/gen_auth.py --user-id 123456 --username my_dev_user
```

### Full Options

| Flag | Short | Description | Default |
| --- | --- | --- | --- |
| `--user-id` | `-i` | **Required.** Telegram User ID. | — |
| `--username` | `-u` | Telegram username. | None |
| `--first-name` | `-f` | User's first name. | `Dev` |
| `--last-name` | `-l` | User's last name. | `User` |
| `--auth-date` | `-d` | Unix timestamp for `auth_date`. | Current time |
| `--env` | — | Path to `.env` file. | `.env` |
| `--help` | `-h` | Show help message. | — |

---

## Step-by-Step Testing Guide

1. **Generate the Header**:
   Run the script and copy the generated string.

   ```bash
   python scripts/gen_auth.py -i 999 -u tester
   ```

2. **Open Swagger UI**:
   Ensure your local server is running (`uvicorn app.main:app`) and navigate to `http://127.0.0.1:8000/docs`.

3. **Authorize**:
   Click on the **"Authorize"** button (or go directly to the `/api/v1/auth/me` endpoint).

4. **Set the Header**:
   Paste the generated string into the `X-Init-Data` field.

5. **Execute**:
   Call the endpoint. The server will validate the HMAC signature and return your mock user data.

---

## How it Works

The script replicates the Telegram Mini App authentication process:

1. It constructs a `user` JSON object.
2. It builds a "data-check string" by sorting all fields alphabetically.
3. It computes a secret key using the `BOT_TOKEN`.
4. It generates an HMAC-SHA256 hash.
5. It returns a URL-encoded query string containing the fields and the signature.

For more details on the security implementation, see [Security Model](Security-Model).
