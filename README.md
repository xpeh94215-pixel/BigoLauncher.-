# BigoLauncher v0.2.0

Open-source Flutter starter for Windows and Android.

## Implemented in v0.2
- Persistent local profile name.
- Persistent list of local modpack/instance profiles.
- Creates an instance folder with `mods/`, `resourcepacks/`, `saves/` and `bigo-instance.json`.
- PNG skin picker with strict 64×64 validation.
- Copies the selected skin into application support storage and remembers it across launches.
- Skin image preview in the dashboard and store.

## Important status
This is still a launcher foundation, **not yet a Minecraft game launcher**:
- No Java runtime or Minecraft assets/libraries are downloaded.
- The instance manifest records the requested Minecraft version and loader, but does not install Vanilla/Fabric/Forge/NeoForge.
- Google sign-in is not active. Add OAuth client IDs, configure Android SHA fingerprints and implement secure token verification on a backend before enabling it.
- A true rotatable 3D skin model is not yet included; the current version previews the uploaded texture as a 2D image.
- Mod and server catalogs are demonstration UI only. No third-party downloads or server pings are performed.

## Requirements
- Flutter stable 3.24+
- Android Studio + Android SDK for Android
- Visual Studio 2022 with Desktop development with C++ for Windows

## Bootstrap platform projects
Run in the project root:

```bash
flutter create --platforms=windows,android --project-name bigo_launcher .
flutter pub get
flutter run -d windows
```

For Android, connect a device or start an emulator:

```bash
flutter devices
flutter run -d <device-id>
```

## Release builds

```bash
flutter build windows --release
flutter build apk --release
```

## Next engineering milestones
1. Add a real 3D skin viewer and skin editor.
2. Implement Microsoft/Xbox authentication for licensed Java accounts (Google is only for BigoLauncher identity).
3. Implement Mojang version manifest, asset/library downloads, Java runtime provisioning and launch process.
4. Add Fabric/Forge/NeoForge installers and dependency-aware mod downloads.
5. Add Bedrock support as a separate platform integration; Bedrock add-ons are not Java mods.
6. Build a backend for account linking, mod catalog metadata, uploads, moderation and server discovery.

## Security
Do not store Microsoft passwords. Use Microsoft's supported OAuth flow and secure token storage. Validate downloaded mod metadata, source, license, dependencies and checksums.
