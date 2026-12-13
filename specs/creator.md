# Creators

A specification for how applications read credits and follow the sources of works, events and collections.

A speaker writes a talk. A producer records it. A publisher uploads both files. The talk can credit the speaker and the recording can credit the producer, even when both records belong to the publisher.

This draft defines what applications can say about each object and how to read those statements together. The application responsible for an object determines which records supply its credits and who may correct them. [Records](record.md) determines which record a path refers to. An application may also supply the identity mappings in effect in a city.

## What a credit says

A **credit** names a person or organization in relation to one object. A work credits its creators. An event credits its speakers or performers. A collection can credit the people who selected and arranged the works in it.

An application must have a statement about that object to give someone credit. Signing, uploading, publishing or keeping a record alone supplies no such statement. The same person may both upload and create a work. The application needs evidence of each fact separately.

Credits do not pass from one object to another. A speaker need not have written the slides. Including a photograph in a collection gives the compiler no credit for taking it. A translation can name the original author and the translator separately.

## Objects

Applications following this specification produce a **reading**, a map for one object. The fields below describe the result of reading records. They introduce no record type, signed header field or host request. An application may obtain the fields from several records. A reading describes one object at a time, even if several objects share the same file.

Every object has three required fields.

| Field | Value |
|---|---|
| `id` | A complete, normalized [Zu path](path.md#normalization) with the DID from `by` as authority, a record type and a key. It identifies the source record. |
| `type` | One of [`CreativeWork`](https://schema.org/CreativeWork), [`Event`](https://schema.org/Event) and [`Collection`](https://schema.org/Collection). |
| `name` | The title of the work, event or collection, as text. |

The `type` here classifies the object. It is distinct from the record type in its path. Changing the title or credit at the same path leaves `id` unchanged. To refer to a particular version, keep the path and record CID together as specified in [Records](record.md#header).

All other fields are optional. A missing credit means there is no credit to give in this reading. The object can still be found, cited and collected.

The following rules apply throughout the reading.

- Text is a string with at least one non-whitespace character.
- Use a list even for a single entry in a list field. Omit empty lists and missing fields. No field accepts `null`.
- Keep the order of entries. Do not repeat an identical entry in a list. Maps with the same fields and values are equal regardless of field order.
- Use only the fields defined here for the object’s type. Keep application-specific data in the source.
- A set of readings must contain at most one object per `id`.

A failure of these rules concerns the reading alone. It has no effect on the validity of a [record](record.md#verifying-a-record) or on the choice of a record at a path.

### People and organizations

Each entry in a list of people or organizations is a map. It needs `name`, `did` or both.

| Field | Value |
|---|---|
| `name` | The name to credit, as text. A published name or pseudonym is sufficient. |
| `did` | A [DID](did.md#accepted-did-methods) accepted for a record’s `by`, or a stand-in for a person in this city. |
| `type` | `Person` or `Organization` when known. |
| `url` | A public home page. |
| `roleName` | Optional text describing this entry’s role. See [Credit notes](#credit-notes). |

A person need not join a city to receive credit. When a city reserves an invitation for someone, an application may refer to that person by a **stand-in**. Write it as `did:seat:<cid>`, where `<cid>` is the [DRISL CID](data-model.md#link-and-cid-formats) of the invitation record in its string form. This reference is local to the city. It cannot sign a record or occupy the authority of an object’s `id`.

This specification takes the mapping from a stand-in to a person’s DID as input. It defines neither the invitation records nor how a city accepts a claim or assignment.

### The six usual relations

| On | Field | Value |
|---|---|---|
| Work or collection | [`creator`](https://schema.org/creator) | A list of the people or organizations who made the work or compiled the collection. |
| Event | [`performer`](https://schema.org/performer) | A list of the speakers or performers. |
| Event | [`organizer`](https://schema.org/organizer) | A separate list of the organizers. |
| Work | `event` | The `id` of the event the work came from. |
| Work | [`isBasedOn`](https://schema.org/isBasedOn) | A list of sources from which the work was made or adapted. |
| Collection | [`hasPart`](https://schema.org/hasPart) | A list of the works or collections included, in the order the collection gives them. |

In the **On** column, Work means `CreativeWork`. In a reference to a work, the target can be either a `CreativeWork` or a `Collection`. Use its `id` for a Zu object. Use an absolute HTTP or HTTPS URL for an external resource or home page. A URL must have a host and no user information.

`event` is a Zu field. It gives the origin of a work. Filing a work with the materials of another event does not change its origin. An application that stores membership separately computes `hasPart` from the memberships in effect. Taking a work out of a collection leaves the work in place.

### More specific relations

Use these fields only when the source states the more specific fact.

| On | Field | Value |
|---|---|---|
| Work | [`recordedAt`](https://schema.org/recordedAt) | The `id` of the event this work directly recorded, in whole or in part. |
| Event | [`workFeatured`](https://schema.org/workFeatured) | A list of works presented or exhibited at this event. |
| Work | [`translationOfWork`](https://schema.org/translationOfWork) | The work from which this separately identifiable translation was made. |
| Work | [`translator`](https://schema.org/translator) | A list of the credited translators. |
| Work | [`citation`](https://schema.org/citation) | A list of works explicitly cited. A reference given only as prose stays in the text. |

`event` and `recordedAt` are mutually exclusive. When direct recording is established, use `recordedAt` in place of `event`. An upload time, an audio file or placement on an event page cannot establish where a recording was made. If the recording claim is withdrawn, use `event` only if the origin is still known.

A work shown at an event may have been made long before it. A work from an event may never have been shown there. Neither direction implies the other.

A subtitle track or a language setting alone supplies no new work. A link alone establishes neither citation nor adaptation. A report can cite a talk and draw on its recording. If it both cites and adapts one work, keep both relations to that work.

## Reading credits together

Start with the objects and statements available to the reader in one city. Use the source application’s rules for accepting a statement. A proposed correction has no effect until accepted. The [choice of a current record](record.md#which-record-a-path-refers-to) applies within one path. It cannot choose between different signers’ claims to a credit.

### Primary credit

On a work or collection, take `creator` in the order stated. On an event, take `performer` in the order stated. An application showing one primary credit line must use only these entries. If the field is absent, leave the primary credit empty.

Keep `organizer` separate. If an organizer also speaks, retain both relations and show the person among the speakers. In a combined display, list all speakers and performers first, then the remaining organizers.

### Finding a person’s works

1. Select the object type and relation requested. For a person’s works, use `CreativeWork` and `creator`. Look up speaking (`Event`, `performer`), translating (`CreativeWork`, `translator`) and compiling (`Collection`, `creator`) separately.
2. For both the lookup and each credit, replace a stand-in with the DID that the city maps it to. If there is no mapping, keep the original reference.
3. Match the resulting DIDs for equality. A name or URL alone never matches a DID. Return each matching `id` once.

On a credit line, show each resolved identity at its first position. Use that entry’s `name`, or its original `did` when no name is given. Keep all names, references and roles in the reading. Do not combine entries on the strength of equal names.

When a person claims a reserved invitation or receives it by assignment, repeat the lookup with the new city state. Leave the original records and their paths unchanged. Expiry alone, a new invitation with the same name or a mapping in another city cannot establish a match.

### Following a reference

For a Zu reference, check both ends in the reader’s view before following or exposing it. `event` and `recordedAt` must point to an `Event`. The targets of `isBasedOn`, `hasPart`, `citation`, `translationOfWork` and `workFeatured` must be a `CreativeWork` or a `Collection`.

For external references, keep a well-formed URL without fetching it. Do not use a public-facing URL to bypass the visibility check on a known Zu object.

If a target is the source itself, unavailable, hidden or of the wrong type, omit that reference from the result. Keep the other references in order. Omit a field with no remaining references. Apply the same rule to reverse lookups, counts and previews. Check the reader’s view before pagination. A target can appear on a different page.

- To find works from an event, combine the works that name it in `event` or `recordedAt`.
- To find direct recordings, follow `recordedAt` alone. To find works shown there, read `workFeatured` on the event.
- To find what refers to a work, follow the visible references backwards. Return each source object once, with every matching relation.

Compute these lookups one step at a time. A work that cites a recording does not inherit the event of that recording.

A change to one credit affects only the object it names. If a work loses its creator credit, remove the work from that creator’s list. Keep the work, its sources and citations of it. If the work itself becomes unavailable, apply the reference rule again.

## Examples

The following reading is valid. The person who uploaded the photograph is known. The photographer is unknown.

```json
{
  "id": "zu://did:web:desk.example/arc/file/photo",
  "type": "CreativeWork",
  "name": "Audience",
  "event": "zu://did:web:desk.example/ev/event/forum",
  "creditText": "Uploaded by the event team."
}
```

After the source accepts a credit for the photograph, the same path has this reading.

```json
{
  "id": "zu://did:web:desk.example/arc/file/photo",
  "type": "CreativeWork",
  "name": "Audience",
  "creator": [{ "name": "Studio", "type": "Organization" }],
  "event": "zu://did:web:desk.example/ev/event/forum",
  "creditText": "Photograph by Studio. Uploaded by the event team."
}
```

The following reading is invalid. The same work gives both `event` and `recordedAt`.

```json
{
  "id": "zu://did:web:media.example/arc/file/sound",
  "type": "CreativeWork",
  "name": "Discussion",
  "event": "zu://did:web:desk.example/ev/event/forum",
  "recordedAt": "zu://did:web:desk.example/ev/event/forum"
}
```

### Test vectors

In the [test vectors](../vectors/creator.json), `valid` names individual readings that pass the field rules. `invalid` gives readings or batches that fail them. Test the shape first. Checking the targets of references requires the other objects.

Each case names the complete set available to one reader in `read`. `bindings` gives that city’s stand-in mappings, empty when absent. Names such as `talk` are shorthand for the objects’ full paths. Versions of the same object occur in separate cases.

Each `expect` gives the results to check.

| Field | Expected result |
|---|---|
| `primary` | The names or DIDs on the primary credit line, in order. |
| `combined` | The event’s performers followed by the remaining organizers, in order. |
| `find` | The set of objects matching a DID, field and object type. |
| `event` | The sets of works from an event and of direct recordings, and the ordered list of featured works. |
| `links` | All remaining references on each named object, preserving list order. |
| `incoming` | The set of sources referring to each target, with the set of relations from each source. |

## Usage and Implementation Guidelines

The `by` filter in [Queries](query.md#the-query) selects records belonging to an individual. An application looking for a creator computes the answer from credits. Fetching only records whose `by` is that creator would miss works uploaded by others.

Applications should keep the source path and version of each accepted statement for checking corrections. A reading by itself provides no proof that a credited person endorsed it. Two applications can compare results when they have the same accepted statements, city state and visible objects.

### Credit notes

All three object types may carry the following notes.

- [`creditText`](https://schema.org/creditText) is text for a reader. It can say who made a work, who uploaded it for them and whom to thank.
- [`contributor`](https://schema.org/contributor) is an optional list of other people or organizations credited for their contributions.
- [`roleName`](https://schema.org/roleName) on an entry is optional text describing that contribution or role. No classification is required.

Neither `creditText` nor `roleName` creates another relation. A contributor has no implied primary credit. Uploading alone confers no contributor credit. When an application knows who uploaded a file, it may keep the operation separately. In Schema.org an [`Action`](https://schema.org/Action) can give the uploader as its [`agent`](https://schema.org/agent) and the work as its [`object`](https://schema.org/object).

### Schema.org

The linked terms use the meanings given by Schema.org. The maps above are a compact application reading. In JSON-LD use `@id` and `@type` for object identity and type. To express a [`Role`](https://schema.org/Role), repeat the relation inside the role, such as `contributor` within `contributor`.

The `event` field, the `did` on a credit, and `creditText` on an event are local conventions. Omit them or qualify them separately when exporting. Do not translate `event` to `recordedAt` without evidence of a direct recording.

## Security and Privacy Considerations

A credit does not confer ownership, copyright, a license or authority to edit, publish, transfer or remove anything. Applications must decide each operation independently. The first creator in a list has no additional authority.

Publishing a name, DID or source path can reveal an association. A stand-in can later resolve to a person. Check what may be disclosed before publishing the statement. Withholding a reference from a later reading cannot recall copies that readers already hold.

## Possible Future Changes

A later specification could define how one application accepts a signed correction from another, including when the original signer is unavailable. This draft gives no one a default right to take over that path.

A work assembled from several events may need a way to identify the part recorded at each event.
