# SafePickup

Smart and safe school dismissal for Leaders' Future International School, Riyadh.

**Open the app:** https://dramalrashad92-bit.github.io/safepickup/

- A QR pickup card for each family. One scan at the gate calls the student on her own classroom screen, by voice.
- Class teacher taps "Sent to the gate", the duty teacher checks her photo and hands her over, and the parent gets a live update.
- Floor supervisors record absence and early leave with permission.
- Smart Insights learns from past days: busiest time at the gate, slowest classes, and whether dismissal is getting faster.

Each person signs in with a username and PIN and sees only their own part.

Built by Nadeen Rashad Elatar (Grade 6) for the Student AI & Robotics Challenge 2026–27, Track 3: Smart School.

## How it works

- `index.html`: the whole app (HTML, CSS, JavaScript). It uses jsQR to read the camera, the Web Speech API for the voice call, and the Web Audio API for sounds.
- Data and sign-in: Firebase (Cloud Firestore in Dammam, me-central2, and Firebase Authentication). Every device sees changes live.
- `firestore.rules`: who may read or change what. A parent can read only her own children; only the admin can change students and accounts. PINs are not stored in the database.
