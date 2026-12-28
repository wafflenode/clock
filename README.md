# WaffleNode Clock

This repository is the public mirror of the WaffleNode clock: a
hash-chained log that ticks once a minute on wafflenode.com. Every tick
records the state of the WaffleNode draw and lock chains in the minute
it is made, up to the moment it ticks, so anyone can keep their own
copy of the history. If the
history on the site ever changed, it would no longer match the copies
here.

## Layout

- ticks/YYYY/MM/DD/<tick_seq>.json — one file per tick, named by its
  sequence number, filed under the tick's claimed minute (UTC).
- keys.json — the public key that signs every tick.

## What a tick contains

The tick's sequence number, its claimed minute, the hash of the tick
before it, the latest verified League of Entropy round at that minute
and a hash of that round's signature, the lock chain's head hash and
count, the draw chain's head hash and count, the epoch, any gap in
minutes since the previous tick, and an Ed25519 signature over the
tick's hash.

The tick hash is SHA-256 over this exact byte layout: the text
WAFFLE-CLOCK-v1 followed by a newline, then tick_seq (8-byte
big-endian), minute (8-byte big-endian), prev_tick_hash (32 raw bytes),
round (8-byte big-endian), round_sig_sha256 (32 raw bytes), lock_head
(32 raw bytes), lock_count (8-byte big-endian), draw_head (32 raw
bytes), draw_count (8-byte big-endian), epoch (4-byte big-endian).

## Verifying

Recompute each tick's hash from its fields, check that each tick names
the hash of the one before it, and check the signature against the
public key in keys.json. The same key fingerprint is published on the
site's clock page. A standalone verifier (clock-verify.py) ships with
the WaffleNode source.

## Signing key

Algorithm: Ed25519
Public key (hex): 7cf07aaa806087b7bbb5dcadcf3bfcf6050fb3518f58e1cfdfb5fb6b59028249
SHA-256 fingerprint: 60854d4b46f894f7d1ff1838c600366d6c5c3924d4f00bdf4f8680e7161a034b

## Status

Pre-launch testing: tick files currently land on the dev-test branch.
The production clock starts at launch, when ticks move to the main
branch and this note comes out.
