# APIs implementation status

## Introduction

Please, not that only *some* functions available in the official
MDaemon® SDK are available to Node.js via `node-mdaemon-api`, but many
more are not yet implemented.

## How to find out what is available

A status document quickly becomes obsolete. So it was decided to provide
instructions for finding out what `node-mdaemon-api` does directly via
Node.js.

We assume that the package `node-mdaemon-api` has already been installed
(with npm or yarn):

    npm install node-mdaemon-api

Launch Node.js and load the package `node-mdaemon-api`. Finally:

- **to find all exported properties**, simply try to print the constant
  (`md` in the example below, from version 21.5.1-alpha.1) you loaded
  the package in.

```dos

Microsoft Windows [Version 6.3.9600]
(c) 2013 Microsoft Corporation. All rights reserved.

C:\

C:\>node
Welcome to Node.js v16.13.1.
Type ".help" for more information.
> const md = require('node-mdaemon-api');
undefined
> md
{
  isBadHandle: [Function (anonymous)],
  getMdInfo: [Function (anonymous)],
  getModuleInfo: [Function (anonymous)],
  login: [Function (anonymous)],
  loginSync: [Function (anonymous)],
  readDomainGatewaysSync: [Function (anonymous)],
  readDomainGateways: [Function (anonymous)],
  readDomainsSync: [Function (anonymous)],
  readDomains: [Function (anonymous)],
  readMailingListsSync: [Function (anonymous)],
  readMailingLists: [Function (anonymous)],
  readUserGroupsSync: [Function (anonymous)],
  readUserGroups: [Function (anonymous)],
  readUserTemplatesSync: [Function (anonymous)],
  readUserTemplates: [Function (anonymous)],
  readUsersSync: [Function (anonymous)],
  readUsers: [Function (anonymous)],
  MD_CalGetDefaultFolder: [Function (anonymous)],
  MD_ContactGetDefaultFolder: [Function (anonymous)],
  MD_DocumentCopyDocument: [Function (anonymous)],
  MD_DocumentCopyFileIntoFolder: [Function (anonymous)],
  MD_DocumentDeleteDocument: [Function (anonymous)],
  MD_DocumentFreeItem: [Function (anonymous)],
  MD_DocumentGetDefaultFolder: [Function (anonymous)],
  MD_DocumentGetFileName: [Function (anonymous)],
  MD_DocumentGetFileSize: [Function (anonymous)],
  MD_DocumentGetId: [Function (anonymous)],
  MD_DocumentGetItem: [Function (anonymous)],
  MD_DocumentGetModifiedBy: [Function (anonymous)],
  MD_DocumentGetModifiedTime: [Function (anonymous)],
  MD_NoteGetDefaultFolder: [Function (anonymous)],
  MD_TaskGetDefaultFolder: [Function (anonymous)],
  MD_ClearListSettingsCache: [Function (anonymous)],
  MD_DeleteList: [Function (anonymous)],
  MD_InitListInfo: [Function (anonymous)],
  MD_ListExists: [Function (anonymous)],
  MD_ListGetCount: [Function (anonymous)],
  MD_ListGetNames: [Function (anonymous)],
  MD_AppPasswordGetCount: [Function (anonymous)],
  MD_ClearSettingsCache: [Function (anonymous)],
  MD_ClusterGetEnabled: [Function (anonymous)],
  MD_ClusterGetLocalNodeId: [Function (anonymous)],
  MD_ClusterGetLocalServerGUID: [Function (anonymous)],
  MD_ClusterGetLocalServerId: [Function (anonymous)],
  MD_ClusterGetNodeId: [Function (anonymous)],
  MD_ClusterGetPrimaryComputerName: [Function (anonymous)],
  MD_ClusterGetServerGUID: [Function (anonymous)],
  MD_ClusterGetServerId: [Function (anonymous)],
  MD_ClusterLocalNodeIsPrimary: [Function (anonymous)],
  MD_CreateAlias: [Function (anonymous)],
  MD_CreateFileName: [Function (anonymous)],
  MD_DeleteAlias: [Function (anonymous)],
  MD_DeleteAllAliases: [Function (anonymous)],
  MD_DeleteDomain: [Function (anonymous)],
  MD_DeleteGateway: [Function (anonymous)],
  MD_FlagReloadUsers: [Function (anonymous)],
  MD_GatewayLicenseFull: [Function (anonymous)],
  MD_GetAppDir: [Function (anonymous)],
  MD_GetByAlias: [Function (anonymous)],
  MD_GetByEmail: [Function (anonymous)],
  MD_GetByFullName: [Function (anonymous)],
  MD_GetByMailDir: [Function (anonymous)],
  MD_GetByMailbox: [Function (anonymous)],
  MD_GetDBPath: [Function (anonymous)],
  MD_GetDirSize: [Function (anonymous)],
  MD_GetDomainCount: [Function (anonymous)],
  MD_GetDomainNameUsingIP: [Function (anonymous)],
  MD_GetDomainNames: [Function (anonymous)],
  MD_GetDomainsGAB: [Function (anonymous)],
  MD_GetEmail: [Function (anonymous)],
  MD_GetFileCount: [Function (anonymous)],
  MD_GetForwardingInfo: [Function (anonymous)],
  MD_GetFree: [Function (anonymous)],
  MD_GetGatewayCount: [Function (anonymous)],
  MD_GetGatewayNames: [Function (anonymous)],
  MD_GetIsAdmin: [Function (anonymous)],
  MD_GetIsDomainAdmin: [Function (anonymous)],
  MD_GetLicensesUsed: [Function (anonymous)],
  MD_GetPassword: [Function (anonymous)],
  MD_GetPruningFlags: [Function (anonymous)],
  MD_GetSharedUserInfo: [Function (anonymous)],
  MD_GetUserInfo: [Function (anonymous)],
  MD_GroupAddMember: [Function (anonymous)],
  MD_GroupClearCache: [Function (anonymous)],
  MD_GroupCreate: [Function (anonymous)],
  MD_GroupDelete: [Function (anonymous)],
  MD_GroupExists: [Function (anonymous)],
  MD_GroupFindMember: [Function (anonymous)],
  MD_GroupGetAll: [Function (anonymous)],
  MD_GroupGetAllWithDesc: [Function (anonymous)],
  MD_GroupGetCount: [Function (anonymous)],
  MD_GroupGetMembers: [Function (anonymous)],
  MD_GroupGetUserGroups: [Function (anonymous)],
  MD_GroupInit: [Function (anonymous)],
  MD_GroupRemoveMember: [Function (anonymous)],
  MD_GroupRename: [Function (anonymous)],
  MD_GroupRenameMember: [Function (anonymous)],
  MD_InitDomainInfo: [Function (anonymous)],
  MD_InitGatewayInfo: [Function (anonymous)],
  MD_InitMessageInfo: [Function (anonymous)],
  MD_InitUserInfo: [Function (anonymous)],
  MD_InvalidateAliases: [Function (anonymous)],
  MD_InvalidateBadPasswords: [Function (anonymous)],
  MD_InvalidateLANIPs: [Function (anonymous)],
  MD_IsAVLicenseTooSmall: [Function (anonymous)],
  MD_IsDBConnected: [Function (anonymous)],
  MD_IsLicenseActive: [Function (anonymous)],
  MD_IsProVersion: [Function (anonymous)],
  MD_IsTrialVersion: [Function (anonymous)],
  MD_IsValidAlias: [Function (anonymous)],
  MD_LogonUser: [Function (anonymous)],
  MD_RegisterWindow: [Function (anonymous)],
  MD_ReloadUsers: [Function (anonymous)],
  MD_RenameDomain: [Function (anonymous)],
  MD_SendInstantMessage: [Function (anonymous)],
  MD_SetIsDomainAdmin: [Function (anonymous)],
  MD_SpoolMessage: [Function (anonymous)],
  MD_UnregisterWindow: [Function (anonymous)],
  MD_UpdateSuppressList: [Function (anonymous)],
  MD_UserCount: [Function (anonymous)],
  MD_UserExists: [Function (anonymous)],
  MD_UserLicenseFull: [Function (anonymous)],
  MD_ValidateUser: [Function (anonymous)],
  MD_ValidateUserEx: [Function (anonymous)],
  MD_VerifyAccountDB: [Function (anonymous)],
  MD_VerifyDomainInfo: [Function (anonymous)],
  MD_VerifyMessageInfo: [Function (anonymous)],
  MD_VerifyUserInfo: [Function (anonymous)],
  MD_WriteDomain: [Function (anonymous)]
}
>
```

- **to exclude all functions**, use

```js
> > Object.getOwnPropertyNames(md).filter(n => typeof md[n] !== 'function');
[ 'isReady', 'mdAppPath', 'version', 'versions', 'versionsMatch' ]
```

---
[Home](Home)
