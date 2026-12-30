# Message-Spec (advanced messages)

**Schema owner: Iskandert's Library `1.16.0.0.0+`** (`net.unfamily.iskalib.text.MessageSpec`). Iskandert's Utilities delegates to it (schema byte-identical); Another Stages accepts it on **all** `stage_*` message fields (advanced form **since AS `1.1.0.0.0`**). The legacy plain-string form stays 100% compatible everywhere.

The advanced form lets a datapack or KubeJS script control, per message:

- **where it lands** — `chat`, `action_bar` (default for legacy strings), or `title` (real title packets since Library `1.16.0.0.0`),
- **who receives it** — a target selector with an optional distance filter,
- **how it looks** — a `#RRGGBB` color applied when the text has no color of its own.

It is accepted by:

| Consumer | How |
|----------|-----|
| Another Stages JSON | every `message`-like field (`message`, `break_message`, `interact_message`, `pickup_message`) accepts a **string** (legacy) or a **MessageSpec object** |
| Another Stages KubeJS | every text-accepting verb also accepts an `IskaLib.message()` builder |
| Iskandert's Utilities JSON | `message` actions (Command Items, Suspicious Delivery, ...) — same schema, delivered by the Library class |
| Any KubeJS script / event | standalone `IskaLib.message()...send(player)` |

---

## JSON object schema

```json
{
  "message": {
    "target": "@a",
    "distance": 0,
    "color": "#FFD700",
    "in": "action_bar",
    "text": "message.mypack.locked"
  }
}
```

### `target`

| | |
|--|--|
| **What it does** | Player selector that decides who receives the message. With `@s` / omitted, AS sends to the interacting player (the rule subject); Utilities resolves it against the action origin source. |
| **Default** | `@a` (object form). |
| **Accepted values** | Any player selector: `@a`, `@s`, `@p`, `[distance=..10]` selectors, fake-player names are not valid. |
| **How it combines** | Selector is resolved from the subject's / origin's command source; failures are fail-closed (message dropped, warn log). |
| **Side effects** | Server-only — players outside the selector never see the message. |
| **What it does *not* do** | Does not grant stages; does not filter JEI/tooltips (those render, not send). |

### `distance`

| | |
|--|--|
| **What it does** | Radius filter (blocks) applied to the resolved selector from the origin position. |
| **Default** | `0` = no filter. |
| **Accepted values** | number (blocks). |
| **How it combines** | AND with `target`: only players matching the selector **and** within the radius receive it. |
| **Side effects** | Server-only distance check at send time. |
| **What it does *not* do** | No KubeJS verb (use a `[distance=..]` selector in `target`). |

### `color`

| | |
|--|--|
| **What it does** | Applies a text color to the message. |
| **Default** | `#FFFFFF` (white). |
| **Accepted values** | `#RRGGBB` hex. Invalid/short hex → white + log warn. |
| **How it combines** | Applied **only** when the resolved text has no own color; a Kube `Text` colored natively (`.color('#FFD700')` / `.gold()`) always wins. |
| **Side effects** | Style color on the Component; italic is forced off for the object form. |
| **What it does *not* do** | Does not support formatting codes (`§`), gradients, or shadow colors. |

### `in` (channel)

| | |
|--|--|
| **What it does** | Where the message is delivered: chat, action bar, or a real title. |
| **Default** | `chat` (object form). Legacy **string** form keeps the action bar. |
| **Accepted values** | `chat` · `action_bar` / `actionbar` · `title`. Unknown value → chat + log warn. |
| **How it combines** | Independent of `target` / `color`. |
| **Side effects** | `title` sends `ClientboundSetTitlesAnimationPacket` (10/70/20 ticks) + title text — **behavior change since Library `1.16.0.0.0`** (Utilities previously fell back to chat). |
| **What it does *not* do** | No subtitle field (yet); titles do not show in chat history. |

### `text`

| | |
|--|--|
| **What it does** | The message content, resolved as a translation key. |
| **Default** | none — empty text drops the send (warn in Utilities). |
| **Accepted values** | Translation key (dotted, no spaces recommended). In AS object form it is always `Component.translatable`; the AS **legacy string** heuristic (dotted-no-spaces → key, else literal) applies to strings, not objects. |
| **How it combines** | Wins as the message body; `color` styles it unless it carries its own color. |
| **Side effects** | Server-side resolution via lang files. |
| **What it does *not* do** | Does not accept JSON text components (no array/object rich text). |

---

## KubeJS: `IskaLib.message()`

Standalone send (any server script / event), or passed **as the value** of any text-accepting AS verb:

```js
// Standalone, any event:
IskaLib.message()
  .text(Component.translatable('my.key', player.name).color('#FFD700')) // native KubeJS color on Component
  .text('plain.key')          // or legacy string (resolveText heuristic)
  .display('chat')            // 'chat' (default) | 'action_bar' | 'title'
  .target('@a')               // optional selector; omit = passed subject
  .send(player)

// Advanced: builder as argument, same everywhere
AnotherStagesEvents.restrictions(event => {
  event.items.restrict()
    // ...
    .tooltip(IskaLib.message()
      .text(Component.translatable('msg.locked', player.name).color('#FFD700')))

  event.blocks.restrict()
    // ...
    .breakMessage(IskaLib.message().text('another_stages.block.locked').display('title'))
})
```

| Verb | Default | What it does |
|------|---------|--------------|
| `.text(Component \| String)` | `''` | Message body. A natively colored `Component` (`.color('#FFD700')`, `.gold()`, …) wins over builder color. |
| `.color('#RRGGBB')` | none | Optional, 1:1 with JSON `color`; applies only to plain strings / uncolored Components. |
| `.display(String)` | `'chat'` | `'chat'` \| `'action_bar'` \| `'title'`. Set it explicitly when the verb's legacy default is the action bar (builder does not inherit verb defaults). |
| `.target(String)` | omit = subject | Optional player selector (no `distance` verb — use a `[distance=..]` selector). |
| `.send(player)` | — | Standalone delivery to the subject (resolves `target` from it). |

When a verb receives the builder, the rule stores the full spec (text + color + channel + target) and delivery goes through the Library `MessageSpec`. Tooltips / hidden names accept the builder for **text + color only** (`display` / `target` are ignored — they render, they do not send).

---

## Consumers & reload

- **Another Stages** fields: `message` (gui / dimension / claim), `break_message` / `interact_message` (block), `pickup_message` / `hidden_item_name` (item). Reload: `/reload`, `/another_stages reload`, `/iska_lib_stage reload`, `/kubejs reload server-scripts`.
- **Iskandert's Utilities**: `message` actions — schema unchanged; reload via `/iska_lib_dev reload` or `/reload`.
- **Library**: class `net.unfamily.iskalib.text.MessageSpec` (both MC 26.1.2 and 1.21.1).
