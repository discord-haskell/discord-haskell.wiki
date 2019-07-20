### Major functions

```haskell
~> :info runDiscord 
runDiscord :: RunDiscordOpts -> IO ()

~> :info RunDiscordOpts 
data RunDiscordOpts = RunDiscordOpts
    { discordToken :: T.Text
    , discordOnStart :: DiscordHandle -> IO ()
    , discordOnEnd :: IO ()
    , discordOnEvent :: DiscordHandle -> Event -> IO ()
    , discordOnLog :: Text -> IO ()
    }

 ~> :info DiscordHandle 
data DiscordHandle = DiscordHandle 
    { --[[ Some internal data that you normally won't use ]]
    }

```

### Emoji

To get the format to use for Emoji, type `\:emoji:` into
a discord chat. You should copy-paste that into the request. This
can be a bit finicky. 

For example `:thumbsup::skin-tone-3:` is `"👍\127997"`. 
A custom emoji will look like `<name:id_number>` or `name:id_number`.

See [examples/rest.hs](https://github.com/aquarial/discord-haskell/blob/master/examples/rest.hs)
 for a `CreateReaction` request in use.