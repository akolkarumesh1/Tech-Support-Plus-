Tech Support Plus (v16.9)

Complete PHP + SQLite web platform for Tech Support Plus (techsupportplus.in), including the v16.9 Own Remote Application Support portal with signed, single-use download links, SQLite audit logging, and live SHA-256 verification.


Key Features


Service Desk & Live Tracking: Ticket creation, status updates, sales quotations (quotation.php), and live tracking (track.php).

PC Hardware Diagnostic: Browser-based diagnostic workflow (diagnostic.php) paired with HMAC-signed Windows hardware scanner downloads (download-scanner.php).

Own Remote Application Support (remote-support.php & download-remote.php):
Server-side HMAC-SHA256 signed, 5-minute expiring download links.
Single-use nonce replay protection (remote_used_nonces table, auto-purged after 24 hours).
SQLite download audit logging (remote_download_audit table) recording timestamp, IP, User-Agent, nonce, and status.
Live SHA-256 checksum and file size display directly on the download page.
Page-level security headers (Content-Security-Policy, X-Frame-Options: DENY, X-Content-Type-Options: nosniff, Referrer-Policy, Permissions-Policy, Cache-Control: no-store).
Output buffer clearing before binary streaming to prevent .exe corruption.
DevTools guard (assets/js/tsp-devtools-guard.js) and shortcut locks.

SEO & Agent Readiness: Built-in robots.txt, sitemap.xml, llms.txt, mcp.php, and .well-known/mcp/server-card.json.


Deployment (Hostinger / Apache + PHP)


Upload the repository contents to your web root (e.g., public_html/).

Ensure data/, data/private_files/, and uploads/ are writable by PHP.

Place your built standalone TechSupportPlus.exe inside data/private_files/TechSupportPlus.exe. Direct HTTP access is blocked by data/private_files/.htaccess.

Open /remote-support.php to verify the live SHA-256 checksum and test a single-use download link.


Public Repository Safety


Live SQLite databases, .env files, uploaded user files, and compiled .exe binaries are excluded via .gitignore.

Rotate any secrets stored in your production SQLite settings table (remote_hmac_secret, scanner_hmac_secret) if you ever move environments.


License

MIT License — see LICENSE.

