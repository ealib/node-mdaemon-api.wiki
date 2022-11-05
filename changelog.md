# `node-mdaemon-api` Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

> **NOTE**: APIs marked *NEW* do not exist in MDaemon's native SDK, but
> are made available to the Node.js developer for ease of development
> and completeness.

## 22.0.3-alpha.19 - *unreleased*

### Added

- implement MD_SetUserInfo

### Changed

- build with MDaemon 22.0.3 headers
- build with Node.js 18.12.1 headers
  
## 22.0.2-alpha.18 - 2022-08-23

### Added

- define MD_AppPassword
- implement MD_AppPasswordCreate
- implement MD_AppPasswordDelete
- implement MD_AppPasswordDeleteAll
- implement MD_AppPasswordGetAll
- implement MD_AppPasswordGetByID
- implement MD_AppPasswordRename
- implement MD_AppPasswordValidate
- implement MD_GetDomainIP
- implement MD_GetDomainIP6
- implement MD_GetMyIPAddresses

### Changed

- build with MDaemon 22.0.2 headers
- build with Node.js 16.17.0 headers
- minor optimization in MD_AppPasswordGetCount
- minor optimization in MD_GetAppDir

### Fixed

- fix MD_InvalidateAliases
  
## 22.0.2-alpha.17 - 2022-08-19

### Added

- implement MD_AttachmentLinkingDelete
- implement MD_DeleteMessageFile
- implement MD_IsDynamicPasswordStr
- implement MD_IsSecurePasswordStr
- implement MD_IsSystemAddress
- implement MD_ListReplaceMember
- implement MD_PostAppMessage
- implement MD_SendAppMessage
- implement MD_SetGhostCount
- implement MD_SetNotificationFlag
- implement MD_StripSubAddressedPath

### Changed

- small optimisation in MD_CreateAlias
- small optimisation in MD_DeleteAlias
- small optimisation in MD_DeleteAllAliases
- small optimisation in MD_InvalidateAliases
- small optimisation in MD_IsValidAlias
- small optimisation in MD_TranslateAlias

## 22.0.0-alpha.16 - 2022-07-01

### Added

- implement MD_GetSharedListMemberInfo
- implement MD_ListGetNamesByMember
- implement MD_ListIsDBReady
- implement MD_ListNotificationAddress
- implement MD_ListPassword
- implement MD_ListSetDigest
- implement MD_ListSetNomail
- implement MD_ListSetNormal
- implement MD_ListSetReadOnly
- implement MD_ListSetRealName
- implement MD_ListSubscribeNote
- implement MD_ListSuppressed
- implement MD_ListUnsubscribeNote
- implement MD_ListWriteMember
- implement MD_VerifyListInfo
- implement MD_WriteList
- implement readMailingList (**NEW**)
- implement readMailingListSync (**NEW**)

## 22.0.0-alpha.15 - 2022-06-18

### Added

- implement MD_GetListBoolKey
- implement MD_GetListLongKey
- implement MD_GetListStringKey
- implement MD_GroupCopy
- implement MD_ListDigestMBF
- implement MD_ListModerated
- implement MD_ListUpdateDomain

## 21.5.2-alpha.14 - 2022-05-14

### Added

- implement MD_ListGetReminderPath
- implement MD_ListInsertCaption
- implement MD_ListIsMember
- implement MD_ListMemberCount
- implement MD_ListPrecedenceLevel
- implement MD_ListRemoveFromAll
- implement MD_ListRemoveMember

## 21.5.2-alpha.13 - 2022-05-07

### Added

- fix enums in TypeScript file
- implement MD_ListAddMember
- implement MD_ListAllowSubscribe
- implement MD_ListArchiveCatalog
- implement MD_ListDefaultMode
- implement MD_ListEnabled
- implement MD_ListGetPathName

### Changed

- move changelog from package to wiki

## 21.5.2-alpha.12 - 2022-04-30

### Added

- implement MD_GetAccessType (**NEW**)
- implement MD_GetAllowIMAPAccess
- implement MD_GetEditIMAPRules
- implement MD_GetExtractInbound
- implement MD_GetExtractOutbound
- implement MD_GetQuotaCounts
- implement MD_GetRequireAppPassword
- implement MD_ListAllowExpn
- implement MD_ListCrackMessage
- implement MD_ListPrivate
- implement MD_SetAccessType
- implement MD_SetAllowIMAPAccess (**NEW**)
- implement MD_SetAllowPOPAccess (**NEW**)
- implement MD_SetDontExpirePassword
- implement MD_SetEditIMAPRules
- implement MD_SetEnableComAgent
- implement MD_SetEnableInstantMessaging
- implement MD_SetExemptFromAuthMatch
- implement MD_SetExtractInbound
- implement MD_SetExtractOutbound
- implement MD_SetFullName
- implement MD_SetHideFromEveryone
- implement MD_SetIsDisabled
- implement MD_SetIsForwarding
- implement MD_SetKeepForwardedMail
- implement MD_SetMailbox
- implement MD_SetRequireAppPassword

### Fixed

- fix MD_GetDomain
- fix MD_GetFullName
- fix MD_GetMailbox
- fix MD_SetFullName

### Changed

- optimize MD_SetIsFrozen

## 21.5.2-alpha.11 - 2022-04-23

### Added

- implement MD_GetCreatePlaceholderEvents
- implement MD_GetDeclineConflictingRequests
- implement MD_GetDeclineRecurringRequests
- implement MD_GetDomain
- implement MD_GetMailDir
- implement MD_SetAllowTFA
- implement MD_SetApplyDomainSignature
- implement MD_SetApplyQuotas
- implement MD_SetAutoDecode
- implement MD_SetComments
- implement MD_SetCreatePlaceholderEvents
- implement MD_SetDeclineConflictingRequests
- implement MD_SetDeclineRecurringRequests
- implement MD_SetDomain
- implement MD_SetMailDir
- implement MD_SetMaxMessageCount
- document semaphore APIs
- CHANGELOG.md created

---
> MDaemon is copyright © 1996-2022 [MDaemon Technologies Ltd.](https://www.altn.com/Company/)
---
[Home](Home)
