For the list of changes between versions go to the [changelog.md](https://github.com/aquarial/discord-haskell/blob/master/changelog.md)

I initially forked this library from https://github.com/TiltMeSenpai/Discord.hs. I wanted to write a bot in Haskell, but I couldn't understand the example code. I wanted a simpler interface.

I changed the core abstractions of the library from Monad Transformers to `Chan`s and `MVar`s. The interface was simple to understand, but imperative and unwieldy. I'm moving the interface to a handler based abstraction.

