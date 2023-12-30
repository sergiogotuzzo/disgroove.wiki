#### getApplication()
Returns the [application](https://discord.com/developers/docs/resources/application#application-object) object associated with the requesting bot user.

#### getChannel(channelId)
Get a [channel](https://discord.com/developers/docs/resources/channel#channel-object) by ID. Returns a channel object. If the channel is a thread, a [thread member](https://discord.com/developers/docs/resources/channel#thread-member-object) object is included in the returned result.

#### createGuild(options)
Create a new [guild](https://discord.com/developers/docs/resources/guild#guild-object). Returns a guild object on success. Fires a [Guild Create](https://discord.com/developers/docs/topics/gateway-events#guild-create) Gateway event.

#### getGuild(guildId, options)
Returns the [guild](https://discord.com/developers/docs/resources/guild#guild-object) object for the given id. If with_counts is set to true, this endpoint will also return approximate_member_count and approximate_presence_count for the guild.

#### createGuildFromTemplate(code, options)
Create a new [guild](https://discord.com/developers/docs/resources/guild#guild-object) based on a template. Returns a guild object on success. Fires a [Guild Create](https://discord.com/developers/docs/topics/gateway-events#guild-create) Gateway event.

#### getInvite(code, options)
Returns an [invite](https://discord.com/developers/docs/resources/invite#invite-object) object for the given code.

#### deleteInvite(code, reason)
Delete an invite. Requires the MANAGE_CHANNELS permission on the channel this invite belongs to, or MANAGE_GUILD to remove any [invite](https://discord.com/developers/docs/resources/invite#invite-object) across the guild. Returns an invite object on success. Fires an [Invite Delete](https://discord.com/developers/docs/topics/gateway-events#invite-delete) Gateway event.

#### createStageInstance(options, reason)
Creates a new Stage instance associated to a Stage channel. Returns that [Stage instance](https://discord.com/developers/docs/resources/stage-instance#stage-instance-object-stage-instance-structure). Fires a [Stage Instance Create](https://discord.com/developers/docs/topics/gateway-events#stage-instance-create) Gateway event.

Requires the user to be a moderator of the Stage channel.

#### getStageInstance(channelId)
Gets the stage instance associated with the Stage channel, if it exists.

#### getNitroStickerPacks()
Returns a list of available sticker packs.

#### getUser(userId)
Returns a [user](https://discord.com/developers/docs/resources/user#user-object) object for a given user ID.

#### getGuilds(options)
Returns a list of partial [guild](https://discord.com/developers/docs/resources/guild#guild-object) objects the current user is a member of. For OAuth2, requires the guilds scope.

#### getVoiceRegions()
Returns an array of [voice region](https://discord.com/developers/docs/resources/voice#voice-region-object) objects that can be used when setting a voice or stage channel's [rtc_region](https://discord.com/developers/docs/resources/channel#channel-object-channel-structure).

#### getGateway()
Returns an object with a valid WSS URL which the app can use when [Connecting](https://discord.com/developers/docs/topics/gateway#connecting) to the Gateway. Apps should cache this value and only call this endpoint to retrieve a new URL when they are unable to properly establish a connection using the cached one.

#### getGatewayBot()
Returns an object based on the information in [Get Gateway](https://discord.com/developers/docs/topics/gateway#get-gateway), plus additional metadata that can help during the operation of large or [sharded](https://discord.com/developers/docs/topics/gateway#sharding) bots. Unlike the [Get Gateway](https://discord.com/developers/docs/topics/gateway#get-gateway), this route should not be cached for extended periods of time as the value is not guaranteed to be the same per-call, and changes as the bot joins/leaves guilds.

#### updatePresence(options)
Sent by the client to indicate a presence or status update.

#### getOAuth2Application()
Returns the bot's [application](https://discord.com/developers/docs/resources/application#application-object) object.

#### getOAuth2Authorization()
Returns info about the current authorization. Requires authentication with a bearer token.

#### connect()

#### disconnect()