# Changelog

What each version of Zu v0.3 changed from the version before. Each version is marked by a git tag of the same name. Changes not yet released are listed under Unreleased.

## Unreleased

Changed:

- [Cities](specs/city.md): a coordinator may open a reserved invitation (`city/invite` at `seat:<name>`, with `seat` and `until`, plus `seat-link:<cid>` links), whose stand-in `did:seat:<cid>` enters `residents` and may hold roles on the governance chain while excluding unsettled stand-ins from the coordinator vote count `n`. Settling a reserved invitation with `seat/claim` or `seat/assign` transfers residency and held roles to the person's DID and maps `did:seat:<cid>` to that DID across the city and its applications; `seat/withdraw` ends the stand-in's residency and roles.
- [Cities](specs/city.md): the coordinators may make a resident leave, by a vote under a new seventh rule. The vote is a `city/role` record with `kind` `resident` and `ok` `false` about another resident; it passes by majority as a coordinator's appointment does, except that the person concerned is not counted, and it closes when the person leaves. A person who has left may join again with a new join; an admission that lists a join made before they left has no effect. The open question on this is answered.
- [Request Authentication](specs/auth.md): a statement may name a pass in `cap`, and its `by` is then the holder's `did:key`.
- [DIDs](specs/did.md): `did:key` is accepted for one use, as the holder of a pass. The DID documents of cities and hosts carry a `service` entry `#pol` of type `city` or `host`; the open questions on how they are marked are answered.
- [Records](specs/record.md): a host answers a governance record of a city that does not follow the latest one, or whose time is off, with the new word `stale`.
- [Services](specs/svc.md): which services a city loads is kept in its host's own configuration, and only the list the host gives is specified. An application lists the names of the services it needs; every service listed is required, and a service it can do without is not listed. The two open questions on these are answered.
- [Services](specs/svc.md): a statement is used for one call, as [Request Authentication](specs/auth.md) already said; the sentence that let it be sent again with another call is removed. A call may be made under a pass.
- Capabilities is renamed [Services](specs/svc.md), so that the word capability is kept for a signed pass that states what its holder may do (see the [README](README.md)). The module is listed as `svc`. A host lists the services it has loaded at `GET /.well-known/zu-svc`, which was `zu-cap`, under `svcs`, which was `caps`, and software makes a call with `POST /.well-known/zu-svc/<service>/<call>`. A description states the `$type` value `svc`, which was `cap`.
- [Services](specs/svc.md): names in a description are not keywords of common programming languages. The input of a call is described under `args`, which was `in`, and its output under `ret`, which was `out`. In the list of what a host has loaded, the CID of a description is under `spec`, which was `def`.

Added:

- [Cities](specs/city.md), a new specification under Auth: how cities and hosts are marked, residents and invitations, the roles of coordinator, curator and inviter, appointments and votes by majority, and the chain in which a city's host orders these records. A host accepts a governance record only when it follows the latest one and its time is within 60 seconds of the host's clock.
- [Capabilities](specs/cap.md), a new specification under Auth: a pass is a record of type `cap/grant` in which a person lets a key make some calls to services in a city; the giver revokes it by removing it.
- [Services](specs/svc.md) lists, under Possible Future Changes, that an application may later also call a provider directly with credentials that the person has set up, without depending on the city.
- The [README](README.md) states a direction, not specified yet: permissions are capabilities, signed passes that their holders can hand on only with less, as in Meadowcap, UCAN and Keyhive.

## v0.3.8 (2026-11-15)

Added:

- [Capabilities](specs/svc.md), a new specification under App: what a host can do for applications besides keeping records. A capability has a name and one or more calls, written together as `stt/start`. Its description is a map that states each call, the shape of its input and of its output as field descriptions, and the words it may fail with; the description is named by its CID. A host lists the capabilities it has loaded at `GET /.well-known/zu-cap`, each with the CID of the description it follows, and software makes a call with `POST /.well-known/zu-cap/<capability>/<call>`. Every call may fail with `bad`, `deny`, `none`, `big`, `full` or `busy`. How a city records which capabilities it loads, and how an application states which ones it needs, are not specified yet.
- The [README](README.md) notes, under App, a mechanism to be designed later: every version of an application is scanned automatically, and the page of an application shows a security scorecard.
- The [README](README.md) notes, under App, that reproducible builds will be introduced later, by which anyone can check that an application was built from its source.

Changed:

- The modules in the [README](README.md) are grouped in five lanes: Data, Sync, Net, Auth and App. A module is listed under the lane most of it belongs to, and a section of it that belongs to another lane is listed under that lane as well, such as how records are delivered (Sync), the stream of events that tells software of new records (Net), and how a type is written (App). The specifications themselves are unchanged.

Still open, listed under Possible Future Changes in each specification: what was carried over from v0.3.7 and is not answered above, and, new in this version, for capabilities, how a city records which capabilities it loads and which service does the work of each, how an application states the capabilities it needs, how the names of capabilities are kept apart when the same name is chosen twice, whether a description states the limits a host may set, whether calls that change nothing are told apart from the others, and how a call takes a file that no record refers to. Left to a later design: how the body of a type is defined, how classes are kept apart when the same name is chosen twice, keys that are fixed for a type or derived from another record, a fingerprint that a writer of records cannot defeat, the security scorecard of an application, and reproducible builds.

## v0.3.7 (2026-11-15)

Added:

- [Synchronization](specs/sync.md): software learns of new records from a stream of events, `GET /.well-known/zu-live` with a filter as its parameters, answered as server-sent events. An event carries the CID of a record that reached the host and its `by`, `to` and `type`, and no record. Events are hints: a host may leave some out, and software compares when it opens the stream and after an interruption. The open question on how software learns of new records is dropped.
- [Records](specs/record.md): records are delivered to a host with `POST /.well-known/zu-recs`. The body of the request has the `recs` and `blocks` of the answer to a query, and the request carries no authentication. The answer states, under `stat`, what the host did with each record: `ok`, `want` when it holds the header and wants the body, or one of the words `bad`, `big`, `full`, `deny` and `busy` when it did not accept it. The open question in [Synchronization](specs/sync.md) on how a record is delivered to a host is dropped.

Changed:

- Key Handover is renamed [Login](specs/login.md), and its names are shortened in the manner of Unix names. The receiving page finds the login page at `/.well-known/zu-login`; it was `/.well-known/zu-handover`. The three messages state the `$type` values `login`, `key` and `sealed`; they were `handover-request`, `handover` and `handover-sealed`. The string a login page sends when it is ready is `zu-login-ready`, and the HKDF info string is `zu-login-1`. The module is listed as `login` in the [README](README.md). The steps of the exchange are unchanged.
- [Synchronization](specs/sync.md): the party that starts a comparison writes the set in its request as the filter of a query, with the parameters `by`, `to` and `type`, and the other party may decline to compare a set. A record that a party holds back because its `at` is ahead of its clock belongs to the set that party holds. Each message of a comparison is carried by a request of its own, `POST /.well-known/zu-diff`, with the filter as its parameters and one Negentropy message as its body; the body of the answer is the host's message. The host keeps nothing between two requests, and answers a set it declines to compare with status 400.

Still open, listed under Possible Future Changes in each specification: what was carried over from v0.3.6 and is not answered above, and, new in this version, for synchronization, how software that cannot keep a connection open is told of new records. Left to a later design: how the body of a type is defined, how classes are kept apart when the same name is chosen twice, keys that are fixed for a type or derived from another record, and a fingerprint that a writer of records cannot defeat.

## v0.3.6 (2026-11-15)

Added:

- [Records](specs/record.md): a record may state the city it is meant for, in a header field `to` that holds the city's DID. A record that belongs to the person wherever they go, such as a profile, has no `to`. The field is signed with the rest of the header and is not part of the path: the record still belongs to `by`, and stays valid when the city no longer exists. It is in the header so that it can be read when the body is held back, discarded, or absent because the record removes another. [Queries](specs/query.md) filter by `to`, and [Synchronization](specs/sync.md) names a set by it. The open question on whether a record can state which cities it is meant for is answered; whether a record may be meant for several cities, and whether the records at one path may name different cities, are new open questions.

Changed:

- [Paths](specs/path.md) and [Records](specs/record.md): a type is written as a class and a kind, two short lowercase words separated by a slash, such as `ev/event`. It was an NSID, a reversed domain followed by a name. The path keeps its three parts, individual, type and key; as a `zu://` URI it reads `zu://<DID>/ev/event/<key>`. A class gathers related sorts of records, and is not an application: a type does not say which software wrote a record. [Queries](specs/query.md) and [Synchronization](specs/sync.md) select every type of one class with a star, as in `ev/*`.
- [Paths](specs/path.md): a key is a random string generated by the software that writes the record, and does not describe the record, because the record header is not hidden. Keys that are fixed for a type, or derived from another record, are left to a later design.
- [Records](specs/record.md): whether software checks a body against what it expects of the record's type, and what it does with a body it does not expect, is left to the software, and does not change whether a record is valid or which record a path refers to. This was stated in Types.
- [Synchronization](specs/sync.md): for now the comparison is that of [Negentropy](https://github.com/hoytech/negentropy/blob/master/docs/negentropy-protocol-v1.md), protocol version 1. A record is compared as an item whose timestamp is its `at` and whose ID is the SHA-256 hash that its CID carries. Records with the same `at` are ordered by that ID; they were ordered by path. The fingerprint and the messages are Negentropy's. Into how many ranges a party splits a range, and below how many records it lists them, is its own choice. The party that sent the first message learns which records each of the two lacks. How a set is written in a request, how the messages are carried, how a record is delivered to a host, and how software learns of new records are left to a later design, as is a fingerprint that a writer of records cannot defeat. The [README](README.md) says the same.

Removed:

- [NSIDs](https://github.com/zuchiangmai/zu/blob/v0.3.5/specs/nsid.md) and [Types](https://github.com/zuchiangmai/zu/blob/v0.3.5/specs/type.md) are withdrawn; their text stays at the tag `v0.3.5`. How the body of a type is defined, and how classes are kept apart when the same name is chosen twice, will be designed later; the [README](README.md) lists both under what is left for later. [Data Model](specs/data-model.md) no longer lists the values of a union among the uses of `$type`, and [Blobs](specs/blob.md) no longer says that a type may narrow what a blob field accepts. The open questions of the two documents go with them.

Still open, listed under Possible Future Changes in each specification: what was carried over from v0.3.5 and is not answered above, and, new in this version, whether a record may be meant for several cities, whether the records written at one path may name different cities, and, for synchronization, how a set is written in a request and how the messages are carried between the parties. Left to a later design: how the body of a type is defined, how classes are kept apart when the same name is chosen twice, keys that are fixed for a type or derived from another record, and a fingerprint that a writer of records cannot defeat.

## v0.3.5 (2026-11-14)

Added:

- [Queries](specs/query.md): software asks a host for records with `GET /.well-known/zu-recs`. A filter of `by`, `type`, `key`, `since` and `until` selects records by what their headers state; `n`, `from` and `all` shape the answer. The answer is a DRISL map of record headers, latest first, with bodies the host chose to send along and a value for continuing. A host returns for each path the record the path refers to unless asked for all, with the filter applied to that record, and answers the same however it has indexed its records. Questions about what a body says, such as which events start this week, are answered by the software, not the host.
- [Blobs](specs/blob.md): a record is delivered first, and the files it refers to are then uploaded with `PUT /.well-known/zu-blob/<cid>`. A host accepts a blob only if a current record it holds refers to it, and checks the bytes against the CID; the upload carries no authentication. A host keeps a blob while a current record it holds refers to it, may discard it afterwards, and discards it when the records that referred to it have been removed; there is no request for deleting a blob. A blob counts against the individual whose records refer to it.
- [Synchronization](specs/sync.md): two parties find out which records each of them lacks. They first agree on a set of records, named by `by` and `type` as a query names it, and including records that have been replaced or removed. Within the set records are ordered by `at` and then by path. The parties compare fingerprints of ranges; a range whose fingerprints differ is split by the number of records in it, and a small range is listed. Comparing transfers no records. The form follows Willow's region-based set reconciliation. The encoding of the messages is left to a later design, as are how a record is delivered to a host and how software learns of new records as they arrive.
- [Types](https://github.com/zuchiangmai/zu/blob/v0.3.5/specs/type.md): a type of record is defined by a record of its own, written by whoever controls the domain in the type's name, and found by resolving that domain as a handle. A definition states `v`, `doc`, `key`, `body` and `defs`; a field description names one of the data model's types, or `ref`, `union` or `any`, and may carry `req`, `fields`, `items`, `format`, `min`, `max`, `enum`, `const`, `accept` and `nullable`. The `max` of a string counts Unicode code points. A time in a body is an integer in milliseconds, as in a record header, and there is no string format for it. A `ref` names a shape in this definition, in another definition, or the body of another type; the value of a `union` states which shape it follows in `$type`, and a shape its definition does not list is kept unchecked. Keys are `self` or `any`. Software stores a record and passes it on without knowing its type. Whether software checks a record against its definition, and what it does with a record that does not follow it, is left to the software; it does not change whether the record is valid or which record a path refers to. A definition may change only in ways that keep records written for the old definition following the new one, and the other way round; the constraints on a field are not changed. The document is adapted from the atproto Lexicon specification, with Lexicon's service endpoints left out and the names in Zu's own style. The types the protocol itself defines are named under the domain authority `ink.zuzalu`, and the one defined here is `ink.zuzalu.type`. The open questions on how the records of a type are defined, and on which kinds of keys a type uses, are dropped.

Changed:

- [Paths](specs/path.md), [Retrieval](specs/retrieval.md), [Data Model](specs/data-model.md) and [Records](specs/record.md) now point to Queries and Blobs, and Records and Queries to Synchronization.
- [Records](specs/record.md) states that whether a body follows the definition of its type is a separate check, which does not change whether a record is valid or which record a path refers to.
- [Records](specs/record.md): a host does not discard the header of a record because the record has been replaced or removed. When a record is removed, a host discards the bodies of the records that the removing record follows at that path, and the files those bodies referred to, and no longer serves them; a body or a file that a current record refers to is kept. The body of a record that has been replaced but not removed may be discarded, and whether a host keeps it is a new open question. Before, software could keep or discard earlier records as it chose.
- [Data Model](specs/data-model.md) lists the values of a union among the uses of `$type`.
- [README](README.md) lists Types, Queries, Blobs and Synchronization among the modules, and its Scope section names what v0.3 now specifies: how records are signed, named, addressed, defined by their types, asked for and fetched, how files are given to a host and kept, and how two parties find out which records each of them lacks. What remains to be designed for synchronization within v0.3 is the encoding of the messages, how a record is delivered to a host, and how software learns of new records as they arrive.

Still open, listed under Possible Future Changes in each specification: what was carried over from v0.3.4 and is not answered above, and, new in this version, which DID holds the definitions of the protocol's own types, whether a definition may describe a type under another domain, whether a definition record also states its NSID in its body, whether a query can ask for the records that list a given record in `prev`, whether the sets that synchronization compares are exactly the filters of a query, how long a host keeps a blob that no current record refers to, whether a host states its limits before an upload, whether a host keeps the body of a record that has been replaced but not removed, and, for synchronization, how records with the same `at` are ordered, what stands for a record in a comparison, whether a set can be narrowed by key, how a range is split, how a record is delivered to a host, and how software learns of new records as they arrive.

## v0.3.4 (2026-11-13)

Added:

- [Key Handover](https://github.com/zuchiangmai/zu/blob/v0.3.6/specs/handover.md): the messages and steps by which a Zu signing key is handed to another page. The receiving page finds the handover page at `/.well-known/zu-handover` of the handle's domain. On the same device the two pages exchange a request and the key with `postMessage`, and the handover page takes the receiving origin from the browser. Between devices the receiving page shows a code with a room URL and a one-time P-256 public key; the handover page seals the key with ECDH, HKDF-SHA-256 and AES-256-GCM and posts it to the room, which the receiving origin's host relays once, within 5 minutes, without being able to read it. The open question in [DIDs](specs/did.md) on how the pages find each other and what they exchange is dropped.

Changed:

- [Data Model](specs/data-model.md): DASL is stated as the set of specifications Zu follows for hash-linked data, with a table of the parts it uses — CID for links, DRISL for data that is signed or hashed, RASL for fetching content, and CAR for moving data in bulk once that is specified. Where DASL specifies something Zu needs, Zu uses it rather than defining its own. The open question on CAR archives is now only which document specifies bulk movement.

Still open, listed under Possible Future Changes in each specification: what was carried over from v0.3.3 and is not answered above, and, new in this version, whether the code for a handover may be shown by the device that holds the key, whether a person's records are sent along with the key, and which document specifies moving data in bulk.

## v0.3.3 (2026-11-13)

Added:

- [Cryptography](specs/cryptography.md): Zu signing keys are Ed25519 keys and no other type is accepted. Data is signed as a DRISL-encoded map that states its `$type` and `v`, and signatures are verified by one strict set of rules, so that all software agrees: canonical encodings, no small-order points, `S` below the group order, and the equation without the cofactor. Public keys are written as multikeys. The document is adapted from the atproto Cryptography specification.
- [Request Authentication](specs/auth.md): where a host has to know who is asking, software sends a signed statement in the `Authorization` header, with the scheme `Zu`. The statement names the DID, the origin of the host it is for, a time and a nonce; a host accepts it once, within 5 minutes of its own clock, and only under a key in the current DID document. Delivering signed records and fetching public content need no statement.
- [Map](specs/map.md): the `/.well-known/zu-did` response should carry `Access-Control-Allow-Origin: *`, so that a page of another origin can check a handle by itself.
- [Records](specs/record.md): every record is signed by itself. A record is a signed header and a body linked by CID. The header states the record's path, a time reported by the signer, the earlier records it follows (`prev`), and the public key that signed it; the CID of the header is the CID of the record. A record that updates or removes another lists it in `prev`. When a path has been written more than once it refers to the record that no other record of the path follows, and between concurrent records to the one with the greatest time. Time is filled in by the rules of a hybrid logical clock and only orders concurrent records. A record signed with a key since removed from a `did:zu` document stays valid if its time is before the removal.
- [README](README.md) and [Path](specs/path.md): two directions are stated, without a format. Everything is a plugin: the data is an event log, so an application is derived data, one view among others, and different applications can be created freely while the data is more durable. And for the purpose of coordination, the many kinds of data that have weak or coordination properties should be organized as causal logs.
- [README](README.md): a direction is stated for how data is synchronized, without a format. It is RBSR: two parties compare fingerprints of the records they hold in a range, and split a range whose fingerprints differ into smaller ranges. Which form of RBSR, what is reconciled, and the format are not designed yet.

Changed:

- [Paths](specs/path.md), [Data Model](specs/data-model.md), [NSIDs](https://github.com/zuchiangmai/zu/blob/v0.3.5/specs/nsid.md) and [DIDs](specs/did.md) now point to Records and Cryptography. Five open questions are answered by them and dropped: which record a path refers to when a key has been written more than once, how records are signed, whether a record states its type inside its own data (asked in two documents), and whether signing keys of other types are accepted.
- [DIDs](specs/did.md) and [README](README.md): a person now signs in to another city by handing the Zu signing key held in the first city's web origin over to the other city's page, instead of having the first city's page sign for it. The same handover brings the key to another device. A key is handed over only after the person chose to do so in the page that holds it, that page shows who receives the key, the receiving page checks the key against the DID document before using it, and rotation keys are never handed over. Signing keys are stored in a form the page can export. Signing in this way does not change the DID document and needs no rotation key; the person keeps the handles they already have. How cities relate to signing keys is left to a later design. The four open questions asked for the earlier version are replaced by two: how the pages find each other and what they exchange, and how a rotation key is used after it has been saved.
- [DIDs](specs/did.md): when a DID is created, software should require the person to save the rotation key in a password manager before going on.
- [Paths](specs/path.md), [Retrieval](specs/retrieval.md), [DIDs](specs/did.md) and [Map](specs/map.md): an individual's data is looked for at the domains of the handles its DID claims. A person's DID document carries no `service` entry for it, and the handle domains may be used as hints when fetching content. The open questions on where an individual's records are stored and on how software learns the host from a DID are dropped; the one on `service` entries now asks which entries hosts carry and whether people carry any. How software asks a host for records is not specified yet.
- [DIDs](specs/did.md): `did:webvh` is not accepted as a DID method. The open question on it is dropped. A `did:web` document that a `did:webvh` DID publishes in parallel is still accepted as `did:web`.
- [DIDs](specs/did.md): a host may run several cities. Each city has a DID and keys of its own, not shared with any other city on the same host, and held for now by the host. Control of a city's keys by several signers is left to a future version.
- [README](README.md): the Scope section now lists what is to be designed within v0.3 (how data is synchronized) and what is left for later (data that is not public; packing, exporting and moving an individual's data; control of a city's keys by several signers).

Still open, listed under Possible Future Changes in each specification: what was carried over from v0.3.2 and is not answered above, and, new in this version, how the two pages of a key handover find each other and what they exchange, how a rotation key is used after it has been saved, whether the verification rules should be those of ZIP-215, the five questions on records (the size of the body, stolen keys, naming the cities a record is meant for, numbering records, and limits), and whether an authentication statement names its request.

## v0.3.2 (2026-11-09)

Added:

- [DIDs](specs/did.md): for now, a person signs in to city A with the Zu signing key held in the web origin of city B, where the person signed up. City A's page asks city B's page to sign, gets back only the signature, and adds no key of its own to the DID. This is a first version. Future work: introduce a decentralized group key mechanism. How the two pages find each other and exchange messages, what a sign-in signature covers, which requests city B's page signs without asking, and what happens when city B's site is gone are new open questions.

Changed:

- [README](README.md): a Scope section states that v0.3 specifies the relationship between one city and the data of its people, and, as a first version, signing in to another city. Data exchanged between cities is being designed; peer-to-peer connections between people of different cities are left to be designed later.
- [DIDs](specs/did.md) and [Retrieval](specs/retrieval.md): their open questions and possible future changes leave room for an iroh relay run by a host, as a `service` entry and as a way to fetch content besides HTTPS.
- [Map](specs/map.md) and [DIDs](specs/did.md): the directory stores DID documents, with the handles written in them, but no longer checks those handles, and keeps no record of confirmed handles. As in atproto, software resolves each handle through DNS or HTTPS and checks it in both directions itself; caching results and re-resolving them periodically is recommended. Whether hosts look up handles is a new open question; the questions on how long past results are kept, who witnesses the map's records, and the lookup endpoint are dropped.
- [DIDs](specs/did.md): a DID may have several Zu signing keys, for example one for each device and web origin that holds a private key. Every `verificationMethod` whose fragment is `zu`, or `zu-` followed by eight characters derived from the key, is a Zu signing key, and all of them stand for the DID. Previously only the first `#zu` key was used, and a DID used the same signing key in every city. How a signing key relates to the handles a DID claims is a new open question. The limit of 10 `verificationMethods` entries is used for now and will be raised for `did:zu`, departing from `did:plc`; how far is a new open question.

Still open, listed under Possible Future Changes in each specification: everything carried over from v0.3.1, and, new in this version, how a Zu signing key relates to the handles a DID claims, how far the limit of 10 signing keys is raised, whether hosts look up handles, and the four questions on signing in to another city.

## v0.3.1 (2026-11-06)

Added:

- [NSIDs](https://github.com/zuchiangmai/zu/blob/v0.3.5/specs/nsid.md): record types are named by a reversed domain followed by a name, such as `com.example.note`, following atproto's NSIDs. Whoever controls the domain names the types under it.
- [Paths](specs/path.md): every record is addressed by individual > type > key. The individual is a DID, and people, cities and hosts are all individuals. A path is written as a `zu://` URI, such as `zu://did:zu:ewvi7nxzyoun6zhxrhs64oiz/com.example.note/self`. The key syntax follows atproto's record keys.
- [Retrieval](specs/retrieval.md): content is fetched by its CID with DASL RASL, from `https://<host>/.well-known/rasl/<cid>`, and must be checked against the CID before it is used. A host serves this way only content it would give to anyone.

Changed:

- [Data Model](specs/data-model.md): record types are named by NSIDs, so the open question is now only whether a record also states its type inside its own data. Links point to Retrieval for how content is fetched.
- [Map](specs/map.md): the `zu://` handle in `alsoKnownAs` is described as a `zu://` URI with no path.
- [CONVENTIONS](CONVENTIONS.md): the protocol version is written as `major.minor.patch`, marked by a git tag, and its changes are listed in this file.

Still open, carried over from v0.3.0 and listed under Possible Future Changes in each specification: which kinds of keys a type uses, which record a key refers to when it has been written more than once, how an individual's records are grouped and signed, and how software finds from a DID the host that stores the individual's records.

## v0.3.0 (2026-11-04)

The first set of v0.3 specifications, a breaking redesign of v0.2:

- [DIDs](specs/did.md): Zu accepts `did:zu` and `did:web`. The signing key is an Ed25519 key named `#zu`. People, cities and hosts each have a DID; a host keeps its DID when its domain names change.
- [`did:zu`](specs/did-zu.md): the `did:plc` method under its own name, with its directory at `https://plc.zuzalu.ink`.
- [Map](specs/map.md): handles are claimed as `zu://` entries in `alsoKnownAs`, the first being the primary handle, and confirmed by their domain through a `_zu` DNS TXT record or `/.well-known/zu-did`. The directory checks a handle once and records only confirmed handles; each device records for itself which handles no longer work.
- [Data Model](specs/data-model.md): data is encoded in DRISL, linked by DASL CIDs, and refers to files by blob references.
