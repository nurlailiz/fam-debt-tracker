# Dino Payment Tracker

A phone-friendly page for siblings to track shared payments: monthly ones and one-time ones.

- `index.html` is the whole app. The Firebase settings are near the bottom. Names are stored in Firebase, not here.
- `firestore.rules` is a copy of the database rules. Paste it into Firebase under Firestore Database, Rules, whenever it changes.

Payments are stored in Firebase, and the PINs and family code are set there under Authentication, Users. Never put names, PINs or the family code in this repository.
