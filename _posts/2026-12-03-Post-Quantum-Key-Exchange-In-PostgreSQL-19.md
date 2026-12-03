---
title: "PostgreSQL 19 supports post-quantum key exchange, but a default install doesn't use it"
date: 2026-12-03
description: >-
  What post-quantum cryptography is, and what stock PostgreSQL 17, 18 and 19 negotiate
  on OpenSSL 3.5: the hybrid group libpq already asks for, the one setting that turns
  it on, and why pg_stat_ssl can't show you the difference.
---

On December 2, the NSA [advised](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) owners, operators and vendors of National Security Systems to accelerate their move to post-quantum cryptography (PQC) immediately. The advisory is addressed to National Security Systems, which most Postgres deployments are not. The reason behind it applies to anyone holding data that has to stay confidential for years. In the NSA's words, "Adversaries are already collecting encrypted information to decrypt once the capabilities become available."

Questions about post-quantum readiness were already coming in most weeks, and they usually come down to two things: what is PQC, and is my Postgres affected?

One part of a Postgres deployment is exposed to that kind of collection today, which is the TLS key exchange on every connection. PostgreSQL 18 and 19 can close it with one setting when they run on OpenSSL 3.5. A default install doesn't have that setting, and Postgres gives you no way to see the difference from inside the database. I tested this on stock PostgreSQL 19.0, 18.7 and 17.12. The commands and output are below.

## What post-quantum cryptography is

A large enough quantum computer breaks the public-key algorithms in use today. Shor's algorithm solves the math problems that RSA, Diffie-Hellman and elliptic curve cryptography depend on, so key exchange and digital signatures built on them fail completely. Symmetric ciphers hold up much better. Grover's algorithm roughly halves their effective key length, which leaves AES-256 with about 128 bits of security.

Post-quantum cryptography is a set of replacement public-key algorithms that run on ordinary computers and are believed to resist a quantum attacker. It needs no quantum hardware, you get it by upgrading software. NIST standardized the first three algorithms in August 2024. The one that matters here is ML-KEM ([FIPS 203](https://csrc.nist.gov/pubs/fips/203/final)), which replaces the key exchange.

Key exchange comes first because of how the collection works. Someone records your encrypted traffic now and stores it. The recording includes the TLS handshake, and if that handshake used X25519 or P-256, breaking it later gives up the session key and everything the session carried. The AES-256 that encrypted the session is fine. The step that agreed on its key is the exposed part.

For TLS 1.3 the replacement is a hybrid group called `X25519MLKEM768`, defined in [RFC 10024](https://datatracker.ietf.org/doc/rfc10024/) and shipped in OpenSSL 3.5. It runs X25519 and ML-KEM-768 together and derives the session key from both, so an attacker has to break both.

## What a stock server negotiates

I started the `postgres:19`, `postgres:18` and `postgres:17` images from Docker Hub, added a self-signed certificate, set `ssl = on` and changed nothing else. These are Docker's images, not the PostgreSQL project's, and they install the PGDG packages on Debian 13. All three link against OpenSSL 3.5.9, so the library supports the hybrid group in every case. The output below is from PostgreSQL 19. I also ran the negotiation checks on RHEL 10.3 with PostgreSQL 19.0 from the PGDG repository, which is on OpenSSL 3.5.9 as well. They came out the same, with one difference covered near the end.

| Server | Default setting | An OpenSSL 3.5 client gets | Can negotiate `X25519MLKEM768` |
| --- | --- | --- | --- |
| PostgreSQL 17.12 | `ssl_ecdh_curve = prime256v1` | P-256 | No |
| PostgreSQL 18.7 | `ssl_groups = X25519:prime256v1` | X25519 | Only after changing `ssl_groups` |
| PostgreSQL 19.0 | `ssl_groups = X25519:prime256v1` | X25519 | Only after changing `ssl_groups` |

`openssl s_client` speaks the Postgres SSL startup, so it can show what a connection negotiates. With OpenSSL 3.5 defaults, the client offers the hybrid group first, but the stock PostgreSQL 19 server still picks X25519:

```
$ openssl s_client -starttls postgres -connect localhost:5432 </dev/null 2>&1 \
    | grep -E 'Negotiated TLS1.3 group|Peer Temp Key|^New, '
Peer Temp Key: X25519, 253 bits
New, TLSv1.3, Cipher is TLS_AES_256_GCM_SHA384
```

If the client insists on the hybrid group, the handshake fails:

```
$ openssl s_client -starttls postgres -connect localhost:5432 -groups X25519MLKEM768 -tls1_3 </dev/null 2>&1 \
    | grep -E 'Negotiated TLS1.3 group|^New, |alert'
2030DFB5FFFF0000:error:0A000410:SSL routines:ssl3_read_bytes:ssl/tls alert handshake failure:../ssl/record/rec_layer_s3.c:918:SSL alert number 40
Negotiated TLS1.3 group: <NULL>
New, (NONE), Cipher is (NONE)
```

## libpq already asks for it

libpq has no connection option for key exchange groups. I tried one to be sure:

```
$ psql "host=localhost user=postgres sslmode=require sslgroups=X25519" -c "select 1"
psql: error: invalid connection option "sslgroups"
```

Since libpq doesn't set a group list, it uses OpenSSL's, and OpenSSL 3.5 puts `X25519MLKEM768` first. To confirm that, I set the server to accept the hybrid group and nothing else, then connected with an unmodified `psql` 19:

```
$ psql -c "ALTER SYSTEM SET ssl_groups = 'X25519MLKEM768'" -c "SELECT pg_reload_conf()"
$ psql "host=localhost user=postgres sslmode=require" -At -F ' | ' \
    -c "SELECT ssl, version, cipher, bits FROM pg_stat_ssl WHERE pid = pg_backend_pid()"
t | TLSv1.3 | TLS_AES_256_GCM_SHA384 | 256
```

It connects, so the client was offering the hybrid group all along. On PostgreSQL 18 and 19 with OpenSSL 3.5 on both ends, the client asks for post-quantum key exchange on every connection and the server's default group list turns it down. At default log settings, neither side logs anything about it.

## The fix

Put the hybrid group first in `ssl_groups` and keep the classical groups behind it:

```ini
ssl_groups = 'X25519MLKEM768:X25519:prime256v1'
ssl_min_protocol_version = 'TLSv1.3'
```

ML-KEM groups only exist in TLS 1.3, so I raised the minimum protocol version as well. That refuses any client that can't do TLS 1.3, so leave it at the default if you still have some. Both settings take effect on a reload:

```
$ psql -c "SELECT pg_reload_conf()"
$ openssl s_client -starttls postgres -connect localhost:5432 </dev/null 2>&1 \
    | grep -E 'Negotiated TLS1.3 group|Peer Temp Key|^New, '
Negotiated TLS1.3 group: X25519MLKEM768
New, TLSv1.3, Cipher is TLS_AES_256_GCM_SHA384
```

A client without the hybrid group, which is any client on OpenSSL older than 3.5, still connects with this list. I stood in for one by pinning `s_client` to X25519:

```
$ openssl s_client -starttls postgres -connect localhost:5432 -groups X25519 -tls1_3 </dev/null 2>&1 \
    | grep -E 'Negotiated TLS1.3 group|Peer Temp Key|^New, '
Peer Temp Key: X25519, 253 bits
New, TLSv1.3, Cipher is TLS_AES_256_GCM_SHA384
```

That fallback keeps old clients working, and it also means their sessions are still recordable. Once every client is on OpenSSL 3.5, you can drop the classical groups. With the server set to `X25519MLKEM768` alone, the X25519-only client is refused and the server log says why:

```
LOG:  could not accept SSL connection: no suitable key share
```

That log line is the only place I found where Postgres tells you a client couldn't do the hybrid group, and you only get it once the fallback is gone.

A client limited to TLS 1.2 can't use the hybrid group at all. With `ssl_min_protocol_version` at its default of `TLSv1.2`, such a client connects on X25519:

```
$ openssl s_client -starttls postgres -connect localhost:5432 -tls1_2 </dev/null 2>&1 \
    | grep -E 'Peer Temp Key|^New, '
Peer Temp Key: X25519, 253 bits
New, TLSv1.2, Cipher is ECDHE-RSA-AES256-GCM-SHA384
```

With `ssl_min_protocol_version = 'TLSv1.3'` the same client is refused, and so is `psql` when it is capped at TLS 1.2:

```
$ PGSSLMAXPROTOCOLVERSION=TLSv1.2 psql "host=localhost user=postgres sslmode=require" -c "select 1"
psql: error: connection to server at "localhost" (127.0.0.1), port 5432 failed: SSL error: tlsv1 alert protocol version
This may indicate that the server does not support any SSL protocol version between TLSv1.2 and TLSv1.2.

LOG:  could not accept SSL connection: unsupported protocol
```

## You can't see it from inside Postgres

`pg_stat_ssl` on PostgreSQL 19 has the columns `pid`, `ssl`, `version`, `cipher`, `bits`, `client_dn`, `client_serial` and `issuer_dn`. None of them is the key exchange group. The row for a connection read the same before and after the fix:

```
version | TLSv1.3
cipher  | TLS_AES_256_GCM_SHA384
bits    | 256
```

`\conninfo` in `psql` 19 reports the same protocol, cipher and bits and nothing about the group. If your evidence for transport security is a query against `pg_stat_ssl`, it can't tell a recordable session from a protected one.

The check has to come from outside, with `s_client` from OpenSSL 3.5 or later. Match on the group name, not on the presence of the `Negotiated TLS1.3 group` line, because a failed handshake prints that line with `<NULL>`. A classical handshake prints `Peer Temp Key` instead. Run the check again after any OpenSSL or PostgreSQL package update, since a different OpenSSL changes what gets negotiated and nothing in Postgres reports it.

## PostgreSQL 17 and earlier

PostgreSQL 17.12 on the same OpenSSL 3.5.9 negotiates P-256 and nothing else. It refused a client pinned to X25519, and it refused the hybrid group. Its `ssl_ecdh_curve` setting takes a single curve name, and neither name works:

```
LOG:  parameter "ssl_ecdh_curve" changed to "X25519MLKEM768"
LOG:  ECDH: unrecognized curve name: X25519MLKEM768
LOG:  SSL configuration was not reloaded

LOG:  parameter "ssl_ecdh_curve" changed to "X25519"
LOG:  ECDH: could not create key
LOG:  SSL configuration was not reloaded
```

On a reload the server keeps its old SSL configuration and carries on with P-256. I left `X25519` in place and restarted, and the server did not come back:

```
FATAL:  ECDH: could not create key
```

Upgrading OpenSSL under PostgreSQL 17 doesn't get you post-quantum key exchange. `ssl_groups` arrived in PostgreSQL 18, so the server upgrade comes first.

## The other layers

The same split applies everywhere else in a Postgres deployment. Anything protected by AES-256 with a symmetric key is in good shape. Anything that depends on RSA or elliptic curves to move or wrap a key is exposed.

| Layer | What to check |
| --- | --- |
| Client connections, replication | The TLS key exchange, covered above. A physical standby connects with libpq, so the primary's `ssl_groups` should cover it. |
| Data at rest (TDE) | EDB's Transparent Data Encryption uses AES-XTS, which at 256 bits needs no change. The potential exposure is outside the database, in the TLS session between the KMS client and the KMS when the data key is wrapped or unwrapped. TDE runs the wrap and unwrap commands you configure and takes no part in that session. Whether it uses a hybrid group is between the KMS client and the KMS, and the KMS has to support it before the client can negotiate it. |
| Column encryption (`pgcrypto`) | `pgp_sym_encrypt` with `cipher-algo=aes256` is fine. `pgp_pub_encrypt` only supports RSA and ElGamal keys, and has no post-quantum option. |
| Backups | A backup encrypted with a symmetric passphrase is fine. One encrypted to a public key isn't, and backups are kept far longer than a session lasts. |

## What this doesn't cover

`X25519MLKEM768` is not what the NSA's own suite asks for. CNSA 2.0 specifies ML-KEM-1024. PostgreSQL 19 accepted `SecP384r1MLKEM1024` and `MLKEM1024` in `ssl_groups` and negotiated each one when `s_client` asked for it by name. An OpenSSL 3.5 client with upstream defaults doesn't offer either, and libpq has no option to make it, so on Debian 13 a libpq client needs the group list set in its OpenSSL configuration. With a `Groups` line there, an unmodified `psql` connected to a server that accepted only `SecP384r1MLKEM1024`. Debian 13's stock `openssl.cnf` has no section for that setting, so it takes a few lines of configuration, not one.

RHEL 10 is different. Its default crypto policy adds `SecP256r1MLKEM768` and `SecP384r1MLKEM1024` to the OpenSSL client's group list (`/etc/crypto-policies/back-ends/opensslcnf.config`). I set PostgreSQL 19.0 on RHEL 10.3 to `ssl_groups = 'SecP384r1MLKEM1024'` and nothing else. An unmodified `psql` connected and `s_client` negotiated `SecP384r1MLKEM1024`. On Debian 13 with the same OpenSSL 3.5.9, both failed with a handshake failure. On RHEL 10 the server setting is enough to get ML-KEM-1024 from a libpq client. The pure `MLKEM1024` group isn't in the default policy list, and a default client failed against a server that accepted only that group. I didn't test FIPS mode or any other crypto policy.

The server certificate is still RSA or ECDSA. A recording doesn't help an attacker there. They would have to break the certificate's key while impersonating the server on a live connection, which puts it behind key exchange in priority. It is still unsolved.

Connection poolers and drivers that don't use libpq have their own TLS stacks. pgJDBC uses Java's TLS implementation, not OpenSSL, so nothing above tells you what a Java application negotiates. Check each one from outside the same way.

## The steps in order

Steps, in order:

1. Run PostgreSQL 18 or later. `ssl_groups` doesn't exist before 18, and `ssl_ecdh_curve` in 17 and earlier takes one curve and no hybrid group.
2. Have OpenSSL 3.5 or later on the server and on every client that uses libpq. Older clients still connect, but on a classical group. Drivers with their own TLS stack, such as pgJDBC, need their own check.
3. Set `ssl_groups = 'X25519MLKEM768:X25519:prime256v1'` and reload. ML-KEM groups only exist in TLS 1.3, so a client limited to TLS 1.2 stays on a classical group. Setting `ssl_min_protocol_version = 'TLSv1.3'` refuses those clients instead.
4. Check from outside with `openssl s_client -starttls postgres` from OpenSSL 3.5 or later, and look for `Negotiated TLS1.3 group: X25519MLKEM768`. Repeat it after any OpenSSL or Postgres package update.
5. Look at the layers outside the server's listener: the KMS connection if you are using out-of-core TDE, backups encrypted to a public key, and poolers.
6. Once every client is on OpenSSL 3.5 or later, drop `X25519` and `prime256v1` from `ssl_groups`. Clients that can't do the hybrid group are then refused, and the server log shows `no suitable key share`.

References:

- [PostgreSQL 19 documentation, `ssl_groups`](https://www.postgresql.org/docs/19/runtime-config-connection.html)
- [NSA press release, December 2, 2026](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)
- [RFC 10024, hybrid key agreement for TLS 1.3](https://datatracker.ietf.org/doc/rfc10024/)
- [NIST FIPS 203, ML-KEM](https://csrc.nist.gov/pubs/fips/203/final)
