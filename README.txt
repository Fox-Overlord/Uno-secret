UNO Online: room-code multiplayer

Requirements: Node.js 18+ (no npm packages needed).

1. Extract this ZIP.
2. Open a terminal in the uno_online folder.
3. Run: node server.js
4. Open http://localhost:3000
5. Click Create room, then share the 6-character code.

Friends on the same Wi-Fi can visit http://YOUR-PC-LOCAL-IP:3000 (allow Node.js through the firewall).
Friends over the internet need a public HTTPS host for this Node.js server, such as Render or Railway. Upload the folder as a Node web service with start command: node server.js. The host must allow persistent Node servers and set PORT.

The server holds game state and deals each player only their own hand. Shift+M enables the hidden God Mode for that player, which also exposes all hands and the next card, and permits summoning cards. This is a deliberately cheat-enabled game, not a cheat-resistant competitive server. Any player who knows the shortcut can use it.

Rules: simplified UNO (no stacking, challenges, or UNO call penalties). The server enforces card matching, turns, +2, +4, Skip, Reverse, and Wild. Rooms are in memory and expire after 24 hours of inactivity; restarting the server erases them. No accounts or reconnect across different browser sessions; same-tab refresh works.
