# scoop-bucket

A personal [Scoop](https://scoop.sh) bucket.

```powershell
scoop bucket add fantom https://github.com/FantomTchi7/scoop-bucket
```

## Apps

| App | Description |
| --- | --- |
| [`nu-fishlike`](bucket/nu-fishlike.json) | [Nushell](https://www.nushell.sh) with fish-style completion insertion. See [FISHLIKE.md](https://github.com/FantomTchi7/nushell/blob/fishlike/FISHLIKE.md). |

### nu-fishlike

It provides the same `nu` command as the official `main/nu`, so install one or the other:

```powershell
scoop uninstall nu
scoop install fantom/nu-fishlike
```

Then turn the feature on in `config.nu`:

```nu
if 'insert' in ($env.config.completions | columns) {
    $env.config.completions.insert = true
}
```

## Updating a manifest

Releases come from [FantomTchi7/nushell](https://github.com/FantomTchi7/nushell/releases).
After a new release, update the manifest with Scoop's own tooling:

```powershell
& "$(scoop prefix scoop)\bin\checkver.ps1" -Dir bucket -App nu-fishlike -Update
```
