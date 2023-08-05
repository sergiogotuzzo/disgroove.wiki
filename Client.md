## Methods

#### getApplication()

Returns the [application](https://github.com/XenKys/disgroove/blob/main/src/structures/Application.ts) associated with the requesting bot user.

#### getChannel(channelId)

Get a channel by ID. Returns a [channel](https://github.com/XenKys/disgroove/blob/main/src/structures/Channel.ts). If the channel is a thread, a [thread member](https://github.com/XenKys/disgroove/blob/main/src/types/channel.ts#L388) object is included in the returned result.

#### createGuild(options)

Create a new guild. Returns a [guild](https://github.com/XenKys/disgroove/blob/main/src/structures/Guild.ts) on success. Fires a [Guild Create](https://discord.com/developers/docs/topics/gateway-events#guild-create) Gateway event.

#### getGuild(guildId, options?)

Returns the [guild](https://github.com/XenKys/disgroove/blob/main/src/structures/Guild.ts) for the given id. If `with_counts` is set to `true`, this endpoint will also return `approximate_member_count` and `approximate_presence_count` for the guild.

#### createGuildFromTemplate(code, options)

Create a new guild based on a template. Returns a [guild](https://github.com/XenKys/disgroove/blob/main/src/structures/Guild.ts) on success. Fires a [Guild Create](https://discord.com/developers/docs/topics/gateway-events#guild-create) Gateway event.

#### getInvite(code, options?)

Returns an [invite](https://github.com/XenKys/disgroove/blob/main/src/structures/Invite.ts) for the given code.

#### deleteInvite(code, reason?)

Delete an invite. Requires the `MANAGE_CHANNELS` permission on the channel this invite belongs to, or `MANAGE_GUILD` to remove any invite across the guild. Returns an [invite](https://github.com/XenKys/disgroove/blob/main/src/structures/Invite.ts) on success. Fires an [Invite Delete](https://discord.com/developers/docs/topics/gateway-events#invite-delete) Gateway event.

#### createStageInstance(options, reason?)

Creates a new Stage instance associated to a Stage channel. Returns that [Stage instance](https://github.com/XenKys/disgroove/blob/main/src/structures/StageInstance.ts). Fires a [Stage Instance Create](https://discord.com/developers/docs/topics/gateway-events#stage-instance-create) Gateway event.

Requires the user to be a moderator of the Stage channel.

#### getStageInstance(channelId)

Gets the stage instance associated with the Stage channel, if it exists.

#### listNitroStickerPacks()

Returns the list of sticker packs available to Nitro subscribers.

#### getUser(userId?)

Returns a [user](https://github.com/XenKys/disgroove/blob/main/src/structures/User.ts) for a given user ID.

#### getGuilds(options?)

Returns a list of [guild](https://github.com/XenKys/disgroove/blob/main/src/structures/Guild.ts) the current user is a member of. Requires the `guilds` OAuth2 scope.

#### listVoiceRegions()

Returns an array of [voice region](https://github.com/XenKys/disgroove/blob/main/src/types/voice.ts#L46) objects that can be used when setting a voice or stage channel's `rtc_region`.

#### updatePresence(options)

Update the presence of the client

#### getOAuth2Application()

Returns the bot's [application](https://github.com/XenKys/disgroove/blob/main/src/structures/Application.ts).

#### getOAuth2Authorization()

Returns info about the current authorization. Requires authentication with a bearer token.

#### connect()

Connects the client to the gateway

#### disconnect()

Clear the heartbeat interval