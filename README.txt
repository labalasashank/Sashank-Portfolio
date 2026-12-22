LABALA SASHANK — LOCAL PORTFOLIO
=================================

HOW TO RUN LOCALLY
------------------
Double-click `start-portfolio.bat`.
It starts a lightweight local server (built-in Windows PowerShell — no Node or Python needed)
and opens http://127.0.0.1:4174/ automatically in your default browser.

Note: Always launch via `start-portfolio.bat` rather than opening `index.html` directly as
a file:// URL, because browsers block ES modules and WebGL image textures on file:// URLs.

FOLDER CONTENTS
---------------
- index.html             Main single-file portfolio (HTML, CSS, JS, WebGL hero)
- resume.html            Printable HTML resume source
- assets/                20 local images, Iron Man Mark 85 overlay, and resume PDF
- start-portfolio.bat    One-click Windows local server launcher
- serve.ps1              Zero-dependency PowerShell HTTP server (used by the .bat file)

EXTERNAL DEPENDENCIES
---------------------
Internet access is only needed for Google Fonts (Oswald, Space Grotesk), Three.js, and Lenis
loaded via CDN in index.html.
