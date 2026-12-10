# KFC Diagram (desktop)

The desktop app for [KFC Diagram](https://github.com/kainatquaderee/kfc-diagram), my rebranded fork of draw.io. Same editor, in an Electron window, with `.kfc` as its own file type.

KFC = Kreative Flow Charts.

## Download

Grab the AppImage from the [releases page](https://github.com/kainatquaderee/kfc-diagram-desktop/releases). Make it executable and run it:

```sh
chmod +x KFC-Diagram-x86_64-*.AppImage
./KFC-Diagram-x86_64-*.AppImage
```

## Build it yourself

You need Node.js 22.12 or later (I build with Node 24) and npm. The editor is a git submodule, so clone recursively:

```sh
git clone --recursive https://github.com/kainatquaderee/kfc-diagram-desktop.git
cd kfc-diagram-desktop
npm install
npm start
```

To build the Linux packages:

```sh
npx electron-builder --config electron-builder-linux-mac.json --linux AppImage deb --x64 --publish never
```

Output lands in `dist/`.

## Releasing

Releases are built by a GitHub Action, not by hand. In the **Actions** tab pick
**Release AppImage**, click **Run workflow**, and type the version you want
(for example `32.8.4`) — that version is written into the build, so the
AppImage is named `KFC-Diagram-x86_64-32.8.4.AppImage` and reports it in Help >
About. The run creates the tag `v32.8.4` and uploads the AppImage plus its
`.sha256` file to a new release. It refuses to run if that version already
exists, so bump the number for every build.

## Notes

- Files are `.kfc` — plain XML, the same format as draw.io XML, so old files still open.
- The editor submodule is my fork, [kfc-diagram](https://github.com/kainatquaderee/kfc-diagram), not upstream.
- Only the Linux desktop app is built here. The Windows and macOS installers from upstream are left out.
- The app doesn't self-update. When a new release is out, download it and swap the AppImage.

## Credits

Built on [jgraph/drawio-desktop](https://github.com/jgraph/drawio-desktop) and [jgraph/drawio](https://github.com/jgraph/drawio), GPL v3 and Apache 2.0.
