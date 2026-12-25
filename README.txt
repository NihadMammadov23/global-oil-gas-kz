GLOBAL OIL & GAS INNOVATIONS — WEBSITE FOR globaloilgas.kz
Instructions (Azərbaycan dili + English): 1-Global-site-installation-AZ-EN.pdf (upload) and 2-Global-site-requests-to-email-AZ-EN.pdf (e-mail)

1. Upload EVERYTHING from this folder (including the hidden .htaccess files) into the site's root folder
   on the hosting (public_html / www / htdocs). Requires PHP 7.4 or newer.
2. Mail for the «Подбор решения» page: open api/mail-config.php and fill in 'to', 'smtp_user', 'smtp_pass'
   (Mail.ru app password). Test: api/mail-test.php?key=... (see PDF file 2, section 4).
3. Turn on HTTPS in the hosting panel, then remove # in the two lines after "HTTPS switch" in .htaccess.

Files:
index.html            the whole site (all pages, RU/KZ/EN)
img/ vid/            pictures and videos
fonts/                Onest and Geologica fonts (licences inside)
api/request.php       sends requests from «Подбор решения» to e-mail; backup copies in api/requests/
api/docx.php          builds the Word file (.docx) attached to every request letter; no settings, nothing to install
api/mail-config.php   mail settings (the only file you need to edit)
api/mail-test.php     test page for the mail settings (works for 24 hours after mail-config.php was saved with a test_key)
api/quotes.php        ticker: National Bank of Kazakhstan rates; Brent/WTI need api/av-key.txt (optional)
.htaccess             old *.html addresses -> home page, video types, caching, https switch
robots.txt sitemap.xml  for search engines

Security:
- .htaccess (4 files) sets the security headers, closes service files and stops scripts in img/ vid/ fonts/. Upload them too.
- On nginx-only hosting .htaccess does not work: ask the hosting support to deny access to /api/requests/, /api/*.txt, /api/*.json
  and to every *.php in /api/ except request.php, mail-test.php and quotes.php.
- The page allows only its own inline scripts (Content-Security-Policy hashes). If you edit a script inside index.html, the browser
  will refuse it until the new hash is written into the <meta> line and into .htaccess.
