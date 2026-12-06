DARKLAKE LOGIN + WEBSITE
========================
Slogan: Betrial is more than Death

FILES (keep them in the SAME folder, names all lowercase)
  index.html   login page ("Verify yourself"), the first page visitors see
  home.html    the DARKLAKE website, opened after a successful login
  logo1.png    original dark logo file (optional, logos are embedded in the pages)
  logo2.png    original light logo file (optional)
  README.txt   this file

PUBLISH ON GITHUB (GitHub Pages)
  1. github.com > New repository (e.g. darklake), Public, Create.
  2. "uploading an existing file", drag in all the files, Commit changes.
  3. Settings > Pages > Source: "Deploy from a branch", Branch: main, folder: / (root), Save.
  4. After 1-2 minutes the site is at https://YOUR-USERNAME.github.io/darklake/

HOW IT WORKS
  1. index.html: white page, clean round logo, and a black "Verify yourself" pill that drifts around.
     Tap it, enter the Identification Number and Password (5 wrong tries lock the form for 30 seconds).
  2. A window asks "Are you authorised?"
       No  -> the visitor is sent out of the site at once (about:blank).
       Yes -> the page reads the sign-in ID and the device details (brand/model, system and version,
              browser and version, screen, touch, cores, memory, network, language, time zone),
              saves them, and opens home.html.
  2b. When "Yes" is tapped, the browser asks permission to share the device location (GPS). If allowed, the
     coordinates are saved with that login and a small pin button appears next to it in the Device log;
     tapping it opens Apple Maps (iPhone/iPad/Mac) or Google Maps (others) at that spot. If refused, it says so.
  3. home.html: the round logo is the same in light and dark mode. The sun/moon icon spins anticlockwise
     (half a turn) when switching to dark and clockwise when switching to light.
  4. At the bottom of home.html, "Device login information" shows every detail that was read, the number
     of logins and logouts, total time signed in, and the full login history (date, time and device details
     of every login/logout) in a small scrolling window. Nothing can be deleted from the page. "Log out" records the logout.
  Where the data is stored: ONLY in the browser of the device that logged in (localStorage). This is a
  static site, so nothing is sent to you or to any server, and you cannot see other people's devices.
  To collect data from all visitors you need a server or a form/database service.
  A browser cannot read the Apple/Google account signed in on a phone, and some browsers hide the exact
  phone model. Those fields show "Not shared by this browser".

RECEIVE THE LOCATION (OPTIONAL "SEND OUT")
  By default everything stays in the visitor's own browser. To get each login (time, device, exact location and
  a Google Maps link) sent to YOU:
  1. Make a free form endpoint, e.g. at formspree.io (New form), and copy its URL (https://formspree.io/f/xxxxxxx).
  2. In index.html find   var REPORT_URL=''   and paste the URL between the quotes. Save and upload.
  3. Each time someone answers Yes, the details arrive in your Formspree inbox/email.
  Note: the endpoint URL is visible in the page source, so anyone could send junk to it. Never put secret keys
  (such as a Telegram bot token) in these files.

CHANGE THE ID OR PASSWORD
  1. Open your site in Chrome/Edge/Safari/Firefox, open the developer console
     (F12, or Ctrl+Shift+J / Cmd+Option+J), paste the line below, change NEWID (use CAPITAL letters)
     and NEWPASSWORD, then press Enter:

     crypto.subtle.digest('SHA-256',new TextEncoder().encode('darklake|NEWID|NEWPASSWORD')).then(b=>console.log([...new Uint8Array(b)].map(x=>x.toString(16).padStart(2,'0')).join('')))

  2. Copy the long text it prints.
  3. In index.html find   var HASH='   and replace the text between the quotes with it. Save and upload.

IMPORTANT - SECURITY LIMITS
  GitHub Pages is a static host: this login runs inside the visitor's browser. It keeps casual visitors out,
  but it is NOT real protection. A technical visitor can read the page code, try guesses offline,
  or open home.html's source directly. Never put secrets or private data in these files.
  For real security use a server-side login (or hosting with built-in password protection).

BROWSERS
  Current Safari, Chrome, Edge, Firefox (desktop and mobile). The page must be opened from https
  (GitHub Pages) or by double-clicking the file on your computer.
