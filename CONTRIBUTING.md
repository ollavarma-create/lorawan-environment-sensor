# Contributing

Use a feature branch and a pull request targeting `main`. Keep hardware changes, dependency upgrades and payload changes separate. Run `pio run` and `node test/decoder.test.cjs` before submitting. Both CI jobs must pass. Never commit device keys or Wi-Fi credentials. Use the ignored `src/secrets.local.h` file.

Document changes to payload formats and preserve compatibility or version them explicitly. Hardware behavior, power consumption, radio coverage and session persistence require physical testing; a successful build is not hardware validation. Do not publish production binaries containing device secrets.

The pinned PlatformIO platform and RadioLib versions are the current build baseline. Update them only in a dedicated, tested PR.
