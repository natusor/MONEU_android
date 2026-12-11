# MONEU Wallet for Android

MONEU Wallet is a full MONEU node and wallet on your phone. It downloads the whole
blockchain, verifies every block itself and can mine.

MONEU is an electronic cash system with a leaf shield. A private key alone moves
no coins. Spending also needs the noise file your addresses are bound to, and the
unused leaves inside it. More about the MONEU blockchain at https://moneu.cc

Not your noise file, not your coins.

## Version

Version 0.2.5
Package cc.moneu.wallet
Android 9 or newer, 64 bit phone

## Download

Download MONEU-Wallet.apk from this repository.

## Verify what you downloaded

Never install a wallet you have not checked. Two things prove this file is mine.

### The checksum

    sha256sum -c SHA256SUMS

### The signature

My binary signing key is 62ED724E57AF49D9.

    gpg --verify MONEU-Wallet.apk.asc MONEU-Wallet.apk

### The app signature inside the APK

Every MONEU Wallet I release carries the same certificate. Its SHA-256 is

    e88a5388921b2bc0e2b0d67158b6a2cd59602de525cf042b42c659179362c9f6

With Android build tools you can read it yourself.

    apksigner verify --print-certs MONEU-Wallet.apk

An update that carries another certificate is not mine and Android will refuse to
install it over this one.

## Install

Copy the APK to your phone and open it. Android will ask once whether this app may
install unknown apps. Allow it, install, then switch that permission off again.

## First run

1. The node starts by itself and begins to download the blockchain. This takes a
   few hours the first time.
2. Press CREATE WALLET and choose a passphrase of at least eight characters.
3. Press NOISE FILE and use the same passphrase. The phone measures its own
   physical noise and writes a 32 MB file. This takes a few minutes.
4. Press BACKUP. One file lands in Download/MONEU and holds the wallet and the
   noise file together with their checksums.
5. Copy that file onto two separate encrypted media and keep them apart.

Your coins live in the noise file as much as in the key. Lose it and the coins are
gone, and nobody can bring them back, not even me.

## Mining

Open MINING and press START MINING once the phone is synchronized. Every block
gives 77 coins. A phone is slow next to a computer, so treat it as a way to support
the network rather than a way to earn.

## Restore

RESTORE WALLET COPY appears only when the phone holds no wallet. Point it at a
backup file and the wallet comes back exactly as it was. It unlocks once the
blockchain is synchronized, because the leaves already spent must be known first.

## Build it yourself

The source is at https://github.com/natusor/MONEU and builds with Qt 6.10 and the
Android NDK. The APK here is built from that source with no change.

## Licence

MIT. See LICENSE.
