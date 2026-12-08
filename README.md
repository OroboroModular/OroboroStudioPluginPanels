# Oroboro Studio plugin panels

Device panels for other makers' plugins, for Oroboro Studio's device chain, made with the
[Oroboro Studio Plugin Panel SDK](https://github.com/OroboroModular/OroboroStudioPluginPanelSDK)
and published in the [Community Library](https://www.oroboro.space/library). Each folder is one
library item:

| Folder | Panel | For |
|---|---|---|
| `zebra3/` | `Zebra3.oropanel` | Zebra3, its CLAP (`com.u-he.Zebra3`) |
| `serum2/` | `Serum 2.oropanel` | Serum 2, its VST3 (`56534558667350736572756D20320000`) |

In each folder:

- the `.oropanel` file: the panel (made with the
  [Plugin Panel SDK](https://github.com/OroboroModular/OroboroStudioPluginPanelSDK), format 2);
- `meta.json`: the item's `meta` for the library's `POST /items` (`kind: "panel"`, name, summary,
  description, tags, licence CC-BY-4.0);
- `picture.png`: the panel drawn in a card in Studio, the item's `picture`.

## The panels

Both are tight: four short rows. On top, filter 1 as a curve with the plugin's sound behind it,
envelope 1 and a level meter; under it the first oscillator(s), the filter's knobs and the output;
at the foot the synth's own macros (Zebra3's Controls A to D, Serum 2's Macros 1 to 4). Every
control is the card's own knob (automation, macros, MIDI learn), and the plugin's whole parameter
list stays in the card's menu.

- Parameters are named by their ids, read from the plugins themselves (Zebra3 3.0.2's CLAP, Serum 2
  2.1.4's VST3 on Windows): each panel's `meta.json` lists them.
- The filter curve is drawn as a low-pass, the filters' default type, whatever type is chosen: Studio
  reads at most 64 choices from a parameter, and these filters have 105 and 108 types.
- Only the ids that could be checked are named. Zebra3's VST3 and Audio Unit, and Serum 2's Audio Unit
  (and a CLAP, if it has one), weren't installed here: add their ids to `plugins` once read from an
  installation (a VST3's `moduleinfo.json` or Studio's plugin list; an Audio Unit's
  `type:subtype:manufacturer` from `auval -a`), after checking that the parameter ids are the same
  in that format.

## Published

In oroboro.space's Community Library since 2026-12-07, under the account jormungandr:

| Panel | Item | Page |
|---|---|---|
| Zebra3 | `5f6f01bf-045a-42df-bae0-0655724c360a` | https://www.oroboro.space/library/panel/88d3a1abd0b5 |
| Serum 2 | `969e75a8-7155-45f2-a104-21f5ba061ff4` | https://www.oroboro.space/library/panel/6d95216d514d |

A change to a panel goes out as the item's next version (`POST /items/{id}/versions`).

## Checking

```
oropanel check zebra3/Zebra3.oropanel "serum2/Serum 2.oropanel"
```

(`oropanel` is the [Plugin Panel SDK](https://github.com/OroboroModular/OroboroStudioPluginPanelSDK)'s tool: download
it from its [releases](https://github.com/OroboroModular/OroboroStudioPluginPanelSDK/releases).) To try one in
Studio: `oropanel install <file>` puts it in your panels folder; Settings > Extensions > Look
again reads it.

## Licence

The panels are CC BY 4.0 (Creative Commons Attribution 4.0 International): use, change and pass
them on, commercially too, crediting Oroboro. See [LICENSE](LICENSE) and the licence's legal
code, https://creativecommons.org/licenses/by/4.0/legalcode.

Zebra3 is a trademark of u-he, and Serum 2 of Xfer Records. These panels aren't affiliated with
or endorsed by u-he or Xfer Records.
