# sso-login-all

Log into all your AWS SSO orgs at once. Skips the ones you're already logged into.

```bash
$ sso-login-all
✓ fizz@ramparts
→ fizz@ferkakta
✓ ramparts-govcloud
✓ fizz@fdsapro
Done. 1 logged in, 3 skipped.
```

I work across four AWS organizations, each with its own Identity Center instance. Four `aws sso login` commands every morning, four browser tabs, four approvals. `sso-login-all` reads your `~/.aws/config`, finds every `[sso-session]` block, checks the token cache, and only opens a browser for the expired ones.

## Install

```bash
curl -o ~/.local/bin/sso-login-all \
  https://raw.githubusercontent.com/fizz/sso-login-all/main/sso-login-all
chmod +x ~/.local/bin/sso-login-all
```

Needs `python3` and AWS CLI v2.

## Usage

```bash
sso-login-all                          # all sessions
sso-login-all my-org govcloud          # specific sessions
sso-login-all --list                   # show what's valid and what's expired
```

Session names match the `[sso-session <name>]` blocks in your config.

## Setup

Your `~/.aws/config` needs named SSO sessions. If you're putting `sso_start_url` directly in profile blocks, pull it out into a session and reference it:

```ini
[sso-session my-org]
sso_start_url = https://my-org.awsapps.com/start
sso_region = us-east-1
sso_registration_scopes = sso:account:access

[profile my-org-admin]
sso_session = my-org
sso_account_id = 123456789012
sso_role_name = AdministratorAccess
region = us-east-1
```

One session per Identity Center instance. Every profile under that session shares the login.

## How it works

Parses `~/.aws/config` for `[sso-session]` blocks. For each one, reads its `sso_start_url` and scans `~/.aws/sso/cache/*.json` for a token with a matching URL and a future `expiresAt`. Valid tokens get skipped. Expired or missing tokens trigger `aws sso login --sso-session <name>`.

## License

MIT
