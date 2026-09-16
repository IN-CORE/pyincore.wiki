Organization level secret `PYTEST_USER_TOKEN` is **not** a token; it is `incrtest`'s username + password wrapped in an
HS256 JWT. 
CI (`pyincore`, `pyincore-viz`, `pyincore-data`) decodes it and logs in.

`.incorepw` is **2 lines**:
```
HS256 JWT of {"username","password"}
signing key
```

---
## Update the `incrtest` user's password
`incrtest` exists in **both** dev and prod realms. CI authenticates against **dev** (`dev.in-core.org`), not prod. Change the password in the realm you actually need.

### 1. Change the password (Keycloak)

The admin console UI of dev is currently broken (mixed-content: it requests `http://` from an HTTPS page). Use `kcadm.sh` inside the pod instead.

### 2. Encode the new `PYTEST_USER_TOKEN`
Only needs openssl. Prompts for password + signing key; neither is echoed or kept in history.
```
read -rsp "New incrtest password: " PW; echo; read -rsp "Signing key: " KEY; echo; b64url() { openssl base64 -A | tr '+/' '-_' | tr -d '='; }; H=$(printf '%s' '{"typ":"JWT","alg":"HS256"}' | b64url); P=$(printf '%s' "{\"username\":\"incrtest\",\"password\":\"$PW\"}" | b64url); S=$(printf '%s' "$H.$P" | openssl dgst -sha256 -hmac "$KEY" -binary | b64url); umask 077; printf '%s.%s.%s\n%s\n' "$H" "$P" "$S" "$KEY" > .incorepw; unset PW KEY; echo "wrote .incorepw"
```

Confirm it is 2 lines

### 3. Update the secret. You can the web UI and the CLI.
Web UI: https://github.com/organizations/IN-CORE/settings/secrets/actions
CLI: `gh secret set PYTEST_USER_TOKEN --org IN-CORE --visibility all < .incorepw`
Note that repo-level secrets override org-level, so clear or update any that exist

### 4. Clean up local pw
```
rm -P .incorepw
```

### 5. Verify CI
Either run any pytest in the UI of any pyincore- repo. Or
```
gh workflow run pytest.yaml --repo IN-CORE/pyincore-data
gh run list --repo IN-CORE/pyincore-data --limit 3
```


