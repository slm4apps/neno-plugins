# Neno plugins

The registry of plugins for [Neno](https://github.com/slm4apps/neno), the language for backend servers that reads like English.

A plugin is Neno source: one folder of `.neno` files, its tests and a README. The model compiles it like any other Neno program, so the same source always gives the same bytes and anyone can rebuild a plugin and compare.

## Names

| Name | Who | Example |
|---|---|---|
| `neno/NAME` | official plugins from the Neno project | `neno/store`, `neno/json` |
| `OWNER/NAME` | anyone, under their own GitHub name | `amina/stripe` |

In a program:

```
use the neno/json plugin
use the amina/stripe plugin
```

## A plugin

The first line of the main file says what it is:

```
this is the plugin amina/stripe, version 3
it takes card payments with Stripe
its licence is MIT
use the neno/json plugin
```

More files of the same plugin start with `this is part of the plugin amina/stripe`. There is no separate manifest: the wordings, the system calls and the plugins it uses are read from the source.

## The index

`index/OWNER/NAME` is plain text, one line per version:

```
version 3  sha256 9f2c...  neno 0.2.3
```

Versions are never overwritten. The official default plugins are listed under `index/neno/`; they ship inside Neno.

## Publishing

`neno login` and then `neno publish` in the plugin's folder. Every version is checked before it is listed:

- its tests pass on Linux arm64, Linux x86-64 and the Mac;
- the model builds every line of it;
- it has a complete `this is the plugin` line, a README with an example and a licence;
- the version is new and the name belongs to the publisher;
- the sha256 is computed by the registry.

## Licence

The registry is Apache-2.0. Each plugin carries its own licence.
