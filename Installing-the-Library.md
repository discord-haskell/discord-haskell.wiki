### Disclaimer

I haven't tested any of these, so please let me know in an issue if they're misleading or don't work.

Also open an issue if the dependencies are too strictly bound and you think I should loosen them.

### Cabal - Hackage

discord-haskell is on hosted on hackage at https://hackage.haskell.org/package/discord-haskell

Use the latest version in your cabal file:

```cabal
cabal-version:       2.0
name:                dostuff2

library
  hs-source-dirs:      src
  default-language:    Haskell2010
  -- extensions:  
  build-depends:
                       base >=4 && <5
                     , discord-haskell == <latest version>

```


### Stack - Hackage

In `stack.yaml`
```yaml
resolver: lts-13.29

extra-deps:
- discord-haskell-1.0.0
- emoji-0.1.0.2
```

In `project.cabal`

```cabal
cabal-version:       2.0
name:                haskell-bot
version:             0.0.1

executable haskell-bot
  main-is:             src/Main.hs
  default-language:    Haskell2010
  ghc-options:         -threaded
  build-depends:       base
                     , text
                     , discord-haskell
```

### Stack - GitHub

In `stack.yaml`
```yaml
resolver: lts-12.10
extra-deps:
- git: git@github.com:aquarial/discord-haskell.git
  commit: <most recent commit>
  extra-dep: true
```

In `project.cabal`

```cabal
cabal-version:       2.0
name:                dostuff2

library
  hs-source-dirs:      src
  default-language:    Haskell2010
  build-depends:
                       base >=4 && <5
                     , discord-haskell
```
