---
title: Comparison of Constrained Application Protocol (CoAP) Security Protocols
abbrev: CoAP Security Protocol Comparison
docname: draft-ietf-iotops-security-protocol-comparison-latest

ipr: trust200902
wg: IOTOPS Working Group
cat: info
submissiontype: IETF
venue:
  group: IOT Operations (iotops)
  mail: iotops@ietf.org
  github: lwig-wg/protocol-comparison

coding: utf-8
pi: # can use array (if all yes) or hash here
  toc: yes
  sortrefs: yes
  symrefs: yes
  tocdepth: 3

author:
- name: John Preuß Mattsson
  initials: J
  surname: Preuß Mattsson
  org: Ericsson
  email: john.mattsson@ericsson.com
- name: Francesca Palombini
  surname: Palombini
  org: Ericsson
  email: francesca.palombini@ericsson.com
- name: Mališa Vučinić
  surname: Vučinić
  org: INRIA
  email: malisa.vucinic@inria.fr

normative:

  RFC5246:
  RFC6347:
  RFC7925:
  RFC8613:
  RFC9147:
  RFC9528:
  RFC9668:
  RFC9846:
  RFC10021:

informative:

  RFC4944:
  RFC5280:
  RFC5480:
  RFC6282:
  RFC6550:
  RFC6655:
  RFC7250:
  RFC7252:
  RFC7400:
  RFC7748:
  RFC7924:
  RFC8032:
  RFC8323:
  RFC8376:
  RFC8410:
  RFC8439:
  RFC8724:
  RFC8824:
  RFC8949:
  RFC8996:
  RFC9030:
  RFC9052:
  RFC9053:
  RFC9146:
  RFC9175:
  RFC9200:
  RFC9325:
  RFC9360:
  RFC9529:
  RFC9547:
  I-D.ietf-core-attacks-on-coap:
  I-D.ietf-cose-cbor-encoded-cert:
  I-D.ietf-iotops-7228bis:
  I-D.ietf-schc-8824-update:
  I-D.ietf-tls-ctls:
  I-D.ietf-tls-super-jumbo-record-limit:
  I-D.ietf-uta-tls13-iot-profile:

  SP-800-186:
    target: https://doi.org/10.6028/NIST.SP.800-186
    title: "Recommendations for Discrete Logarithm-based Cryptography: Elliptic Curve Domain Parameters"
    seriesinfo:
      "NIST": "Special Publication 800-186"
    author:
      -
        ins: L. Chen
      -
        ins: D. Moody
      -
        ins: K. Randall
      -
        ins: A. Regenscheid
      -
        ins: A. Robinson
    date: February 2023

  SP-800-52:
    target: https://doi.org/10.6028/NIST.SP.800-52r2
    title: "Guidelines for the Selection, Configuration, and Use of Transport Layer Security (TLS) Implementations"
    seriesinfo:
      "NIST": "Special Publication 800-52 Revision 2"
    author:
      -
        ins: K. McKay
      -
        ins: D. Cooper
    date: August 2019

  SP-800-38C:
    target: https://doi.org/10.6028/NIST.SP.800-38C
    title: "Recommendation for Block Cipher Modes of Operation: the CCM Mode for Authentication and Confidentiality"
    seriesinfo:
      "NIST": "Special Publication 800-38C"
    author:
      -
        ins: M. Dworkin
    date: May 2004

  SP-800-38D:
    target: https://doi.org/10.6028/NIST.SP.800-38D
    title: "Recommendation for Block Cipher Modes of Operation: Galois/Counter Mode (GCM) and GMAC"
    seriesinfo:
      "NIST": "Special Publication 800-38D"
    author:
      -
        ins: M. Dworkin
    date: November 2007

  FIPS-180-4:
    target: https://doi.org/10.6028/NIST.FIPS.180-4
    title: "Secure Hash Standard (SHS)"
    author:
      -
        ins: NIST
    date: August 2015

  FIPS-186-5:
    target: https://doi.org/10.6028/NIST.FIPS.186-5
    title: "Digital Signature Standard (DSS)"
    author:
      -
        ins: NIST
    date: February 2023

  IEEE802.15.4:
    target: https://doi.org/10.1109/IEEESTD.2020.9144691
    title: "IEEE Standard for Low-Rate Wireless Networks"
    author:
      -
        ins: IEEE
    date: July 2020
    seriesinfo:
      IEEE Std: 802.15.4-2020

  BSI-TLS:
    target: https://www.bsi.bund.de/SharedDocs/Downloads/EN/BSI/Publications/TechGuidelines/TG02102/BSI-TR-02102-2.pdf
    title: "Technical Guideline TR-02102-2 Cryptographic Mechanisms: Recommendations and Key Lengths Part 2 – Use of Transport Layer Security (TLS)"
    author:
      -
        ins: "Bundesamt für Sicherheit in der Informationstechnik"
    date: January 2026

  SCHC-eval:
    target: https://ieeexplore.ieee.org/document/9685592
    title: Effective interoperability and security support for constrained IoT networks
    author:
      -
        ins: M. Dumay
      -
        ins: D. Barthel
      -
        ins: L. Toutain
      -
        ins: J. Lecoeuvre
    date: December 2021

  OlegHahm-ghc:
    target: https://github.com/OlegHahm/ghc
    title: Generic Header Compression
    author:
      -
        ins: O. Hahm
    date: July 2016

  IoT-Cert:
    target: https://kth.diva-portal.org/smash/get/diva2:1153958/FULLTEXT01.pdf
    title: Digital Certificates for the Internet of Things
    author:
      -
        ins: F. Forsby
    date: June 2017

  Illustrated-TLS12:
    target: https://tls12.xargs.org/
    title: The Illustrated TLS 1.2 Connection
    author:
      -
        ins: M. Driscoll

  Illustrated-TLS13:
    target: https://tls13.xargs.org/
    title: The Illustrated TLS 1.3 Connection
    author:
      -
        ins: M. Driscoll

  Performance:
    target: https://hal.science/hal-04382397
    title: Performance Comparison of EDHOC and DTLS 1.3 in Internet-of-Things Environments
    author:
      -
        ins: G. Fedrecheski
      -
        ins: M. Vučinić
      -
        ins: T. Watteyne
    date: January 2024

--- abstract

This document analyzes and compares the sizes of key exchange flights and
the per-packet message size overheads when using different security protocols to secure the Constrained Application Protocol (CoAP). Small message sizes are very important for reducing energy consumption, latency, and time to completion in constrained radio networks such as Low-Power Wide Area Networks (LPWANs). The analyzed security protocols are Transport Layer Security (TLS), Datagram Transport Layer Security (DTLS), Ephemeral Diffie-Hellman Over COSE (EDHOC), Object Security for Constrained RESTful Environments (OSCORE), and Group OSCORE. The DTLS and TLS record layers are analyzed with and without Generic Header Compression for IPv6 over Low-Power Wireless Personal Area Networks (6LoWPAN-GHC). DTLS is analyzed with and without Connection ID. The analysis helps deployers, implementers, and protocol designers to estimate the cost of securing CoAP and to choose protocols and options accordingly.

--- middle

# Introduction

Small message sizes are very important for reducing energy consumption, latency, and time to completion in constrained radio networks such as Low-Power Wireless Personal Area Networks (LoWPANs) and Low-Power Wide Area Networks (LPWANs). Constrained radio networks are not only characterized by very small frame sizes on the order of tens of bytes transmitted a few times per day at ultra-low speeds, but also by high latency and severe duty cycle constraints. Some constrained radio networks are also multi-hop, where the space available for payload in each frame shrinks with the length of the path, for example because a source routing header with one entry per hop is added in the non-storing mode of RPL {{RFC6550}}. Too large payload sizes may lead to unacceptable completion times due to fragmentation into a large number of frames and long waiting times between sending each frame (or resending frames, in the case of transmission errors). In constrained radio networks, the processing energy costs are typically almost negligible compared to the energy costs for radio and the energy costs for sensor measurement. Keeping the number of bytes or frames low is also essential for low latency and time to completion as well as efficient use of spectrum to support a large number of devices. See {{RFC8376}} for an overview of LPWANs and {{I-D.ietf-iotops-7228bis}} for terminology.

To reduce overhead, processing, and energy consumption in constrained radio networks, the IETF has specified a number of technologies for constrained networks, including:

* IPv6 over Low-Power Wireless Personal Area Networks (6LoWPAN) {{RFC4944}} with its header compression {{RFC6282}} and Generic Header Compression (6LoWPAN-GHC) {{RFC7400}};
* IPv6 over the Time-Slotted Channel Hopping mode of IEEE 802.15.4 {{IEEE802.15.4}} (6TiSCH) {{RFC9030}};
* the IPv6 Routing Protocol for Low-Power and Lossy Networks (RPL) {{RFC6550}};
* Static Context Header Compression and fragmentation (SCHC) {{RFC8724}};
* the Concise Binary Object Representation (CBOR) {{RFC8949}}, CBOR Object Signing and Encryption (COSE) {{RFC9052}}, and CBOR Encoded X.509 Certificates (C509) {{I-D.ietf-cose-cbor-encoded-cert}};
* the Constrained Application Protocol (CoAP) {{RFC7252}} and its security protocols Object Security for Constrained RESTful Environments (OSCORE) {{RFC8613}} and Group OSCORE {{RFC10021}};
* the Authentication and Authorization for Constrained Environments (ACE) framework {{RFC9200}};
* Ephemeral Diffie-Hellman Over COSE (EDHOC) {{RFC9528}}; and
* Datagram Transport Layer Security (DTLS) 1.3 {{RFC9147}}.

Compact message formats and protocols have also been explored as a means to decrease the energy consumption of IP-based applications and systems in general {{RFC9547}}.

This document analyzes and compares the sizes of Authenticated Key Exchange (AKE) flights and the per-packet message size overheads when using different security protocols to secure CoAP over UDP {{RFC7252}} and TCP {{RFC8323}}. The analyzed security protocols are DTLS 1.2 {{RFC6347}}, DTLS 1.3 {{RFC9147}}, TLS 1.2 {{RFC5246}}, TLS 1.3 {{RFC9846}}, EDHOC {{RFC9528}} {{RFC9668}}, OSCORE {{RFC8613}}, and Group OSCORE {{RFC10021}}. For comprehensiveness, {{ctls}} also gives indicative numbers for Compact TLS 1.3 (cTLS) {{I-D.ietf-tls-ctls}}, which is work in progress.

{{handshake}} compares the overhead of mutually authenticated key exchange protocols, while {{record}} covers the overhead of protocols for protection of application data. The protocols are analyzed with different algorithms and options. The DTLS and TLS record layers are analyzed with and without 6LoWPAN-GHC compression {{RFC7400}}. DTLS is analyzed with and without Connection ID {{RFC9146}}. {{ops}} discusses what the numbers mean for the operation of a network.

The analysis can be used to inform deployment decisions. Given the frame size, data rate, and duty cycle of a radio technology, the flight sizes in {{handshake}} indicate how many frames, and how much time and energy, a key exchange needs, and the overheads in {{record}} indicate how much of each frame remains for application data. This helps when choosing the security protocol, the type of credentials, and options such as Connection ID and header compression. The byte-level breakdowns are also useful to implementers and to designers of new protocols and encodings. Message size is only one of several criteria for selecting a security protocol, and this document does not recommend one protocol over another.

# Terminology and Notation {#terminology}

Readers are expected to be familiar with the terms and concepts of CoAP {{RFC7252}}, TLS 1.3 {{RFC9846}}, DTLS 1.3 {{RFC9147}}, EDHOC {{RFC9528}}, and OSCORE {{RFC8613}}, and with the terms described in {{RFC7925}}.

## Terms

The following terms are used in this document:

Authenticated Key Exchange (AKE):
: A protocol in which two endpoints authenticate each other and establish shared secret keys. The TLS handshake and EDHOC are AKEs.

Protocol for protection of application data:
: A protocol that encrypts and integrity protects application data with keys from an AKE or provisioned by other means, e.g., the (D)TLS record layers, OSCORE, and Group OSCORE.

Flight:
: One or more messages that one endpoint sends without waiting for a message from its peer (Section 5.7 of {{RFC9147}}). In the TLS 1.3, DTLS 1.3, and EDHOC key exchanges, the client (the EDHOC Initiator) sends flights #1 and #3, and the server (the EDHOC Responder) sends flight #2.

Integrity Check Value (ICV):
: The authentication tag of the Authenticated Encryption with Associated Data (AEAD) algorithms used in this document. "ICV", "tag", and "Auth Tag" are used interchangeably.

Raw Public Key (RPK):
: A public key that is sent without the enclosing certificate {{RFC7250}}.

Pre-Shared Key (PSK):
: A symmetric key that is shared between the endpoints before the key exchange.

ECDHE:
: Ephemeral Elliptic Curve Diffie-Hellman key exchange.

Connection ID (CID):
: The identifier that lets a DTLS endpoint map a record to a connection independently of addresses and ports {{RFC9146}} {{RFC9147}}. "CID" always refers to DTLS; the EDHOC connection identifiers are called C_I and C_R (Section 3.3 of {{RFC9528}}).

kid:
: The COSE header parameter that identifies a key by a key identifier {{RFC9052}}.

x5t:
: The COSE header parameter that identifies an X.509 certificate by a hash value {{RFC9360}}.

## Notation {#notation}

The examples in Sections {{<handshake}} and {{<record}} use the following conventions:

* Bytes are given as two hexadecimal digits in lower case, e.g., "fe fd".
* A pair of upper-case letters is a placeholder for one byte whose value depends on the instance and does not matter for the size: "LL" is a byte of a length field, "SS" is a byte of a sequence number (the record sequence number or the handshake message sequence number), "EE" is a byte of the epoch, "HH" is the first byte of the DTLS 1.3 unified header (DTLSCiphertext), and "ID" is a byte of an identifier such as a PSK identity or a ticket.
* "..." stands for bytes that are not shown; their number follows from the stated length.
* The number in parentheses after a field name is the length of the bytes shown below it; nested fields are indented and counted separately. Where an example is followed by a sum, a term that covers several fields names them in parentheses.
* Text after "//" is a comment.

The (D)TLS examples are not test vectors: the cryptographic parts are replaced with byte strings of the same length, and the placeholders above are used for other fields whose values are arbitrary.

# Underlying Layers {#layers}

The overheads described in Sections {{<handshake}} and {{<record}} are independent of the underlying layers as they do not consider DTLS handshake message fragmentation, how to compose DTLS handshake messages into records, and how the underlying layers influence the choice of application plaintext sizes. The complete overhead for all layers depends on the combination of layers as well as assumptions regarding the devices and applications; these considerations are out of scope of this document. This section only gives a short overview of the overheads of UDP, TCP, and CoAP.

DTLS is usually sent over UDP, which has an 8-byte header, while TLS is usually sent over TCP, which has a 20-byte header when no TCP options are used. TCP also needs segments that carry no application data, for connection establishment, acknowledgments, and connection termination.

EDHOC is usually sent over CoAP. With the assumptions in {{marco}} of this document, CoAP adds 12 bytes to EDHOC message_1 (flight #1) and 5 bytes to message_2 (flight #2). For message_3 (flight #3), CoAP adds 12 bytes when message_3 is sent on its own, and 1 byte in the example when message_3 is sent together with the first OSCORE-protected request using the EDHOC + OSCORE combined request defined in {{RFC9668}}. OSCORE and Group OSCORE are part of the CoAP message and are typically sent over UDP. A comparison of the total size for DTLS and EDHOC when transported over IEEE 802.15.4 and 6LoWPAN is provided in {{Performance}}.

IPv6, UDP, and CoAP headers can be compressed with SCHC {{RFC8724}} {{RFC8824}} {{I-D.ietf-schc-8824-update}}. The use of SCHC can significantly reduce the overhead. {{SCHC-eval}} gives an evaluation of how SCHC reduces this overhead for OSCORE and the DTLS 1.2 record layer when used in several LPWAN radio technologies.

Fragmentation can also increase the total overhead. CoAP, the (D)TLS handshake, 6LoWPAN, SCHC, and IP all provide fragmentation. If, how, and where fragmentation is done depends heavily on the underlying layers. See {{ops}} for the operational implications.

# Overhead of Authenticated Key Exchange Protocols {#handshake}

This section analyzes and compares the sizes of key exchange flights for different protocols.

To enable a comparison between protocols, the following assumptions are made:

* The overhead calculations in this section use an 8-byte ICV (e.g., AEAD_AES_128_CCM_8 {{RFC6655}} or AES-CCM-16-64-128 {{RFC9053}}) or a 16-byte ICV (e.g., AES-CCM {{SP-800-38C}}, AES-GCM {{SP-800-38D}}, or ChaCha20-Poly1305 {{RFC8439}}).
* A minimum number of algorithms and cipher suites is offered. The algorithms used are: for key exchange, ECDHE with P-256 {{SP-800-186}} (called secp256r1 in TLS) or with X25519 {{RFC7748}}; for signatures, the Elliptic Curve Digital Signature Algorithm (ECDSA) {{FIPS-186-5}} with P-256 and SHA-256, or Ed25519 {{RFC8032}}; for authenticated encryption, AES in Counter with CBC-MAC mode with an 8-byte ICV (AES-CCM_8, written CCM_8 below); and the hash function SHA-256 {{FIPS-180-4}}.
* The length of key identifiers (kid) is 1 byte, and the length of x5t hash values is 8 bytes.
* The length of DTLS Connection IDs (CIDs) and of EDHOC connection identifiers is 1 byte.
* DTLS handshake message fragmentation is not considered.
* As many (D)TLS handshake messages as possible are sent in a single record.
* Only mandatory (D)TLS extensions are included.
* Denial-of-Service (DoS) protection with DTLS HelloVerifyRequest {{RFC6347}}, HelloRetryRequest {{RFC9147}}, or the CoAP Echo Option {{RFC9175}} is not considered.

The choices of algorithms are based on the profiles in {{RFC7925}} and {{I-D.ietf-uta-tls13-iot-profile}}, and on the EDHOC application profiles, see Section 3.9 of {{RFC9528}}.

{{summ-handshake}} gives a short summary of the message overhead based on different parameters and assumptions. The following sections detail the assumptions and the calculations.

## Summary {#summ-handshake}

The DTLS overhead is dependent on the CID, and the EDHOC overhead is dependent on the EDHOC connection identifiers. The EDHOC overhead is also dependent on the key or certificate identifiers included. Key identifiers are byte strings used to identify a cryptographic key. Certificate identifiers are used to identify a certificate. If 8-byte key identifiers are used instead of 1-byte key identifiers, the EDHOC kid numbers for flights #2 and #3 increase by 8 bytes (9 bytes for flight #3 with static DH keys).

The TLS and DTLS overhead is dependent on the group used for key exchange and on the signature algorithm. The groups secp256r1 and x25519 are defined for TLS 1.3 in Section 4.3.7 of {{RFC9846}}, and the signature schemes ecdsa_secp256r1_sha256 and ed25519 in Section 4.3.3 of {{RFC9846}}. secp256r1 and ecdsa_secp256r1_sha256 have a less compact encoding than x25519 and ed25519: a secp256r1 key share is a 65-byte uncompressed point and an ECDSA signature is DER-encoded, whereas an x25519 key share is 32 bytes and an ed25519 signature is always 64 bytes.

{{fig-compare1}} compares the message sizes of DTLS 1.3 and EDHOC handshakes with CID and the mandatory-to-implement algorithms CCM_8, P-256, and ECDSA {{I-D.ietf-uta-tls13-iot-profile}} {{RFC9528}}. In the EDHOC rows, "Signature" and "Static DH" denote authentication with signature keys and with static Diffie-Hellman keys (Section 3.2 of {{RFC9528}}), and "x5t" and "kid" denote how the authentication credential is identified (see {{terminology}}). The DTLS 1.3 rows are derived in {{dtls13}} and the EDHOC rows in {{edhoc}}. The cached information rows assume that {{RFC7924}} is used with DTLS 1.3, see {{cached}}.

~~~~~~~~~~~~~~~~~~~~~~~ aasvg
=====================================================================
 Flight                                   #1      #2      #3   Total
---------------------------------------------------------------------
 DTLS 1.3 - RPKs, ECDHE                  185     452     255     892
 DTLS 1.3 - Compressed RPKs, ECDHE       185     420     223     828
 DTLS 1.3 - Cached RPK, RPK, ECDHE       225     400     255     880
 DTLS 1.3 - Cached X.509, RPK, ECDHE     219     395     255     869
 DTLS 1.3 - PSK, ECDHE                   219     226      56     501
 DTLS 1.3 - PSK                          136     153      56     345
---------------------------------------------------------------------
 EDHOC - Signature X.509s, x5t, ECDHE     37     115      90     242
 EDHOC - Signature RPKs,   kid, ECDHE     37     102      77     216
 EDHOC - Static DH X.509s, x5t, ECDHE     37      58      33     128
 EDHOC - Static DH RPKs,   kid, ECDHE     37      45      19     101
=====================================================================
~~~~~~~~~~~~~~~~~~~~~~~
{: #fig-compare1 title="Comparison of message sizes in bytes with Connection ID (CCM_8, P-256, and ECDSA)" artwork-align="center"}

{{fig-compare2}} compares the message sizes of DTLS 1.3 {{RFC9147}} and TLS 1.3 {{RFC9846}} handshakes without CID but with the same algorithms CCM_8, P-256, and ECDSA.

~~~~~~~~~~~~~~~~~~~~~~~ aasvg
=====================================================================
 Flight                                   #1      #2      #3   Total
---------------------------------------------------------------------
 DTLS 1.3 - RPKs, ECDHE                  179     445     254     878
 DTLS 1.3 - PSK, ECDHE                   213     219      55     487
 DTLS 1.3 - PSK                          130     146      55     331
---------------------------------------------------------------------
 TLS 1.3  - RPKs, ECDHE                  162     392     233     787
 TLS 1.3  - PSK, ECDHE                   196     190      50     436
 TLS 1.3  - PSK                          113     117      50     280
=====================================================================
~~~~~~~~~~~~~~~~~~~~~~~
{: #fig-compare2 title="Comparison of message sizes in bytes without Connection ID (CCM_8, secp256r1, and ecdsa_secp256r1_sha256 or PSK)" artwork-align="center"}

{{fig-compare3}} is the same as {{fig-compare2}} but with the more compactly encoded key shares and signatures of x25519 and ed25519.

~~~~~~~~~~~~~~~~~~~~~~~ aasvg
=====================================================================
 Flight                                   #1      #2      #3   Total
---------------------------------------------------------------------
 DTLS 1.3 - RPKs, ECDHE                  146     358     200     704
 DTLS 1.3 - PSK, ECDHE                   180     186      55     421
 DTLS 1.3 - PSK                          130     146      55     331
---------------------------------------------------------------------
 TLS 1.3  - RPKs, ECDHE                  129     305     179     613
 TLS 1.3  - PSK, ECDHE                   163     157      50     370
 TLS 1.3  - PSK                          113     117      50     280
=====================================================================
~~~~~~~~~~~~~~~~~~~~~~~
{: #fig-compare3 title="Comparison of message sizes in bytes without Connection ID (CCM_8, x25519, and ed25519 or PSK)" artwork-align="center"}

The numbers in Figures {{<fig-compare1}}, {{<fig-compare2}}, and {{<fig-compare3}} were calculated with 8-byte tags, consistent with the algorithms that are mandatory to implement per {{I-D.ietf-uta-tls13-iot-profile}} and Section 8 of {{RFC9528}}. If 16-byte tags are used with a SHA-256 cipher suite, the (D)TLS numbers for flights #2 and #3 increase by 8 bytes and the numbers in the Total column by 16 bytes. For EDHOC with signature keys, only message_3 increases, by 8 bytes; for EDHOC with static DH keys and a cipher suite with a 16-byte MAC, message_2 increases by 8 bytes and message_3 by 17 bytes (16 bytes with x5t).

The numbers in Figures {{<fig-compare1}}, {{<fig-compare2}}, and {{<fig-compare3}} do not consider underlying layers, as explained in {{layers}}.

## DTLS 1.3 {#dtls13}

This section gives an estimate of the message sizes of DTLS 1.3 with different authentication methods. The record and handshake message formats are specified in Sections 4 and 5 of {{RFC9147}} (Figure 4 of {{RFC9147}} shows examples of the record headers), and Section 5.7 of {{RFC9147}} gives an overview of the messages in each flight. The notation of the examples is explained in {{notation}}.

### Message Sizes RPK + ECDHE {#size-dtls13rpk}

In this section, CCM_8, P-256, ECDSA, and a 1-byte CID are used. The format of the RPKs is shown in {{rpkformat}}.

#### Flight \#1 {#dtls13f1rpk}

~~~~~~~~~~~~~~~~~~~~~~~
Record Header - DTLSPlaintext (13 bytes):
16 fe fd EE EE SS SS SS SS SS SS LL LL

  Handshake Header - Client Hello (12 bytes):
  01 LL LL LL SS SS 00 00 00 LL LL LL

    Legacy Version (2 bytes):
    fe fd

    Client Random (32 bytes):
    00 01 02 03 04 05 06 07 08 09 0a 0b 0c 0d 0e 0f 10 11 12 13
    14 15 16 17 18 19 1a 1b 1c 1d 1e 1f

    Legacy Session ID (1 byte):
    00

    Legacy Cookie (1 byte):
    00

    Cipher Suites (TLS_AES_128_CCM_8_SHA256) (4 bytes):
    00 02 13 05

    Compression Methods (null) (2 bytes):
    01 00

    Extensions Length (2 bytes):
    LL LL

      Extension - Supported Groups (secp256r1) (8 bytes):
      00 0a 00 04 00 02 00 17

      Extension - Signature Algorithms (ecdsa_secp256r1_sha256)
      (8 bytes):
      00 0d 00 04 00 02 04 03

      Extension - Key Share (secp256r1) (75 bytes):
      00 33 00 47 00 45 00 17 00 41
      04 00 01 02 03 04 05 06 07 08 09 0a 0b 0c 0d 0e 0f 10 11 12
      13 14 15 16 17 18 19 1a 1b 1c 1d 1e 1f 00 01 02 03 04 05 06
      07 08 09 0a 0b 0c 0d 0e 0f 10 11 12 13 14 15 16 17 18 19 1a
      1b 1c 1d 1e 1f

      Extension - Supported Versions (1.3) (7 bytes):
      00 2b 00 03 02 fe fc

      Extension - Client Certificate Type (Raw Public Key) (6 bytes):
      00 13 00 02 01 02

      Extension - Server Certificate Type (Raw Public Key) (6 bytes):
      00 14 00 02 01 02

      Extension - Connection Identifier (42) (6 bytes):
      00 36 00 02 01 42
~~~~~~~~~~~~~~~~~~~~~~~

DTLS 1.3 RPK + ECDHE flight #1 gives 185 bytes of overhead:

~~~~~~~~~~~~~~~~~~~~~~~
13 + 12 + 2 + 32 + 1 + 1 + 4 + 2 + 2 + 8 + 8 + 75 + 7 + 6 + 6 + 6
= 185 bytes
~~~~~~~~~~~~~~~~~~~~~~~

With an x25519 key share, the overhead is 185 - 33 = 152 bytes.

#### Flight \#2 {#dtls13f2rpk}

~~~~~~~~~~~~~~~~~~~~~~~
Record Header - DTLSPlaintext (13 bytes):
16 fe fd EE EE SS SS SS SS SS SS LL LL

  Handshake Header - Server Hello (12 bytes):
  02 LL LL LL SS SS 00 00 00 LL LL LL

    Legacy Version (2 bytes):
    fe fd

    Server Random (32 bytes):
    00 01 02 03 04 05 06 07 08 09 0a 0b 0c 0d 0e 0f 10 11 12 13
    14 15 16 17 18 19 1a 1b 1c 1d 1e 1f

    Legacy Session ID (1 byte):
    00

    Cipher Suite (TLS_AES_128_CCM_8_SHA256) (2 bytes):
    13 05

    Compression Method (null) (1 byte):
    00

    Extensions Length (2 bytes):
    LL LL

      Extension - Key Share (secp256r1) (73 bytes):
      00 33 00 45 00 17 00 41
      04 00 01 02 03 04 05 06 07 08 09 0a 0b 0c 0d 0e 0f 10 11 12
      13 14 15 16 17 18 19 1a 1b 1c 1d 1e 1f 00 01 02 03 04 05 06
      07 08 09 0a 0b 0c 0d 0e 0f 10 11 12 13 14 15 16 17 18 19 1a
      1b 1c 1d 1e 1f

      Extension - Supported Versions (1.3) (6 bytes):
      00 2b 00 02 fe fc

      Extension - Connection Identifier (43) (6 bytes):
      00 36 00 02 01 43

Record Header - DTLSCiphertext (3 bytes):
HH 42 SS

  Handshake Header - Encrypted Extensions (12 bytes):
  08 LL LL LL SS SS 00 00 00 LL LL LL

    Extensions Length (2 bytes):
    LL LL

      Extension - Client Certificate Type (Raw Public Key) (5 bytes):
      00 13 00 01 02

      Extension - Server Certificate Type (Raw Public Key) (5 bytes):
      00 14 00 01 02

  Handshake Header - Certificate Request (12 bytes):
  0d LL LL LL SS SS 00 00 00 LL LL LL

    Request Context (1 byte):
    00

    Extensions Length (2 bytes):
    LL LL

      Extension - Signature Algorithms (ecdsa_secp256r1_sha256)
      (8 bytes):
      00 0d 00 04 00 02 04 03

  Handshake Header - Certificate (12 bytes):
  0b LL LL LL SS SS 00 00 00 LL LL LL

    Request Context (1 byte):
    00

    Certificate List Length (3 bytes):
    LL LL LL

    Certificate Length (3 bytes):
    LL LL LL

    Certificate (Uncompressed secp256r1 RPK) (91 bytes):
    30 59 30 13 ... // DER-encoded RPK

    Certificate Extensions (2 bytes):
    00 00

  Handshake Header - Certificate Verify (12 bytes):
  0f LL LL LL SS SS 00 00 00 LL LL LL

    Signature (ecdsa_secp256r1_sha256) (average 75 bytes):
    04 03 LL LL
    30 LL 02 LL ... 02 LL ... // DER-encoded signature

  Handshake Header - Finished (12 bytes):
  14 LL LL LL SS SS 00 00 00 LL LL LL

    Verify Data (32 bytes):
    00 01 02 03 04 05 06 07 08 09 0a 0b 0c 0d 0e 0f 10 11 12 13
    14 15 16 17 18 19 1a 1b 1c 1d 1e 1f

  Record Type (1 byte):
  16

Auth Tag (8 bytes):
e0 8b 0e 45 5a 35 0a e5
~~~~~~~~~~~~~~~~~~~~~~~

DTLS 1.3 RPK + ECDHE flight #2 gives 452 bytes of overhead:

~~~~~~~~~~~~~~~~~~~~~~~
13 (plaintext record header) + 137 (Server Hello)
+ 3 (ciphertext record header) + 24 (Encrypted Extensions)
+ 23 (Certificate Request) + 112 (Certificate)
+ 87 (Certificate Verify) + 44 (Finished) + 1 (record type)
+ 8 (auth tag) = 452 bytes
~~~~~~~~~~~~~~~~~~~~~~~

The DER-encoded ECDSA signature is 70 to 72 bytes (71 on average), and the Signature field adds the 2-byte signature scheme and a 2-byte length, so it is 75 bytes on average.

The overhead changes as follows with other choices:

* With a point-compressed secp256r1 RPK, the overhead is 452 - 32 = 420 bytes (the RPK is 59 bytes instead of 91 bytes, see {{rpkformat}}).
* With an ed25519 RPK and signature, the overhead is 452 - 47 - 7 = 398 bytes (the RPK is 44 bytes instead of 91 bytes, and the Signature field is 68 bytes instead of 75 bytes on average).
* With an x25519 key share, the overhead is 452 - 33 = 419 bytes.
* With x25519 and ed25519, the overhead is 452 - 47 - 33 - 7 = 365 bytes.

#### Flight \#3 {#dtls13f3rpk}

~~~~~~~~~~~~~~~~~~~~~~~
Record Header - DTLSCiphertext (3 bytes):
HH 43 SS

  Handshake Header - Certificate (12 bytes):
  0b LL LL LL SS SS 00 00 00 LL LL LL

    Request Context (1 byte):
    00

    Certificate List Length (3 bytes):
    LL LL LL

    Certificate Length (3 bytes):
    LL LL LL

    Certificate (Uncompressed secp256r1 RPK) (91 bytes):
    30 59 30 13 ... // DER-encoded RPK

    Certificate Extensions (2 bytes):
    00 00

  Handshake Header - Certificate Verify (12 bytes):
  0f LL LL LL SS SS 00 00 00 LL LL LL

    Signature (ecdsa_secp256r1_sha256) (average 75 bytes):
    04 03 LL LL
    30 LL 02 LL ... 02 LL ... // DER-encoded signature

  Handshake Header - Finished (12 bytes):
  14 LL LL LL SS SS 00 00 00 LL LL LL

    Verify Data (32 bytes) // SHA-256:
    00 01 02 03 04 05 06 07 08 09 0a 0b 0c 0d 0e 0f 10 11 12 13
    14 15 16 17 18 19 1a 1b 1c 1d 1e 1f

  Record Type (1 byte):
  16

Auth Tag (8 bytes) // AES-CCM_8:
00 01 02 03 04 05 06 07
~~~~~~~~~~~~~~~~~~~~~~~

DTLS 1.3 RPK + ECDHE flight #3 gives 255 bytes of overhead:

~~~~~~~~~~~~~~~~~~~~~~~
3 (ciphertext record header) + 112 (Certificate)
+ 87 (Certificate Verify) + 44 (Finished) + 1 (record type)
+ 8 (auth tag) = 255 bytes
~~~~~~~~~~~~~~~~~~~~~~~

The overhead changes as follows with other choices:

* With a point-compressed secp256r1 RPK, the overhead is 255 - 32 = 223 bytes (the RPK is 59 bytes instead of 91 bytes, see {{rpkformat}}).
* With an ed25519 RPK and signature, the overhead is 255 - 47 - 7 = 201 bytes (the RPK is 44 bytes instead of 91 bytes, and the Signature field is 68 bytes instead of 75 bytes on average).


### Message Sizes PSK + ECDHE

#### Flight \#1 {#dtls13f1pskecdhe}

The differences in overhead compared to {{dtls13f1rpk}} are:

The following extensions are added:

~~~~~~~~~~~~~~~~~~~~~~~
+ Extension - PSK Key Exchange Modes (6 bytes):
  00 2d 00 02 01 01

+ Extension - Pre-Shared Key (48 bytes):
  00 29 00 2c
  00 07 00 01 ID 00 00 00 00
  00 21 20 00 01 02 03 04 05 06 07 08 09 0a 0b 0c 0d 0e 0f 10
  11 12 13 14 15 16 17 18 19 1a 1b 1c 1d 1e 1f
~~~~~~~~~~~~~~~~~~~~~~~

The following extensions are removed:

~~~~~~~~~~~~~~~~~~~~~~~
- Extension - Signature Algorithms (ecdsa_secp256r1_sha256) (8 bytes)

- Extension - Client Certificate Type (Raw Public Key) (6 bytes)

- Extension - Server Certificate Type (Raw Public Key) (6 bytes)
~~~~~~~~~~~~~~~~~~~~~~~

DTLS 1.3 PSK + ECDHE flight #1 gives 219 bytes of overhead:

~~~~~~~~~~~~~~~~~~~~~~~
185 + 6 + 48 - 8 - 6 - 6 = 219 bytes
~~~~~~~~~~~~~~~~~~~~~~~

#### Flight \#2 {#dtls13f2pskecdhe}

The differences in overhead compared to {{dtls13f2rpk}} are:

The following extension is added:

~~~~~~~~~~~~~~~~~~~~~~~
+ Extension - Pre-Shared Key (6 bytes)
  00 29 00 02 00 00
~~~~~~~~~~~~~~~~~~~~~~~

The following are removed:

~~~~~~~~~~~~~~~~~~~~~~~
- Handshake Message Certificate (112 bytes)

- Handshake Message CertificateVerify (87 bytes)

- Handshake Message CertificateRequest (23 bytes)

- Extension - Client Certificate Type (Raw Public Key) (5 bytes)

- Extension - Server Certificate Type (Raw Public Key) (5 bytes)
~~~~~~~~~~~~~~~~~~~~~~~

DTLS 1.3 PSK + ECDHE flight #2 gives 226 bytes of overhead:

~~~~~~~~~~~~~~~~~~~~~~~
452 + 6 - 112 - 87 - 23 - 5 - 5 = 226 bytes
~~~~~~~~~~~~~~~~~~~~~~~

#### Flight \#3 {#dtls13f3pskecdhe}

The differences in overhead compared to {{dtls13f3rpk}} are:

The following are removed:

~~~~~~~~~~~~~~~~~~~~~~~
- Handshake Message Certificate (112 bytes)

- Handshake Message Certificate Verify (87 bytes)
~~~~~~~~~~~~~~~~~~~~~~~

DTLS 1.3 PSK + ECDHE flight #3 gives 56 bytes of overhead:

~~~~~~~~~~~~~~~~~~~~~~~
255 - 112 - 87 = 56 bytes
~~~~~~~~~~~~~~~~~~~~~~~



### Message Sizes PSK

#### Flight \#1 {#dtls13f1psk}

The differences in overhead compared to {{dtls13f1pskecdhe}} are:

The following extensions are removed:

~~~~~~~~~~~~~~~~~~~~~~~
- Extension - Supported Groups (secp256r1) (8 bytes)

- Extension - Key Share (75 bytes)
~~~~~~~~~~~~~~~~~~~~~~~

The following extension is changed (same size), as only psk_ke is offered:

~~~~~~~~~~~~~~~~~~~~~~~
Extension - PSK Key Exchange Modes (6 bytes):
  00 2d 00 02 01 00
~~~~~~~~~~~~~~~~~~~~~~~

DTLS 1.3 PSK flight #1 gives 136 bytes of overhead:

~~~~~~~~~~~~~~~~~~~~~~~
219 - 8 - 75 = 136 bytes
~~~~~~~~~~~~~~~~~~~~~~~

#### Flight \#2 {#dtls13f2psk}

The differences in overhead compared to {{dtls13f2pskecdhe}} are:

The following extension is removed:

~~~~~~~~~~~~~~~~~~~~~~~
- Extension - Key Share (73 bytes)
~~~~~~~~~~~~~~~~~~~~~~~

DTLS 1.3 PSK flight #2 gives 153 bytes of overhead:

~~~~~~~~~~~~~~~~~~~~~~~
226 - 73 = 153 bytes
~~~~~~~~~~~~~~~~~~~~~~~

#### Flight \#3 {#dtls13f3psk}

There are no differences in overhead compared to {{dtls13f3pskecdhe}}.

DTLS 1.3 PSK flight #3 gives 56 bytes of overhead.




### Cached Information {#cached}

This section considers the effect of {{RFC7924}} on the message size overhead. {{RFC7924}} is specified for TLS 1.2 and DTLS 1.2; the numbers assume that the server's certificate in the DTLS 1.3 Certificate message is replaced by its 32-byte hash.

Cached information lets the client refer to a server certificate cached from a previous connection, which moves bytes from flight #2 to flight #1. The cached certificate can be an RPK or X.509.

The differences compared to {{size-dtls13rpk}} are detailed in the following subsections.

#### Flight \#1

For the flight #1, the following is added:

~~~~~~~~~~~~~~~~~~~~~~~
+ Extension - Client Cached Information (40 bytes):
  00 19 LL LL LL LL
  01 20 00 01 02 03 04 05 06 07 08 09 0a 0b 0c 0d 0e 0f 10
  11 12 13 14 15 16 17 18 19 1a 1b 1c 1d 1e 1f
~~~~~~~~~~~~~~~~~~~~~~~

DTLS 1.3 flight #1 with a cached RPK gives 225 bytes of overhead:

~~~~~~~~~~~~~~~~~~~~~~~
185 + 40 = 225 bytes
~~~~~~~~~~~~~~~~~~~~~~~

In the case the cached certificate is X.509, the following is removed:

~~~~~~~~~~~~~~~~~~~~~~~
- Extension - Server Certificate Type (Raw Public Key) (6 bytes)
~~~~~~~~~~~~~~~~~~~~~~~

DTLS 1.3 flight #1 with a cached X.509 certificate gives 219 bytes of overhead:

~~~~~~~~~~~~~~~~~~~~~~~
225 - 6 = 219 bytes
~~~~~~~~~~~~~~~~~~~~~~~

#### Flight \#2

For the flight #2, the following is added:

~~~~~~~~~~~~~~~~~~~~~~~
+ Extension - Server Cached Information (7 bytes):
  00 19 LL LL LL LL 01
~~~~~~~~~~~~~~~~~~~~~~~

And the following is reduced:

~~~~~~~~~~~~~~~~~~~~~~~
- Server Certificate (91 bytes -> 32 bytes)
~~~~~~~~~~~~~~~~~~~~~~~

DTLS 1.3 flight #2 with a cached RPK gives 400 bytes of overhead:

~~~~~~~~~~~~~~~~~~~~~~~
452 + 7 - 59 = 400 bytes
~~~~~~~~~~~~~~~~~~~~~~~

In the case the cached certificate is X.509, the following is removed:

~~~~~~~~~~~~~~~~~~~~~~~
- Extension - Server Certificate Type (Raw Public Key) (5 bytes)
~~~~~~~~~~~~~~~~~~~~~~~

DTLS 1.3 flight #2 with a cached X.509 certificate gives 395 bytes of overhead:

~~~~~~~~~~~~~~~~~~~~~~~
400 - 5 = 395 bytes
~~~~~~~~~~~~~~~~~~~~~~~


### Resumption {#resumption}

To enable resumption, the server sends the handshake message New Session Ticket after the handshake has completed.

~~~~~~~~~~~~~~~~~~~~~~~
Record Header - DTLSCiphertext (3 bytes):
HH 42 SS

  Handshake Header - New Session Ticket (12 bytes):
  04 LL LL LL SS SS 00 00 00 LL LL LL

    Ticket Lifetime (4 bytes):
    00 01 02 03

    Ticket Age Add (4 bytes):
    00 01 02 03

    Ticket Nonce (2 bytes):
    01 00

    Ticket (6 bytes):
    00 04 ID ID ID ID

    Extensions (2 bytes):
    00 00

  Record Type (1 byte):
  16

Auth Tag (8 bytes) // AES-CCM_8:
00 01 02 03 04 05 06 07
~~~~~~~~~~~~~~~~~~~~~~~

Enabling resumption adds 42 bytes, sent by the server after the initial DTLS handshake:

~~~~~~~~~~~~~~~~~~~~~~~
3 + 12 + 4 + 4 + 2 + 6 + 2 + 1 + 8 = 42 bytes
~~~~~~~~~~~~~~~~~~~~~~~

The resumption handshake is an ordinary PSK handshake with or without ECDHE; with the 4-byte ticket above, flight #1 is 3 bytes larger than in the PSK examples.

### DTLS Without Connection ID

Without a CID, the DTLS 1.3 flight sizes change as follows (flight #1 and flight #2 no longer carry the 6-byte Connection Identifier extension, and the 1-byte CID is no longer present in the DTLSCiphertext record headers of flight #2 and flight #3).

~~~~~~~~~~~~~~~~~~~~~~~
DTLS 1.3 flight #1:   -6 bytes
DTLS 1.3 flight #2:   -7 bytes
DTLS 1.3 flight #3:   -1 byte
~~~~~~~~~~~~~~~~~~~~~~~



### Raw Public Keys (RPKs) {#rpkformat}

RPKs in TLS consist of a DER-encoded ASN.1 SubjectPublicKeyInfo structure {{RFC7250}}. This section illustrates the format of a P-256 (secp256r1) SubjectPublicKeyInfo {{RFC5480}} with and without point compression as well as an ed25519 SubjectPublicKeyInfo {{RFC8410}}. The object identifiers for ecPublicKey and secp256r1 are defined in Sections 2.1.1 and 2.1.1.1 of {{RFC5480}}, and the object identifier for ed25519 in Section 3 of {{RFC8410}}. Point compression in SubjectPublicKeyInfo is defined in Section 2.2 of {{RFC5480}} and is, therefore, theoretically possible to use in RPKs and X.509 certificates used in (D)TLS; it is shown here to illustrate the possible saving.

#### secp256r1 SubjectPublicKeyInfo Without Point Compression

~~~~~~~~~~~~~~~~~~~~~~~
0x30 // Sequence
0x59 // Size 89

0x30 // Sequence
0x13 // Size 19
0x06 0x07 0x2a 0x86 0x48 0xce 0x3d 0x02 0x01
     // OID 1.2.840.10045.2.1 (ecPublicKey)
0x06 0x08 0x2a 0x86 0x48 0xce 0x3d 0x03 0x01 0x07
     // OID 1.2.840.10045.3.1.7 (secp256r1)

0x03 // Bit string
0x42 // Size 66
0x00 // Unused bits 0
0x04 // Uncompressed
...... 64 bytes X and Y

Total of 91 bytes
~~~~~~~~~~~~~~~~~~~~~~~

#### secp256r1 SubjectPublicKeyInfo With Point Compression

~~~~~~~~~~~~~~~~~~~~~~~
0x30 // Sequence
0x39 // Size 57

0x30 // Sequence
0x13 // Size 19
0x06 0x07 0x2a 0x86 0x48 0xce 0x3d 0x02 0x01
     // OID 1.2.840.10045.2.1 (ecPublicKey)
0x06 0x08 0x2a 0x86 0x48 0xce 0x3d 0x03 0x01 0x07
     // OID 1.2.840.10045.3.1.7 (secp256r1)

0x03 // Bit string
0x22 // Size 34
0x00 // Unused bits 0
0x03 // Compressed
...... 32 bytes X

Total of 59 bytes
~~~~~~~~~~~~~~~~~~~~~~~

#### ed25519 SubjectPublicKeyInfo

~~~~~~~~~~~~~~~~~~~~~~~
0x30 // Sequence
0x2a // Size 42

0x30 // Sequence
0x05 // Size 5
0x06 0x03 0x2b 0x65 0x70
     // OID 1.3.101.112 (ed25519)

0x03 // Bit string
0x21 // Size 33
0x00 // Unused bits 0
...... 32 bytes

Total of 44 bytes
~~~~~~~~~~~~~~~~~~~~~~~



## TLS 1.3

The major changes compared to DTLS 1.3 are a different record header, a smaller handshake header, and that Connection ID is not supported. Additional work has the goal of further reducing the overhead of TLS 1.3; see {{ctls}}.

### Message Sizes RPK + ECDHE

CCM_8, x25519, and ed25519 are used in this section. The format of the RPKs is shown in {{rpkformat}}.

#### Flight \#1 {#tls13f1rpk}

~~~~~~~~~~~~~~~~~~~~~~~
Record Header - TLSPlaintext (5 bytes):
16 03 03 LL LL

  Handshake Header - Client Hello (4 bytes):
  01 LL LL LL

    Legacy Version (2 bytes):
    03 03

    Client Random (32 bytes):
    00 01 02 03 04 05 06 07 08 09 0a 0b 0c 0d 0e 0f 10 11 12 13
    14 15 16 17 18 19 1a 1b 1c 1d 1e 1f

    Legacy Session ID (1 byte):
    00

    Cipher Suites (TLS_AES_128_CCM_8_SHA256) (4 bytes):
    00 02 13 05

    Compression Methods (null) (2 bytes):
    01 00

    Extensions Length (2 bytes):
    LL LL

      Extension - Supported Groups (x25519) (8 bytes):
      00 0a 00 04 00 02 00 1d

      Extension - Signature Algorithms (ed25519)
      (8 bytes):
      00 0d 00 04 00 02 08 07

      Extension - Key Share (x25519) (42 bytes):
      00 33 00 26 00 24 00 1d 00 20
      00 01 02 03 04 05 06 07 08 09 0a 0b 0c 0d 0e 0f 10 11 12 13
      14 15 16 17 18 19 1a 1b 1c 1d 1e 1f

      Extension - Supported Versions (1.3) (7 bytes):
      00 2b 00 03 02 03 04

      Extension - Client Certificate Type (Raw Public Key) (6 bytes):
      00 13 00 02 01 02

      Extension - Server Certificate Type (Raw Public Key) (6 bytes):
      00 14 00 02 01 02
~~~~~~~~~~~~~~~~~~~~~~~

TLS 1.3 RPK + ECDHE flight #1 gives 129 bytes of overhead:

~~~~~~~~~~~~~~~~~~~~~~~
5 + 4 + 2 + 32 + 1 + 4 + 2 + 2 + 8 + 8 + 42 + 7 + 6 + 6 = 129 bytes
~~~~~~~~~~~~~~~~~~~~~~~

#### Flight \#2 {#tls13f2rpk}

~~~~~~~~~~~~~~~~~~~~~~~
Record Header - TLSPlaintext (5 bytes):
16 03 03 LL LL

  Handshake Header - Server Hello (4 bytes):
  02 LL LL LL

    Legacy Version (2 bytes):
    03 03

    Server Random (32 bytes):
    00 01 02 03 04 05 06 07 08 09 0a 0b 0c 0d 0e 0f 10 11 12 13
    14 15 16 17 18 19 1a 1b 1c 1d 1e 1f

    Legacy Session ID (1 byte):
    00

    Cipher Suite (TLS_AES_128_CCM_8_SHA256) (2 bytes):
    13 05

    Compression Method (null) (1 byte):
    00

    Extensions Length (2 bytes):
    LL LL

      Extension - Key Share (x25519) (40 bytes):
      00 33 00 24 00 1d 00 20
      00 01 02 03 04 05 06 07 08 09 0a 0b 0c 0d 0e 0f 10 11 12 13
      14 15 16 17 18 19 1a 1b 1c 1d 1e 1f

      Extension - Supported Versions (1.3) (6 bytes):
      00 2b 00 02 03 04

Record Header - TLSCiphertext (5 bytes):
17 03 03 LL LL

  Handshake Header - Encrypted Extensions (4 bytes):
  08 LL LL LL

    Extensions Length (2 bytes):
    LL LL

      Extension - Client Certificate Type (Raw Public Key) (5 bytes):
      00 13 00 01 02

      Extension - Server Certificate Type (Raw Public Key) (5 bytes):
      00 14 00 01 02

  Handshake Header - Certificate Request (4 bytes):
  0d LL LL LL

    Request Context (1 byte):
    00

    Extensions Length (2 bytes):
    LL LL

      Extension - Signature Algorithms (ed25519)
      (8 bytes):
      00 0d 00 04 00 02 08 07

  Handshake Header - Certificate (4 bytes):
  0b LL LL LL

    Request Context (1 byte):
    00

    Certificate List Length (3 bytes):
    LL LL LL

    Certificate Length (3 bytes):
    LL LL LL

    Certificate (ed25519 RPK) (44 bytes):
    30 2a 30 05 ... // DER-encoded RPK

    Certificate Extensions (2 bytes):
    00 00

  Handshake Header - Certificate Verify (4 bytes):
  0f LL LL LL

    Signature (ed25519) (68 bytes):
    08 07 LL LL
    00 01 02 03 04 05 06 07 08 09 0a 0b 0c 0d 0e 0f 10 11 12 13
    14 15 16 17 18 19 1a 1b 1c 1d 1e 1f 00 01 02 03 04 05 06 07
    08 09 0a 0b 0c 0d 0e 0f 10 11 12 13 14 15 16 17 18 19 1a 1b
    1c 1d 1e 1f

  Handshake Header - Finished (4 bytes):
  14 LL LL LL

    Verify Data (32 bytes):
    00 01 02 03 04 05 06 07 08 09 0a 0b 0c 0d 0e 0f 10 11 12 13
    14 15 16 17 18 19 1a 1b 1c 1d 1e 1f

  Record Type (1 byte):
  16

Auth Tag (8 bytes):
e0 8b 0e 45 5a 35 0a e5
~~~~~~~~~~~~~~~~~~~~~~~

TLS 1.3 RPK + ECDHE flight #2 gives 305 bytes of overhead:

~~~~~~~~~~~~~~~~~~~~~~~
5 (plaintext record header) + 90 (Server Hello)
+ 5 (ciphertext record header) + 16 (Encrypted Extensions)
+ 15 (Certificate Request) + 57 (Certificate)
+ 72 (Certificate Verify) + 36 (Finished) + 1 (record type)
+ 8 (auth tag) = 305 bytes
~~~~~~~~~~~~~~~~~~~~~~~

#### Flight \#3 {#tls13f3rpk}

~~~~~~~~~~~~~~~~~~~~~~~
Record Header - TLSCiphertext (5 bytes):
17 03 03 LL LL

  Handshake Header - Certificate (4 bytes):
  0b LL LL LL

    Request Context (1 byte):
    00

    Certificate List Length (3 bytes):
    LL LL LL

    Certificate Length (3 bytes):
    LL LL LL

    Certificate (ed25519 RPK) (44 bytes):
    30 2a 30 05 ... // DER-encoded RPK

    Certificate Extensions (2 bytes):
    00 00

  Handshake Header - Certificate Verify (4 bytes):
  0f LL LL LL

    Signature (ed25519) (68 bytes):
    08 07 LL LL
    00 01 02 03 04 05 06 07 08 09 0a 0b 0c 0d 0e 0f 10 11 12 13
    14 15 16 17 18 19 1a 1b 1c 1d 1e 1f 00 01 02 03 04 05 06 07
    08 09 0a 0b 0c 0d 0e 0f 10 11 12 13 14 15 16 17 18 19 1a 1b
    1c 1d 1e 1f

  Handshake Header - Finished (4 bytes):
  14 LL LL LL

    Verify Data (32 bytes) // SHA-256:
    00 01 02 03 04 05 06 07 08 09 0a 0b 0c 0d 0e 0f 10 11 12 13
    14 15 16 17 18 19 1a 1b 1c 1d 1e 1f

  Record Type (1 byte):
  16

Auth Tag (8 bytes) // AES-CCM_8:
00 01 02 03 04 05 06 07
~~~~~~~~~~~~~~~~~~~~~~~

TLS 1.3 RPK + ECDHE flight #3 gives 179 bytes of overhead:

~~~~~~~~~~~~~~~~~~~~~~~
5 (ciphertext record header) + 57 (Certificate)
+ 72 (Certificate Verify) + 36 (Finished) + 1 (record type)
+ 8 (auth tag) = 179 bytes
~~~~~~~~~~~~~~~~~~~~~~~




### Message Sizes PSK + ECDHE

#### Flight \#1 {#tls13f1pskecdhe}

The differences in overhead compared to {{tls13f1rpk}} are:

The following extensions are added:

~~~~~~~~~~~~~~~~~~~~~~~
+ Extension - PSK Key Exchange Modes (6 bytes):
  00 2d 00 02 01 01

+ Extension - Pre-Shared Key (48 bytes):
  00 29 00 2c
  00 07 00 01 ID 00 00 00 00
  00 21 20 00 01 02 03 04 05 06 07 08 09 0a 0b 0c 0d 0e 0f 10
  11 12 13 14 15 16 17 18 19 1a 1b 1c 1d 1e 1f
~~~~~~~~~~~~~~~~~~~~~~~

The following extensions are removed:

~~~~~~~~~~~~~~~~~~~~~~~
- Extension - Signature Algorithms (ed25519) (8 bytes)

- Extension - Client Certificate Type (Raw Public Key) (6 bytes)

- Extension - Server Certificate Type (Raw Public Key) (6 bytes)
~~~~~~~~~~~~~~~~~~~~~~~

TLS 1.3 PSK + ECDHE flight #1 gives 163 bytes of overhead:

~~~~~~~~~~~~~~~~~~~~~~~
129 + 6 + 48 - 8 - 6 - 6 = 163 bytes
~~~~~~~~~~~~~~~~~~~~~~~

#### Flight \#2 {#tls13f2pskecdhe}

The differences in overhead compared to {{tls13f2rpk}} are:

The following extension is added:

~~~~~~~~~~~~~~~~~~~~~~~
+ Extension - Pre-Shared Key (6 bytes)
  00 29 00 02 00 00
~~~~~~~~~~~~~~~~~~~~~~~

The following are removed:

~~~~~~~~~~~~~~~~~~~~~~~
- Handshake Message Certificate (57 bytes)

- Handshake Message CertificateVerify (72 bytes)

- Handshake Message CertificateRequest (15 bytes)

- Extension - Client Certificate Type (Raw Public Key) (5 bytes)

- Extension - Server Certificate Type (Raw Public Key) (5 bytes)
~~~~~~~~~~~~~~~~~~~~~~~

TLS 1.3 PSK + ECDHE flight #2 gives 157 bytes of overhead:

~~~~~~~~~~~~~~~~~~~~~~~
305 + 6 - 57 - 72 - 15 - 5 - 5 = 157 bytes
~~~~~~~~~~~~~~~~~~~~~~~

#### Flight \#3 {#tls13f3pskecdhe}

The differences in overhead compared to {{tls13f3rpk}} are:

The following are removed:

~~~~~~~~~~~~~~~~~~~~~~~
- Handshake Message Certificate (57 bytes)

- Handshake Message Certificate Verify (72 bytes)
~~~~~~~~~~~~~~~~~~~~~~~

TLS 1.3 PSK + ECDHE flight #3 gives 50 bytes of overhead:

~~~~~~~~~~~~~~~~~~~~~~~
179 - 57 - 72 = 50 bytes
~~~~~~~~~~~~~~~~~~~~~~~




### Message Sizes PSK

#### Flight \#1 {#tls13f1psk}

The differences in overhead compared to {{tls13f1pskecdhe}} are:

The following extensions are removed:

~~~~~~~~~~~~~~~~~~~~~~~
- Extension - Supported Groups (x25519) (8 bytes)

- Extension - Key Share (42 bytes)
~~~~~~~~~~~~~~~~~~~~~~~

The following extension is changed (same size), as only psk_ke is offered:

~~~~~~~~~~~~~~~~~~~~~~~
Extension - PSK Key Exchange Modes (6 bytes):
  00 2d 00 02 01 00
~~~~~~~~~~~~~~~~~~~~~~~

TLS 1.3 PSK flight #1 gives 113 bytes of overhead:

~~~~~~~~~~~~~~~~~~~~~~~
163 - 8 - 42 = 113 bytes
~~~~~~~~~~~~~~~~~~~~~~~

#### Flight \#2 {#tls13f2psk}

The differences in overhead compared to {{tls13f2pskecdhe}} are:

The following extension is removed:

~~~~~~~~~~~~~~~~~~~~~~~
- Extension - Key Share (40 bytes)
~~~~~~~~~~~~~~~~~~~~~~~

TLS 1.3 PSK flight #2 gives 117 bytes of overhead:

~~~~~~~~~~~~~~~~~~~~~~~
157 - 40 = 117 bytes
~~~~~~~~~~~~~~~~~~~~~~~

#### Flight \#3 {#tls13f3psk}

There are no differences in overhead compared to {{tls13f3pskecdhe}}.

TLS 1.3 PSK flight #3 gives 50 bytes of overhead.


## TLS 1.2 and DTLS 1.2

TLS 1.2 and DTLS 1.2 handshakes are not analyzed in detail in this document. One rough comparison of expected size between TLS 1.2 and TLS 1.3 handshakes can be found by counting the number of bytes in the example handshakes of {{Illustrated-TLS12}} and {{Illustrated-TLS13}}. In these examples, the server authenticates with a certificate and the client is not authenticated.

The numbers of bytes for TLS 1.2 in the four flights are 170, 1188, 117, and 75, for a total of 1550 bytes. The numbers of bytes for TLS 1.3 in the three flights are 253, 1361, and 80, for a total of 1694 bytes. In general, (D)TLS 1.2 and (D)TLS 1.3 handshakes can be expected to have a similar number of bytes.


## EDHOC {#edhoc}

This section gives an estimate of the message sizes of EDHOC {{RFC9528}} authenticated with static Diffie-Hellman keys and where the static Diffie-Hellman keys are identified with a kid. All examples are given in CBOR diagnostic notation (Section 8 of {{RFC8949}}) and in hexadecimal, and are based on the test vectors in Section 3 of {{RFC9529}}. Unlike in {{RFC9529}}, message_1 offers a single cipher suite; the bytes of message_2 and message_3 are taken from {{RFC9529}} and are therefore illustrative.

### Message Sizes RPK

#### message_1 {#edhoc-m1}

~~~~~~~~~~~~~~~~~~~~~~~
message_1 = (
  3,
  2,
  h'8af6f430ebe18d34184017a9a11bf511c8dff8f834730b96c1b7c8dbca2f
    c3b6',
  -24
)
~~~~~~~~~~~~~~~~~~~~~~~

~~~~~~~~~~~~~~~~~~~~~~~
message_1 (37 bytes):
03 02 58 20 8a f6 f4 30 eb e1 8d 34 18 40 17 a9 a1 1b f5 11 c8
df f8 f8 34 73 0b 96 c1 b7 c8 db ca 2f c3 b6 37
~~~~~~~~~~~~~~~~~~~~~~~

#### message_2 {#edhoc-m2}

~~~~~~~~~~~~~~~~~~~~~~~
message_2 = (
  h'419701d7f00a26c2dc587a36dd752549f33763c893422c8ea0f955a13a4f
    f5d59862a1eef9e0e7e1886fcd'
)
~~~~~~~~~~~~~~~~~~~~~~~

~~~~~~~~~~~~~~~~~~~~~~~
message_2 (45 bytes):
58 2b 41 97 01 d7 f0 0a 26 c2 dc 58 7a 36 dd 75 25 49 f3 37 63
c8 93 42 2c 8e a0 f9 55 a1 3a 4f f5 d5 98 62 a1 ee f9 e0 e7 e1
88 6f cd
~~~~~~~~~~~~~~~~~~~~~~~

#### message_3 {#edhoc-m3}

~~~~~~~~~~~~~~~~~~~~~~~
message_3 = (
  h'e562097bc417dd5919485ac7891ffd90a9fc'
)
~~~~~~~~~~~~~~~~~~~~~~~

~~~~~~~~~~~~~~~~~~~~~~~
message_3 (19 bytes):
52 e5 62 09 7b c4 17 dd 59 19 48 5a c7 89 1f fd 90 a9 fc
~~~~~~~~~~~~~~~~~~~~~~~

### Summary of EDHOC Message Sizes

Based on the example above, it is relatively easy to calculate numbers also for EDHOC authenticated with signature keys and for authentication credentials identified with a SHA-256/64 hash (x5t). Signatures increase the size of flights #2 and #3 by 57 or 58 bytes (a 64-byte signature replaces an 8-byte MAC, and the CBOR encoding of the longer byte string needs 1 or 2 more bytes), while x5t increases the size by 13-14 bytes compared to kid. The typical message sizes for the previous example and for the other combinations are summarized in {{fig-summary}}. Note that EDHOC treats authentication keys stored in RPKs and in X.509 certificates in the same way. More detailed examples can be found in {{RFC9529}}.

~~~~~~~~~~~~~~~~~~~~~~~ aasvg
==========================================================
                     Static DH Keys        Signature Keys
                    ----------------      ----------------
                     kid        x5t        kid        x5t
----------------------------------------------------------
 message_1            37         37         37         37
 message_2            45         58        102        115
 message_3            19         33         77         90
----------------------------------------------------------
 Total               101        128        216        242
==========================================================
~~~~~~~~~~~~~~~~~~~~~~~
{: #fig-summary title="Typical EDHOC message sizes in bytes" artwork-align="center"}

## Summary {#summ-handshake-end}

Performing a fair comparison requires choosing a specific deployment and looking at the topology, the whole protocol stack, frame sizes (e.g., 51 or 128 bytes), how and where in the protocol stack fragmentation is done, and the expected packet loss. Note that the number of bytes in each frame that is available for the key exchange protocol may depend on the underlying protocol layers as well as on the number of hops in multi-hop networks. The packet loss may depend on how many other devices are transmitting at the same time and may increase during network formation.  The total overhead will be larger due to mechanisms for fragmentation, retransmission, and packet ordering.  The overhead due to fragmentation is roughly proportional to the number of fragments, while the expected overhead due to retransmission in noisy environments is a superlinear function of the flight sizes when the loss of a fragment requires retransmission of the whole flight. See also {{ops}}.






# Overhead for Protection of Application Data {#record}

To enable comparison, all the overhead calculations in this section use an 8-byte ICV (e.g., AEAD_AES_128_CCM_8 {{RFC6655}} or AES-CCM-16-64-128 {{RFC9053}}) or a 16-byte ICV (e.g., AES-CCM {{SP-800-38C}}, AES-GCM {{SP-800-38D}}, or ChaCha20-Poly1305 {{RFC8439}}), a plaintext of 6 bytes, and the sequence number '05'. This follows the example in Figure 16 of {{RFC7400}}. The notation of the examples is explained in {{notation}}.

Note that the compressed overhead calculations for DTLS 1.2, DTLS 1.3, TLS 1.2, and TLS 1.3 are dependent on the epoch, sequence number, and length (where applicable), and all the overhead calculations are dependent on the CID when used. Note also that the OSCORE overhead calculations are dependent on the CoAP Option numbers, as well as the length of the OSCORE parameters Sender ID, ID Context, and Sender Sequence Number (where applicable). The following calculations are only examples.

{{summ-record}} gives a short summary of the message overhead based on different parameters and assumptions. The following sections detail the assumptions and the calculations.

## Summary {#summ-record}

The DTLS overhead is dependent on the CID parameter. The following overheads apply for all CIDs with the same length.

The compression overhead (GHC) is dependent on the epoch, sequence number, CID, and length parameters (where applicable). The following overheads should be representative for sequence numbers and CIDs with the same length.

The OSCORE overhead is dependent on the included CoAP Option numbers as well as the length of the OSCORE Sender ID and Sender Sequence Number parameters. The following overheads apply for all sequence numbers and Sender IDs with the same length, and for an ID Context of zero length.

~~~~~~~~~~~ aasvg
===============================================================
 Sequence Number                  '05'      '1005'    '100005'
---------------------------------------------------------------
 DTLS 1.2                          29         29         29
 DTLS 1.3                          12         12         12
---------------------------------------------------------------
 DTLS 1.2 (GHC)                    16         16         17
 DTLS 1.3 (GHC)                    13         13         13
---------------------------------------------------------------
 TLS  1.2                          21         21         21
 TLS  1.3                          14         14         14
---------------------------------------------------------------
 TLS  1.2 (GHC)                    17         18         19
 TLS  1.3 (GHC)                    15         15         15
---------------------------------------------------------------
 OSCORE request                    13         14         15
 OSCORE response                   11         11         11
---------------------------------------------------------------
 Group OSCORE pairwise request     14         15         16
 Group OSCORE pairwise response    11         11         11
===============================================================
~~~~~~~~~~~
{: #fig-overhead title="Overhead (8-byte ICV) in bytes as a function of sequence number (Connection/Sender ID = '')"}
{: artwork-align="center"}

~~~~~~~~~~~ aasvg
==============================================================
 Connection/Sender ID              ''        '42'      '4002'
--------------------------------------------------------------
 DTLS 1.2                          29         31         32
 DTLS 1.3                          12         13         14
--------------------------------------------------------------
 DTLS 1.2 (GHC)                    16         19         20
 DTLS 1.3 (GHC)                    13         14         15
--------------------------------------------------------------
 OSCORE request                    13         14         15
 OSCORE response                   11         11         11
--------------------------------------------------------------
 Group OSCORE pairwise request     14         15         16
 Group OSCORE pairwise response    11         11         11
==============================================================
~~~~~~~~~~~
{: #fig-overhead2 title="Overhead (8-byte ICV) in bytes as a function of Connection/Sender ID (Sequence Number = '05')"}
{: artwork-align="center"}

~~~~~~~~~~~ aasvg
=============================================================
 Protocol                       Overhead      Overhead (GHC)
-------------------------------------------------------------
 DTLS 1.2                          21               8
 DTLS 1.3                           4               5
-------------------------------------------------------------
 TLS  1.2                          13               9
 TLS  1.3                           6               7
-------------------------------------------------------------
 OSCORE request                     5
 OSCORE response                    3
-------------------------------------------------------------
 Group OSCORE pairwise request      6
 Group OSCORE pairwise response     3
=============================================================
~~~~~~~~~~~
{: #fig-overhead3 title="Overhead (excluding ICV) in bytes (Connection/Sender ID = '', Sequence Number = '05')"}
{: artwork-align="center"}

The DTLS 1.3 numbers in {{fig-overhead3}} include 1 byte of padding, which is not needed with a 16-byte ICV.

The numbers in Figures {{<fig-overhead}}, {{<fig-overhead2}}, and {{<fig-overhead3}} do not consider the different Token processing requirements for clients {{RFC9175}} required for secure operation as motivated by {{I-D.ietf-core-attacks-on-coap}}. As reuse of Tokens is easier in OSCORE than DTLS, OSCORE might have slightly lower overhead than DTLS 1.3 for long connections even if DTLS 1.3 has slightly lower overhead than OSCORE for short connections. The mechanism in {{I-D.ietf-tls-super-jumbo-record-limit}} reduces the overhead of uncompressed TLS 1.3 records carrying application data by 4 bytes for ciphertexts of up to 64 bytes, such as the example in this section, and by 3 bytes for larger ciphertexts.

The numbers in Figures {{<fig-overhead}} and {{<fig-overhead2}} were calculated with an 8-byte ICV, which is mandatory to implement in {{I-D.ietf-uta-tls13-iot-profile}} and Section 8 of {{RFC9528}}. If a 16-byte ICV is used, all numbers increase by 8, except the DTLS 1.3 numbers, which increase by 7 as no padding is needed.

The numbers in Figures {{<fig-overhead}}, {{<fig-overhead2}}, and {{<fig-overhead3}} do not consider underlying layers, as explained in {{layers}}.

## DTLS 1.2

### DTLS 1.2 (Basic)

This section analyzes the overhead of DTLS 1.2 {{RFC6347}}. The nonce follows the strict profiling given in {{RFC7925}}.  This example is taken directly from Figure 16 of {{RFC7400}}.

~~~~~~~~~~~
DTLS 1.2 record layer (35 bytes, 29 bytes overhead):
17 fe fd 00 01 00 00 00 00 00 05 00 16 00 01 00
00 00 00 00 05 ae a0 15 56 67 92 4d ff 8a 24 e4
cb 35 b9

Content type:
17
Version:
fe fd
Epoch:
00 01
Sequence number:
00 00 00 00 00 05
Length:
00 16
Nonce:
00 01 00 00 00 00 00 05
Ciphertext:
ae a0 15 56 67 92
ICV:
4d ff 8a 24 e4 cb 35 b9
~~~~~~~~~~~

DTLS 1.2 gives 29 bytes overhead.

### DTLS 1.2 with 6LoWPAN-GHC

This section analyzes the overhead of DTLS 1.2 {{RFC6347}} when compressed with 6LoWPAN-GHC {{RFC7400}}. The compression was done with {{OlegHahm-ghc}}.

Note that the sequence number '01' used in Figure 15 of {{RFC7400}} gives an exceptionally small overhead that is not representative.

Note that this header compression is not available when DTLS is used over transports that do not use 6LoWPAN together with 6LoWPAN-GHC.

~~~~~~~~~~~
Compressed DTLS 1.2 record layer (22 bytes, 16 bytes overhead):
b0 c3 03 05 00 16 f2 0e ae a0 15 56 67 92 4d ff
8a 24 e4 cb 35 b9

Compressed DTLS 1.2 record layer header and nonce:
b0 c3 03 05 00 16 f2 0e
Ciphertext:
ae a0 15 56 67 92
ICV:
4d ff 8a 24 e4 cb 35 b9
~~~~~~~~~~~

When compressed with 6LoWPAN-GHC, DTLS 1.2 with the above parameters (epoch, sequence number, length) gives 16 bytes overhead.

### DTLS 1.2 with Connection ID

This section analyzes the overhead of DTLS 1.2 {{RFC6347}} with Connection ID {{RFC9146}}. The overhead calculations in this section use CID = '42'. The DTLS record layer with CID = '' (the empty string) is equal to DTLS without Connection ID.

~~~~~~~~~~~
DTLS 1.2 record layer (37 bytes, 31 bytes overhead):
19 fe fd 00 01 00 00 00 00 00 05 42 00 17 00 01
00 00 00 00 00 05 ae a0 15 56 67 92 ec 4d ff 8a
24 e4 cb 35 b9

Content type (tls12_cid):
19
Version:
fe fd
Epoch:
00 01
Sequence number:
00 00 00 00 00 05
Connection ID:
42
Length:
00 17
Nonce:
00 01 00 00 00 00 00 05
Ciphertext (including encrypted content type):
ae a0 15 56 67 92 ec
ICV:
4d ff 8a 24 e4 cb 35 b9
~~~~~~~~~~~

DTLS 1.2 with Connection ID gives 31 bytes overhead.

### DTLS 1.2 with Connection ID and 6LoWPAN-GHC

This section analyzes the overhead of DTLS 1.2 {{RFC6347}} with Connection ID {{RFC9146}} when compressed with 6LoWPAN-GHC {{RFC7400}} {{OlegHahm-ghc}}.

Note that the sequence number '01' used in Figure 15 of {{RFC7400}} gives an exceptionally small overhead that is not representative.

Note that this header compression is not available when DTLS is used over transports that do not use 6LoWPAN together with 6LoWPAN-GHC.

~~~~~~~~~~~
Compressed DTLS 1.2 record layer (25 bytes, 19 bytes overhead):
01 19 fc 04 05 42 00 17 f3 0f ae a0 15 56 67 92
ec 4d ff 8a 24 e4 cb 35 b9

Compressed DTLS 1.2 record layer header and nonce:
01 19 fc 04 05 42 00 17 f3 0f
Ciphertext (including encrypted content type):
ae a0 15 56 67 92 ec
ICV:
4d ff 8a 24 e4 cb 35 b9
~~~~~~~~~~~

When compressed with 6LoWPAN-GHC, DTLS 1.2 with the above parameters (epoch, sequence number, Connection ID, length) gives 19 bytes overhead.

## DTLS 1.3

### DTLS 1.3 (Basic)

This section analyzes the overhead of DTLS 1.3 {{RFC9147}}. The changes compared to DTLS 1.2 are: omission of version number, merging of epoch into the first byte containing signaling bits, optional omission of length, and reduction of sequence number into a 1-byte or 2-byte field.

DTLS 1.3 is only analyzed with an omitted length field and with an 8-bit sequence number (see Figure 4 of {{RFC9147}}). With an 8-byte ICV, 1 byte of padding is needed, as the ciphertext including the ICV has to be at least 16 bytes (Section 4.2.3 of {{RFC9147}}).

~~~~~~~~~~~
DTLS 1.3 record layer (18 bytes, 12 bytes overhead):
23 05 ae a0 15 56 67 92 ec 3b 4d ff 8a 24 e4 cb 35 b9

First byte (including epoch):
23
Sequence number (encrypted):
05
Ciphertext (including encrypted content type and padding):
ae a0 15 56 67 92 ec 3b
ICV:
4d ff 8a 24 e4 cb 35 b9
~~~~~~~~~~~

DTLS 1.3 gives 12 bytes overhead.

### DTLS 1.3 with 6LoWPAN-GHC

This section analyzes the overhead of DTLS 1.3 {{RFC9147}} when compressed with 6LoWPAN-GHC {{RFC7400}} {{OlegHahm-ghc}}.

Note that this header compression is not available when DTLS is used over transports that do not use 6LoWPAN together with 6LoWPAN-GHC.

~~~~~~~~~~~
Compressed DTLS 1.3 record layer (19 bytes, 13 bytes overhead):
12 23 05 ae a0 15 56 67 92 ec 3b 4d ff 8a 24 e4
cb 35 b9

Compressed DTLS 1.3 record layer header and nonce:
12 23 05
Ciphertext (including encrypted content type and padding):
ae a0 15 56 67 92 ec 3b
ICV:
4d ff 8a 24 e4 cb 35 b9
~~~~~~~~~~~

When compressed with 6LoWPAN-GHC, DTLS 1.3 with the above parameters (epoch, sequence number, no length) gives 13 bytes overhead.

### DTLS 1.3 with Connection ID

This section analyzes the overhead of DTLS 1.3 {{RFC9147}} with Connection ID.

In this example, the length field is omitted, and the 1-byte field is used for the sequence number. The minimal DTLSCiphertext structure is used (see Figure 4 of {{RFC9147}}), with the addition of the Connection ID field.

~~~~~~~~~~~
DTLS 1.3 record layer (19 bytes, 13 bytes overhead):
33 42 05 ae a0 15 56 67 92 ec 3b 4d ff 8a 24 e4 cb 35 b9

First byte (including epoch):
33
Connection ID:
42
Sequence number (encrypted):
05
Ciphertext (including encrypted content type and padding):
ae a0 15 56 67 92 ec 3b
ICV:
4d ff 8a 24 e4 cb 35 b9
~~~~~~~~~~~

DTLS 1.3 with Connection ID gives 13 bytes overhead.

### DTLS 1.3 with Connection ID and 6LoWPAN-GHC

This section analyzes the overhead of DTLS 1.3 {{RFC9147}} with Connection ID when compressed with 6LoWPAN-GHC {{RFC7400}} {{OlegHahm-ghc}}.

Note that this header compression is not available when DTLS is used over transports that do not use 6LoWPAN together with 6LoWPAN-GHC.

~~~~~~~~~~~
Compressed DTLS 1.3 record layer (20 bytes, 14 bytes overhead):
13 33 42 05 ae a0 15 56 67 92 ec 3b 4d ff 8a 24
e4 cb 35 b9

Compressed DTLS 1.3 record layer header and nonce:
13 33 42 05
Ciphertext (including encrypted content type and padding):
ae a0 15 56 67 92 ec 3b
ICV:
4d ff 8a 24 e4 cb 35 b9
~~~~~~~~~~~

When compressed with 6LoWPAN-GHC, DTLS 1.3 with the above parameters (epoch, sequence number, Connection ID, no length) gives 14 bytes overhead.

## TLS 1.2

### TLS 1.2 (Basic)

This section analyzes the overhead of TLS 1.2 {{RFC5246}}. The changes compared to DTLS 1.2 are that the TLS 1.2 record header carries neither an epoch nor an explicit sequence number, and that the version is different.

~~~~~~~~~~~
TLS 1.2 Record Layer (27 bytes, 21 bytes overhead):
17 03 03 00 16 00 00 00 00 00 00 00 05 ae a0 15
56 67 92 4d ff 8a 24 e4 cb 35 b9

Content type:
17
Version:
03 03
Length:
00 16
Nonce:
00 00 00 00 00 00 00 05
Ciphertext:
ae a0 15 56 67 92
ICV:
4d ff 8a 24 e4 cb 35 b9
~~~~~~~~~~~

TLS 1.2 gives 21 bytes overhead.

### TLS 1.2 with 6LoWPAN-GHC

This section analyzes the overhead of TLS 1.2 {{RFC5246}} when compressed with 6LoWPAN-GHC {{RFC7400}} {{OlegHahm-ghc}}.

Note that 6LoWPAN-GHC is not defined for TCP; the numbers in this section only illustrate how the GHC bytecode compresses a TLS record.

~~~~~~~~~~~
Compressed TLS 1.2 record layer (23 bytes, 17 bytes overhead):
05 17 03 03 00 16 85 0f 05 ae a0 15 56 67 92 4d
ff 8a 24 e4 cb 35 b9

Compressed TLS 1.2 record layer header and nonce:
05 17 03 03 00 16 85 0f 05
Ciphertext:
ae a0 15 56 67 92
ICV:
4d ff 8a 24 e4 cb 35 b9
~~~~~~~~~~~

When compressed with 6LoWPAN-GHC, TLS 1.2 with the above parameters (sequence number, length) gives 17 bytes overhead.

## TLS 1.3

### TLS 1.3 (Basic)

This section analyzes the overhead of TLS 1.3 {{RFC9846}}. The changes compared to TLS 1.2 are that the TLS 1.3 record layer has no explicit nonce and that the content type is encrypted.

~~~~~~~~~~~
TLS 1.3 Record Layer (20 bytes, 14 bytes overhead):
17 03 03 00 0f ae a0 15 56 67 92 ec 4d ff 8a 24
e4 cb 35 b9

Content type:
17
Legacy version:
03 03
Length:
00 0f
Ciphertext (including encrypted content type):
ae a0 15 56 67 92 ec
ICV:
4d ff 8a 24 e4 cb 35 b9
~~~~~~~~~~~

TLS 1.3 gives 14 bytes overhead.

### TLS 1.3 with 6LoWPAN-GHC

This section analyzes the overhead of TLS 1.3 {{RFC9846}} when compressed with 6LoWPAN-GHC {{RFC7400}} {{OlegHahm-ghc}}.

Note that 6LoWPAN-GHC is not defined for TCP; the numbers in this section only illustrate how the GHC bytecode compresses a TLS record.

~~~~~~~~~~~
Compressed TLS 1.3 record layer (21 bytes, 15 bytes overhead):
14 17 03 03 00 0f ae a0 15 56 67 92 ec 4d ff 8a
24 e4 cb 35 b9

Compressed TLS 1.3 record layer header and nonce:
14 17 03 03 00 0f
Ciphertext (including encrypted content type):
ae a0 15 56 67 92 ec
ICV:
4d ff 8a 24 e4 cb 35 b9
~~~~~~~~~~~

When compressed with 6LoWPAN-GHC, TLS 1.3 with the above parameters (length) gives 15 bytes overhead.

## OSCORE

This section analyzes the overhead of OSCORE {{RFC8613}}.

The calculation below uses Option Delta = '9', Sender ID = '' (empty string), and Sequence Number = '05', and is only an example. Note that Sender ID = '' (empty string) can only be used by one client per server unless an ID Context is used.

~~~~~~~~~~~
OSCORE request (19 bytes, 13 bytes overhead):
92 09 05
ff ec ae a0 15 56 67 92 4d ff 8a 24 e4 cb 35 b9

CoAP option delta and length:
92
Option value (flag byte and sequence number):
09 05
Payload marker:
ff
Ciphertext (including encrypted code and payload marker):
ec ae a0 15 56 67 92
ICV:
4d ff 8a 24 e4 cb 35 b9
~~~~~~~~~~~

The calculation below uses Option Delta = '9', Sender ID = '42', and Sequence Number = '05', and is only an example.

~~~~~~~~~~~
OSCORE request (20 bytes, 14 bytes overhead):
93 09 05 42
ff ec ae a0 15 56 67 92 4d ff 8a 24 e4 cb 35 b9

CoAP option delta and length:
93
Option Value (flag byte, Sequence Number, and Sender ID):
09 05 42
Payload marker:
ff
Ciphertext (including encrypted code and payload marker):
ec ae a0 15 56 67 92
ICV:
4d ff 8a 24 e4 cb 35 b9
~~~~~~~~~~~

The calculation below uses Option Delta = '9'.

~~~~~~~~~~~
OSCORE response (17 bytes, 11 bytes overhead):
90
ff ec ae a0 15 56 67 92 4d ff 8a 24 e4 cb 35 b9

CoAP delta and option length:
90
Option value:
-
Payload marker:
ff
Ciphertext (including encrypted code):
ec ae a0 15 56 67 92
ICV:
4d ff 8a 24 e4 cb 35 b9
~~~~~~~~~~~

OSCORE with the above parameters gives 13-14 bytes overhead for requests and 11 bytes overhead for responses.

Unlike DTLS and TLS, OSCORE has much smaller overhead for responses than requests.

## Group OSCORE

This section analyzes the overhead of Group OSCORE {{RFC10021}}. Group OSCORE defines a pairwise mode where each member of the group can efficiently derive a symmetric pairwise key with any other member of the group for pairwise OSCORE communication. An additional requirement compared to {{RFC8613}} is that ID Context is always included in requests. For example, if the length of the ID Context is 1 byte and the length of the Sender ID is 1 byte, this adds 2 bytes to requests.

The calculation below uses Option Delta = '9', ID Context = '', Sender ID = '42', and Sequence Number = '05', and is only an example. ID Context = '' would be the standard for local deployments only having a single group.

~~~~~~~~~~~
Group OSCORE pairwise request (21 bytes, 15 bytes overhead):
94 19 05 00 42
ff ec ae a0 15 56 67 92 4d ff 8a 24 e4 cb 35 b9

CoAP option delta and length:
94
Option Value (flag byte, sequence nr, ID Context length, Sender ID):
19 05 00 42
Payload marker:
ff
Ciphertext (including encrypted code and payload marker):
ec ae a0 15 56 67 92
ICV:
4d ff 8a 24 e4 cb 35 b9
~~~~~~~~~~~

The pairwise mode OSCORE with the above parameters gives 15 bytes overhead for requests and 11 bytes overhead for responses.

## Summary {#summ-record-end}

DTLS 1.2 has quite a large overhead as it uses an explicit sequence number and an explicit nonce. TLS 1.2 has significantly less (but not small) overhead. TLS 1.3 has quite a small overhead. OSCORE and DTLS 1.3 (using the minimal structure) have very small overhead.

The Generic Header Compression (6LoWPAN-GHC) can in addition to DTLS 1.2 handle TLS 1.2, and DTLS 1.2 with Connection ID. With 6LoWPAN-GHC, a Connection ID adds its length plus 2 bytes to the DTLS 1.2 overhead (the encrypted inner content type, and the tls12_cid content type, which is not in the static dictionary). The compression of TLS 1.2 is not as good as the compression of DTLS 1.2 (as the static dictionary only contains the DTLS 1.2 version number). Similar compression levels as for DTLS could be achieved also for TLS 1.2, but this would require a definition of 6LoWPAN-GHC for TCP and different static dictionaries. For TLS 1.3 and DTLS 1.3, GHC increases the overhead. The 6LoWPAN-GHC header compression is not available when (D)TLS is used over transports that do not use 6LoWPAN together with 6LoWPAN-GHC.

Security protocols like OSCORE, TLS 1.3, and DTLS 1.3 have much lower overhead than DTLS 1.2 and TLS 1.2. The overhead is even smaller than DTLS 1.2 and TLS 1.2 over 6LoWPAN with compression, and, therefore, the small overhead is achieved even on deployments without 6LoWPAN or 6LoWPAN without compression. OSCORE is lightweight because it makes use of CoAP, CBOR, and COSE, which were designed to have as low overhead as possible. As can be seen in {{fig-overhead3}}, Group OSCORE for pairwise communication increases the overhead of OSCORE requests, excluding the ICV, by 20% (1 byte).

Note that the compared protocols have slightly different use cases. TLS and DTLS are designed for the transport layer and are terminated at CoAP proxies. OSCORE is designed for the application layer and protects information end-to-end between the CoAP client and the CoAP server. Group OSCORE is designed for communication in a group.

# Operational Considerations {#ops}

The message sizes in this document have operational consequences, which depend on the underlying layers (see {{layers}}). This section points out the main ones.

## Fragmentation

Whether a flight or a protected message fits in a single link-layer frame is often the most important consequence of its size. In LPWANs and on multi-hop IEEE 802.15.4 paths, the space left for the security protocol in a frame can be a few tens of bytes, and a flight that does not fit has to be fragmented. Each fragment adds headers and, on duty-cycled links, waiting time, and depending on where fragmentation is done, the loss of a single fragment may require the whole message or flight to be retransmitted. The per-packet overheads in {{record}} also reduce the application payload that fits in one frame, so an application that fills frames without security will start to fragment when security is added.

## Time, Energy, and Capacity

On links with low data rates and duty-cycle limits, the number of bytes sent determines the time on air and therefore the energy consumption and the share of the channel used by a device. The flight sizes can be used to estimate how long a device needs to join or rejoin the network, how often a key exchange can be afforded, and the load when many devices perform key exchanges at the same time, e.g., after a power outage. Such estimates need to include retransmissions, whose expected size grows faster than linearly with the flight size when the loss of a fragment requires retransmission of the whole flight (see {{summ-handshake-end}}).

## Verifying the Numbers in a Deployment

The numbers in this document are calculated under the assumptions listed in Sections {{<handshake}} and {{<record}}. Implementations may send additional extensions, offer more cipher suites, use longer identifiers, or split a flight into more records, all of which increase the sizes. Operators are advised to measure the actual message sizes and the number of frames with the protocol stack and configuration used in the deployment.

# Security Considerations

When using the security protocols outlined in this document, it is important to adhere to the latest requirements and recommendations for the respective protocol. It is also crucial to utilize supported versions of libraries that continue to receive security updates in response to identified vulnerabilities.

While the security considerations provided in DTLS 1.2 {{RFC6347}}, DTLS 1.3 {{RFC9147}}, TLS 1.2 {{RFC5246}}, TLS 1.3 {{RFC9846}}, EDHOC {{RFC9528}} {{RFC9668}}, OSCORE {{RFC8613}}, Group OSCORE {{RFC10021}}, and X.509 {{RFC5280}} serve as a good starting point, they are not sufficient due to the fact that some of these specifications were authored many years ago. For instance, being compliant with the TLS 1.2 {{RFC5246}} specification is considered very poor security practice, given that the mandatory-to-implement cipher suite TLS_RSA_WITH_AES_128_CBC_SHA possesses at least three major weaknesses.

Therefore, implementations and configurations must also align with the latest recommendations and best practices. Notable examples when this document was published include BCP 195 ({{RFC9325}} and {{RFC8996}}), {{SP-800-52}}, and {{BSI-TLS}}.

This document compares message sizes only. A smaller message size does not imply equivalent security: the options compared in this document differ in their security properties, for example, in whether they provide forward secrecy (the PSK-only key exchanges do not), in the strength of the integrity protection (8-byte versus 16-byte ICVs), and in whether protection is hop-by-hop or end-to-end. These differences have to be taken into account when the numbers are used to select a protocol or an option, see also {{ops}}.

# IANA Considerations

This document has no actions for IANA.

--- back

# EDHOC Over CoAP and OSCORE {#marco}

The overhead of CoAP and OSCORE when used to transport EDHOC is more complex than the overhead of UDP and TCP. Assuming that the CoAP Token is empty, that the CoAP Content-Format is not used, that the EDHOC Initiator is the CoAP client, that the connection identifiers have 1-byte encodings, and that the CoAP URI path is "edhoc", the additional overhead due to CoAP being used as transport is as follows. The EDHOC messages themselves are shown in {{edhoc-m1}}, {{edhoc-m2}}, and {{edhoc-m3}}, and the transfer of EDHOC over CoAP is specified in Appendix A.2 of {{RFC9528}}.

For EDHOC message_1 ({{edhoc-m1}}), CoAP adds 12 bytes:

~~~~~~~~~~~~~~~~~~~~~~~
--- CoAP header: 4 bytes
--- CoAP token: 0 bytes
--- URI-Path option with value "edhoc": 6 bytes
--- Payload marker 0xff: 1 byte
--- Dummy connection identifier "true": 1 byte

Total: 12 bytes
~~~~~~~~~~~~~~~~~~~~~~~

For EDHOC message_2 ({{edhoc-m2}}), CoAP adds 5 bytes:

~~~~~~~~~~~~~~~~~~~~~~~
--- CoAP header: 4 bytes
--- CoAP token: 0 bytes
--- Payload marker 0xff: 1 byte

Total: 5 bytes
~~~~~~~~~~~~~~~~~~~~~~~

For EDHOC message_3 ({{edhoc-m3}}) without the combined request, CoAP adds 12 bytes:

~~~~~~~~~~~~~~~~~~~~~~~
--- CoAP header: 4 bytes
--- CoAP token: 0 bytes
--- URI-Path option with value "edhoc": 6 bytes
--- Payload marker 0xff: 1 byte
--- Connection identifier C_R (wire encoding): 1 byte

Total: 12 bytes
~~~~~~~~~~~~~~~~~~~~~~~

For EDHOC message_3 sent with the EDHOC + OSCORE combined request (Section 3 of {{RFC9668}}), all the overhead contributions from the previous case are gone, as message_3 is carried in the first OSCORE-protected request. The only additional overhead is 1 byte due to the EDHOC CoAP option in this example (inserting the option can change the encoding of the following option's delta).

# cTLS {#ctls}

For comprehensiveness, this appendix gives indicative message sizes for Compact TLS 1.3 (cTLS) {{I-D.ietf-tls-ctls}}. cTLS is a compact encoding of TLS 1.3 and DTLS 1.3 in which the endpoints agree on a template in advance, so that the parts of the handshake that the template fixes do not have to be sent. cTLS can be used over both datagram and stream transports.

cTLS is kept in an appendix because its specification is work in progress (the numbers are for version -10) and because there is no specification of how CoAP is used with cTLS.

Version -10 of the cTLS specification has a single example, with CCM_8, x25519, and ed25519, in its Appendix A. In that example, both endpoints authenticate with X.509 certificates that are known to the peer in advance and are identified by reference. This document uses that example and calculates numbers for other parameters as follows:

* Using secp256r1 instead of x25519 adds 33 bytes to the KeyShareEntry.key_exchange in flight #1 and flight #2.
* Using ecdsa_secp256r1_sha256 instead of ed25519 adds an average of 9 bytes to CertificateVerify.signature in flight #2 and flight #3 (7 bytes for the longer signature and 2 bytes for its length, which is only omitted for fixed-length signatures).
* Using PSK authentication instead of ed25519 adds 1 byte (PSK identifier) to flight #1 and removes 71 bytes (certificate and certificate_verify) from flights #2 and #3.
* Using PSK key exchange without ECDHE removes the KeyShareEntry.key_exchange from flights #1 and #2 (32 bytes with x25519).
* Using Connection ID adds 1 byte to flights #1 and #3, and 2 bytes to flight #2.

The PSK numbers do not include a PSK binder, as version -10 does not specify how binders are encoded; a binder of full length adds 32 bytes plus framing to flight #1.

{{fig-ctls}} gives the resulting flight sizes without Connection ID and with an 8-byte ICV. It can be compared with the DTLS 1.3 and TLS 1.3 rows of Figures {{<fig-compare2}} and {{<fig-compare3}}, which use the same algorithms.

~~~~~~~~~~~~~~~~~~~~~~~ aasvg
=====================================================================
 Flight                                   #1      #2      #3   Total
---------------------------------------------------------------------
 secp256r1 and ecdsa_secp256r1_sha256:
 cTLS-10  - X.509s by reference, ECDHE   107     202     100     409
 cTLS-10  - PSK, ECDHE                   108     122      20     250
 cTLS-10  - PSK                           43      57      20     120
---------------------------------------------------------------------
 x25519 and ed25519:
 cTLS-10  - X.509s by reference, ECDHE    74     160      91     325
 cTLS-10  - PSK, ECDHE                    75      89      20     184
 cTLS-10  - PSK                           43      57      20     120
=====================================================================
~~~~~~~~~~~~~~~~~~~~~~~
{: #fig-ctls title="cTLS (version -10) message sizes in bytes with CCM_8 and without Connection ID" artwork-align="center"}

Encrypted cTLS records use the DTLS 1.3 record framing, so for Datagram cTLS the overhead for protection of application data is as given for DTLS 1.3 in {{record}}. Stream cTLS always includes the length field and omits the sequence number.

# Change Log
{:removeInRFC="true" numbered="false"}

Changes from -09 to -10:

* Addressed the AD review.
* The abstract lists the protocol families; the versions are listed in the introduction.
* Added a paragraph on how the analysis can be used, and removed the paragraph listing related documents.
* Added a Terminology and Notation section that defines "flight" and other terms and explains the notation of the examples.
* Added an Operational Considerations section.
* Moved cTLS to an appendix and corrected two numbers in the cTLS table.
* Corrected the server's certificate type extensions in EncryptedExtensions to 5 bytes each (Section 3 of RFC 7250). This reduces flight #2 of all RPK handshakes by 2 bytes; PSK numbers are unchanged.
* Removed the numbers and text that depended on draft-mattsson-tls-compact-ecc.
* Corrected numbers: the client cached information extension now includes the hash length (flight #1 +1 byte), the NewSessionTicket example includes the record type (42 bytes), DTLS 1.2 with Connection ID uses the tls12_cid content type with an encrypted inner content type (+1 byte uncompressed, +2 bytes with 6LoWPAN-GHC), two 6LoWPAN-GHC values in the overhead table as a function of sequence number are corrected, the cTLS ECDSA row includes the signature length (405 to 409 bytes), and the TLS 1.3 byte counts from the Illustrated TLS 1.3 Connection are updated to the current version of that site.
* Updated EDHOC message_2 and message_3 to the test vectors in RFC 9529, and corrected the size increase for 8-byte key identifiers.
* Added the 1 byte of padding that DTLS 1.3 records need with an 8-byte ICV (Section 4.2.3 of RFC 9147), which increases the DTLS 1.3 overhead for application data by 1 byte, also in the table excluding the ICV.
* The PSK-only ClientHellos now show psk_key_exchange_modes changed to psk_ke.
* Clarified that 6LoWPAN-GHC is not defined for TCP, that the DTLS 1.3 sequence number is encrypted, that the cached information rows assume RFC 7924 with DTLS 1.3, that the cTLS PSK numbers do not include a binder, how the ticket size affects resumption, that RFC 7924 is specified for (D)TLS 1.2, that the EDHOC message_2 and message_3 bytes are illustrative, when retransmission overhead is superlinear, and when an empty OSCORE Sender ID can be used by several clients.
* Corrected text: the effect of 16-byte tags on EDHOC, the differences between the TLS 1.2 and TLS 1.3 record layers, and the effect of Connection ID on the 6LoWPAN-GHC overhead.
* Each sum in the examples is now introduced by a sentence, and its terms are explained.
* The analyzed protocols and RFC 7925 are now normative references.
* Updated references: TLS 1.3 is RFC 9846, Group OSCORE is RFC 10021, and the BSI guideline is the 2026 version. Removed references to expired and individual Internet-Drafts, including draft-ietf-tls-cert-abridge, and added references for the listed technologies.
* Updated the overhead reduction of draft-ietf-tls-super-jumbo-record-limit to its current version.
* Consistent use of lower-case hexadecimal, and corrected byte values in the examples that did not match their labels or RFC 9147 (DTLS 1.3 version and application data epoch).
* Editorial changes.

Changes from -08 to -09:

* Updated the reference to BSI TR-02102-2 to its January 2025 version.

Changes from -07 to -08:

* Editorial changes including updated references.

Changes from -06 to -07:

* Updated to cTLS-10
* Added reference to draft-mattsson-tls-super-jumbo-record-limit
* Updated to newer version of BSI document

Changes from -05 to -06:

* Editorial changes.

Changes from -04 to -05:

* Editorial changes.

Changes from -03 to -04:

* Added change log
* Updated to cTLS-09, which seems relatively stable.
* Explained key and certificate identifiers.
* Added a paragraph to introduce the section on underlying layers.
* Added text explaining the difference between AKEs and protocols for protection of application data.
* Added reference to RFC 7250, RFC 9547, and "Performance Comparison of EDHOC and DTLS 1.3 in Internet-of-Things Environments".
* Editorial changes.

Changes from -02 to -03:

* Security considerations linking to the security considerations for the protocols as well as newer recommendations and best practices.
* Moved "EDHOC Over CoAP and OSCORE" subsection to appendix.
* References for the algorithms.
* Editorial changes.

Changes from -01 to -02:

* More information about overhead in underlying layers.
* New subsection "EDHOC Over CoAP and OSCORE" contributed by Marco.
* Editorial changes.

Changes from -00 to -01:

* Added links to the IOTOPS mailing list and the GitHub repository.
* Made it clearer that the document focuses on comparing the security protocols and not underlying layers.
* Added a short section on underlying layers. Added references to SCHC documents.
* Changed “Conclusion” to “Summary”.
* Corrected Group OSCORE numbers.
* Updated cTLS numbers to align with -08. Use “cTLS-08” in tables to make it clear that numbers are for -08.
* cTLS is more stable now. Seems like cTLS will not optimize P-256/ECDSA and instead focus on x25519 and EdDSA. The impact of any cTLS changes are now much smaller than before.
* Editorial changes.

# Acknowledgments
{: numbered="no"}

The authors want to thank
{{{Mohamed Boucadair}}},
{{{Carsten Bormann}}},
{{{Thomas Fossati}}},
{{{Russ Housley}}},
{{{Ari Keränen}}},
{{{Erik Kline}}},
{{{Stephan Koch}}},
{{{Achim Kraus}}},
{{{Michael Richardson}}},
{{{Göran Selander}}},
{{{Bill Silverajan}}},
{{{Akram Sheriff}}},
{{{Marco Tiloca}}},
and
{{{Hannes Tschofenig}}}
for comments and suggestions on previous versions of the draft.

All 6LoWPAN-GHC compression was done with {{OlegHahm-ghc}}. {{Illustrated-TLS13}} was a useful resource for the TLS handshake content and formatting and {{IoT-Cert}} was a useful resource for SubjectPublicKeyInfo formatting.

--- fluff
