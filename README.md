# BlueMap Standalone for AMP

Custom AMP Generic Module configuration for running BlueMap completely separately from the Minecraft game server.

## Target

- AMP Generic Module
- Linux
- BlueMap CLI 5.22 by default
- Java 25
- Built-in BlueMap web server on TCP 8100
- Intended for Minecraft Java worlds, including modded worlds
- No BlueMap mod/plugin required on the game server

## Files

AMP expects the template files at the repository root:

- `bluemap.kvp`
- `bluemapconfig.json`
- `bluemapports.json`
- `bluemapupdates.json`

`AMPMetadata.json` is included as an empty metadata file.

## Install the repository in AMP

1. Create a public GitHub repository.
2. Put all files from this folder in the repository root.
3. In ADS/AMP go to:
   `Configuration -> Instance Deployment -> Configuration Repositories`
4. Add:
   `YOUR_GITHUB_USER/YOUR_REPOSITORY:main`
5. Fetch/refresh the configuration repositories.
6. Create a new instance and select **BlueMap Standalone**.
7. Prefer running the instance in a container. The template requests:
   `cubecoders/ampbase:java-25`
8. Allocate a TCP port. Default is `8100`.
9. Update the instance. AMP downloads the BlueMap CLI release from GitHub.

## First start

Leave **Run Mode** set to:

`Initialize / generate configuration`

Start the instance once.

BlueMap should create:

- `config/core.conf`
- `config/webapp.conf`
- `config/webserver.conf`
- `config/maps/`
- `config/storages/`
- `config/packs/`

The process may then exit. That is expected for initialization.

## Required BlueMap configuration

Open `config/core.conf` in AMP's file manager.

Read the Mojang download/EULA notice and, if you agree, set:

```hocon
accept-download: true
```

For modded rendering keep:

```hocon
scan-for-mod-resources: true
```

BlueMap needs access to the mod JARs/resources that exist in the world you want to render. Put/copy the relevant server files into the BlueMap instance so BlueMap can discover them. For mods that dynamically generate models/resources, use a BlueMap pack under:

`config/packs/`

## World location

A simple layout is:

```text
bluemap/
├── bluemap-5.22-cli.jar
├── config/
├── data/
├── bluemap/
│   └── web/
├── world/
└── mods/
```

Upload or otherwise expose the Minecraft world under:

`world/`

Then configure maps in `config/maps/`.

Example Overworld map:

```hocon
world: "world"
dimension: "minecraft:overworld"
name: "Overworld"
storage: "file"
```

Example Nether map:

```hocon
world: "world"
dimension: "minecraft:the_nether"
name: "Nether"
storage: "file"
```

Example End map:

```hocon
world: "world"
dimension: "minecraft:the_end"
name: "The End"
storage: "file"
```

Do not create three copies of the same world merely for the vanilla dimensions. BlueMap can use the same world folder with different dimension identifiers.

## Webserver

The AMP port definition defaults to TCP 8100.

Ensure `config/webserver.conf` uses:

```hocon
enabled: true
port: 8100
```

If AMP maps external port 18100 to internal 8100 in a container, keep BlueMap itself on 8100.

## Normal run mode

After configuration, stop the instance and change:

**BlueMap -> Application -> Run Mode**

to:

`Render + Auto-update + Webserver`

AMP will then start:

```text
java ... -jar bluemap-5.22-cli.jar -r -u -w
```

`-r` starts rendering, `-u` keeps the map updated when the copied world changes, and `-w` runs BlueMap's webserver.

## Modded NeoForge 1.21.1 world

The standalone CLI does not need NeoForge itself to be running.

However, BlueMap should be given access to:

- the copied Minecraft world
- world datapacks
- mod JARs whose block models/textures are used
- relevant resource packs
- custom BlueMap compatibility packs if a mod generates resources dynamically

For a large modpack it is easiest to keep a `mods/` folder in the BlueMap instance mirroring the game server's mod JARs.

## Important: world synchronization

This template deliberately does not attempt to copy a world out of another AMP instance. AMP templates should not assume access to another instance's isolated filesystem.

You still need one of these:

1. A shared datastore/path visible to both instances.
2. A backup/snapshot workflow whose output the BlueMap instance can read.
3. An AMP/plugin-based transfer workflow.
4. Manual upload for testing.

Avoid having BlueMap render directly from files while Minecraft is actively writing region files unless your storage/snapshot method guarantees consistency.

## Updating BlueMap

The version is an AMP setting.

To update from e.g. 5.22 to a future 5.23:

1. Stop BlueMap.
2. Change **BlueMap Version** to `5.23`.
3. Run **Update Application**.
4. Start BlueMap.

The update stage asks GitHub for:
- repository: `BlueMap-Minecraft/BlueMap`
- tag: `v<VERSION>`
- asset: `bluemap-<VERSION>-cli.jar`

This avoids depending on scrape URLs.

## Java

BlueMap 5.22 requires Java 25.

The template requests the AMP image:

`cubecoders/ampbase:java-25`

If your instance is not containerized, the host must already expose Java 25 at `/usr/bin/java`.

## Recommended resources

Start with:

- 4-8 CPU cores available to the instance
- 8 GB max heap
- NVMe/SSD storage
- `render-thread-count` in BlueMap `core.conf` set to something conservative such as 2-4 initially

The render thread count is a BlueMap setting, not an AMP CPU-limit setting.

## Troubleshooting

### `UnsupportedClassVersionError`
The instance is not actually running Java 25. Check the AMP container image and Java runtime.

### Web page doesn't open
Check:
- AMP TCP port 8100 is allocated/published
- `config/webserver.conf` has `enabled: true`
- BlueMap is in a run mode containing `-w`

### No map appears
Check:
- the world exists in the BlueMap instance
- the `world:` path in the map config is correct
- the dimension ID is correct
- `accept-download: true`
- the console/debug log for resource/world errors

### Modded blocks are missing/wrong
Keep `scan-for-mod-resources: true`, provide the mod JARs/datapacks, and use `config/packs/` for manual compatibility resources when needed.
