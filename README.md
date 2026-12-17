<p align="center">
  <img src="cacheforge-banner.svg" alt="CacheForge: Shared-map builder for Halo 3" width="960">
</p>

<p align="center">
  <strong><a href="https://github.com/whoismob/CacheForge/releases/download/v0.1.11/CacheForge.Setup.0.1.11.exe">Download for Windows · v0.1.11</a></strong>
  &nbsp;·&nbsp; <a href="https://github.com/whoismob/CacheForge/releases">Release notes &amp; checksums</a>
</p>

CacheForge helps Halo 3 modders build or repack multiplayer maps that share a `shared.map` cache for Project Reclaimer. It keeps your original files in place and shows which map or build step is running. The installer contains the utility only, not maps, audio banks, or game modes.

## Start here

**You’ll need:** Windows, Halo 3 in MCC, the Halo 3 Editing Kit (H3EK), Reclaimer Kit, and Python 3.12 or newer. CacheForge fills in the tool paths it detects. You can change them with **Browse**.

1. **Choose your source.** To repack already-built maps, select the original shared package under **Existing shared build**, then add two or more playable `.map` files from its `maps` folder. To build from source, add H3EK `.scenario` or Reclaimer Kit `.rkscenario` files instead.
2. **Pick an output folder.** Choose a separate folder with room for the build. Run **Check selection**, then **Build shared package**.
3. **Test before sharing.** Open the output folder after verification and try the maps in a private Reclaimer match. CacheForge does not upload anything to Steam Workshop.

**Just looking for a tag?** Use **Choose donor map & search**. It only reads the map and lists matching tag paths. It doesn’t import anything.

## Preview status

- The installer is **unsigned**. The release page includes a SHA-256 checksum so you can verify your download.
- Blood Gulch and Gephyrophobia passed Reclaimer Kit with zero errors or warnings. The repack preserved all 16 sound-bank files and indexes byte for byte.
- Unsupported cache layouts and conflicting sound banks stop the build rather than silently replacing files.

Found a bug? [Open an issue](https://github.com/whoismob/CacheForge/issues) with the map type, Kit version, and the relevant log lines. Remove personal paths before sharing logs.
