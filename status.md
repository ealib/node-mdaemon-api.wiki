# APIs implementation status

## Introduction

Please, not that only *some* functions available in the official
MDaemon® SDK are available to Node.js via `node-mdaemon-api`, but many
more are not yet implemented.

## How to find out what is available

### TypeScript declaration file

In general, what is documented in the *TypeScript declaration file* is
what is implemented and available in `node-mdaemon-api`.

The *TypeScript declaration file* is available online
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

const md = require('node-mdaemon-api');

Object.getOwnPropertyNames(md).forEach(name => {
    const t = typeof md[name];
    console.log(`- ${name}: ${t}`);
});

```

#### Example

```dos

Microsoft Windows [Version 6.3.9600]
(c) 2013 Microsoft Corporation. All rights reserved.

C:\

C:\>node
Welcome to Node.js v16.13.1.
Type ".help" for more information.
> const md = require('node-mdaemon-api');
undefined
> Object.getOwnPropertyNames(md).forEach(name => {
    const t = typeof md[name];
    console.log(`- ${name}: ${t}`);
});
- isBadHandle: function
- getMdInfo: function
- getModuleInfo: function
- login: function
- loginSync: function
- readDomainGatewaysSync: function
- readDomainGateways: function
- readDomainsSync: function
- readDomains: function
- readMailingListsSync: function
- readMailingLists: function
- readUserGroupsSync: function
- readUserGroups: function
- readUserTemplatesSync: function
- readUserTemplates: function
- readUsersSync: function
- readUsers: function
- isReady: boolean
- mdAppPath: string
- version: string
- versions: object
- versionsMatch: boolean
- MD_CalGetDefaultFolder: function
- MD_ContactGetDefaultFolder: function
- MD_DocumentCopyDocument: function
- MD_DocumentCopyFileIntoFolder: function
- MD_DocumentDeleteDocument: function
- MD_DocumentFreeItem: function
- MD_DocumentGetDefaultFolder: function
- MD_DocumentGetFileName: function
- MD_DocumentGetFileSize: function
- MD_DocumentGetId: function
- MD_DocumentGetItem: function
- MD_DocumentGetModifiedBy: function
- MD_DocumentGetModifiedTime: function
- MD_DocumentRenameDocument: function
- MD_NoteGetDefaultFolder: function
- MD_TaskGetDefaultFolder: function
- MD_ClearListSettingsCache: function
- MD_DeleteList: function
- MD_InitListInfo: function
- MD_ListExists: function
- MD_ListGetCount: function
- MD_ListGetNames: function
- MD_AppPasswordGetCount: function
- MD_ClearSettingsCache: function
- MD_ClusterGetEnabled: function
- MD_ClusterGetLocalNodeId: function
- MD_ClusterGetLocalServerGUID: function
- MD_ClusterGetLocalServerId: function
- MD_ClusterGetNodeId: function
- MD_ClusterGetPrimaryComputerName: function
- MD_ClusterGetServerGUID: function
- MD_ClusterGetServerId: function
- MD_ClusterLocalNodeIsPrimary: function
- MD_CreateAlias: function
- MD_CreateFileName: function
- MD_CreateUserIMAPFolder: function
- MD_DeleteAlias: function
- MD_DeleteAllAliases: function
- MD_DeleteDomain: function
- MD_DeleteGateway: function
- MD_FlagReloadUsers: function
- MD_GatewayLicenseFull: function
- MD_GetAppDir: function
- MD_GetByAlias: function
- MD_GetByEmail: function
- MD_GetByFullName: function
- MD_GetByMailDir: function
- MD_GetByMailbox: function
- MD_GetDBPath: function
- MD_GetDirSize: function
- MD_GetDomainCount: function
- MD_GetDomainNameUsingIP: function
- MD_GetDomainNames: function
- MD_GetDomainsGAB: function
- MD_GetEmail: function
- MD_GetFileCount: function
- MD_GetForwardingInfo: function
- MD_GetFree: function
- MD_GetGatewayCount: function
- MD_GetGatewayNames: function
- MD_GetIsAdmin: function
- MD_GetIsDomainAdmin: function
- MD_GetLicensesUsed: function
- MD_GetPassword: function
- MD_GetPruningFlags: function
- MD_GetSharedDomainInfo: function
- MD_GetSharedUserInfo: function
- MD_GetUserInfo: function
- MD_GroupAddMember: function
- MD_GroupClearCache: function
- MD_GroupCreate: function
- MD_GroupDelete: function
- MD_GroupExists: function
- MD_GroupFindMember: function
- MD_GroupGetAll: function
- MD_GroupGetAllWithDesc: function
- MD_GroupGetCount: function
- MD_GroupGetMembers: function
- MD_GroupGetUserGroups: function
- MD_GroupInit: function
- MD_GroupRemoveMember: function
- MD_GroupRename: function
- MD_GroupRenameMember: function
- MD_InitDomainInfo: function
- MD_InitGatewayInfo: function
- MD_InitMessageInfo: function
- MD_InitUserInfo: function
- MD_InvalidateAliases: function
- MD_InvalidateBadPasswords: function
- MD_InvalidateLANIPs: function
- MD_IsAVLicenseTooSmall: function
- MD_IsDBConnected: function
- MD_IsLicenseActive: function
- MD_IsProVersion: function
- MD_IsTrialVersion: function
- MD_IsValidAlias: function
- MD_LogonUser: function
- MD_RegisterWindow: function
- MD_ReloadUsers: function
- MD_RenameDomain: function
- MD_SendInstantMessage: function
- MD_SetIsDomainAdmin: function
- MD_SpoolMessage: function
- MD_TemplateDelete: function
- MD_TemplateExists: function
- MD_TemplateGetAll: function
- MD_TemplateGetFlags: function
- MD_TemplateRename: function
- MD_TemplateSetFlags: function
- MD_TranslateAlias: function
- MD_UnregisterWindow: function
- MD_UpdateSuppressList: function
- MD_UserCount: function
- MD_UserExists: function
- MD_UserLicenseFull: function
- MD_ValidateUser: function
- MD_ValidateUserEx: function
- MD_VerifyAccountDB: function
- MD_VerifyDomainInfo: function
- MD_VerifyMessageInfo: function
- MD_VerifyUserInfo: function
- MD_WriteDomain: function
undefined
>
```

---
[Home](Home)
