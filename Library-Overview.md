`runDiscord` is your entry point

```haskell
~> :i runDiscord 
runDiscord :: RunDiscordOpts -> IO ()

~> :i RunDiscordOpts 
data RunDiscordOpts = RunDiscordOpts
    { discordToken :: T.Text
    , discordOnStart :: DiscordHandle -> IO ()
    , discordOnEnd :: IO ()
    , discordOnEvent :: DiscordHandle -> Event -> IO ()
    , discordOnLog :: Text -> IO ()
    }

 ~> :i DiscordHandle 
data DiscordHandle = DiscordHandle 
    { --[[ Some internal data that you normally won't use ]]
    }

```