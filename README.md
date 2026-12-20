# Almide UI Hello

The app `almdui new` makes: a counter, built for the web, macOS, iOS,
Android, Windows and Linux from one Almide source with
[Almide UI](https://github.com/almide/almide-ui).

```sh
curl -fsSL https://raw.githubusercontent.com/almide/almide-ui/main/install.sh | sh
almdui dev            # http://localhost:8000, rebuilt and reloaded on save
almdui dev macos      # the desktop app, restarted on save (or linux / windows)
almdui run ios        # or android
almdui build android  # store packages: web macos ios android linux windows
almdui test           # tests/*.test on the web build and the native build
```

`almide-ui.toml` describes the app; CI builds every platform with the
framework's reusable workflow (`.github/workflows/app.yml`). The
[guide](https://github.com/almide/almide-ui/blob/main/docs/guide/README.md)
covers the rest.
