# Rollback Drill

- Executed at: 2026-02-28 18:43:07 CST
- Host: 162.211.231.43
- Container: xboard-web-1
- Base commit used for rollback templates: 601955e60d9b4b1b97a9c2055c946fb73fcbff27

## Full Command And Output Log
```text
$ tar -C '/var/folders/3r/v2s9n2997fn0j_y3smrqbbsc0000gn/T/tmp.mAKdXXVVxB' -czf - resources/views/admin.blade.php theme/Xboard/dashboard.blade.php theme/v2board/dashboard.blade.php | ssh -i ~/.ssh/162.211.231.43_ed25519 -o StrictHostKeyChecking=no root@162.211.231.43 -p 22 "docker exec -i xboard-web-1 sh -lc 'cd /www && tar -xzf -'"
bash: warning: setlocale: LC_ALL: cannot change locale (en_US.UTF-8)
tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'

$ ssh -i ~/.ssh/162.211.231.43_ed25519 -o StrictHostKeyChecking=no root@162.211.231.43 -p 22 "docker exec xboard-web-1 sh -lc 'rm -f /www/theme/Xboard/assets/custom.css /www/theme/v2board/assets/custom.css /www/public/assets/admin/assets/custom.css'"
bash: warning: setlocale: LC_ALL: cannot change locale (en_US.UTF-8)

$ ssh -i ~/.ssh/162.211.231.43_ed25519 -o StrictHostKeyChecking=no root@162.211.231.43 -p 22 "docker exec xboard-web-1 sh -lc 'cd /www && php artisan view:clear >/dev/null 2>&1 || true'"
bash: warning: setlocale: LC_ALL: cannot change locale (en_US.UTF-8)

$ ssh -i ~/.ssh/162.211.231.43_ed25519 -o StrictHostKeyChecking=no root@162.211.231.43 -p 22 "curl -sS http://127.0.0.1:7001/ | grep -n 'custom.css' || true"
bash: warning: setlocale: LC_ALL: cannot change locale (en_US.UTF-8)

$ ssh -i ~/.ssh/162.211.231.43_ed25519 -o StrictHostKeyChecking=no root@162.211.231.43 -p 22 "curl -sS -o /dev/null -w 'GET / -> HTTP %{http_code}
' http://127.0.0.1:7001/"
bash: warning: setlocale: LC_ALL: cannot change locale (en_US.UTF-8)
GET / -> HTTP 200

$ ssh -i ~/.ssh/162.211.231.43_ed25519 -o StrictHostKeyChecking=no root@162.211.231.43 -p 22 "docker exec xboard-web-1 sh -lc 'ls -lah /www/theme/Xboard/assets/custom.css /www/theme/v2board/assets/custom.css /www/public/assets/admin/assets/custom.css'" || true
bash: warning: setlocale: LC_ALL: cannot change locale (en_US.UTF-8)
ls: /www/theme/Xboard/assets/custom.css: No such file or directory
ls: /www/theme/v2board/assets/custom.css: No such file or directory
ls: /www/public/assets/admin/assets/custom.css: No such file or directory

$ tar -C '/Users/sam/xboard-source' -czf - resources/views/admin.blade.php theme/Xboard/dashboard.blade.php theme/v2board/dashboard.blade.php theme/Xboard/assets/custom.css theme/v2board/assets/custom.css public/assets/admin/assets/custom.css | ssh -i ~/.ssh/162.211.231.43_ed25519 -o StrictHostKeyChecking=no root@162.211.231.43 -p 22 "docker exec -i xboard-web-1 sh -lc 'cd /www && tar -xzf -'"
bash: warning: setlocale: LC_ALL: cannot change locale (en_US.UTF-8)
tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'
tar: Ignoring unknown extended header keyword 'LIBARCHIVE.xattr.com.apple.provenance'

$ ssh -i ~/.ssh/162.211.231.43_ed25519 -o StrictHostKeyChecking=no root@162.211.231.43 -p 22 "docker exec xboard-web-1 sh -lc 'cd /www && php artisan view:clear >/dev/null 2>&1 || true'"
bash: warning: setlocale: LC_ALL: cannot change locale (en_US.UTF-8)

$ ssh -i ~/.ssh/162.211.231.43_ed25519 -o StrictHostKeyChecking=no root@162.211.231.43 -p 22 "curl -sS http://127.0.0.1:7001/ | grep -n 'custom.css' || true"
bash: warning: setlocale: LC_ALL: cannot change locale (en_US.UTF-8)
9:  <link rel="stylesheet" href="/theme/Xboard/assets/custom.css?v=20260228-unknown">

$ ssh -i ~/.ssh/162.211.231.43_ed25519 -o StrictHostKeyChecking=no root@162.211.231.43 -p 22 "curl -sS -o /dev/null -w 'GET / -> HTTP %{http_code}
' http://127.0.0.1:7001/"
bash: warning: setlocale: LC_ALL: cannot change locale (en_US.UTF-8)
GET / -> HTTP 200

$ ssh -i ~/.ssh/162.211.231.43_ed25519 -o StrictHostKeyChecking=no root@162.211.231.43 -p 22 "docker exec xboard-web-1 sh -lc 'ls -lah /www/theme/Xboard/assets/custom.css /www/theme/v2board/assets/custom.css /www/public/assets/admin/assets/custom.css'"
bash: warning: setlocale: LC_ALL: cannot change locale (en_US.UTF-8)
-rw-r--r--    1 501      dialout      966 Feb 28 10:28 /www/public/assets/admin/assets/custom.css
-rw-r--r--    1 501      dialout     1.1K Feb 28 10:28 /www/theme/Xboard/assets/custom.css
-rw-r--r--    1 501      dialout     1.1K Feb 28 10:28 /www/theme/v2board/assets/custom.css

```
