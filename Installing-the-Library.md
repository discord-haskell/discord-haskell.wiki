## Status

These will likely use outdated versions, but I'll try to keep them working. If they don't, feel free to edit these pages!
Please open an issue if the dependencies are too strictly bound and you think I should loosen them.

discord-haskell is on hosted on hackage at https://hackage.haskell.org/package/discord-haskell, 
but not on stackage because the library needs to evolve with the discord API. Just because an old stackage version would compile doesn't mean it would work with the server. Long term support is not the intended use-case for discord-haskell.

Choose your style of installing.

## Stack - Hackage

In `stack.yaml`
```yaml
resolver: lts-16.20

extra-deps:
- discord-haskell-1.2.0   
      # check hackage to get the most recent available version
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

## Stack - GitHub

In `stack.yaml`
```yaml
resolver: lts-16.20

extra-deps:
- git: git@github.com:aquarial/discord-haskell.git
  commit: 91bea0b8ca286b11dec726d353cc2de3f4f64111  
   #  use the most recent available commit hash: 
   #  https://github.com/aquarial/discord-haskell/commits/master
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


## Cabal - Hackage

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
                     , discord-haskell == 1.8.0   
         --  check hackage for most recent available version: 
         --   https://hackage.haskell.org/package/discord-haskell
```


