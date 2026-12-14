# Homebrew tap for Forge

[Forge](https://github.com/Membrsltd/forge) tests invention ideas against reality with real scientific tools, on your own machine.

```sh
brew install --cask membrsltd/forge/forge
```

To update: `brew upgrade --cask forge`. To remove: `brew uninstall --cask forge`.

Forge is not yet signed with an Apple Developer ID, so macOS will refuse the
first launch and say the app is damaged. It is not. Clear the quarantine flag
once:

```sh
xattr -dr com.apple.quarantine /Applications/Forge.app
```
