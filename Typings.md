# [Applications](https://discord.com/developers/docs/resources/application)

## [Application object](https://github.com/XenKys/disgroove/blob/dev/lib/types/application.ts#L55)
|Key|Value|
|-|-|
|id|snowflake|
|name|string|
|icon|?string|
|description|string|
|rpcOrigins?|Array of strings|
|botPublic|boolean|
|botRequireCodeGrant|boolean|
|termsOfServiceURL?|string|
|privacyPolicyURL?|string|
|owner?|[User object]()|
|verifyKey|string|
|team|[?Team object]()|
|guildID?|snowflake|
|guild?|[Guild object]()|
|primarySKUID?|snowflake|
|slug?|string|
|coverImage?|string|
|flags?|[Application Flags enum](#application-flags-enum)|
|approximateGuildCount?|number|
|redirectURIS?|Array of strings|
|interactionsEndpointURL?|string|
|roleConnectionsVerificationURL?|string|
|tags?|Array of strings|
|installParams?|[Install Params object](#install-params-object)|
|integrationTypesConfig?|Object with keys of [Application Integration Types enum](#application-integration-types-enum) and values of [Application Integration Type Configuration object](#application-integration-type-configuration-object)|
|customInstallURL?|string|

## [Application Integration Type Configuration object](https://github.com/XenKys/disgroove/blob/dev/lib/types/application.ts#L87)
|Key|Value|
|-|-|
|oauth2InstallParams|[Install Params object](#install-params-object)|

## [Install Params object](https://github.com/XenKys/disgroove/blob/dev/lib/types/application.ts#L91)
|Key|Value|
|-|-|
|scopes|Array of [OAuth2 scopes]()|
|permissions|string|

## [Application Integration Types enum](https://github.com/XenKys/disgroove/blob/dev/lib/constants.ts#L151)
|Name|Value|
|-|-|
|GuildInstall|0|
|UserInstall|1|

## [Application Flags enum](https://github.com/XenKys/disgroove/blob/dev/lib/constants.ts#L157)
|Name|Value|
|-|-|
|ApplicationAutoModerationRuleCreateBadge|1 << 6|
|GatewayPresence|1 << 12|
|GatewayPresenceLimited|1 << 13|
|GatewayGuildMembers|1 << 14|
|GatewayGuildMembersLimited|1 << 15|
|VerificationPendingGuildLimit|1 << 16|
|Embedded|1 << 17|
|GatewayMessageContent|1 << 18|
|GatewayMessageContentLimited|1 << 19|
|ApplicationCommandBadge|1 << 23|