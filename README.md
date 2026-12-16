DRUGTREK WEBSITE — DEPLOYMENT NOTES
===================================

WHAT THIS IS
------------
A static website. One HTML file plus 17 images. No PHP, no Node, no
database, no build step. The server only needs to serve files.

Contents:
  index.html        the whole site (all 10 pages, CSS and JS inline)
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


FOUR THINGS TO SETTLE (please read)
-----------------------------------

1. FONTS AND GDPR  [recommended before launch]
   index.html loads two Google Fonts (Open Sans, Raleway) from
   fonts.googleapis.com / fonts.gstatic.com. That sends every visitor's
   IP address to Google before any consent. German courts have found
   this specific pattern to breach the GDPR.
   Fix: self-host the font files and replace the <link> tags in <head>
   with a local @font-face block. Also makes the page load faster.

2. PRIVACY POLICY  [required]
   The site has no privacy policy page. The contact form collects name,
   organisation and email address. An EU company needs a policy and a
   link to it in the footer.

3. CONTACT FORM
   The form does NOT post to the server. It builds a message and opens
   the visitor's own mail client addressed to v.aidinis@drugtrek.com,
   with a copy-to-clipboard fallback shown on the page. Nothing is sent
   without the visitor sending it.
   If you would rather have submissions land in an inbox or a database,
   this needs a server-side handler (~20 lines of PHP) and the form's
   submit handler in index.html changed to POST to it.

4. LINK PREVIEWS — ONE EDIT ONCE THE DOMAIN IS KNOWN
   In <head> find this line:

       <meta property="og:image" content="og-image.jpg"/>

   Change it to the absolute URL and add og:url:

       <meta property="og:image" content="https://YOURDOMAIN/og-image.jpg"/>
       <meta property="og:url" content="https://YOURDOMAIN/"/>

   Facebook and LinkedIn will not resolve a relative image path, so
   without this the link preview card shows no image.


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
