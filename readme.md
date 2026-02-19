What the results tell you
✅ If you see multiple executions within <1s
That strongly suggests:

Host‑side reverse proxy retry
FastCGI mis‑buffering
PHP‑FPM behind nginx/apache with retry semantics

These commonly cause write duplication → 409 conflict when an app enforces idempotency.

✅ If responses appear cached
Despite no-store headers, this points to:

Host‑level accelerator (Varnish, nginx microcache)
Misconfigured opcode or page cache
Hosting panel “performance” feature

This is a very common cause of rare, “unexplained” 409s.

✅ If PID reuse + replay appears only via WAF
That’s a smoking gun for:

Proxy + FastCGI interaction
proxy_buffering / fastcgi_buffering issues
HTTP/2 → HTTP/1 downgrade edge cases

If the script shows replay or caching:

Disable host‑level caching just for this path
Force proxy_request_buffering off / fastcgi_request_buffering off
Verify the app treats duplicate POSTs idempotently
