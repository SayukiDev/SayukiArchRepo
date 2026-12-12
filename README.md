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

追加するときは `sources.json` の `sources` に足します。
