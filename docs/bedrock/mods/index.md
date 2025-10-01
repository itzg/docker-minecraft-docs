Also known as behavior or resource packs, in order to add mods into your server
you can follow these steps, tested with
[OPS (One Player Sleep)](https://foxynotail.com/addons/ops/),
[bedrocktweaks](https://bedrocktweaks.net/resource-packs/), and
[Raiyons Dynamic Light](https://www.curseforge.com/minecraft-bedrock/addons/raiyons-dynamic-light-addon).

## Step 1: Extract the Addon Files

1. **Download the addon** - Usually comes as `.mcaddon`, `.mcpack`, or `.zip`
   files
2. **Extract the addon** - Both `.mcaddon` and `.mcpack` are renamed `.zip`
   files, so you can extract them with any zip tool:

**Linux/macOS:**

```bash
mkdir -p /tmp/dynamic-light-addon
unzip "Dynamic_LightningV3.4.2_Resources_Packs.mcpack" -d /tmp/dynamic-light-addon/resource
unzip "Dynamic_LightningV3.4.2_Beharviors_Packs.mcpack" -d /tmp/dynamic-light-addon/behavior
ls /tmp/dynamic-light-addon/
```

**Windows:**

```cmd
# Extract to temporary folder, for example:
# C:\temp\addon-extracted\
```

3. **Examine the extracted structure** - You should see folders like:
   - `Raiyon'sDyBe` (Behavior Pack)
   - `Raiyon'sDyRE` (Resource Pack)
   - Or other directly named folders depending on the addon

**For Windows 10 Edition users:** Files are located at
`C:\Users\USER\AppData\Local\Packages\Microsoft.MinecraftUWP_*\LocalState\games\com.mojang`

## Step 2: Get Pack Information
> We will need these in Step 4

1. **Find the manifest files** in each pack folder:
   - `manifest.json` in both behavior and resource pack folders

2. **Extract UUID and version information:**

```bash
# Check behavior pack manifest
cat "/tmp/dynamic-light-addon/behavior/Raiyon'sDyBe/manifest.json" | jq '{name: .header.name, version: .header.version, uuid: .header.uuid}'

# Check resource pack manifest
cat "/tmp/dynamic-light-addon/resource/Raiyon'sDyRE/manifest.json" | jq '{name: .header.name, version: .header.version, uuid: .header.uuid}'
```

**Example output:**

```json
{
  "name": "Raiyon's Dynamic Lightning[§cV3.4.2§r] 1.21.90+",
  "version": [3, 4, 2],
  "uuid": "657087d5-3a90-4ea6-b7dc-10ae07e31ce5"
}
```

## Step 3: Copy Files to Server

Copy the extracted pack folders to your server's data volume:

**Using kubectl (Kubernetes):**

```bash
kubectl cp "/tmp/dynamic-light-addon/behavior/Raiyon'sDyBe" NAMESPACE/minecraft-pod-name:/data/behavior_packs/Raiyons-Dynamic-Lightning-Behavior
kubectl cp "/tmp/dynamic-light-addon/resource/Raiyon'sDyRE" NAMESPACE/minecraft-pod-name:/data/resource_packs/Raiyons-Dynamic-Lightning-Resource
```

**Direct volume access:**

```bash
cp -r "/tmp/dynamic-light-addon/behavior/Raiyon'sDyBe" /path/to/server/data/behavior_packs/Raiyons-Dynamic-Lightning-Behavior
cp -r "/tmp/dynamic-light-addon/resource/Raiyon'sDyRE" /path/to/server/data/resource_packs/Raiyons-Dynamic-Lightning-Resource
```

## Step 4: Update World Configuration
> Remember we grabbed these values in Step 2
1. **Update `worlds/level/world_behavior_packs.json`** (if the addon has a
   behavior pack):

```json
[
  {
    "pack_id": "657087d5-3a90-4ea6-b7dc-10ae07e31ce5",
    "version": [3, 4, 2]
  }
]
```

2. **Update `worlds/level/world_resource_packs.json`** (if the addon has a
   resource pack):

```json
[
  {
    "pack_id": "f94c7e73-0928-4acf-904f-70920c796729",
    "version": [3, 4, 2]
  }
]
```

**Important:**

- Use the exact UUID from each pack's `manifest.json`
- Version format is `[major, minor, patch]` as an array

## Step 5: Restart and Test

1. **Restart the server** - The addon will be loaded automatically
2. **Connect to the server** - You'll get a prompt asking if you want to
   "Download & Join" or just "Join"
3. **Choose "Download & Join"** if you want to see the resource pack changes
   (textures, models, etc.)

**Note:** This prompt is exclusive to resource packs as these alter how
Minecraft looks, while behavior packs alter how Minecraft functions and don't
need to be downloaded on the client side.

## Additional Configuration

**Force Resource Pack Downloads:** If you want to force the resource pack on all
clients, set this environment variable in your container configuration:

```yaml
TEXTUREPACK_REQUIRED: "true"
```

Alternatively, you can directly edit `server.properties`:
```
texturepack-required=true
```

**Managing Downloaded Packs:** Resource packs can be deleted from the client by
going to: Settings > Storage > Cached Data → Select the pack → Click the trash
can

## Troubleshooting

**Common Issues:**

- **Pack not loading:** Verify UUIDs match exactly between `manifest.json` and
  world config files
- **Version mismatches:** Ensure version arrays match exactly
  `[major, minor, patch]`
- **Server won't start:** Check server logs for addon-related errors
- **Missing files:** Ensure pack folders were copied to the correct directories

**Useful Commands:**

```bash
# Check if files were copied correctly
ls -la /data/behavior_packs/
ls -la /data/resource_packs/

# Verify world configuration files
cat /data/worlds/level/world_behavior_packs.json
cat /data/worlds/level/world_resource_packs.json

# Check server logs for addon loading
tail -f /data/server.log
```

For more information
[FoxyNoTail](https://www.youtube.com/watch?v=nWBM4UFm0rQ&t=1380s) did a video
explaining the same on a server running on Windows.

## More information

For more information about managing Bedrock Dedicated Servers in general,
[check out this Reddit post](https://old.reddit.com/user/ProfessorValko/comments/9f438p/bedrock_dedicated_server_tutorial/).
