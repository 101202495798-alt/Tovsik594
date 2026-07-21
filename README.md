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

