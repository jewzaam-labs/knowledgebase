# Navigating from a Web Page to file:// and UNC Links

A page served over http(s) cannot navigate to `file://` or UNC (`\\host\share`)
links in current browsers. Clicking does nothing; Chromium logs "Not allowed to
load local resource" in the console. Sources: textslashplain.com "Restrictions
on File Urls" (Chrome/Edge); Firefox support article "Links to local or network
pages do not work".

Consequence: a local web UI cannot offer click-through links to files on disk.
Serve the file through the same http origin, or open it from the server side.
