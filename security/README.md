## Overview

Since 2023, Violet Moon mods have cryptographic signatures generated at release time. This
will help guarantee that JARs that claim to be from us are "official" and have not been
tampered with.

When releases are made, we convey the signatures alongside any release announcements such
as announcements on the mailing list, attaching them to the GitHub release tag, etc.

## Verifying signatures

### Minisign2 Key (New)

Releases after (TODO date here) are signed with a
[minisign2](https://00f.net/2026/12/04/minisign2/) key. We rotated the signing key due to
post-quantum cryptographic concerns with the ed25519 algorithm.

To verify that a given JAR was produced by the signing key mentioned above, you can do the
following with minisign 2.0+:

1. Download the JAR file and its signature file into the same folder. The signature file
   should be named the same as the main file, with `.minisig2` appended. For example,
   `foo.jar` and `foo.jar.minisig2`.
2. Run `minisign -Vm <file> -P U0w7gXVtwcZ6fUIn/ILNuiUkva87JuT7KNOKJBk0c93cohChErTYXYDQ`
3. You should see: "Signature and comment signature verified"

How do you know that the public key
`U0w7gXVtwcZ6fUIn/ILNuiUkva87JuT7KNOKJBk0c93cohChErTYXYDQ` is really Violet Moon's? This
document, uploaded to Violet Moon's GitHub organization, proves that last gap.

### Ed25519 Key (Old)

Releases from mid-2023 up to (TODO date here) are signed with an ed25519 GPG key, located
adjacent to this file in `SIGNING_PUBLIC_KEY_OLD_20230609.txt` with the fingerprint
`C55FFFF9E4E4C0C09AB04B7C704178B3439DADC3`.

To verify that a given JAR was produced by the signing key mentioned above, you can do the
following on a Unix shell with curl and GPG:

```bash
# Only need to do this once
$ curl https://raw.githubusercontent.com/VazkiiMods/.github/main/security/SIGNING_PUBLIC_KEY_OLD_20230609.txt | gpg --import

# Verify a signature
$ gpg --verify <the asc file> <the jar file>
gpg: Signature made Fri 09 Jun 2023 01:09:48 AM PDT
gpg:                using EDDSA key C55FFFF9E4E4C0C09AB04B7C704178B3439DADC3
gpg: Good signature from "Violet Moon Signing Key" [unknown]
gpg: WARNING: This key is not certified with a trusted signature!
gpg:          There is no indication that the signature belongs to the owner.
Primary key fingerprint: C55F FFF9 E4E4 C0C0 9AB0  4B7C 7041 78B3 439D ADC3
```
You want to make sure that it says "Good signature", and that the primary key fingerprint shown
matches the one I mentioned above in the first paragraph (spaces don't matter).

If you see both of those you can, with pretty strong confidence, trust that the JAR file
was created and released by the Violet Moon developers.

NOTE: The warning at the end is GPG saying "Yes, this public key C55F... created the
signature. But it can't be proven that this public key is actually the real 'Violet Moon
Signing Key'".

This document, uploaded to Violet Moon's GitHub organization, proves that last gap.


## But what if your private key gets stolen?
We're using GitHub actions' [encrypted secrets](https://docs.github.com/en/actions/security-guides/encrypted-secrets) to store the private key.
This means the key is never actually present on any developer's machine (in fact, you can't get it back out of the encrypted secrets page after you put it in).

If GitHub gets compromised and leaks the key, the world will have much much bigger problems. Of course, a developer can still push malicious code, but
we are relying on the open source model to keep us honest here.

## What if a jar is infected locally?
The uploading of releases happens entirely in GitHub actions. Developers do not and should not download and submit the files themselves.
As above, the only time this will actually be a problem is if GitHub itself is compromised.
