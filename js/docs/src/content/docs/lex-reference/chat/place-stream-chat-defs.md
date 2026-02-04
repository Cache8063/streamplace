---
title: place.stream.chat.defs
description: Reference for the place.stream.chat.defs lexicon
---

**Lexicon Version:** 1

## Definitions

<a name="messageview"></a>

### `messageView`

**Type:** `object`

**Properties:**

| Name          | Type                                                                                                                                             | Req'd | Description                                                                            | Constraints        |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ | ----- | -------------------------------------------------------------------------------------- | ------------------ |
| `uri`         | `string`                                                                                                                                         | ✅    |                                                                                        | Format: `at-uri`   |
| `cid`         | `string`                                                                                                                                         | ✅    |                                                                                        | Format: `cid`      |
| `author`      | [`app.bsky.actor.defs#profileViewBasic`](https://github.com/bluesky-social/atproto/tree/main/lexicons/app/bsky/actor/defs.json#profileViewBasic) | ✅    |                                                                                        |                    |
| `record`      | Union of:<br/>&nbsp;&nbsp;[`#messageRecordView`](#messagerecordview)                                                                             | ✅    |                                                                                        |                    |
| `indexedAt`   | `string`                                                                                                                                         | ✅    |                                                                                        | Format: `datetime` |
| `chatProfile` | [`place.stream.chat.profile`](/lex-reference/place-stream-chat-profile)                                                                          | ❌    |                                                                                        |                    |
| `replyTo`     | Union of:<br/>&nbsp;&nbsp;[`#messageView`](#messageview)                                                                                         | ❌    |                                                                                        |                    |
| `deleted`     | `boolean`                                                                                                                                        | ❌    | If true, this message has been deleted or labeled and should be cleared from the cache |                    |

---

<a name="messagerecordview"></a>

### `messageRecordView`

**Type:** `object`

The content of a chat message.

**Properties:**

| Name        | Type                                                                                                   | Req'd | Description                                                               | Constraints                             |
| ----------- | ------------------------------------------------------------------------------------------------------ | ----- | ------------------------------------------------------------------------- | --------------------------------------- |
| `text`      | `string`                                                                                               | ✅    | The primary message content. May be an empty string, if there are embeds. | Max Length: 3000<br/>Max Graphemes: 300 |
| `createdAt` | `string`                                                                                               | ✅    | Client-declared timestamp when this message was originally created.       | Format: `datetime`                      |
| `facets`    | Array of [`place.stream.richtext.defs#facetView`](/lex-reference/place-stream-richtext-defs#facetview) | ❌    | Annotations of text (mentions, URLs, etc)                                 |                                         |
| `streamer`  | `string`                                                                                               | ✅    | The DID of the streamer whose chat this is.                               | Format: `did`                           |
| `reply`     | [`place.stream.chat.message#replyRef`](/lex-reference/place-stream-chat-message#replyref)              | ❌    |                                                                           |                                         |

---

## Lexicon Source

```json
{
  "lexicon": 1,
  "id": "place.stream.chat.defs",
  "defs": {
    "messageView": {
      "type": "object",
      "required": ["uri", "cid", "author", "record", "indexedAt"],
      "properties": {
        "uri": {
          "type": "string",
          "format": "at-uri"
        },
        "cid": {
          "type": "string",
          "format": "cid"
        },
        "author": {
          "type": "ref",
          "ref": "app.bsky.actor.defs#profileViewBasic"
        },
        "record": {
          "type": "union",
          "refs": ["#messageRecordView"]
        },
        "indexedAt": {
          "type": "string",
          "format": "datetime"
        },
        "chatProfile": {
          "type": "ref",
          "ref": "place.stream.chat.profile"
        },
        "replyTo": {
          "type": "union",
          "refs": ["#messageView"]
        },
        "deleted": {
          "type": "boolean",
          "description": "If true, this message has been deleted or labeled and should be cleared from the cache"
        }
      }
    },
    "messageRecordView": {
      "type": "object",
      "description": "The content of a chat message.",
      "required": ["text", "createdAt", "streamer"],
      "properties": {
        "text": {
          "type": "string",
          "maxLength": 3000,
          "maxGraphemes": 300,
          "description": "The primary message content. May be an empty string, if there are embeds."
        },
        "createdAt": {
          "type": "string",
          "format": "datetime",
          "description": "Client-declared timestamp when this message was originally created."
        },
        "facets": {
          "type": "array",
          "description": "Annotations of text (mentions, URLs, etc)",
          "items": {
            "type": "ref",
            "ref": "place.stream.richtext.defs#facetView"
          }
        },
        "streamer": {
          "type": "string",
          "format": "did",
          "description": "The DID of the streamer whose chat this is."
        },
        "reply": {
          "type": "ref",
          "ref": "place.stream.chat.message#replyRef"
        }
      }
    }
  }
}
```
