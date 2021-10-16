# APIs implementation status

- [Introduction](#introduction)
- [Application level functions](#application-level-functions)
- [Database functions](#database-functions)
- [Messaging functions](#messaging-functions)
- [Domain management functions](#domain-management-functions)
- [Account grouping functions](#account-grouping-functions)
- [Account management functions](#account-management-functions)
- [IMAP folder and rule management functions](#imap-folder-and-rule-management-functions)
- [Mailing list management functions](#mailing-list-management-functions)
- [Gateway related functions](#gateway-related-functions)
- [Alias related functions](#alias-related-functions)
- [Clustering](#clustering)

## Introduction

All functions available in official MDaemon® SDK are available to
Node.js via `node-mdaemon-api`, but most of them are *unimplemented*.

Unimplemented APIs are due either to:

- API binding code to be written;
- API is undocumented.

APIs are grouped below as documented in official MDaemon® SDK.

MDaemon® SDK is not available separately from the very MDaemon®.
After installing MDaemon® - for instance in `C:\MDaemon` directory -
look into `C:\MDaemon\Docs\API` for the SDK documentation and examples.

## Application level functions

| API                    |    Implemented     | Undocumented | Notes          |
|------------------------|:------------------:|:------------:|----------------|
| `MD_CreateFileName`    | :white_check_mark: |              | *to be tested* |
| `MD_GetSharedUserInfo` | :white_check_mark: |              |                |
| `MD_RegisterWindow`    | :white_check_mark: |              |                |
| `MD_ReloadUsers`       | :white_check_mark: |              |                |
| `MD_UnregisterWindow`  | :white_check_mark: |              |                |
| `MD_UserLicenseFull`   | :white_check_mark: | :red_circle: |                |

## Database functions

| API                                     |    Implemented     | Undocumented | Notes |
|-----------------------------------------|:------------------:|:------------:|-------|
| `MD_GetAppDir(): string;`               | :white_check_mark: |              |       |
| `MD_GetDBPath(db: MdDatabase): string;` | :white_check_mark: |              |       |

## Messaging functions

| API                     |    Implemented     | Undocumented | Notes |
|-------------------------|:------------------:|:------------:|-------|
| `MD_InitMessageInfo`    | :white_check_mark: |              |       |
| `MD_SendInstantMessage` | :white_check_mark: | :red_circle: |       |
| `MD_SpoolMessage`       | :white_check_mark: |              |       |
| `MD_VerifyMessageInfo`  | :white_check_mark: |              |       |

## Domain management functions

| API                       |    Implemented     | Undocumented | Notes |
|---------------------------|:------------------:|:------------:|-------|
| `MD_DeleteDomain`         | :white_check_mark: |              |       |
| `MD_GetDomainCount`       | :white_check_mark: |              |       |
| `MD_GetDomainNameUsingIP` | :white_check_mark: |              |       |
| `MD_GetDomainNames`       | :white_check_mark: |              |       |
| `MD_GetDomainsGAB`        | :white_check_mark: |              |       |
| `MD_InitDomainInfo`       | :white_check_mark: |              |       |
| `MD_RenameDomain`         | :white_check_mark: |              |       |
| `MD_UpdateSuppressList`   | :white_check_mark: |              |       |
| `MD_VerifyDomainInfo`     | :white_check_mark: |              |       |
| `MD_WriteDomain`          | :white_check_mark: |              |       |

## Account grouping functions

| API                      |    Implemented     | Undocumented | Notes |
|--------------------------|:------------------:|:------------:|-------|
| `MD_GroupAddMember`      | :white_check_mark: |              |       |
| `MD_GroupClearCache`     | :white_check_mark: |              |       |
| `MD_GroupCreate`         |                    |              |       |
| `MD_GroupDelete`         | :white_check_mark: |              |       |
| `MD_GroupExists`         | :white_check_mark: |              |       |
| `MD_GroupFindMember`     |                    |              |       |
| `MD_GroupFree`           |                    |              |       |
| `MD_GroupGetADGroup`     |                    |              |       |
| `MD_GroupGetAll`         | :white_check_mark: |              |       |
| `MD_GroupGetAllWithDesc` | :white_check_mark: |              |       |
| `MD_GroupGetCount`       | :white_check_mark: |              |       |
| `MD_GroupGetMembers`     | :white_check_mark: |              |       |
| `MD_GroupGetUserGroups`  |                    |              |       |
| `MD_GroupInit`           | :white_check_mark: |              |       |
| `MD_GroupRemoveMember`   | :white_check_mark: |              |       |
| `MD_GroupRename`         | :white_check_mark: |              |       |
| `MD_GroupRenameMember`   |                    |              |       |
| `MD_GroupSetUserGroups`  |                    |              |       |
| `MD_GroupUpdate`         |                    |              |       |
| `MD_GroupWrite`          |                    |              |       |

## Account management functions

| API                              |    Implemented     | Undocumented | Notes        |
|----------------------------------|:------------------:|:------------:|--------------|
| `MD_AddUser`                     |                    |              |              |
| `MD_ChangeUser`                  |                    |              |              |
| `MD_DeleteUser`                  |                    |              |              |
| `MD_EraseAutoResp`               |                    |              |              |
| `MD_FilterString`                |                    |              |              |
| `MD_FilterUserInfo`              |                    |              |              |
| `MD_FindClose`                   |                    |              |              |
| `MD_FindFirst`                   |                    |              |              |
| `MD_FindNext`                    |                    |              |              |
| `MD_GetAccessWebConfig`          |                    |              |              |
| `MD_GetAccessWorldClient`        |                    |              |              |
| `MD_GetAddrBookParms`            |                    |              |              |
| `MD_GetAllowAccess`              |                    |              |              |
| `MD_GetAllowChangeViaEmail`      |                    |              |              |
| `MD_GetAllowIMAPAccess`          |                    |              |              |
| `MD_GetAllowPOPAccess`           |                    |              |              |
| `MD_GetApplyQuotas`              |                    |              |              |
| `MD_GetAutoDecode`               |                    |              |              |
| `MD_GetAutoRespInfo`             | :white_check_mark: |              |              |
| `MD_GetByAlias`                  |                    |              |              |
| `MD_GetByEmail`                  | :white_check_mark: |              |              |
| `MD_GetByFullName`               | :white_check_mark: |              |              |
| `MD_GetByMailDir`                | :white_check_mark: |              |              |
| `MD_GetByMailbox`                | :white_check_mark: |              |              |
| `MD_GetCanModifyGAB`             |                    |              |              |
| `MD_GetCreatePlaceholderEvents`  |                    |              |              |
| `MD_GetDeclineRecurringRequests` |                    |              |              |
| `MD_GetDirSize`                  |                    |              |              |
| `MD_GetDomain`                   |                    |              |              |
| `MD_GetEditAdvFwd`               |                    |              |              |
| `MD_GetEditAutoResponder`        |                    |              |              |
| `MD_GetEditEveryone`             |                    |              |              |
| `MD_GetEditFullName`             |                    |              |              |
| `MD_GetEditFwd`                  |                    |              |              |
| `MD_GetEditIMAPRules`            |                    |              |              |
| `MD_GetEditMailDir`              |                    |              |              |
| `MD_GetEditMailRestrictions`     |                    |              |              |
| `MD_GetEditMultiPOP`             |                    |              |              |
| `MD_GetEditPassword`             |                    |              |              |
| `MD_GetEditQuotas`               |                    |              |              |
| `MD_GetEmail`                    |                    |              |              |
| `MD_GetEnableActiveSync`         | :white_check_mark: | :red_circle: |              |
| `MD_GetEnableMultiPOP`           |                    |              |              |
| `MD_GetFileCount`                | :white_check_mark: |              |              |
| `MD_GetForwardingInfo`           | :white_check_mark: |              |              |
| `MD_GetFree`                     | :white_check_mark: |              |              |
| `MD_GetFullName`                 |                    |              |              |
| `MD_GetHideFromEveryone`         |                    |              |              |
| `MD_GetIsAdmin`                  | :white_check_mark: |              |              |
| `MD_GetIsDomainAdmin`            | :white_check_mark: | :red_circle: |              |
| `MD_GetIsForwarding`             |                    |              |              |
| `MD_GetKeepForwardedMail`        |                    |              |              |
| `MD_GetMailDir`                  |                    |              |              |
| `MD_GetMailFormat`               |                    |              |              |
| `MD_GetMailRestrictions`         |                    |              |              |
| `MD_GetMailbox`                  |                    |              |              |
| `MD_GetMaxDiskSpace`             |                    |              |              |
| `MD_GetMaxMessageCount`          |                    |              |              |
| `MD_GetMultiPOPMaxMessageAge`    |                    |              |              |
| `MD_GetMultiPOPMaxMessageSize`   |                    |              |              |
| `MD_GetPassword`                 |                    |              |              |
| `MD_GetProcessCalendarRequests`  |                    |              |              |
| `MD_GetPruningFlags`             | :white_check_mark: |              |              |
| `MD_GetQuotaCounts`              |                    |              |              |
| `MD_GetUseDefaultPruning`        |                    |              |              |
| `MD_GetUserInfo`                 | :white_check_mark: |              |              |
| `MD_GetWebConfigBit`             |                    |              |              |
| `MD_InitUserInfo`                | :white_check_mark: |              |              |
| `MD_IsDynamicPasswordStr`        |                    |              |              |
| `MD_IsSecurePasswordStr`         |                    |              |              |
| `MD_LogonUser`                   | :white_check_mark: |              |              |
| `MD_RestrictInboundMail`         |                    |              |              |
| `MD_RestrictOutboundMail`        |                    |              |              |
| `MD_SetAccessType`               |                    |              |              |
| `MD_SetAccessWebConfig`          |                    |              |              |
| `MD_SetAccessWorldClient`        |                    |              |              |
| `MD_SetAddrBookParms`            |                    |              |              |
| `MD_SetAllowAccess`              |                    |              |              |
| `MD_SetAllowChangeViaEmail`      |                    |              |              |
| `MD_SetApplyQuotas`              |                    |              |              |
| `MD_SetAutoDecode`               |                    |              |              |
| `MD_SetAutoRespInfo`             |                    |              |              |
| `MD_SetCanModifyGAB`             | :white_check_mark: |              | *deprecated* |
| `MD_SetCreatePlaceholderEvents`  |                    |              |              |
| `MD_SetDeclineRecurringRequests` |                    |              |              |
| `MD_SetDomain`                   |                    |              |              |
| `MD_SetEditAdvFwd`               |                    |              |              |
| `MD_SetEditAutoResponder`        |                    |              |              |
| `MD_SetEditEveryone`             |                    |              |              |
| `MD_SetEditFullName`             |                    |              |              |
| `MD_SetEditFwd`                  |                    |              |              |
| `MD_SetEditIMAPRules`            |                    |              |              |
| `MD_SetEditMailDir`              |                    |              |              |
| `MD_SetEditMailRestrictions`     |                    |              |              |
| `MD_SetEditMultiPOP`             |                    |              |              |
| `MD_SetEditPassword`             |                    |              |              |
| `MD_SetEditQuotas`               |                    |              |              |
| `MD_SetEnableMultiPOP`           |                    |              |              |
| `MD_SetForwardingInfo`           |                    |              |              |
| `MD_SetFullName`                 |                    |              |              |
| `MD_SetHideFromEveryone`         |                    |              |              |
| `MD_SetInboundMailRestrictions`  |                    |              |              |
| `MD_SetIsAdmin`                  |                    |              |              |
| `MD_SetIsDomainAdmin`            | :white_check_mark: | :red_circle: |              |
| `MD_SetIsForwarding`             |                    |              |              |
| `MD_SetKeepForwardedMail`        |                    |              |              |
| `MD_SetMailDir`                  |                    |              |              |
| `MD_SetMailFormat`               |                    |              |              |
| `MD_SetMailRestrictions`         |                    |              |              |
| `MD_SetMailbox`                  |                    |              |              |
| `MD_SetMaxDiskSpace`             |                    |              |              |
| `MD_SetMaxMessageCount`          |                    |              |              |
| `MD_SetMultiPOPMaxMessageAge`    |                    |              |              |
| `MD_SetMultiPOPMaxMessageSize`   |                    |              |              |
| `MD_SetOutboundMailRestrictions` |                    |              |              |
| `MD_SetPassword`                 |                    |              |              |
| `MD_SetProcessCalendarRequests`  |                    |              |              |
| `MD_SetPruningFlags`             |                    |              |              |
| `MD_SetUseDefaultPruning`        |                    |              |              |
| `MD_SetUserInfo`                 |                    |              |              |
| `MD_SetWebConfigBit`             |                    |              |              |
| `MD_UpdateQuotaCounts`           |                    |              |              |
| `MD_UserCount`                   | :white_check_mark: |              |              |
| `MD_UserExists`                  | :white_check_mark: |              |              |
| `MD_ValidateUser`                | :white_check_mark: |              |              |
| `MD_VerifyUserInfo`              | :white_check_mark: |              |              |

## IMAP folder and rule management functions

| API                            | Implemented | Undocumented | Notes |
|--------------------------------|:-----------:|:------------:|-------|
| `MD_AddRule`                   |             |              |       |
| `MD_ChangeRule`                |             |              |       |
| `MD_CreateIMAPFolder`          |             |              |       |
| `MD_DeleteRule`                |             |              |       |
| `MD_FindFirstRule`             |             |              |       |
| `MD_FindNextRule`              |             |              |       |
| `MD_GetEditIMAPRules`          |             |              |       |
| `MD_GetIMAPFolders`            |             |              |       |
| `MD_GetPublicIMAPFolderAccess` |             |              |       |
| `MD_PublicIMAPFolderACLRemove` |             |              |       |
| `MD_PublicIMAPFolderACLUpdate` |             |              |       |
| `MD_ReadRule`                  |             |              |       |
| `MD_RuleStringToRuleStruct`    |             |              |       |
| `MD_RuleStructToRuleString`    |             |              |       |
| `MD_SetEditIMAPRules`          |             |              |       |

## Mailing list management functions

| API                           |    Implemented     | Undocumented | Notes |
|-------------------------------|:------------------:|:------------:|-------|
| `MD_ClearListSettingsCache`   | :white_check_mark: |              |       |
| `MD_DeleteList`               | :white_check_mark: |              |       |
| `MD_InitListInfo`             | :white_check_mark: |              |       |
| `MD_ListRemoveFromAll`        |                    |              |       |
| `MD_ListAM`                   |                    |              |       |
| `MD_ListAddMember`            |                    |              |       |
| `MD_ListAllowExpn`            |                    |              |       |
| `MD_ListAllowSubscribe`       |                    |              |       |
| `MD_ListAllowUnsubscribe`     |                    |              |       |
| `MD_ListApplyFooter`          |                    |              |       |
| `MD_ListApplyHeader`          |                    |              |       |
| `MD_ListArchiveCatalog`       |                    |              |       |
| `MD_ListArchiveDigest`        |                    |              |       |
| `MD_ListAuthAutoSubscribe`    |                    |              |       |
| `MD_ListAuthSubscribe`        |                    |              |       |
| `MD_ListAuthUnsubscribe`      |                    |              |       |
| `MD_ListAuthUnsubscribe`      |                    |              |       |
| `MD_ListAutoPrune`            |                    |              |       |
| `MD_ListCrackMessage`         |                    |              |       |
| `MD_ListDefaultMode`          |                    |              |       |
| `MD_ListDigestMBF`            |                    |              |       |
| `MD_ListEnableDigest`         |                    |              |       |
| `MD_ListForceDigestUse`       |                    |              |       |
| `MD_ListForceUniqueID`        |                    |              |       |
| `MD_ListGetCount`             | :white_check_mark: | :red_circle: |       |
| `MD_ListGetNames`             | :white_check_mark: | :red_circle: |       |
| `MD_ListIgnoreRcptErrors`     |                    |              |       |
| `MD_ListInformNonMember`      |                    |              |       |
| `MD_ListInsertCaption`        |                    |              |       |
| `MD_ListIsMember`             |                    |              |       |
| `MD_ListKillFile`             |                    |              |       |
| `MD_ListMaxLineCount`         |                    |              |       |
| `MD_ListMaxMembers`           |                    |              |       |
| `MD_ListMaxMessageCount`      |                    |              |       |
| `MD_ListMaxMessageSize`       |                    |              |       |
| `MD_ListMemberCount`          |                    |              |       |
| `MD_ListModerated`            |                    |              |       |
| `MD_ListMsgTooBigNote`        |                    |              |       |
| `MD_ListNameInSubject`        |                    |              |       |
| `MD_ListNotificationAddress`  |                    |              |       |
| `MD_ListPM`                   |                    |              |       |
| `MD_ListPasswordPost`         |                    |              |       |
| `MD_ListPassword`             |                    |              |       |
| `MD_ListPrecedenceLevel`      |                    |              |       |
| `MD_ListPrivate`              |                    |              |       |
| `MD_ListPublicFolderName`     |                    |              |       |
| `MD_ListRemoteHost`           |                    |              |       |
| `MD_ListRemoveMember`         |                    |              |       |
| `MD_ListReplyAddress`         |                    |              |       |
| `MD_ListRouteMessage`         |                    |              |       |
| `MD_ListRoutingLimit`         |                    |              |       |
| `MD_ListSendStatusMessages`   |                    |              |       |
| `MD_ListSendSubAuth`          |                    |              |       |
| `MD_ListSendUnSubAuth`        |                    |              |       |
| `MD_ListSetDigest`            |                    |              |       |
| `MD_ListSetNomail`            |                    |              |       |
| `MD_ListSetRealName`          |                    |              |       |
| `MD_ListSubscribeNote`        |                    |              |       |
| `MD_ListSuppress`             |                    |              |       |
| `MD_ListSyncWithPublicFolder` |                    |              |       |
| `MD_ListThreadNumbInSubject`  |                    |              |       |
| `MD_ListUnsubscribeNote`      |                    |              |       |
| `MD_ListUseListName`          |                    |              |       |
| `MD_ListUseMemberNames`       |                    |              |       |
| `MD_ListUsePublicFolder`      |                    |              |       |
| `MD_ListWelcomeFile`          |                    |              |       |
| `MD_ListWriteMember`          |                    |              |       |
| `MD_VerifyListInfo`           |                    |              |       |
| `MD_WriteList`                |                    |              |       |

## Gateway related functions

| API                     |    Implemented     | Undocumented | Notes                   |
|-------------------------|:------------------:|:------------:|-------------------------|
| `MD_DeleteGateway`      | :white_check_mark: |              | should return *boolean* |
| `MD_GatewayLicenseFull` | :white_check_mark: | :red_circle: |                         |
| `MD_GetGatewayCount`    | :white_check_mark: |              |                         |
| `MD_GetGatewayNames`    | :white_check_mark: |              |                         |
| `MD_InitGatewayInfo`    | :white_check_mark: |              |                         |
| `MD_VerifyGatewayInfo`  |                    |              |                         |
| `MD_WriteGateway`       |                    |              |                         |

## Alias related functions

| API                   |    Implemented     | Undocumented | Notes |
|-----------------------|:------------------:|:------------:|-------|
| `MD_CreateAlias`      | :white_check_mark: |              |       |
| `MD_DeleteAlias`      | :white_check_mark: |              |       |
| `MD_DeleteAllAliases` | :white_check_mark: |              |       |

## Clustering

| API                            |    Implemented     | Undocumented | Notes |
|--------------------------------|:------------------:|:------------:|-------|
| `MD_ClusterGetEnabled`         | :white_check_mark: | :red_circle: |       |
| `MD_ClusterGetLocalServerGUID` | :white_check_mark: | :red_circle: |       |
| `MD_ClusterLocalNodeIsPrimary` | :white_check_mark: | :red_circle: |       |
