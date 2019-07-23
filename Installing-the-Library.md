### Status

These should work. If they don't, open an issue.
Also open an issue if the dependencies are too strictly bound and you think I should loosen them.

discord-haskell is on hosted on hackage at https://hackage.haskell.org/package/discord-haskell, 
but not on stackage

Choose your style of installing.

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
build-type:          Simple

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
resolver: lts-13.29

extra-deps:
- git: git@github.com:aquarial/discord-haskell.git
  commit: 0eb8aee42dd426a125e68e12eb8876da1e19f7d8
- emoji-0.1.0.2
```

In `project.cabal`

```cabal
cabal-version:       2.0
name:                haskell-bot
version:             0.0.1
build-type:          Simple

executable haskell-bot
  main-is:             src/Main.hs
  default-language:    Haskell2010
  ghc-options:         -threaded
  build-depends:       base
                     , text
                     , discord-haskell
```


### Cabal - Hackage

Use the latest version in your cabal file:

```cabal
cabal-version:       2.0
name:                haskell-bot
version:             0.0.1
build-type:          Simple

executable haskell-bot
  main-is:             src/Main.hs
  default-language:    Haskell2010
  ghc-options:         -threaded
  build-depends:       base
                     , text
                     , discord-haskell == 1.0.0
```


