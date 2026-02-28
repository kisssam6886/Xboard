# Rollback Guide

## Scope
This rollback only affects UI wrapper templates and UI custom CSS files.
No database, payment, auth, or backend business logic changes are included.

## Preconditions
- Run from repo root: `/Users/sam/xboard-source`
- SSH key exists: `~/.ssh/162.211.231.43_ed25519`
- Target host/container: `root@162.211.231.43`, `xboard-web-1`

## Rollback To Base (main)
```bash
set -euo pipefail
REPO="/Users/sam/xboard-source"
BASE_COMMIT=$(git -C "$REPO" rev-parse fork/main)
TMP=$(mktemp -d)
mkdir -p "$TMP/resources/views" "$TMP/theme/Xboard" "$TMP/theme/v2board"

git -C "$REPO" show "${BASE_COMMIT}:resources/views/admin.blade.php" > "$TMP/resources/views/admin.blade.php"
git -C "$REPO" show "${BASE_COMMIT}:theme/Xboard/dashboard.blade.php" > "$TMP/theme/Xboard/dashboard.blade.php"
git -C "$REPO" show "${BASE_COMMIT}:theme/v2board/dashboard.blade.php" > "$TMP/theme/v2board/dashboard.blade.php"

tar -C "$TMP" -czf - \
  resources/views/admin.blade.php \
  theme/Xboard/dashboard.blade.php \
  theme/v2board/dashboard.blade.php \
| ssh -i ~/.ssh/162.211.231.43_ed25519 -o StrictHostKeyChecking=no root@162.211.231.43 -p 22 \
  "docker exec -i xboard-web-1 sh -lc 'cd /www && tar -xzf -'"

ssh -i ~/.ssh/162.211.231.43_ed25519 -o StrictHostKeyChecking=no root@162.211.231.43 -p 22 \
  "docker exec xboard-web-1 sh -lc 'rm -f /www/theme/Xboard/assets/custom.css /www/theme/v2board/assets/custom.css /www/public/assets/admin/assets/custom.css'"

ssh -i ~/.ssh/162.211.231.43_ed25519 -o StrictHostKeyChecking=no root@162.211.231.43 -p 22 \
  "docker exec xboard-web-1 sh -lc 'cd /www && php artisan view:clear >/dev/null 2>&1 || true'"

rm -rf "$TMP"
```

## Verify Rollback
```bash
ssh -i ~/.ssh/162.211.231.43_ed25519 -o StrictHostKeyChecking=no root@162.211.231.43 -p 22 \
  "curl -sS http://127.0.0.1:7001/ | grep -n 'custom.css' || true"

ssh -i ~/.ssh/162.211.231.43_ed25519 -o StrictHostKeyChecking=no root@162.211.231.43 -p 22 \
  "curl -sS -o /dev/null -w 'GET / -> HTTP %{http_code}\n' http://127.0.0.1:7001/"
```

Expected:
- no `custom.css` line in rendered `/` HTML
- `GET / -> HTTP 200`

## Restore This PR Patch
```bash
set -euo pipefail
REPO="/Users/sam/xboard-source"

tar -C "$REPO" -czf - \
  resources/views/admin.blade.php \
  theme/Xboard/dashboard.blade.php \
  theme/v2board/dashboard.blade.php \
  theme/Xboard/assets/custom.css \
  theme/v2board/assets/custom.css \
  public/assets/admin/assets/custom.css \
| ssh -i ~/.ssh/162.211.231.43_ed25519 -o StrictHostKeyChecking=no root@162.211.231.43 -p 22 \
  "docker exec -i xboard-web-1 sh -lc 'cd /www && tar -xzf -'"

ssh -i ~/.ssh/162.211.231.43_ed25519 -o StrictHostKeyChecking=no root@162.211.231.43 -p 22 \
  "docker exec xboard-web-1 sh -lc 'cd /www && php artisan view:clear >/dev/null 2>&1 || true'"
```

## Verify Restore
```bash
ssh -i ~/.ssh/162.211.231.43_ed25519 -o StrictHostKeyChecking=no root@162.211.231.43 -p 22 \
  "curl -sS http://127.0.0.1:7001/ | grep -n 'custom.css'"

ssh -i ~/.ssh/162.211.231.43_ed25519 -o StrictHostKeyChecking=no root@162.211.231.43 -p 22 \
  "curl -sS -o /dev/null -w 'GET / -> HTTP %{http_code}\n' http://127.0.0.1:7001/"
```
