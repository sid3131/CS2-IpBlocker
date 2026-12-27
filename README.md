# IPBlocker

A [CounterStrikeSharp](https://github.com/roflmuffin/CounterStrikeSharp) plugin that stops players
posting IPv4 addresses in CS2 chat. Addresses on your allowlist can still be posted.

It is a fixed version of [PhantomYopta/cs2_IPBlocker](https://github.com/PhantomYopta/cs2_IPBlocker).
The original pattern also matched ordinary numbers with four or more digits. This one only matches
dotted IPv4 addresses.

## Install

1. Install CounterStrikeSharp on your server.
2. Download `IPBlocker.zip` from [Releases](../../releases/latest).
3. Extract it into `game/csgo/addons/counterstrikesharp/plugins/IPBlocker/`, so that `IPBlocker.dll`
   is directly inside that folder.
4. Restart the server.

The release is built for .NET 7. If it does not load on your version of CounterStrikeSharp, see
[Build](#build).

## Allowlist

The first time it loads, the plugin creates `allowedIPs.json` next to the DLL:

```json
{
  "AllowedIPs": [
    "1.1.1.1",
    "192.168.1.1"
  ]
}
```

Replace the two examples with the addresses players may post, such as your own servers. Leave out
the port: `203.0.113.10` also covers `203.0.113.10:27015`. The file is only read when the plugin
loads, so reload the plugin or restart the server after editing it.

## What gets blocked

The plugin checks `say` and `say_team`. A blocked message is not sent, and the player sees:

```
[IPBlocker]: IP Posting is not allowed, <name>!
```

Limitations:

- Only the first address-like match in a message is checked. If it is on the allowlist, or is not a
  valid address (`999.1.1.1`), the whole message goes through, including any address after it.
- Anything written as four dotted numbers from 0 to 255 counts as an address, including a version
  number like `1.2.3.4`.
- IPv6 addresses and domain names are not blocked.

## Build

`IPBlocker.csproj` looks for `CounterStrikeSharp.API.dll` three folders above the project. Put a copy
there, or change `HintPath` to point to yours, then run:

```
dotnet build IPBlocker.csproj
```

The project targets `net7.0`. If your CounterStrikeSharp version uses a newer .NET (for example
.NET 8), set `TargetFramework` to match (`net8.0`) and build against the `CounterStrikeSharp.API.dll`
from your server.

## Credits

- [PhantomYopta](https://github.com/PhantomYopta/cs2_IPBlocker) for the original plugin
- Tian for the chat print helper

## License

The changes in this version are under the [MIT license](LICENSE). The original repository does not
include a license.
