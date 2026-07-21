# Natural Disasters Bedrock Add-On

A Minecraft Bedrock `.mcaddon` project that adds five disaster spawner blocks and a helper item:

- Tornado Spawner
- Volcano Spawner
- Radioactive Nuke Spawner
- Meteor Shower Spawner
- Moon Impact Spawner
- Disaster Wand

Each spawner block has a five-second per-block cooldown. Interact with a spawner to trigger its disaster. Use `/function give_spawners` after enabling the behavior pack to receive all spawners and the wand.

## Download the MCAddon

The ready-to-import add-on file is included in this workspace at:

```text
dist/NaturalDisasters.mcaddon
```

If your chat or coding client supports workspace download links, use this link:

[Download NaturalDisasters.mcaddon](sandbox:/workspace/Tovsik594/dist/NaturalDisasters.mcaddon)

If the link does not open, download or copy the file from `/workspace/Tovsik594/dist/NaturalDisasters.mcaddon`, then open it with Minecraft Bedrock to import the behavior pack and resource pack.

## Build

Run:

```bash
./build.sh
```

The packaged add-on is written to `dist/NaturalDisasters.mcaddon`.

## Gameplay notes

This add-on uses the Bedrock Script API, so enable Beta APIs/experiments if your Bedrock version requires them. The disasters are intentionally dramatic and destructive; test in a backup world.
diff --git a/README.md b/README.md
new file mode 100644
index 0000000000000000000000000000000000000000..2cc577a8a0a0847a248d8f217fc5d14b9f8b0beb
--- /dev/null
+++ b/README.md
@@ -0,0 +1,40 @@
+# Natural Disasters Bedrock Add-On
+
+A Minecraft Bedrock `.mcaddon` project that adds five disaster spawner blocks and a helper item:
+
+- Tornado Spawner
+- Volcano Spawner
+- Radioactive Nuke Spawner
+- Meteor Shower Spawner
+- Moon Impact Spawner
+- Disaster Wand
+
+Each spawner block has a five-second per-block cooldown. Interact with a spawner to trigger its disaster. Use `/function give_spawners` after enabling the behavior pack to receive all spawners and the wand.
+
+## Download the MCAddon
+
+The ready-to-import add-on file is included in this workspace at:
+
+```text
+dist/NaturalDisasters.mcaddon
+```
+
+If your chat or coding client supports workspace download links, use this link:
+
+[Download NaturalDisasters.mcaddon](sandbox:/workspace/Tovsik594/dist/NaturalDisasters.mcaddon)
+
+If the link does not open, download or copy the file from `/workspace/Tovsik594/dist/NaturalDisasters.mcaddon`, then open it with Minecraft Bedrock to import the behavior pack and resource pack.
+
+## Build
+
+Run:
+
+```bash
+./build.sh
+```
+
+The packaged add-on is written to `dist/NaturalDisasters.mcaddon`.
+
+## Gameplay notes
+
+This add-on uses the Bedrock Script API, so enable Beta APIs/experiments if your Bedrock version requires them. The disasters are intentionally dramatic and destructive; test in a backup world.
diff --git a/build.sh b/build.sh
new file mode 100755
index 0000000000000000000000000000000000000000..5c3068dbf663d85c558f4db7efbeeeb3b28af1d7
--- /dev/null
+++ b/build.sh
@@ -0,0 +1,6 @@
+#!/usr/bin/env bash
+set -euo pipefail
+rm -rf dist
+mkdir -p dist
+zip -qr dist/NaturalDisasters.mcaddon natural_disasters_bp natural_disasters_rp README.md
+printf 'Built dist/NaturalDisasters.mcaddon\n'
diff --git a/dist/NaturalDisasters.mcaddon b/dist/NaturalDisasters.mcaddon
new file mode 100644
index 0000000000000000000000000000000000000000..bd4f53a8dd5ed7b95850723d69b4e0191f482dc3
GIT binary patch
literal 12043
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

literal 0
HcmV?d00001

diff --git a/natural_disasters_bp/blocks/meteor_spawner.json b/natural_disasters_bp/blocks/meteor_spawner.json
new file mode 100644
index 0000000000000000000000000000000000000000..3878271487b89627aac9b23325571bbe7758ede3
--- /dev/null
+++ b/natural_disasters_bp/blocks/meteor_spawner.json
@@ -0,0 +1,29 @@
+{
+  "format_version": "1.21.0",
+  "minecraft:block": {
+    "description": {
+      "identifier": "nd:meteor_spawner",
+      "menu_category": {
+        "category": "items",
+        "group": "itemGroup.name.naturalDisasters"
+      }
+    },
+    "components": {
+      "minecraft:display_name": "Meteor Shower Spawner",
+      "minecraft:destructible_by_mining": {
+        "seconds_to_destroy": 1.5
+      },
+      "minecraft:friction": 0.6,
+      "minecraft:geometry": "minecraft:geometry.full_block",
+      "minecraft:material_instances": {
+        "*": {
+          "texture": "meteor_spawner",
+          "render_method": "opaque"
+        }
+      },
+      "minecraft:custom_components": [
+        "nd:disaster_spawner"
+      ]
+    }
+  }
+}
\ No newline at end of file
diff --git a/natural_disasters_bp/blocks/moon_spawner.json b/natural_disasters_bp/blocks/moon_spawner.json
new file mode 100644
index 0000000000000000000000000000000000000000..627a9766fb8772e9c1077f93460d2ed8f1fdd122
--- /dev/null
+++ b/natural_disasters_bp/blocks/moon_spawner.json
@@ -0,0 +1,29 @@
+{
+  "format_version": "1.21.0",
+  "minecraft:block": {
+    "description": {
+      "identifier": "nd:moon_spawner",
+      "menu_category": {
+        "category": "items",
+        "group": "itemGroup.name.naturalDisasters"
+      }
+    },
+    "components": {
+      "minecraft:display_name": "Moon Impact Spawner",
+      "minecraft:destructible_by_mining": {
+        "seconds_to_destroy": 1.5
+      },
+      "minecraft:friction": 0.6,
+      "minecraft:geometry": "minecraft:geometry.full_block",
+      "minecraft:material_instances": {
+        "*": {
+          "texture": "moon_spawner",
+          "render_method": "opaque"
+        }
+      },
+      "minecraft:custom_components": [
+        "nd:disaster_spawner"
+      ]
+    }
+  }
+}
\ No newline at end of file
diff --git a/natural_disasters_bp/blocks/radioactive_spawner.json b/natural_disasters_bp/blocks/radioactive_spawner.json
new file mode 100644
index 0000000000000000000000000000000000000000..1b9abbbd19974fad368f47f84ace2a8b97e75cb2
--- /dev/null
+++ b/natural_disasters_bp/blocks/radioactive_spawner.json
@@ -0,0 +1,29 @@
+{
+  "format_version": "1.21.0",
+  "minecraft:block": {
+    "description": {
+      "identifier": "nd:radioactive_spawner",
+      "menu_category": {
+        "category": "items",
+        "group": "itemGroup.name.naturalDisasters"
+      }
+    },
+    "components": {
+      "minecraft:display_name": "Radioactive Nuke Spawner",
+      "minecraft:destructible_by_mining": {
+        "seconds_to_destroy": 1.5
+      },
+      "minecraft:friction": 0.6,
+      "minecraft:geometry": "minecraft:geometry.full_block",
+      "minecraft:material_instances": {
+        "*": {
+          "texture": "radioactive_spawner",
+          "render_method": "opaque"
+        }
+      },
+      "minecraft:custom_components": [
+        "nd:disaster_spawner"
+      ]
+    }
+  }
+}
\ No newline at end of file
diff --git a/natural_disasters_bp/blocks/tornado_spawner.json b/natural_disasters_bp/blocks/tornado_spawner.json
new file mode 100644
index 0000000000000000000000000000000000000000..12c1eab0fdf2155acde9c70d9c8f850f3d87bbe5
--- /dev/null
+++ b/natural_disasters_bp/blocks/tornado_spawner.json
@@ -0,0 +1,29 @@
+{
+  "format_version": "1.21.0",
+  "minecraft:block": {
+    "description": {
+      "identifier": "nd:tornado_spawner",
+      "menu_category": {
+        "category": "items",
+        "group": "itemGroup.name.naturalDisasters"
+      }
+    },
+    "components": {
+      "minecraft:display_name": "Tornado Spawner",
+      "minecraft:destructible_by_mining": {
+        "seconds_to_destroy": 1.5
+      },
+      "minecraft:friction": 0.6,
+      "minecraft:geometry": "minecraft:geometry.full_block",
+      "minecraft:material_instances": {
+        "*": {
+          "texture": "tornado_spawner",
+          "render_method": "opaque"
+        }
+      },
+      "minecraft:custom_components": [
+        "nd:disaster_spawner"
+      ]
+    }
+  }
+}
\ No newline at end of file
diff --git a/natural_disasters_bp/blocks/volcano_spawner.json b/natural_disasters_bp/blocks/volcano_spawner.json
new file mode 100644
index 0000000000000000000000000000000000000000..f1efb5eabbbcd08133daea04731014c1ab5a319e
--- /dev/null
+++ b/natural_disasters_bp/blocks/volcano_spawner.json
@@ -0,0 +1,29 @@
+{
+  "format_version": "1.21.0",
+  "minecraft:block": {
+    "description": {
+      "identifier": "nd:volcano_spawner",
+      "menu_category": {
+        "category": "items",
+        "group": "itemGroup.name.naturalDisasters"
+      }
+    },
+    "components": {
+      "minecraft:display_name": "Volcano Spawner",
+      "minecraft:destructible_by_mining": {
+        "seconds_to_destroy": 1.5
+      },
+      "minecraft:friction": 0.6,
+      "minecraft:geometry": "minecraft:geometry.full_block",
+      "minecraft:material_instances": {
+        "*": {
+          "texture": "volcano_spawner",
+          "render_method": "opaque"
+        }
+      },
+      "minecraft:custom_components": [
+        "nd:disaster_spawner"
+      ]
+    }
+  }
+}
\ No newline at end of file
diff --git a/natural_disasters_bp/functions/give_spawners.mcfunction b/natural_disasters_bp/functions/give_spawners.mcfunction
new file mode 100644
index 0000000000000000000000000000000000000000..aa755e5ad9a5d69c1b3c3ce6016600bd012cf8e6
--- /dev/null
+++ b/natural_disasters_bp/functions/give_spawners.mcfunction
@@ -0,0 +1,6 @@
+give @s nd:tornado_spawner 1
+give @s nd:volcano_spawner 1
+give @s nd:radioactive_spawner 1
+give @s nd:meteor_spawner 1
+give @s nd:moon_spawner 1
+give @s nd:disaster_wand 1
diff --git a/natural_disasters_bp/items/disaster_wand.json b/natural_disasters_bp/items/disaster_wand.json
new file mode 100644
index 0000000000000000000000000000000000000000..e9d0c04dfb01d0249e42e7cbe61ad879c9420bda
--- /dev/null
+++ b/natural_disasters_bp/items/disaster_wand.json
@@ -0,0 +1,14 @@
+{
+  "format_version": "1.21.0",
+  "minecraft:item": {
+    "description": {
+      "identifier": "nd:disaster_wand",
+      "menu_category": { "category": "equipment", "group": "itemGroup.name.naturalDisasters" }
+    },
+    "components": {
+      "minecraft:display_name": { "value": "Disaster Wand" },
+      "minecraft:icon": "disaster_wand",
+      "minecraft:max_stack_size": 1
+    }
+  }
+}
diff --git a/natural_disasters_bp/manifest.json b/natural_disasters_bp/manifest.json
new file mode 100644
index 0000000000000000000000000000000000000000..fc4545b0420a116441bc622034a9a0f596ebc9e0
--- /dev/null
+++ b/natural_disasters_bp/manifest.json
@@ -0,0 +1,18 @@
+{
+  "format_version": 2,
+  "header": {
+    "name": "Natural Disasters Behavior Pack",
+    "description": "Spawn tornadoes, volcanoes, radioactive nukes, meteor showers, and moon impacts with 5-second cooldown spawner blocks.",
+    "uuid": "8d6ff7a0-5f27-4c29-b829-3ac5f1bc1111",
+    "version": [1, 0, 0],
+    "min_engine_version": [1, 21, 0]
+  },
+  "modules": [
+    { "type": "data", "uuid": "dd72023a-2f6c-4a7a-b3f9-02f95b4c1112", "version": [1, 0, 0] },
+    { "type": "script", "language": "javascript", "uuid": "25c2788f-1ae9-4b90-89ba-0a1ded521113", "entry": "scripts/main.js", "version": [1, 0, 0] }
+  ],
+  "dependencies": [
+    { "module_name": "@minecraft/server", "version": "1.14.0" },
+    { "uuid": "bf3a7f2e-9c51-481f-aabd-b74b27572222", "version": [1, 0, 0] }
+  ]
+}
diff --git a/natural_disasters_bp/scripts/main.js b/natural_disasters_bp/scripts/main.js
new file mode 100644
index 0000000000000000000000000000000000000000..194c5ea09bf557809511984575189f596768b79d
--- /dev/null
+++ b/natural_disasters_bp/scripts/main.js
@@ -0,0 +1,114 @@
+import { BlockPermutation, system, world } from "@minecraft/server";
+
+const COOLDOWN_TICKS = 100;
+const spawnerCooldowns = new Map();
+
+const disasterByBlock = {
+  "nd:tornado_spawner": spawnTornado,
+  "nd:volcano_spawner": spawnVolcano,
+  "nd:radioactive_spawner": spawnRadioactiveNuke,
+  "nd:meteor_spawner": spawnMeteorShower,
+  "nd:moon_spawner": spawnMoonImpact,
+};
+
+world.beforeEvents.worldInitialize.subscribe(({ blockComponentRegistry }) => {
+  blockComponentRegistry.registerCustomComponent("nd:disaster_spawner", {
+    onPlayerInteract(event) {
+      const block = event.block;
+      const player = event.player;
+      const spawn = disasterByBlock[block.typeId];
+      if (!spawn || !player) return;
+
+      const key = `${block.dimension.id}:${block.location.x},${block.location.y},${block.location.z}`;
+      const now = system.currentTick;
+      const readyTick = spawnerCooldowns.get(key) ?? 0;
+      if (now < readyTick) {
+        const seconds = Math.ceil((readyTick - now) / 20);
+        player.sendMessage(`§cSpawner cooling down: ${seconds}s`);
+        return;
+      }
+
+      spawnerCooldowns.set(key, now + COOLDOWN_TICKS);
+      spawn(block.dimension, center(block.location), player.name);
+    },
+  });
+});
+
+function center(location) {
+  return { x: location.x + 0.5, y: location.y + 1, z: location.z + 0.5 };
+}
+
+function announce(dimension, message) {
+  for (const player of world.getPlayers()) {
+    if (player.dimension.id === dimension.id) player.sendMessage(`§6[Natural Disasters] §r${message}`);
+  }
+}
+
+function safeSetBlock(dimension, location, typeId) {
+  const block = dimension.getBlock(location);
+  if (block) block.setPermutation(BlockPermutation.resolve(typeId));
+}
+
+function spawnTornado(dimension, origin, playerName) {
+  announce(dimension, `${playerName} spawned a tornado!`);
+  for (let tick = 0; tick < 220; tick += 5) {
+    system.runTimeout(() => {
+      const angle = tick * 0.33;
+      const drift = tick / 18;
+      const base = { x: origin.x + Math.cos(angle) * drift, y: origin.y, z: origin.z + Math.sin(angle) * drift };
+      dimension.spawnParticle("minecraft:large_explosion", base);
+      for (let y = 0; y < 16; y += 2) {
+        const radius = 1 + y * 0.16;
+        dimension.spawnParticle("minecraft:basic_smoke_particle", { x: base.x + Math.cos(angle + y) * radius, y: base.y + y, z: base.z + Math.sin(angle + y) * radius });
+      }
+      for (const entity of dimension.getEntities({ location: base, maxDistance: 8, excludeTypes: ["minecraft:player"] })) {
+        entity.applyKnockback(Math.cos(angle), Math.sin(angle), 1.8, 0.8);
+      }
+    }, tick);
+  }
+}
+
+function spawnVolcano(dimension, origin, playerName) {
+  announce(dimension, `${playerName} opened a volcano!`);
+  for (let x = -4; x <= 4; x++) for (let z = -4; z <= 4; z++) {
+    const distance = Math.abs(x) + Math.abs(z);
+    if (distance < 7) safeSetBlock(dimension, { x: Math.floor(origin.x + x), y: Math.floor(origin.y - 1 + Math.max(0, 4 - distance)), z: Math.floor(origin.z + z) }, distance < 2 ? "minecraft:lava" : "minecraft:basalt");
+  }
+  for (let tick = 0; tick < 160; tick += 10) {
+    system.runTimeout(() => {
+      const loc = { x: origin.x, y: origin.y + 5, z: origin.z };
+      dimension.spawnParticle("minecraft:lava_particle", loc);
+      dimension.spawnEntity("minecraft:fireball", loc).applyImpulse({ x: (Math.random() - 0.5) * 0.8, y: 1.1, z: (Math.random() - 0.5) * 0.8 });
+    }, tick);
+  }
+}
+
+function spawnRadioactiveNuke(dimension, origin, playerName) {
+  announce(dimension, `${playerName} launched a radioactive nuke in the distance!`);
+  const target = { x: origin.x + 48, y: origin.y + 20, z: origin.z + 48 };
+  dimension.spawnParticle("minecraft:huge_explosion_emitter", target);
+  system.runTimeout(() => {
+    dimension.createExplosion({ x: target.x, y: origin.y, z: target.z }, 14, { breaksBlocks: true, causesFire: true });
+    for (const entity of dimension.getEntities({ location: target, maxDistance: 36 })) entity.addEffect("poison", 20 * 30, { amplifier: 2 });
+  }, 80);
+}
+
+function spawnMeteorShower(dimension, origin, playerName) {
+  announce(dimension, `${playerName} called a meteor shower!`);
+  for (let i = 0; i < 18; i++) {
+    system.runTimeout(() => {
+      const loc = { x: origin.x + Math.random() * 48 - 24, y: origin.y + 28, z: origin.z + Math.random() * 48 - 24 };
+      dimension.spawnParticle("minecraft:campfire_smoke_particle", loc);
+      system.runTimeout(() => dimension.createExplosion({ x: loc.x, y: origin.y, z: loc.z }, 5, { breaksBlocks: true, causesFire: true }), 25);
+    }, i * 12);
+  }
+}
+
+function spawnMoonImpact(dimension, origin, playerName) {
+  announce(dimension, `${playerName} summoned a moon impact! Run!`);
+  for (let y = 42; y > 2; y -= 4) system.runTimeout(() => dimension.spawnParticle("minecraft:endrod", { x: origin.x, y: origin.y + y, z: origin.z }), (42 - y) * 2);
+  system.runTimeout(() => {
+    dimension.createExplosion(origin, 24, { breaksBlocks: true, causesFire: true });
+    dimension.spawnParticle("minecraft:huge_explosion_emitter", origin);
+  }, 220);
+}
diff --git a/natural_disasters_rp/manifest.json b/natural_disasters_rp/manifest.json
new file mode 100644
index 0000000000000000000000000000000000000000..787b8a97b42a9add4ad197bf449fecfc4f53a8fc
--- /dev/null
+++ b/natural_disasters_rp/manifest.json
@@ -0,0 +1,13 @@
+{
+  "format_version": 2,
+  "header": {
+    "name": "Natural Disasters Resource Pack",
+    "description": "Resources for the Natural Disasters mcaddon.",
+    "uuid": "bf3a7f2e-9c51-481f-aabd-b74b27572222",
+    "version": [1, 0, 0],
+    "min_engine_version": [1, 21, 0]
+  },
+  "modules": [
+    { "type": "resources", "uuid": "7e0c9f7e-dc8a-4b63-b9a1-6f897ce72223", "version": [1, 0, 0] }
+  ]
+}
diff --git a/natural_disasters_rp/texts/en_US.lang b/natural_disasters_rp/texts/en_US.lang
new file mode 100644
index 0000000000000000000000000000000000000000..1a919d853953a5d6c2598e79330ca2dd2a9aff3e
--- /dev/null
+++ b/natural_disasters_rp/texts/en_US.lang
@@ -0,0 +1,7 @@
+tile.nd:tornado_spawner.name=Tornado Spawner
+tile.nd:volcano_spawner.name=Volcano Spawner
+tile.nd:radioactive_spawner.name=Radioactive Nuke Spawner
+tile.nd:meteor_spawner.name=Meteor Shower Spawner
+tile.nd:moon_spawner.name=Moon Impact Spawner
+item.nd:disaster_wand.name=Disaster Wand
+itemGroup.name.naturalDisasters=Natural Disasters
diff --git a/natural_disasters_rp/textures/blocks/meteor_spawner.png b/natural_disasters_rp/textures/blocks/meteor_spawner.png
new file mode 100644
index 0000000000000000000000000000000000000000..1ee29f95226033131fd0b07ddf76cb9cad42c083
GIT binary patch
literal 82
zcmeAS@N?(olHy`uVBq!ia0vp^0wB!61|;P_|4#%`lAbP(Ar*6yIZUtr@aIgEFip79
f5Xjut&B$=WZnMD4U31ESiWody{an^LB{Ts5<DeDc

literal 0
HcmV?d00001

diff --git a/natural_disasters_rp/textures/blocks/moon_spawner.png b/natural_disasters_rp/textures/blocks/moon_spawner.png
new file mode 100644
index 0000000000000000000000000000000000000000..80a9588f2769b4f61dfa2bf0fb0c60faaf33a869
GIT binary patch
literal 83
zcmeAS@N?(olHy`uVBq!ia0vp^0wB!61|;P_|4#%`Ql2i3Ar*6yZ)|#csou-r@CwGo
gY&}v2F+2<m>$Y0zG0#Z21ysf0>FVdQ&MBb@02|O2PXGV_

literal 0
HcmV?d00001

diff --git a/natural_disasters_rp/textures/blocks/radioactive_spawner.png b/natural_disasters_rp/textures/blocks/radioactive_spawner.png
new file mode 100644
index 0000000000000000000000000000000000000000..50e390ed0060fb9889980b733eec1edeb19c4021
GIT binary patch
literal 82
zcmeAS@N?(olHy`uVBq!ia0vp^0wB!61|;P_|4#%`lAbP(Ar*6yIV=>v&lfslkab`M
f<6<@*ab^bFqo(q&56mkADq`?-^>bP0l+XkK&Nmd^

literal 0
HcmV?d00001

diff --git a/natural_disasters_rp/textures/blocks/tornado_spawner.png b/natural_disasters_rp/textures/blocks/tornado_spawner.png
new file mode 100644
index 0000000000000000000000000000000000000000..07deafd51dda26a2a50ec009387ac50967a7dc3d
GIT binary patch
literal 82
zcmeAS@N?(olHy`uVBq!ia0vp^0wB!61|;P_|4#%`lAbP(Ar*6yJGxH&_UBBKFip79
e5Xjut&B)*#rzn5)+hQl6A_h-aKbLh*2~7a*mldY~

literal 0
HcmV?d00001

diff --git a/natural_disasters_rp/textures/blocks/volcano_spawner.png b/natural_disasters_rp/textures/blocks/volcano_spawner.png
new file mode 100644
index 0000000000000000000000000000000000000000..4ee299f50072e30d6926aee759b67b1fc8bd215f
GIT binary patch
literal 82
zcmeAS@N?(olHy`uVBq!ia0vp^0wB!61|;P_|4#%`lAbP(Ar*6yBU1G~%@;ajkab`M
f<6<@*ab||X&MyMyOE%8}Dq`?-^>bP0l+XkK<K7i?

literal 0
HcmV?d00001

diff --git a/natural_disasters_rp/textures/item_texture.json b/natural_disasters_rp/textures/item_texture.json
new file mode 100644
index 0000000000000000000000000000000000000000..9a22a87b8e4bef565926663d3587734b205b2d02
--- /dev/null
+++ b/natural_disasters_rp/textures/item_texture.json
@@ -0,0 +1,7 @@
+{
+  "resource_pack_name": "natural_disasters",
+  "texture_name": "atlas.items",
+  "texture_data": {
+    "disaster_wand": { "textures": "textures/items/disaster_wand" }
+  }
+}
diff --git a/natural_disasters_rp/textures/items/disaster_wand.png b/natural_disasters_rp/textures/items/disaster_wand.png
new file mode 100644
index 0000000000000000000000000000000000000000..711166346e12efc1546a18a5bf1b62aa66d3f73c
GIT binary patch
literal 83
zcmeAS@N?(olHy`uVBq!ia0vp^0wB!61|;P_|4#%`Ql2i3Ar*6ycWim^zuwE>@CwGo
gY&}v2F+2<ml}8KoW->nZ1*&53boFyt=akR{03JyeU;qFB

literal 0
HcmV?d00001

diff --git a/natural_disasters_rp/textures/terrain_texture.json b/natural_disasters_rp/textures/terrain_texture.json
new file mode 100644
index 0000000000000000000000000000000000000000..1763272cde15a874f0074c36254aa142182459ca
--- /dev/null
+++ b/natural_disasters_rp/textures/terrain_texture.json
@@ -0,0 +1,11 @@
+{
+  "resource_pack_name": "natural_disasters",
+  "texture_name": "atlas.terrain",
+  "texture_data": {
+    "tornado_spawner": { "textures": "textures/blocks/tornado_spawner" },
+    "volcano_spawner": { "textures": "textures/blocks/volcano_spawner" },
+    "radioactive_spawner": { "textures": "textures/blocks/radioactive_spawner" },
+    "meteor_spawner": { "textures": "textures/blocks/meteor_spawner" },
+    "moon_spawner": { "textures": "textures/blocks/moon_spawner" }
+  }
+}

