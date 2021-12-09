# FAQ
### How can I change the base stats on a player card?
Unfortunately at this time you cannot. The simplest option is to create a new player card with the proper stats, and have the bot delete the old one with the :x: reaction.

### Can I add my/someone else's homebrew/custom features/hacks to the bot?
Yes and no. It really depends on what you're trying to add. If it fits in the existing json files data structures you could fork the project and add them as a pull request. If not, or if there's a specific set of features you want feel free to add a GitHub issue detailing what you are trying to add and we can discuss it. In the future there are plans for more robust mods features, but like all things until someone needs the features it will remain low priority.

### How do I run the bot on my own machine?
1. Clone the git repo
2. Build using dotnet build or visual studio
3. Get a bot token from the discord developer site
4. Make a file in your bot's bin folder called token.json
5. Set the file's take like the following:
`{"DiscordToken":"PASTE_YOUR_TOKEN_HERE"}`

