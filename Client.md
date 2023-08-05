# Client

The bot instance

## Methods

#### getApplication()

Returns the [application](https://github.com/XenKys/disgroove/blob/main/src/structures/Application.ts) associated with the requesting bot user.

#### getChannel(channelId)

Get a channel by ID. Returns a [channel](https://github.com/XenKys/disgroove/blob/main/src/structures/Channel.ts). If the channel is a thread, a [thread member](https://github.com/XenKys/disgroove/blob/main/src/types/channel.ts#L388) object is included in the returned result.

#### createGuild(options)

Create a new guild. Returns a [guild](https://github.com/XenKys/disgroove/blob/main/src/structures/Guild.ts) on success. Fires a [Guild Create](https://discord.com/developers/docs/topics/gateway-events#guild-create) Gateway event.

#### getGuild(guildId, options)

Returns the [guild](https://github.com/XenKys/disgroove/blob/main/src/structures/Guild.ts) for the given id. If `with_counts` is set to `true`, this endpoint will also return `approximate_member_count` and `approximate_presence_count` for the guild.

#### createGuildFromTemplate(code, options)

Create a new guild based on a template. Returns a [guild](https://github.com/XenKys/disgroove/blob/main/src/structures/Guild.ts) on success. Fires a [Guild Create](https://discord.com/developers/docs/topics/gateway-events#guild-create) Gateway event.

