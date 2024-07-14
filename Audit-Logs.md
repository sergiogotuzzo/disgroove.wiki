## [Audit Log object](https://github.com/XenKys/disgroove/blob/dev/lib/types/audit-log.ts#L66)
|Key|Value|Optional|Nullable|
|-|-|-|-|
|applicationCommands|Array of [Application Command object]()|false|false|
|auditLogEntries|Array of [Audit Log Entry object](#audit-log-entry-object)|false|false|
|autoModerationRules|Array of [Auto Moderation Rule object]()|false|false|
|guildScheduledEvents|Array of [Guild Scheduled Event object]()|false|false|
|integrations|Array of [Integration object]()|false|false|
|threads|Array of [Channel object]()|false|false|
|users|Array of [User object]()|false|false|
|webhooks|Array of [Webhook object]()|false|false|

## [Audit Log Entry object](https://github.com/XenKys/disgroove/blob/dev/lib/types/audit-log.ts#L77)
|Key|Value|Optional|Nullable|
|-|-|-|-|
|targetID|snowflake|false|true|
|changes|Array of [Audit Log Change object](#audit-log-change-object)|true|false|
|userID|snowflake|false|true|
|id|snowflake|false|false|
|actionType|[Audit Log Events enum](#audit-log-events-enum)|false|false|
|options|[Optional Audit Log Entry Info object](#optional-audit-log-entry-info-object)|true|false|
|reason|string|true|false|

## [Optional Audit Log Entry Info object](https://github.com/XenKys/disgroove/blob/dev/lib/types/audit-log.ts#L87)
|Key|Value|Optional|Nullable|
|-|-|-|-|
|applicationID|snowflake|false|false|
|autoModerationRuleName|string|false|false|
|autoModerationRuleTriggerType|string|false|false|
|channelID|snowflake|false|false|
|count|string|false|false|
|deleteMemberDays|string|false|false|
|id|snowflake|false|false|
|membersRemoved|string|false|false|
|messageID|snowflake|false|false|
|roleName|string|false|false|
|type|string|false|false|
|integrationType|string|false|false|

## [Audit Log Change object](https://github.com/XenKys/disgroove/blob/dev/lib/types/audit-log.ts#L102)
|Key|Value|Optional|Nullable|
|-|-|-|-|
|newValue|any|true|false|
|oldValue|any|true|false|
|key|string|false|false|

## [Audit Log Events enum](https://github.com/XenKys/disgroove/blob/dev/lib/constants.ts#L183)
|Name|Value|
|-|-|
|GuildUpdate|1|
|ChannelCreate|10|
|ChannelUpdate|11|
|ChannelDelete|12|
|ChannelOverwriteCreate|13|
|ChannelOverwriteUpdate|14|
|ChannelOverwriteDelete|15|
|MemberKick|20|
|MemberPrune|21|
|MemberBanAdd|22|
|MemberBanRemove|23|
|MemberUpdate|24|
|MemberRoleUpdate|25|
|MemberMove|26|
|MemberDisconnect|27|
|BotAdd|28|
|RoleCreate|30|
|RoleUpdate|31|
|RoleDelete|32|
|InviteCreate|40|
|InviteUpdate|41|
|InviteDelete|42|
|WebhookCreate|50|
|WebhookUpdate|51|
|WebhookDelete|52|
|EmojiCreate|60|
|EmojiUpdate|61|
|EmojiDelete|62|
|MessageDelete|72|
|MessageBulkDelete|73|
|MessagePin|74|
|MessageUnpin|75|
|IntegrationCreate|80|
|IntegrationUpdate|81|
|IntegrationDelete|82|
|StageInstanceCreate|83|
|StageInstanceUpdate|84|
|StageInstanceDelete|85|
|StickerCreate|90|
|StickerUpdate|91|
|StickerDelete|92|
|GuildScheduledEventCreate|100|
|GuildScheduledEventUpdate|101|
|GuildScheduledEventDelete|102|
|ThreadCreate|110|
|ThreadUpdate|111|
|ThreadDelete|112|
|ApplicationCommandPermissionUpdate|121|
|AutoModerationRuleCreate|140|
|AutoModerationRuleUpdate|141|
|AutoModerationRuleDelete|142|
|AutoModerationBlockMessage|143|
|AutoModerationFlagToChannel|144|
|AutoModerationUserCommunicationDisabled|145|
|CreatorMonetizationRequestCreated|150|
|CreatorMonetizationTermsAccepted|151|
|OnboardingPromptCreate|163|
|OnboardingPromptUpdate|164|
|OnboardingPromptDelete|165|
|OnboardingCreate|166|
|OnboardingUpdate|167|
|HomeSettingsCreate|190|
|HomeSettingsUpdate|191|