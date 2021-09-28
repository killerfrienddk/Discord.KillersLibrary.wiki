# Discord.KillersLibrary

[![NuGet](https://buildstats.info/nuget/Discord.KillersLibrary.Labs)](https://www.nuget.org/packages/Discord.KillersLibrary.Labs)
[![Discord](https://discord.com/api/guilds/890629777818542092/widget.png)](https://discord.gg/2rFB54xQs7)


This is an addon for the Discord API Wrapper [Discord.Net-Labs](https://github.com/discord-net-labs/Discord.Net-Labs).

## Installation
Make sure to use the preview version of this package if you are planning to use the preview of Discord.Net.Labs.

## Features
 - [Creating dynamic embed pages](https://github.com/killerfrienddk/Discord.KillersLibrary.Labs/wiki/Embed-Pages).
 - [Creating dynamic multi buttons](https://github.com/killerfrienddk/Discord.KillersLibrary.Labs/wiki/Multi-Buttons).
 - [Multi buttons select](https://github.com/killerfrienddk/Discord.KillersLibrary.Labs/wiki/Multi-Buttons-Select).
 - [Removing all multi buttons messages and the select message.](https://github.com/killerfrienddk/Discord.KillersLibrary.Labs/wiki/Multi-Buttons-Select#example-removing-all-multi-buttons-messages-and-the-select-message).
 - [There is some Methods that will return either a DiscordID From either slash or normal commands](https://github.com/killerfrienddk/Discord.KillersLibrary.Labs/blob/main/Killer/Services/CommonService.cs).
 - [Same thing for GuildID](https://github.com/killerfrienddk/Discord.KillersLibrary.Labs/blob/main/Killer/Services/CommonService.cs).
 - [It does also contain FileUpload and SendMessages that both work with the slash and normal commands](https://github.com/killerfrienddk/Discord.KillersLibrary.Labs/blob/main/Killer/Services/CommonService.cs).
 - [Discord.net Preconditions](https://github.com/killerfrienddk/Discord.KillersLibrary.Labs/blob/main/Killer/Utilities/Preconditions.cs).
 - [Markdown Utilities](https://github.com/killerfrienddk/Discord.KillersLibrary.Labs/blob/main/Killer/Utilities/MarkdownUtilities.cs).
 - [String Utilities](https://github.com/killerfrienddk/Discord.KillersLibrary.Labs/blob/main/Killer/Utilities/StringUtilities.cs).
 - More is to be added in the future.
   
## Usage
To properly use the features this addon provides you need to add the `EmbedPagesService` or `MultiButtonsService` to your service provider depending on which part you want.

```cs
var provider = new ServiceCollection()
    .AddSingleton<EmbedPagesService>() // For embedding pages.
    .AddSingleton<MultiButtonsService>(); // For multi buttons.
    ....
```
### Dependency Injection in commands.
```cs
public EmbedPagesService EmbedPagesService { get; set; }
public MultiButtonsService MultiButtonsService { get; set; }
```

### Dependency Injection using ctor.
```cs
private readonly EmbedPagesService _embedPagesService;
private readonly MultiButtonsService _multiButtonsService;

public CTOR(EmbedPagesService embedPagesService, MultiButtonsService multiButtonsService) {
    _embedPagesService = embedPagesService;
    _multiButtonsService = multiButtonsService;
}
```