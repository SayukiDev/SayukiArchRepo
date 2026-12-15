# SayukiArchRepo

[ArchBuilder](https://github.com/SayukiDev/ArchBuilder) で自分用のパッケージを GitHub のリリースから集め、pacman のリポジトリーとして GitHub Pages に公開しています。
6 時間ごとと、`sources.json` を変えて push したときに確認し、取得元のリリースが前回から変わっていればビルドして公開します。

## 使い方

`/etc/pacman.conf` に追加します。

```ini
[sayuki]
SigLevel = Optional TrustAll
Server = https://sayukidev.github.io/SayukiArchRepo/$arch
```

## パッケージ

| パッケージ | 取得元 |
|---|---|
| vrcfacetrackinggo | [SayukiDev/VRCFaceTrackingGO](https://github.com/SayukiDev/VRCFaceTrackingGO) |
| ovr-utils | [SayukiDev/OVR-Utils](https://github.com/SayukiDev/OVR-Utils) (x86_64 のみ) |
| wayvr-lite-md3-git | [SayukiDev/WayvrLiteMd3](https://github.com/SayukiDev/WayvrLiteMd3) (x86_64 のみ) |
| bsmanager | [SayukiDev/BSManager](https://github.com/SayukiDev/BSManager) (x86_64 のみ) |
| ovr-booter | [SayukiDev/OVR-Booter](https://github.com/SayukiDev/OVR-Booter) (x86_64 のみ) |
| dfr-manager | [SayukiDev/vrchat-dfr-linux](https://github.com/SayukiDev/vrchat-dfr-linux) (x86_64 のみ) |
| protonplus | [Vysp3r/ProtonPlus](https://github.com/Vysp3r/ProtonPlus) |

追加するときは `sources.json` の `sources` に足します。
