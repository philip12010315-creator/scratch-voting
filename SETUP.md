# Setup
1. Enable GitHub Pages from main / root.
2. Create Firebase project and register Web app; paste public web config into config.js.
3. Enable Google authentication and add GitHub Pages host to authorized domains.
4. Create Firestore in production mode and publish firestore.rules.
5. Sign in as teacher, then use Firebase Authentication console to find UID. Create admins/{UID} with enabled=true in Firestore console. Never publish student information in repository.
6. Test two student accounts and teacher access, concurrent votes, cross-class denial and SB3 playback before opening actual voting. Player dependency must be validated with a real SB3.
