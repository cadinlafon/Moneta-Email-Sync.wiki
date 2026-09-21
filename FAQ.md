# FAQ

## Is this a complete banking API?

No. It reads financial notification emails and turns them into structured transaction data.

## Does it use OAuth?

Not currently. Gmail uses IMAP with a Google App Password. OAuth is a future direction.

## Do I need a Google Cloud project for Gmail?

Not for the current App Password path.

## Where are App Passwords stored?

They are AES-GCM encrypted before being stored in Firestore.

## Are full email bodies stored?

The Worker processes message bodies in memory and does not intentionally store a full email archive.

## Can I use another Firebase project?

Yes. Configure `FIREBASE_PROJECT_ID`, service-account credentials, and the frontend Firebase project consistently.

## Can I use another database?

The current code is written around Firestore. Adapting it to another database requires replacing the Firestore client/data-access layer and adjusting transaction persistence.

## Can I use another frontend framework?

Yes. The Worker is HTTP-based. The supplied UI happens to be React, but any frontend can call the API with a Firebase ID token.

## Can I add my own categories?

Yes. The Worker matches against categories already present in the user's account. It does not create arbitrary categories automatically.

## Can I change the AI thresholds?

Yes. Change `CONFIDENCE_AUTO_IMPORT` and `CONFIDENCE_REVIEW`, then test carefully.

## Can users choose how often to sync?

Yes. Manual, 5-minute, 10-minute, 15-minute, 30-minute, hourly, 2-hour, daily, and custom schedules are supported.

## What happens when an email is wrong?

Use the review queue for medium-confidence results or `/email/reprocess` to classify a previously scanned message again.

## Can I use this commercially?

Check [[License and Legal]] and the repository's actual license before distributing a product built on it.
