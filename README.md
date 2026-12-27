# Scoop bucket for Kyn

[Kyn](https://github.com/dills122/kyn) checks whether related files change together in a Git repository.

With [Scoop](https://scoop.sh/) installed on Windows, run these commands in PowerShell.

```powershell
scoop bucket add dills122 https://github.com/dills122/scoop-bucket
scoop install dills122/kyn
kyn --help
```

To update an existing installation, run `scoop update` followed by `scoop update kyn`. See [kyn.json](kyn.json) for the packaged version and download checksums.
