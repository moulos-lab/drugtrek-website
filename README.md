DRUGTREK WEBSITE — DEPLOYMENT NOTES
===================================

WHAT THIS IS
------------
A static website. One HTML file plus 17 images. No PHP, no Node, no
database, no build step. The server only needs to serve files.

Contents:
  index.html        the whole site (all 10 pages, CSS and JS inline)
  fonts/            self-hosted web fonts (woff2)
  *.jpg, *.png,     images and logos
  *.svg
  og-image.jpg      link-preview image for social/email previews


HOW TO DEPLOY
-------------
1. Unzip into the web root (or any subfolder of it).
2. Make sure index.html is served as the directory index.
3. Serve over HTTPS.

That's it. All paths are relative, so it works at a domain root
(https://drugtrek.com/) or in a subfolder (https://example.gr/drugtrek/)
with no changes.

Navigation uses URL fragments (#science, #pipeline, ...), so NO rewrite
rules, NO .htaccess and NO SPA fallback config are needed.

Tested: Chrome, desktop / tablet / phone widths, English and Greek.
No JavaScript console errors.


STILL TO SETTLE (please read)
-----------------------------

1. PRIVACY POLICY  [required, still open]
   The site has no privacy policy page. The contact form collects name,
   organisation and email address. An EU company needs a policy and a
   link to it in the footer.

2. CONTACT FORM
   The form does NOT post to the server. It builds a message and opens
   the visitor's own mail client addressed to v.aidinis@drugtrek.com,
   with a copy-to-clipboard fallback shown on the page. Nothing is sent
   without the visitor sending it.
   If you would rather have submissions land in an inbox or a database,
   this needs a server-side handler (~20 lines of PHP) and the form's
   submit handler in index.html changed to POST to it.

DONE IN THIS UPDATE
-------------------

* Fonts are now self-hosted (fonts/opensans.woff2, fonts/raleway.woff2,
  130 KB together). The page makes no requests to Google any more, which
  removes the GDPR problem and makes it load faster.

* og:image and og:url now carry absolute https://www.drugtrek.com/ URLs,
  so link previews in email, LinkedIn and WhatsApp show the image.


NOTE ON GREEK HEADINGS
----------------------

Raleway, the headings font, has no Greek glyphs - Google Fonts publishes
no Greek subset for it. Greek headings therefore fall back to Open Sans,
which does cover Greek. That was already happening before this update,
but the fallback was whatever font the visitor's computer happened to
choose, so it looked different on every machine. Open Sans is now named
explicitly, so Greek headings are consistent everywhere and match the
body text.


NOT INCLUDED
------------
No analytics, no cookie banner, no tracking of any kind. The only
browser storage used is one localStorage key ("drugtrek-lang") holding
the visitor's chosen language.


LANGUAGES
---------
English and Greek, switched client-side by the EN/EL buttons in the top
bar. Both languages are inside index.html; there is no second file and
no separate /el/ path.
