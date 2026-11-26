# CSTian Society Duo Tournament

A mobile-first registration website for the CSTian Society offline duo tournament. It uses Firebase Authentication and Cloud Firestore for registration review, tournament settings, and the public team roster.

## Features

- Duo team registration with player and payment details
- Admin sign-in and pending/approved/rejected team management
- Saved team round/status shown on the public roster
- Admin-editable tournament rules, registration deadline, and contact/payment settings
- Responsive layout designed for phones

## Project files

- `index.html` - website, registration form, public roster, and admin panel
- `banner.jpg` - tournament banner image
- `firestore.rules` - Firestore access rules

## Run locally

Serve the project with a local web server, such as the VS Code Live Server extension, and open `index.html`. The admin panel is available at `/?page=admin`.

## Firebase setup

1. Configure the Firebase web app settings in `index.html` for your own Firebase project, if needed.
2. Enable Email/Password sign-in in Firebase Authentication and create the authorized admin account.
3. Create a Cloud Firestore database and publish the rules from `firestore.rules`.
4. Add your local and deployed website domains to Firebase Authentication's authorized domains.
5. Before production, verify the deployed Firestore rules restrict registration reads and admin-only writes as intended.

The site is static and can be served by any HTTPS web host. Participant registration data is stored in Firestore, not in this repository.
