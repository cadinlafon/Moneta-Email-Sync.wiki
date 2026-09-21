# Email Providers

## Current provider

The reference implementation supports **Gmail** through IMAP:

```text
Host: imap.gmail.com
Port: 993
TLS: enabled
Authentication: Gmail App Password
```

## Gmail setup

Users must enable 2-Step Verification and create a Google App Password.

The Worker verifies the credentials before saving them.

## Why App Passwords?

The current implementation intentionally avoids an OAuth consent-screen setup and keeps deployment simple. This is a temporary authentication design; OAuth is a planned improvement.

## Other providers

The code is structured around an IMAP session abstraction, but provider-specific support is not automatically guaranteed. A provider needs:

- IMAP host/port support
- TLS support
- Authentication compatible with the connector
- Folder/label semantics that can be mapped into the search layer

Before advertising a provider as supported, test:

- Authentication
- Folder selection
- Search syntax
- Header parsing
- MIME/body parsing
- Message IDs
- Disconnect behavior

## Adding another provider

A provider adapter should implement the same logical operations used by the sync core:

1. Open authenticated session.
2. Select folder.
3. Search candidate messages.
4. Return message metadata.
5. Fetch message body.
6. Close session.

See [[Email Parsing]] and [[Development]].
