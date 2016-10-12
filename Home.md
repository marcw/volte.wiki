# Volte

Volte is a different take on email.

## Aim of the project

The aim of the project is to test whether it is possible to build the common UX of a social network on top of the internet email infrastructure.

## Why?

Because, like it or hate it, email is a damn good decentralized technology. The problem is that it hasn't really evolved in since the 1970s. It is still used mainly as a human communication protocol to exchange text. But we are in the semantic age of the internet and we can now try to play with that on top of the email to send machine-readable messages.

## Ideas

- Usernames can be exchanged with something similar to snapchat (the ghost face + qrcode-like)
- We have to think how encryption could be implemented. GPG verification + private/public key encryption could be implemented.

## IMAP Management

### MUA configuration (draft)

Every server implementing Volte MUST comply to these rules: 

The configuration for an user `username@server.org` should behave like this:

- IMAP server MUST be available at imap.server.org on port 993 and the connection MUST be encrypted.
- SMTP server MUST be available at smtp.server.org on port 465 and the connection MUST be encrypted.

### Mailbox organizations (draft)

This organization MUST be used by all MUA implementations:

+ INBOX <-- where incoming mails arrive
+ Saved <-- Saved messages (think of it like the Facebook SAVE or Twitter favorite function)
+ Sent <-- Sent messages by the logged-in user of the MUA
+ Draft <-- Draft messages
+ Trash <-- Trashed messages
+ Archived <-- Archived messages (old messages, non-favorited) ???

### Auto-deletion of old messages (draft)

This should be left to the MUA implementation.

## Messages formats

All messages MUST be encoded in the `json-ld` format and included in the email body
as a mime part with content-type `application/ld+json`. Mail messages which
doesn't contain a `application/ld+json` mime part should be ignored by a Volte
MUA. Messages should be compliant to [schema.org](https://schema.org) specifications.

### "Social media post" message

@see https://schema.org/SocialMediaPosting

When sending, the `author` key should be filled with the MUA knowledge about the user. 

