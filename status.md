# APIs implementation status

## Introduction

Please, note that only _some_ functions available in the official
MDaemon® SDK are available to Node.js via `node-mdaemon-api`, but many
more are not yet implemented.

## How to find out what is available

### TypeScript declaration file

In general, what is documented in the _TypeScript declaration file_ is
what is implemented and available in `node-mdaemon-api`.

The _TypeScript declaration file_ is available online
[here](https://github.com/ealib/node-mdaemon-api/blob/main/index.d.ts).

### Inspect the very `node-mdaemon-api`

Instructions for finding out what `node-mdaemon-api` does directly via
Node.js itself.

We assume that the package `node-mdaemon-api` has already been installed
(with npm or yarn):

    npm install node-mdaemon-api

Launch Node.js and load the package `node-mdaemon-api`. Finally:

Enumerate the Node.js-visible symbols with their type:

```js
const md = require("node-mdaemon-api");

Object.getOwnPropertyNames(md).forEach((name) => {
  const t = typeof md[name];
  console.log(`- ${name}: ${t}`);
});
```

## Exports

### Top level

|                               Name | ES Type  |
| ---------------------------------: | :------: |
|                      `isBadHandle` | function |
|                        `getMdInfo` | function |
|                    `getModuleInfo` | function |
|                            `login` | function |
|                        `loginSync` | function |
|           `readDomainGatewaysSync` | function |
|               `readDomainGateways` | function |
|                  `readDomainsSync` | function |
|                      `readDomains` | function |
|             `readMailingListsSync` | function |
|                 `readMailingLists` | function |
|               `readUserGroupsSync` | function |
|                   `readUserGroups` | function |
|            `readUserTemplatesSync` | function |
|                `readUserTemplates` | function |
|                    `readUsersSync` | function |
|                        `readUsers` | function |
|                          `isReady` | boolean  |
|                        `mdAppPath` |  string  |
|                              `sem` |  object  |
|                          `version` |  string  |
|                         `versions` |  object  |
|                    `versionsMatch` | boolean  |
|           `MD_CalGetDefaultFolder` | function |
|       `MD_ContactGetDefaultFolder` | function |
|          `MD_DocumentCopyDocument` | function |
|    `MD_DocumentCopyFileIntoFolder` | function |
|        `MD_DocumentDeleteDocument` | function |
|              `MD_DocumentFreeItem` | function |
|      `MD_DocumentGetDefaultFolder` | function |
|           `MD_DocumentGetFileName` | function |
|           `MD_DocumentGetFileSize` | function |
|                 `MD_DocumentGetId` | function |
|               `MD_DocumentGetItem` | function |
|         `MD_DocumentGetModifiedBy` | function |
|       `MD_DocumentGetModifiedTime` | function |
|        `MD_DocumentRenameDocument` | function |
|          `MD_NoteGetDefaultFolder` | function |
|          `MD_TaskGetDefaultFolder` | function |
|        `MD_ClearListSettingsCache` | function |
|                    `MD_DeleteList` | function |
|                  `MD_InitListInfo` | function |
|                 `MD_ListAddMember` | function |
|                 `MD_ListAllowExpn` | function |
|            `MD_ListAllowSubscribe` | function |
|            `MD_ListArchiveCatalog` | function |
|              `MD_ListCrackMessage` | function |
|               `MD_ListDefaultMode` | function |
|                   `MD_ListEnabled` | function |
|                    `MD_ListExists` | function |
|                  `MD_ListGetCount` | function |
|                  `MD_ListGetNames` | function |
|               `MD_ListGetPathName` | function |
|           `MD_ListGetReminderPath` | function |
|             `MD_ListInsertCaption` | function |
|                  `MD_ListIsMember` | function |
|               `MD_ListMemberCount` | function |
|           `MD_ListPrecedenceLevel` | function |
|                   `MD_ListPrivate` | function |
|             `MD_ListRemoveFromAll` | function |
|              `MD_ListRemoveMember` | function |
|           `MD_AppPasswordGetCount` | function |
|         `MD_GetRequireAppPassword` | function |
|         `MD_SetRequireAppPassword` | function |
|            `MD_ClearSettingsCache` | function |
|             `MD_ClusterGetEnabled` | function |
|         `MD_ClusterGetLocalNodeId` | function |
|     `MD_ClusterGetLocalServerGUID` | function |
|       `MD_ClusterGetLocalServerId` | function |
|              `MD_ClusterGetNodeId` | function |
| `MD_ClusterGetPrimaryComputerName` | function |
|          `MD_ClusterGetServerGUID` | function |
|            `MD_ClusterGetServerId` | function |
|     `MD_ClusterLocalNodeIsPrimary` | function |
|      `MD_CompromisedPasswordCheck` | function |
|                   `MD_CreateAlias` | function |
|                `MD_CreateFileName` | function |
|          `MD_CreateUserIMAPFolder` | function |
|                   `MD_DeleteAlias` | function |
|              `MD_DeleteAllAliases` | function |
|                  `MD_DeleteDomain` | function |
|                 `MD_DeleteGateway` | function |
|                 `MD_EraseAutoResp` | function |
|                `MD_ExportAllUsers` | function |
|               `MD_FlagReloadUsers` | function |
|            `MD_GatewayLicenseFull` | function |
|                 `MD_GetAccessType` | function |
|        `MD_GetAllowChangeViaEmail` | function |
|            `MD_GetAllowIMAPAccess` | function |
|             `MD_GetAllowPOPAccess` | function |
|                   `MD_GetAllowTFA` | function |
|                     `MD_GetAppDir` | function |
|       `MD_GetApplyDomainSignature` | function |
|                `MD_GetApplyQuotas` | function |
|          `MD_GetAttachmentLinking` | function |
|                 `MD_GetAutoDecode` | function |
|               `MD_GetAutoRespInfo` | function |
|                    `MD_GetByAlias` | function |
|                    `MD_GetByEmail` | function |
|                 `MD_GetByFullName` | function |
|                  `MD_GetByMailDir` | function |
|                  `MD_GetByMailbox` | function |
|                   `MD_GetComments` | function |
|    `MD_GetCreatePlaceholderEvents` | function |
|                     `MD_GetDBPath` | function |
| `MD_GetDeclineConflictingRequests` | function |
|   `MD_GetDeclineRecurringRequests` | function |
|                    `MD_GetDirSize` | function |
|               `MD_GetDoNotDisturb` | function |
|                     `MD_GetDomain` | function |
|                `MD_GetDomainCount` | function |
|          `MD_GetDomainNameUsingIP` | function |
|                `MD_GetDomainNames` | function |
|                 `MD_GetDomainsGAB` | function |
|         `MD_GetDontExpirePassword` | function |
|              `MD_GetEditIMAPRules` | function |
|                      `MD_GetEmail` | function |
|             `MD_GetEnableComAgent` | function |
|     `MD_GetEnableInstantMessaging` | function |
|        `MD_GetExemptFromAuthMatch` | function |
|             `MD_GetExtractInbound` | function |
|            `MD_GetExtractOutbound` | function |
|                  `MD_GetFileCount` | function |
|             `MD_GetForwardingInfo` | function |
|                       `MD_GetFree` | function |
|                   `MD_GetFullName` | function |
|               `MD_GetGatewayCount` | function |
|               `MD_GetGatewayNames` | function |
|           `MD_GetHideFromEveryone` | function |
|                    `MD_GetIsAdmin` | function |
|                 `MD_GetIsDisabled` | function |
|              `MD_GetIsDomainAdmin` | function |
|               `MD_GetIsForwarding` | function |
|                   `MD_GetIsFrozen` | function |
|          `MD_GetKeepForwardedMail` | function |
|               `MD_GetLicensesUsed` | function |
|                    `MD_GetMailDir` | function |
|                    `MD_GetMailbox` | function |
|               `MD_GetMaxDiskSpace` | function |
|            `MD_GetMaxMessageCount` | function |
|         `MD_GetMustChangePassword` | function |
|                   `MD_GetPassword` | function |
|         `MD_GetPasswordCreateDate` | function |
|    `MD_GetProcessCalendarRequests` | function |
|               `MD_GetPruningFlags` | function |
|                `MD_GetQuotaCounts` | function |
|                 `MD_GetRequireTFA` | function |
|           `MD_GetSharedDomainInfo` | function |
|             `MD_GetSharedUserInfo` | function |
|              `MD_GetSignatureFile` | function |
|              `MD_GetSubAddressing` | function |
|          `MD_GetUseDefaultPruning` | function |
|         `MD_GetUserIMAPFolderPath` | function |
|                   `MD_GetUserInfo` | function |
|                `MD_GroupAddMember` | function |
|               `MD_GroupClearCache` | function |
|                   `MD_GroupCreate` | function |
|                   `MD_GroupDelete` | function |
|                   `MD_GroupExists` | function |
|               `MD_GroupFindMember` | function |
|                   `MD_GroupGetAll` | function |
|           `MD_GroupGetAllWithDesc` | function |
|                 `MD_GroupGetCount` | function |
|               `MD_GroupGetMembers` | function |
|            `MD_GroupGetUserGroups` | function |
|                     `MD_GroupInit` | function |
|             `MD_GroupRemoveMember` | function |
|                   `MD_GroupRename` | function |
|             `MD_GroupRenameMember` | function |
|                `MD_InitDomainInfo` | function |
|               `MD_InitGatewayInfo` | function |
|               `MD_InitMessageInfo` | function |
|                  `MD_InitUserInfo` | function |
|             `MD_InvalidateAliases` | function |
|        `MD_InvalidateBadPasswords` | function |
|              `MD_InvalidateLANIPs` | function |
|           `MD_IsAVLicenseTooSmall` | function |
|                 `MD_IsDBConnected` | function |
|               `MD_IsLicenseActive` | function |
|              `MD_IsPasswordTooOld` | function |
|                  `MD_IsProVersion` | function |
|                `MD_IsTrialVersion` | function |
|                  `MD_IsValidAlias` | function |
|                     `MD_LogonUser` | function |
|                `MD_RegisterWindow` | function |
|                   `MD_ReloadUsers` | function |
|                  `MD_RenameDomain` | function |
|          `MD_RenameUserIMAPFolder` | function |
|            `MD_SendInstantMessage` | function |
|                 `MD_SetAccessType` | function |
|        `MD_SetAllowChangeViaEmail` | function |
|            `MD_SetAllowIMAPAccess` | function |
|             `MD_SetAllowPOPAccess` | function |
|                   `MD_SetAllowTFA` | function |
|       `MD_SetApplyDomainSignature` | function |
|                `MD_SetApplyQuotas` | function |
|          `MD_SetAttachmentLinking` | function |
|                 `MD_SetAutoDecode` | function |
|                   `MD_SetComments` | function |
|    `MD_SetCreatePlaceholderEvents` | function |
| `MD_SetDeclineConflictingRequests` | function |
|   `MD_SetDeclineRecurringRequests` | function |
|                     `MD_SetDomain` | function |
|         `MD_SetDontExpirePassword` | function |
|              `MD_SetEditIMAPRules` | function |
|             `MD_SetEnableComAgent` | function |
|     `MD_SetEnableInstantMessaging` | function |
|        `MD_SetExemptFromAuthMatch` | function |
|             `MD_SetExtractInbound` | function |
|            `MD_SetExtractOutbound` | function |
|                   `MD_SetFullName` | function |
|           `MD_SetHideFromEveryone` | function |
|                 `MD_SetIsDisabled` | function |
|              `MD_SetIsDomainAdmin` | function |
|               `MD_SetIsForwarding` | function |
|                   `MD_SetIsFrozen` | function |
|          `MD_SetKeepForwardedMail` | function |
|                    `MD_SetMailDir` | function |
|                    `MD_SetMailbox` | function |
|               `MD_SetMaxDiskSpace` | function |
|            `MD_SetMaxMessageCount` | function |
|         `MD_SetMustChangePassword` | function |
|                   `MD_SetPassword` | function |
|    `MD_SetProcessCalendarRequests` | function |
|                 `MD_SetRequireTFA` | function |
|              `MD_SetSubAddressing` | function |
|          `MD_SetUseDefaultPruning` | function |
|                  `MD_SpoolMessage` | function |
|                `MD_TemplateDelete` | function |
|                `MD_TemplateExists` | function |
|                `MD_TemplateGetAll` | function |
|              `MD_TemplateGetFlags` | function |
|                `MD_TemplateRename` | function |
|              `MD_TemplateSetFlags` | function |
|                `MD_TranslateAlias` | function |
|              `MD_UnregisterWindow` | function |
|            `MD_UpdateSuppressList` | function |
|                     `MD_UserCount` | function |
|                    `MD_UserExists` | function |
|               `MD_UserLicenseFull` | function |
|                  `MD_ValidateUser` | function |
|                `MD_ValidateUserEx` | function |
|               `MD_VerifyAccountDB` | function |
|              `MD_VerifyDomainInfo` | function |
|             `MD_VerifyMessageInfo` | function |
|                `MD_VerifyUserInfo` | function |
|                   `MD_WriteDomain` | function |

### `sem` object

|                                              Name | ES Type  |
| ------------------------------------------------: | :------: |
|                               `runAclFileCleanup` | function |
|                     `reloadActiveSyncUsersConfig` | function |
|                               `reloadAliasConfig` | function |
|                  `reloadArchivingWhiteListConfig` | function |
|                   `reloadAttachmentLinkingConfig` | function |
|    `reloadAutoresponderApprovedAttachmentsConfig` | function |
|              `reloadAutoresponderExceptionConfig` | function |
|                         `reloadBadPasswordConfig` | function |
|                                `reloadBatvConfig` | function |
|                           `startBayesianLearning` | function |
|                            `reloadCatalogsConfig` | function |
|                       `reloadContentFilterConfig` | function |
|                       `reloadColorizedLogsConfig` | function |
|                 `reloadCredentialsMatchWhiteList` | function |
|                               `reloadDmarcConfig` | function |
|                   `updateDmarcPublicSuffixConfig` | function |
|                            `reloadDmarcWhiteList` | function |
|                                 `reloadDnsConfig` | function |
|                             `reloadDomainsConfig` | function |
|                       `reloadDomainSharingConfig` | function |
|                                 `shutDownMDaemon` | function |
|                            `reloadGatewaysConfig` | function |
|                         `reloadGreylistingConfig` | function |
|                       `reloadAccountGroupsConfig` | function |
|                        `reloadMailingListsConfig` | function |
|                          `reloadHostScreenConfig` | function |
|            `reloadInactiveAccountExceptionConfig` | function |
|                            `reloadIPScreenConfig` | function |
|                            `reloadIPShieldConfig` | function |
|                         `reloadLanDomainsConfigs` | function |
|                              `reloadLanIPsConfig` | function |
|                  `reloadLdapAndGatewayUserConfig` | function |
|                                  `lockProcessing` | function |
|                                `unlockProcessing` | function |
|                             `reloadLoggingConfig` | function |
|               `reloadSpamFilterWhiteListAndSpamd` | function |
|                             `restartMingerServer` | function |
|                                   `reloadMxCache` | function |
|                      `reloadDNSBLWhiteListConfig` | function |
|                          `reloadNoPriorityConfig` | function |
|                   `reloadStartTLSWhiteListConfig` | function |
|                        `reloadPriorityMailConfig` | function |
|                        `initiateBadQueueDelivery` | function |
|                             `initiateListDigests` | function |
|                  `initiateHoldingQueueProcessing` | function |
|              `initiateRemoteMailCheckAndDelivery` | function |
|                   `initiateRemoteQueueProcessing` | function |
|                    `initiateRetryQueueProcessing` | function |
|                         `reloadAutoPruningConfig` | function |
|                        `reloadPublicSuffixConfig` | function |
|                    `reloadStartTlsRequiredConfig` | function |
|                                  `restartMDaemon` | function |
|                            `restartContentFilter` | function |
|                        `restartWorldClientServer` | function |
|                           `reloadAllCachedConfig` | function |
|             `reloadReverseLookupsExceptionConfig` | function |
|                            `reloadScheduleConfig` | function |
|              `reloadSmartSpoolingWhiteListConfig` | function |
|                    `reloadSpamBotDetectionConfig` | function |
|                       `reloadSpamHoneypotsConfig` | function |
|                          `reloadSpfDkimVbrConfig` | function |
| `reloadBlackListConfigAndClearCachedDomainConfig` | function |
|           `reloadTarpitAndDynamicScreeningConfig` | function |
|                   `reloadHeaderTranslationConfig` | function |
|                                  `redrawTrayIcon` | function |
|                `reloadTrustedDomainsAndAddresses` | function |
|               `initiateAntivirusDefinitionUpdate` | function |
|                        `initiateSpamFilterUpdate` | function |
|                                  `reloadUserList` | function |
|                                  `createWatchdog` | function |
|                                  `watchdogExists` | function |

---

> MDaemon is copyright © 1996-2022 [MDaemon Technologies Ltd.](https://www.altn.com/Company/)

---

[Home](Home)
