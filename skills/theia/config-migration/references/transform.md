# The rules file (`<node>_v1_to_v2.json`)

One file covers one config message. The names `v1` and `v2` are always the same; what counts are the two digests.

```json
{
  "config_type": "CounterConfig",
  "from_digest": "cfg_aaa",
  "to_digest": "cfg_bbb",
  "rules": [
    {"op": "rename", "from": "label", "to": "tag"},
    {"op": "add", "field": "hysteresis", "default": 3},
    {"op": "remove", "field": "dead"},
    {"op": "set", "field": "step", "value": 10},
    {"op": "copy", "from": "a", "to": "b"},
    {"op": "transform", "path": "mode", "map": {"1": 2, "2": 5}, "default": 0},
    {"op": "custom", "fn": "fixup_counter"}
  ]
}
```

Rules run in order.

| `op` | Fields | Does |
|---|---|---|
| `rename` | `from`, `to` | same place, new name: the value stays |
| `add` | `field`, `default` | gives a new field its value |
| `remove` | `field` | clears a field |
| `set` | `field`, `value` | overwrites |
| `copy` | `from`, `to` | copies between two fields that both exist |
| `transform` | `path`, `map`, optional `default` | replaces a value by a table; a value not in the table stays, or takes `default` |
| `custom` | `fn` | calls a C function that you write |

A field may be written `x` or `$.x`. The preview also follows `$.a.b` into a nested message; the plugin does not. For a
nested field write a `custom` rule.

## What `gen-migration` guesses

It compares field by field, by position:

| Old and new at the same place | Draft |
|---|---|
| same name, same type | nothing: the value stays |
| other name | `rename`, with a note |
| same name, other type | `custom`, with a note |
| only in the new one (at the end) | `add`, with the default declared in the `.art`, else zero or empty |
| only in the old one (at the end) | `remove` |

So a field inserted in the middle looks like a row of renames. That is the sign that the new field is in the wrong
place: move it to the end of the message.

The notes stand in the key `_review`. `theia release-swp --migrate` refuses a file that still has one. A draft that
exists is left alone; the managed block in `BUILD.bazel` is merged, so entries of an earlier change stay.

## A rule of your own

For `{"op": "custom", "fn": "fixup_counter"}`, `gen-transform` writes a second file `<node>_v1_to_v2_custom.cc` **once**,
with an empty function that gets the old and the new C structure. Fill it. Then name the file in `BUILD.bazel`:

```python
migration_plugin(name = "counter", src = "counter_v1_to_v2.cc", custom = "counter_v1_to_v2_custom.cc")
```

`gen-migration` writes the entry without `custom`. Move the entry out of the managed block when you change it.

Both structures have the type of the **new** version; the old bytes were read into it by field number. A field whose
type changed may therefore arrive empty. When the old bytes are needed, write the whole plugin against
`services/per/impl/migration_plugin_api.h`, as `services/per/migrations/example/v1_to_v2.cc` does.

## Preview and plugin are two programs

`tools/migrate/migrate.py` works on JSON, the plugin on the C structure. They must give the same result. Known
differences:

| Case | Preview | Plugin |
|---|---|---|
| `custom` | stops with "unknown rule op" | calls your function |
| `add` on a field that has a value | leaves it | overwrites it |
| `transform` on a text field | works | the generated comparison is made for numbers; use `custom` |
| nested field | works | not supported |

To add a rule kind, change `apply_rule` in `tools/migrate/migrate.py` **and** `_emit_rules` in
`artheia/artheia/generators/transform_codegen.py` in the same change.

## Not possible

One value per node, one in and one out. `moveKey`, `split`, `merge` and `fanout` are refused, and so is any
`cardinality` other than `1:1`.
