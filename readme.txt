README.txt - Proxy Server

====================
EXECUTION
====================

1. RUNNING THE PROXY SERVER
   - Open your command prompt/terminal
   - Navigate to the directory containing the proxy server code
   - Run the program by typing "python proxy_server.py 127.0.0.1" into the terminal.

2. OPENING BROWSER & TESTING
   - Open preferred browser, ex. Google Chrome
   - Enter the proxy URL format in your browser's address bar, using port 8889
   - Example: http://localhost:8889/www.google.com

====================
IMPORTANT NOTES
====================

CACHE MANAGEMENT:
- The proxy stores cache files in the same directory as the code
- Your browser also caches data independently
- For accurate testing, you must:
  1. Delete cached files from the proxy server directory
  2. Clear your browser's cache (Settings > Privacy > Clear Browsing Data)

PORT CONFIGURATION:
- Default port: 8889
- To use a different port, modify the port number in the server code
- Update your browser requests to match the new port number

AUTHOR'S NOTE: When conducting my own tests on this code, I noticed the websites took awhile to load and add a cache file into my folder. It might take up to 5 minutes, but the program does work. Thank you!