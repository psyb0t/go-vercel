# Changelog

All notable changes per release. Versions follow [semver](https://semver.org).

## v0.52.0, 2026-12-16

- Breaking: the numbered `UserEventPayload` types shifted again. `UserEventPayload414` loses fields such as `Env`, `Factors`, `Geolocation`, `LoginSessionId`, `Os`, `UserAgent`, `Username` and the `Via*` fields. `UserEventPayload536.Set` and `UserEventPayload536.UnmarshalJSON` are removed, and `UserEventPayload537` and `UserEvent_Payload.FromUserEventPayload590` are new.
- Breaking: the `GetOrder200JSONResponseBodyError0` variants were renumbered. `GetOrder200JSONResponseBodyError02.Details` now holds a `Tlds` list, and the code constants such as `GetOrder200JSONResponseBodyError02CodePriceMismatch` moved to other variants. `GetOrder200JSONResponseBodyError06` and `FromGetOrder200JSONResponseBodyError06` are new.
- Breaking: `UserEventPayload447` to `UserEventPayload452` change `ConnectionId` and `CertificateFingerprints` between required and optional. `UserEventPayload439`, `UserEventPayload440` and `UserEventPayload441` change their `Project` struct.
- Breaking: `RemoveProjectEnv200JSONResponseBody0`, `RemoveProjectEnv200JSONResponseBody1.System` (now a value, not a pointer) and `GetProjectBoxesResponse.JSON200` change type.
- Added `ProjectConnectionCreated`, `ProjectConnectionUpdated` and `ProjectConnectionDeleted` webhook event constants for `CreateWebhook`, `GetWebhook` and `GetWebhooks`.
- Added the `DeleteKmsIssuerPolicyParamsKindOidcGrant` constant.

## v0.51.0, 2026-12-16

- Breaking: the blob store calls take a new params argument. `Client.CreateStorageStoresBlob`, `CreateStorageStoresBlobWithBody`, `DeleteStorageStoresBlobById` and their `ClientWithResponses` and interface counterparts now take `*CreateStorageStoresBlobParams` or `*DeleteStorageStoresBlobByIdParams`. Both params types are new.
- Breaking: the numbered `UserEventPayload` types were renumbered again, so about 2800 identifiers moved or were removed. This includes `UserEventPayload534.Set` and `UserEventPayload534.UnmarshalJSON`. `UserEventPayload536.Set` and `UserEventPayload536.UnmarshalJSON` are new, and `UserEvent_Payload` gains `FromUserEventPayload588`, `FromUserEventPayload589`, `MergeUserEventPayload588` and `MergeUserEventPayload589`.
- Breaking: the project response bodies change their inline struct types. This affects `GetProjectResponse.JSON200`, `CreateProjectResponse.JSON200`, `DeleteProjectAvatarResponse.JSON200`, `GetProjects200JSONResponseBody0`, `GetProjects200JSONResponseBody1.Projects` and `GetProjects200JSONResponseBody2.Projects`.
- Breaking: the inline `JSON200` and `GetJSON200` types change on `CancelDeploymentResponse`, `GetMicrofrontendsInGroupResponse`, `GetVercelCiInvocationResponse`, `GetVercelCiInvocationTreeResponse`, `ListVercelCiInvocationAttemptsResponse` and `ListVercelCiInvocationsResponse`.
- Breaking: `OidcTokenClaims` changes type on `CreateDeployment200JSONResponseBody1`, `GetDeployment200JSONResponseBody1` and `GetDeployment200JSONResponseBody2`.
- Added a `StaticIp` field with `...StaticIpTrue` and `...StaticIpFalse` constants on log drain delivery types, for example `CreateDrain200JSONResponseBody0Delivery0.StaticIp` and `GetAllLogDrains200JSONResponseBody1Drains0Delivery0.StaticIp`.
- Added `LastAuthenticatedAt` to `AuthTokenScopes0` and `AuthTokenScopes1`, and a `read-write:blob` permission constant on `UserEventPayload391Permissions`.

## v0.50.0, 2026-12-15

- Breaking: the numbered `UserEventPayload` types were renumbered again, so fields and types moved between numbers. `UserEventPayload555.SharedWithTeamId`, `UserEventPayload555.SharedWithTeamSlug`, `UserEventPayload557.Public`, `UserEventPayload558.RemovedTeamIds`, `UserEventPayload559.ChatId`, `UserEventPayload562.Next` and `UserEventPayload564.Decision` are removed, along with their related constants and `UserEventPayload562Next0`, `UserEventPayload562Previous0` and similar types.
- Breaking: `UserEventPayload554.ProjectId` changes from `string` to `*string`. `UserEventPayload560` and `UserEventPayload564` are no longer comparable.
- Breaking: `UpdateFirewallConfigJSONBody.FromUpdateFirewallConfigJSONBody16` to `FromUpdateFirewallConfigJSONBody25` and `MergeUpdateFirewallConfigJSONBody16` to `MergeUpdateFirewallConfigJSONBody25` are removed.
- Breaking: `GetActiveAttackStatus200JSONResponseBody`, `GetActiveAttackStatus200JSONResponseBody0` and `GetActiveAttackStatus200JSONResponseBody1` are removed. `GetActiveAttackStatusResponse.JSON200` and `GetJSON200` now use an inline struct type.
- Breaking: `UpdateAttackChallengeModeJSONBody0.AttackModeEnabled` and `UpdateAttackChallengeModeJSONBody1.AttackModeEnabled` change from `bool` to named enum types.
- Breaking: the `Builder` field changes type on `CancelDeployment200JSONResponseBodyServices0`, `CancelDeployment200JSONResponseBodyServices1`, `CreateDeployment200JSONResponseBody1Services0`, `CreateDeployment200JSONResponseBody1Services1`, `GetDeployment200JSONResponseBody1Services0` and `GetDeployment200JSONResponseBody1Services1`.
- Added team firewall methods on `ClientInterface` and `ClientWithResponsesInterface`: `ListTeamFirewallConfigs`, `GetTeamFirewallConfig`, `GetTeamFirewallConfigProjects`, `PutTeamFirewallConfig`, `UpdateTeamFirewallConfig`, `ModifyTeamFirewallConfigDraft`, `ActivateTeamFirewallConfig` and `DeleteTeamFirewallConfig`, each with `WithBody` and `WithResponse` variants where they take a body.
- Added page integrity methods: `GetPageIntegrityConfig`, `PutPageIntegrityConfig`, `ListPageIntegrityItems`, `ApprovePageIntegrityItem`, `RejectPageIntegrityItem`, `BatchApprovePageIntegrityItems`, `BatchRejectPageIntegrityItems`, `BatchDeletePageIntegrityItems`, `DeletePageIntegrityResource`, `ClearPageIntegrityInventory`, `GetPageIntegrityScriptSrcPreview`, `ListSuggestedConnectSrcPatterns` and `ListSuggestedScriptApprovalPatterns`.
- Added private link endpoint methods: `CreatePrivateLinkNetworkEndpoint`, `ListPrivateLinkNetworkEndpoints`, `ReadPrivateLinkNetworkEndpoint`, `UpdatePrivateLinkNetworkEndpoint` and `DeletePrivateLinkNetworkEndpoint`.
- Added `GetRollingReleaseV2` and `GetRollingReleaseHealthChecks`, plus many new request, response and payload types for these endpoints.

## v0.49.0, 2026-12-14

- Breaking: the numbered `UserEventPayload` types were renumbered after a new payload was inserted, so fields and types moved between numbers. For example `UserEventPayload538.NextProjectCount`, `UserEventPayload539.CustomAlertTitle`, `UserEventPayload540.AlertType` and `UserEventPayload541.Destinations` are removed from those types and now appear on `UserEventPayload539`, `UserEventPayload540`, `UserEventPayload541` and `UserEventPayload543`.
- Breaking: `UserEventPayload541DestinationsEmail`, `UserEventPayload541DestinationsInApp`, `UserEventPayload541DestinationsPush`, `UserEventPayload541DestinationsUnavailable` and `UserEventPayload548Processes` are removed, along with their constants. The `UserEventPayload543Destinations*` types replace the first four.
- Breaking: `UserEventPayload543.Title` changes from `string` to `*string`. `UserEventPayload541`, `UserEventPayload551` and `UserEventPayload559` are no longer comparable.
- Breaking: `UserEventPayload556.Public` and the `UserEventPayload556Public` constants are removed.
- Added `UserEventPayload586` with `UserEvent_Payload.FromUserEventPayload586` and `UserEvent_Payload.MergeUserEventPayload586`.
- Added `UserEventPayload538.IsDefault` and `UserEventPayload538.MinimumSeverity`, and the `UserEventPayload538IsDefault` type with `UserEventPayload538IsDefaultFalse` and `UserEventPayload538IsDefaultTrue`.
- Added the `alert-investigation-severity-scope-updated` event type as `ListEventTypeNameAlertInvestigationSeverityScopeUpdated` and `ListEventTypeReplacedByAlertInvestigationSeverityScopeUpdated`. Their `Valid` methods return true for it.

## v0.48.1, 2026-12-13

- Added the `AiGatewayVirtualModelConfigModels1EffortMax` constant (value "max") for `AiGatewayVirtualModelConfigModels1Effort`. `AiGatewayVirtualModelConfigModels1Effort.Valid` now returns true for it.
- Moved the `UserEventPayload236NewPlan` constants (`UserEventPayload236NewPlanEnterprise`, `UserEventPayload236NewPlanHobby`, `UserEventPayload236NewPlanPro`) to another generated file. Names and values are unchanged.

## v0.48.0, 2026-12-12

- Breaking: `UserEventPayload533.Set` and `UserEventPayload533.UnmarshalJSON` are removed. Many numbered `UserEventPayload` types lose fields and enum constants, for example `UserEventPayload324.Mode`, `UserEventPayload324.FailureMode`, `UserEventPayload329.ActorType` and `UserEventPayload334.ChangedFields`. `UserEventPayload330` is no longer comparable and `UserEventPayload331.PrivateModel` gains `ProviderSlug`.
- Breaking: `UpdateProjectJSONBody_ConnectConfigurations_Item` and `UpdateProjectJSONBodyConnectConfigurations0` are removed. `UpdateProjectJSONBody.ConnectConfigurations` and `UpdateProjectJSONRequestBody.ConnectConfigurations` now use an inline struct with `BuildsEnabled`, `ConnectConfigurationId`, `EnvId` and `Passive`.
- Breaking: `FilterProjectEnvs200JSONResponseBody0` changes from a named type to a slice of structs.
- Breaking: the `JSON200` field and `GetJSON200` method change type on `CreateIntegrationStoreDirectResponse` and `GetMicrofrontendsGroupsResponse`, which now returns a typed struct with `Groups` instead of `map[string]interface{}`.
- Added `Filter2` KQL filter variants for drains, for example `CreateDrainJSONBodyFilterFilter2` and `CreateDrain200JSONResponseBody0FilterV2Filter2`, with `From`, `Merge` and `As` methods on the matching `Filter` union types for the create, get, list and update drain calls.

## v0.47.0, 2026-12-11

- Breaking: `UserEventPayload532.Set` and `UserEventPayload532.UnmarshalJSON` are removed, and `UserEventPayload533.Set` and `UserEventPayload533.UnmarshalJSON` are added. Many numbered `UserEventPayload` types lose fields and enum constants, for example `UserEventPayload387.AppId`, `UserEventPayload387.Permissions` and all `UserEventPayload387Permissions*` constants.
- Breaking: `UserEvent_Payload_410_Factors`, `UserEvent_Payload_489_ProjectIds` and `UserEvent_Payload_515_Data` are removed.
- Breaking: `UpdateFirewallConfigJSONBody22Value0`, `UpdateFirewallConfigJSONBody22Value1`, `UpdateFirewallConfigJSONBody22Value2` and `UpdateFirewallConfigJSONBody_22_Value` are removed, and `UpdateFirewallConfigJSONBody22.Value` changes type.
- Breaking: the `JSON200` field and `GetJSON200` method change type on `CreateProjectResponse`, `GetProjectResponse`, `UpdateProjectResponse`, `GetFirewallConfigResponse`, `PutFirewallConfigResponse`, `GetMicrofrontendsInGroupResponse` and the avatar responses. `GetProjects200JSONResponseBody0` and `GetProjects200JSONResponseBody1.Projects` also change.
- Added `Auth` to the drain delivery response types, for example `CreateDrain200JSONResponseBody0Delivery0.Auth`, with OIDC `jwt-bearer` and `token-exchange` variants.
- Added queue trigger types such as `GetDeployment200JSONResponseBody1FunctionsTriggers3`, with `From`, `Merge` and `As` methods on the matching `Triggers_Item` types for the get, create and cancel deployment responses.
- Added `UpdateFirewallConfigJSONBody23`, `UpdateFirewallConfigJSONBody24` and `UpdateFirewallConfigJSONBody25`, and `UserEventPayload583` and `UserEventPayload584`, with `From` and `Merge` methods.
- Added the `AiTranscriptsFromTeamViewer` team permission, for example `InvitedTeamMemberTeamPermissionsAiTranscriptsFromTeamViewer`.
- Raised the minimum Go version in `go.mod` to 1.26.12 and moved the `Dockerfile.dev` base image to `golang:1.26.12-trixie`, which fixes GO-2026-7049, GO-2026-7051 and GO-2026-7052 in the standard library.

## v0.46.0, 2026-12-10

- Breaking: `UserEventPayload526.Set` and `UserEventPayload526.UnmarshalJSON` are removed. Many other numbered `UserEventPayload` types lose fields and enum constants, for example `UserEventPayload323.Mode`, `UserEventPayload323.FailureMode`, `UserEventPayload332.ChangedFields` and `UserEventPayload335.Budget`.
- Breaking: `UserEventPayload328` and `UserEventPayload329` lose `PrivateModel` and are no longer comparable.
- Breaking: the `CreateWebhookJSONBodyEventsBudgetReached` constant is removed.
- Added `Credentials` to `CreateSandboxesV2JSONBody`, `CreateSandboxesV3JSONBody` and `CreateSandboxesV4JSONBody`, and to the matching request body types.
- Added `GetDeploymentsParams.Ids`.
- Added queue trigger types such as `GetDeployment200JSONResponseBody1FunctionsExperimentalTriggers3`, with `From`, `Merge` and `As` methods on the matching `ExperimentalTriggers_Item` types for the get, create and cancel deployment responses.
- Added the `ConnectorProjectDeveloper` team permission, for example `InvitedTeamMemberTeamPermissionsConnectorProjectDeveloper` and `UpdateTeamMemberJSONBodyTeamPermissionsConnectorProjectDeveloper`.
- Added event type constants such as `ListEventTypeNameAiGatewayPolicyOverrideUpdated`, `ListEventTypeNameSamlIdpMaterialPendingSet` and `ListEventTypeNameIntegrationResourceTokenSigningKeyRotated`, with matching `ListEventTypeReplacedBy` constants.
- Generated client files are regrouped, and `client_025.gen.go` is added.

## v0.45.0, 2026-12-09

- Breaking: `UserEventPayload522.Set` and `UserEventPayload522.UnmarshalJSON` are removed. Many other numbered `UserEventPayload` types lose fields and enum constants, for example `UserEventPayload311.Budget`, `UserEventPayload311.Change`, `UserEventPayload311.ScopeType`, `UserEventPayload312.Credential` and `UserEventPayload313.Changes`.
- Breaking: the element struct of `AggregateEvents200JSONResponseBodyData0` has a new optional `IsBot` field, so its anonymous struct type changes. The same kind of change applies to `AggregatePageviews200JSONResponseBodyData0`, and the `From`, `Merge` and `As` methods on the matching `_Data` types take the new type.
- Added the perimeter API: `CreatePerimeter`, `DeletePerimeter`, `GetPerimeter`, `GetPerimeterVersion`, `ListPerimeters`, `ListPerimeterVersions`, `PutPerimeter`, `RenamePerimeter` and `RollbackPerimeter`, with `WithBody` variants and `WithResponse` forms on `ClientInterface` and `ClientWithResponsesInterface`, plus their request and response types.
- Added AI gateway event constants such as `UserEventTypeAiGatewayRouterCreated`, `UserEventTypeAiGatewayAutoRouterUpdated` and the matching `ListEventTypeName` and `ListEventTypeReplacedBy` constants.
- Generated client files are regrouped, and `client_030.gen.go` is added.

## v0.44.0, 2026-12-08

- Breaking: `UserEventPayload521.Set` and `UserEventPayload521.UnmarshalJSON` are removed. Many other numbered `UserEventPayload` types lose fields such as `ProjectId`, `ProjectName`, `Name`, `Previous` and `Enabled`, with their enum constants.
- Breaking: `AuthTokenScopes0.Sudo` has a new optional `Email` field, so its anonymous struct type changes. Code that builds or assigns that struct literal must change.
- Breaking: the `ProtectionBypass1` response types lose `IsEnvVar`, `Note` and the `IsEnvVar` and `ScopeAutomationBypass` constants. This affects `CreateProject200JSONResponseBodyProtectionBypass1`, `DeleteProjectAvatar200JSONResponseBodyProtectionBypass1` and the matching update, get and microfrontends response types.
- Breaking: the `GetMicrofrontendsInGroup200JSONResponseBodyProjectsEnvContentHint0` to `ContentHint16` types and their `Type` constants are removed, along with the `ProjectsEnvDecrypted` and `ProjectsEnvTarget` types.
- Added `FromCreateProject200JSONResponseBodyProtectionBypass2` and `MergeCreateProject200JSONResponseBodyProtectionBypass2`, with equivalent `From` and `Merge` methods on the other project response `ProtectionBypass` additional-properties types.
- Generated client files are regrouped, and `client_030.gen.go` is deleted.

## v0.43.0, 2026-12-05

- Breaking: the numbered `UserEventPayload` types (`UserEventPayload10`, `UserEventPayload100` to `UserEventPayload102` and many others) are renumbered and reshaped. Many fields are removed, such as `UserEventPayload10.Action`, `UserEventPayload10.Environment`, `UserEventPayload100.Id`, `UserEventPayload100.Name` and `UserEventPayload101.Domain`. Callers that read these fields must switch to the new types.
- Breaking: `UserEventPayload10.ProjectId` and `UserEventPayload10.ProjectName` change from `*string` to `string`.
- Breaking: `UserEvent_Payload` loses `FromUserEventPayload281` and `MergeUserEventPayload281`. `UserEventPayload71` and `UserEventPayload192` lose `Set` and `UnmarshalJSON`.
- Added `UserEvent_Payload.FromUserEventPayload82`, `FromUserEventPayload570`, `MergeUserEventPayload82` and `MergeUserEventPayload570`, and `Set` and `UnmarshalJSON` on `UserEventPayload121` and `UserEventPayload521`.
- Added the `UserEventPayload101Provider` type with constants such as `UserEventPayload101ProviderGithub`, `UserEventPayload101ProviderGitlab` and `UserEventPayload101ProviderGoogle`, and the `UserEventPayload101.Provider` field.
- Added fields such as `UserEventPayload10.Namespace`, `UserEventPayload10.ScheduleId`, `UserEventPayload100.LogDrainUrl` and `UserEventPayload102.ToDeploymentId`.
- Added the list event constants `ListEventTypeNameMessageboardRestored`, `ListEventTypeNameMessageboardPrivateRestored`, `ListEventTypeReplacedByMessageboardRestored` and `ListEventTypeReplacedByMessageboardPrivateRestored`.

## v0.42.0, 2026-12-04

- Added drive snapshot endpoints: `CreateDriveSnapshot`, `CreateDriveSnapshotWithBody`, `DeleteDriveSnapshot`, `ForkDriveSnapshotV1`, `ForkDriveSnapshotV1WithBody`, `GetDriveSnapshot` and `ListDriveSnapshots` on `Client` and `ClientInterface`, with the matching `*WithResponse` methods on `ClientWithResponses` and `ClientWithResponsesInterface`. Added the `DriveSnapshot` type, the `CreateDriveSnapshotParams`, `DeleteDriveSnapshotParams`, `GetDriveSnapshotParams` and `ListDriveSnapshotsParams` types, and the matching `*Response` types and sort constants.
- Breaking: the git source and git repo unions in the deployment responses change. `CancelDeployment200JSONResponseBodyGitSource11` to `18` lose fields such as `GitUrl`, `Org`, `Repo`, `RepoId`, `Host`, `ProjectId`, `Owner` and `Slug`, and their `Type*` constants are removed. `Ref` and `Sha` become `*string`. The same applies to the `CreateDeployment`, `GetDeployment`, `GetDeployments` and `SearchRepo` response types.
- Breaking: the `Mounts` field on `CreateSandboxesV2JSONBody`, `CreateSandboxesByNameForkV2JSONBody` and `CreateSandboxesByNameForkV3JSONBody` (and the matching `JSONRequestBody` types) changes type.
- Breaking: the `Builder` field on `CancelDeployment200JSONResponseBodyServices0` and similar service types changes type.
- Breaking: the drain union types change again. The `From*` and `Merge*` methods on `GetDrains200JSONResponseBody_Drains` and `GetAllLogDrains200JSONResponseBody_1_Drains` take new element types.
- Breaking: audit log payload types change throughout. Many `UserEventPayload` types lose fields, `UserEventPayload129` and `UserEventPayload283` lose `Set` and `UnmarshalJSON`, and `UserEvent_Payload` loses `FromUserEventPayload82` and `MergeUserEventPayload82`.
- Added `AuthUserImportFlowGitProviderEntire` and `GetVercelCiRepositorySettingsParamsProviderEntire`.
- Added list event type names such as `ListEventTypeNameAdminSamlLoginProviderChanged`, `ListEventTypeNameIntegrationResourceTokenMinted`, `ListEventTypeNameMessageboardUpdated`, `ListEventTypeNameOrganizationDsyncActivate` and `ListEventTypeNameVercelCiResumed`, with matching `ListEventTypeReplacedBy*` constants.
- Generated code is redistributed across the `client_NNN.gen.go` files.

## v0.41.0, 2026-12-03

- Breaking: `CreateSecurityFirewallConfigByConfigVersionActivate` and `DeleteSecurityFirewallConfigByConfigVersion` now take a params argument (`CreateSecurityFirewallConfigByConfigVersionActivateParams`, `DeleteSecurityFirewallConfigByConfigVersionParams`). This changes the matching `WithResponse` methods, the `ClientInterface` and `ClientWithResponsesInterface` entries, and `NewCreateSecurityFirewallConfigByConfigVersionActivateRequest` and `NewDeleteSecurityFirewallConfigByConfigVersionRequest`.
- Breaking: the `tty build logs` field `TtyBuildLogs` is removed from `CreateDeployment200JSONResponseBody1`, and the `CancelDeployment200JSONResponseBodyTtyBuildLogs` types and constants are removed.
- Breaking: the response bodies for `CancelDeploymentResponse`, `CreateSecurityFirewallConfigByConfigVersionActivateResponse`, `PutFirewallConfigResponse`, `EditRedirectResponse`, `StageRedirectsResponse`, `RestoreRedirectsResponse` and `UpdateVersionResponse` change type, so `JSON200` and `GetJSON200` differ. `DeleteRedirects200JSONResponseBody0`, `1` and `2` change their `Version` field type.
- Breaking: audit log payload types change. `UserEventPayload100.Data` becomes a struct, and fields are removed from `UserEventPayload101`, `UserEventPayload102` (now not comparable), `UserEventPayload103` and `UserEventPayload104`. `UserEventPayload128` and `UserEventPayload282` lose `Set` and `UnmarshalJSON`, and `UserEvent_Payload` loses `FromUserEventPayload138` and `MergeUserEventPayload138`.
- Added list event type names such as `ListEventTypeNameAlertGroupAcknowledged`, `ListEventTypeNameAlertGroupMuted`, `ListEventTypeNameAlertGroupUnmuted` and `ListEventTypeNameMessageboardDeleted`.
- Generated code is redistributed across the `client_NNN.gen.go` files, and `client_030.gen.go` is added.

## v0.40.0, 2026-12-02

- Breaking: the conditional bypass endpoints are removed. `CreateConditionalBypass`, `CreateConditionalBypassWithBody`, `UpdateConditionalBypass`, `UpdateConditionalBypassWithBody`, `GetConditionalBypass` and `DeleteConditionalBypass` are gone from `Client` and `ClientInterface`, as are the matching `*WithResponse` methods on `ClientWithResponses` and `ClientWithResponsesInterface`. The `CreateConditionalBypass200JSONResponseBody...` types and constants are removed too.
- Added `ResolveConfiguration` and `ResolveConfigurationWithBody` on `ClientInterface`, with `ResolveConfigurationWithResponse` and `ResolveConfigurationWithBodyWithResponse` on `ClientWithResponsesInterface`. Added `NewResolveConfigurationRequest`, `NewResolveConfigurationRequestWithBody`, `ParseResolveConfigurationResponse`, `ResolveConfigurationJSONBody`, `ResolveConfigurationJSONRequestBody` and `ResolveConfigurationResponse`.
- Breaking: the drain union types change. The `From*` and `Merge*` methods on `GetDrains200JSONResponseBody_Drains` and `GetAllLogDrains200JSONResponseBody_1_Drains` take new element types. `GetDrainResponse.JSON200` and `GetJSON200` change type.
- Breaking: the project response bodies change type. This affects `JSON200` and `GetJSON200` on `CreateProjectResponse`, `GetProjectResponse`, `UpdateProjectResponse`, `UploadProjectAvatarResponse`, `DeleteProjectAvatarResponse`, `GetMicrofrontendsInGroupResponse` and `UpdateMicrofrontendsResponse`, and `GetProjects200JSONResponseBody2.Projects`.
- Breaking: audit log payload types change. `UserEventPayload541` to `549` lose fields such as `ProtectionEnabled`, `Vulnerabilities`, `Configuration`, `Cadence`, `Tier` and `ChatId`, and `UserEventPayload543.Peering` and `UserEventPayload545.Team` change type. `UserEventPayload400ToWorkos` is removed.
- Generated code is redistributed across the `client_NNN.gen.go` files, and `client_030.gen.go` is deleted.

## v0.39.0, 2026-12-01

- Breaking: the audit log event payload types `UserEventPayloadNNN` are renumbered and reshaped. `UserEventPayload281` loses `Set` and `UnmarshalJSON`, and `UserEventPayload248`, `250` to `254` and `256` lose fields such as `OrganizationSlug`, `TargetUser`, `Avatar`, `Slug`, `DirectoryId` and `TeamId`. Matching `UserEvent_Payload_NNN_*` helper types are removed.
- Added `UserEventPayload282` with `Set` and `UnmarshalJSON`, and `UserEvent_Payload.FromUserEventPayload558` to `561` with the matching `Merge*` methods.
- Breaking: the element type of `AggregateEvents200JSONResponseBodyData0` and `AggregatePageviews200JSONResponseBodyData0` changes, so the `As*`, `From*` and `Merge*` methods on `AggregateEvents200JSONResponseBody_Data` and `AggregatePageviews200JSONResponseBody_Data` change signature. Added `BotCategory`, `BotName` and `BotStatus` to these rows and to `CountEvents200JSONResponseBodyData0` and `CountPageviews200JSONResponseBodyData0`.
- Breaking: the `Builder` field of `CancelDeployment200JSONResponseBodyServices0` and `Services1`, and the `CreateDeployment` and `GetDeployment` equivalents, changes type. Added `Image` and `Proxy` to the `Services1` types, with `ProxyMatcher0` and `ProxyMatcher1` types.
- Breaking: `ListOrganizationsResponse.JSON200` and `GetJSON200` change type because `Organization` gains `RequiresAuthentication`. Added `OrganizationRequiresAuthentication` with `True` and `False` constants.
- Added `ListEventTypeName` and `ListEventTypeReplacedBy` constants for project transfer request events and `OrganizationAdminGrant`, for example `ListEventTypeNameProjectTransferRequestAccepted`.
- Generated code is redistributed across the `client_NNN.gen.go` files.

## v0.38.1, 2026-11-27

- Updated the doc comments of `UpdateTeamMember`, `UpdateTeamMemberWithBody`, `UpdateTeamMemberWithResponse` and `UpdateTeamMemberWithBodyWithResponse`. A pending membership superseded by Directory Sync cannot receive direct v0 roles.
- Added doc comments to the `Code` field of `CreateProjectTransferRequestResponse.JSON200`, `GetJSON200` and `ParseCreateProjectTransferRequestResponse`. The code accepts the project transfer request.
- No exported API changes.

## v0.38.0, 2026-11-26

- Breaking: the `Fallthrough3` and `RulesOutcome3` experiment variants are removed from flag responses, with their `Type` enums and `Experiment` constants. Affected: `FlagEnvironmentsFallthrough3`, `FlagEnvironmentsRulesOutcome3`, `CreateFlag201JSONResponseBodyEnvironmentsFallthrough3`, `UpdateFlag200JSONResponseBodyEnvironmentsRulesOutcome3` and the `ListFlagVersions200JSONResponseBody` equivalents.
- Breaking: the matching `As*`, `From*` and `Merge*` methods are removed, for example `Flag_Environments_Fallthrough.AsFlagEnvironmentsFallthrough3` and `Flag_Environments_Rules_Outcome.MergeFlagEnvironmentsRulesOutcome3`.
- Breaking: `CreateSpeedInsightsToggleResponse.JSON200` and `GetJSON200` gain a `Changed` field, which changes the anonymous struct type.
- Added `DoNotInheritDefaultAppManagedRules` to the microfrontends settings in project responses, for example `GetProject200JSONResponseBodyMicrofrontends1` and `UpdateProject200JSONResponseBodyMicrofrontends1`, and to `UpdateMicrofrontendsJSONBody` and `UpdateMicrofrontendsJSONRequestBody`. Each has a `...DoNotInheritDefaultAppManagedRules` bool enum type with `True` and `False` constants.
- Added `CreateSpeedInsightsToggle200JSONResponseBodyChanged` with `True` and `False` constants.
- Generated code is redistributed across the `client_NNN.gen.go` files, and `client_030.gen.go` is removed.

## v0.37.0, 2026-11-25

- Breaking: `AiGatewayVirtualModelConfig.SelectorOptions` gains an `Intelligence` field, which changes its anonymous struct type.
- Breaking: `AuthUser.ResourceConfig` gains `MessageboardAttachmentBytes`, `MessageboardChannelsPerBoard`, `MessageboardMessages` and `MessageboardStoredAttachmentBytes`, which changes its anonymous struct type.
- Breaking: the `BuildMachineTypeN14cpu28gb` constants are removed from project responses, for example `GetProject200JSONResponseBodyResourceConfigBuildMachineTypeN14cpu28gb` and `UpdateProject200JSONResponseBodyDefaultResourceConfigBuildMachineTypeN14cpu28gb`.
- Breaking: `UserEventPayload` types are renumbered again. Many lose methods such as `UserEventPayload127.Set`, `UserEventPayload127.UnmarshalJSON`, `UserEventPayload280.Set` and `UserEventPayload280.UnmarshalJSON`. `UserEvent_Payload.FromUserEventPayload137` and `UserEvent_Payload.MergeUserEventPayload137` are removed.
- Added `AiGatewayVirtualModelConfig.AutoRouterDefaultVersion` and `AiGatewayVirtualModelConfigSelectorIntelligence`.
- Added `AiGatewayVirtualModelConfigModels1.Effort` with the `AiGatewayVirtualModelConfigModels1Effort` enum: `None`, `Minimal`, `Low`, `Medium`, `High` and `Xhigh`.
- Added `BuildMachineTypeElastic` constants for project responses, for example `GetProject200JSONResponseBodyResourceConfigBuildMachineTypeElastic`.
- Added `ListEventTypeNameFlagsLayerCreated`, `ListEventTypeNameFlagsLayerUpdated`, `ListEventTypeNameFlagsLayerDeleted` and the matching `ListEventTypeReplacedByFlagsLayer*` and `UserEventTypeFlagsLayer*` constants.

## v0.36.0, 2026-11-24

- Breaking: `CreateFlagJSONBody.Environments` and `CreateFlagJSONRequestBody.Environments` change from a map to a struct with fixed `Development`, `Preview` and `Production` fields. The shared `CreateFlagJSONBodyEnvironments*` and `CreateFlagJSONBody_Environments_*` helper types are replaced by per-environment ones such as `CreateFlagJSONBody_Environments_Development_Fallthrough`.
- Breaking: `CreateSdkKeyJSONBodySdkKeyTypeClient` and `CreateSdkKeyJSONBodySdkKeyTypeMobile` are removed.
- Breaking: `UserEventPayload` types are renumbered again and many lose methods such as `UserEventPayload125.Set`, `UserEventPayload125.UnmarshalJSON`, `UserEventPayload277.Set` and `UserEventPayload277.UnmarshalJSON`. `UserEvent_Payload_136_Job` and `UserEvent_Payload_185_Target` are removed.
- Breaking: `ClientInterface` and `ClientWithResponsesInterface` gain `LookupEdgeConfigToken` and `LookupEdgeConfigTokenWithResponse`, so custom implementations must add them.
- Breaking: `GetAccountInfoResponse.JSON200` gains a `Contacts` list of email and optional name entries.
- Added `Client.LookupEdgeConfigToken`, `ClientWithResponses.LookupEdgeConfigTokenWithResponse`, `NewLookupEdgeConfigTokenRequest`, `ParseLookupEdgeConfigTokenResponse`, `LookupEdgeConfigTokenParams` and `LookupEdgeConfigTokenResponse`.
- Added the `AutoPausedDeliveryErrors` disabled reason constants for log drain responses, for example `CreateDrain200JSONResponseBody0DisabledReasonAutoPausedDeliveryErrors`.

## v0.35.0, 2026-11-24

- Breaking: `ListAuthTokens`, `ListAuthTokensWithResponse` and `NewListAuthTokensRequest` take a new `*ListAuthTokensParams` argument, with `Kind` and `Status` filters. The matching `ClientInterface` and `ClientWithResponsesInterface` methods change the same way.
- Added `AuthToken.Kind` and the `AuthTokenKind` enum with `AuthTokenKindAccessToken`, `AuthTokenKindApp`, `AuthTokenKindOther` and `AuthTokenKindSignInSession`.
- Added `AppliesTo` (`team` or `user`) to `AiGatewayBudgetDefault`, `UpsertAiGatewayBudgetDefaultJSONBody` and `UpsertAiGatewayBudgetDefaultJSONRequestBody`, and `AiGatewayBudget.ExpiresAt`.
- Breaking: `UserEventPayload` types are renumbered again and many lose fields and enum types. For example `UserEventPayload392.KeyId`, `UserEventPayload393.SigningEnabled`, `UserEventPayload408.Username` and `UserEventPayload400.Verified` are removed.
- Breaking: `UserEventPayload392.ConnectionId`, `UserEventPayload392.ActorType` and `UserEventPayload396.ProjectId` become pointers, `UserEventPayload404.Uid` becomes `string`, and `UserEventPayload398` and `UserEventPayload408` are no longer comparable.
- Breaking: the budget structs in `UserEventPayload31`, `UserEventPayload33`, `UserEventPayload35` and `UserEventPayload36` gain `ExpiresAt`, and the `UserEventPayload35` ones also gain `AppliesTo`.
- Added `UserEvent_Payload.FromUserEventPayload552` and `MergeUserEventPayload552`.
- Added webhook event type constants `ListEventTypeNameSamlLoginProviderChanged` and `ListEventTypeNameSandboxAiGatewayCredentialsConfigured`, with matching `ListEventTypeReplacedBy` constants.

## v0.34.0, 2026-11-21

- Breaking: `UpsertAiGatewayBudgetJSONBody.LimitAmount` and `UpsertAiGatewayBudgetJSONRequestBody.LimitAmount` change from `float32` to `*float32`.
- Breaking: `AiGatewayBudgetList.DefaultCoveredCounts` gains an optional `App` field of type `*float32`, so code that builds or compares the anonymous struct must change.
- Added the `app` scope type for AI gateway budgets: `AiGatewayBudgetScopeTypeApp`, `AiGatewayBudgetDefaultScopeTypeApp`, `ListAiGatewayBudgetsParamsScopeTypeApp`, `ArchiveAiGatewayBudgetParamsScopeTypeApp`, `UpsertAiGatewayBudgetJSONBodyScopeTypeApp` and related default scope constants.
- Added `AppId` to `ArchiveAiGatewayBudgetParams`, `UpsertAiGatewayBudgetJSONBody` and `UpsertAiGatewayBudgetJSONRequestBody`, and `IncreaseBy` to the two upsert bodies.
- Breaking: many `UserEventPayload` types are renumbered and lose fields and enum types. For example `UserEventPayload245.Avatar`, `UserEventPayload246.Name`, `UserEventPayload246.Slug`, `UserEventPayload247.Domain` and the `UserEventPayload249` directory sync and `Next` role fields are removed.
- Breaking: `UserEventPayload275` loses `Set` and `UnmarshalJSON`. `UserEventPayload253` and `UserEventPayload254` are no longer comparable.
- Added `UserEventPayload277.Set`, `UserEventPayload277.UnmarshalJSON`, `UserEvent_Payload.FromUserEventPayload550`, `FromUserEventPayload551`, `MergeUserEventPayload550` and `MergeUserEventPayload551`.
- Added webhook event type constants `ListEventTypeNameOrganizationAdminInviteRevoked` and `ListEventTypeNameOrganizationAdminRemoved`, with matching `ListEventTypeReplacedBy` constants.

## v0.33.0, 2026-11-20

- Breaking: `Client.ListContractCommitments`, `ClientWithResponses.ListContractCommitmentsWithResponse`, `NewListContractCommitmentsRequest`, `ParseListContractCommitmentsResponse`, `ListContractCommitmentsParams` and `ListContractCommitmentsResponse` are removed, along with the matching `ClientInterface` and `ClientWithResponsesInterface` methods.
- Added `Client.SignFlagOverrides`, `Client.SignFlagOverridesWithBody`, `ClientWithResponses.SignFlagOverridesWithResponse`, `ClientWithResponses.SignFlagOverridesWithBodyWithResponse`, `NewSignFlagOverridesRequest`, `NewSignFlagOverridesRequestWithBody` and `ParseSignFlagOverridesResponse`. Custom implementations of the two interfaces must add the new methods.
- Breaking: many `UserEventPayload` types lose fields and enum types. For example `UserEventPayload100.Id`, `UserEventPayload107.PrNumber`, `UserEventPayload108.Next` and the `UserEventPayload128` password protection fields are removed.
- Breaking: `UserEventPayload124` and `UserEventPayload274` lose `Set` and `UnmarshalJSON`. `UserEvent_Payload.FromUserEventPayload134` and `UserEvent_Payload.MergeUserEventPayload134` are removed.
- Breaking: the `JSON200` field and `GetJSON200` method of `GetTeamAccessRequestResponse` and `GetTeamMembersResponse` change type. The access request `joinedFrom` object gains `SsoIdFingerprint`.
- Added `ExpiryNotificationLeadTime` to the sandbox create and fork request bodies and to `NamedSandbox`. Added `Session.StopReason` with `SessionStopReason`.
- Added webhook event types `SandboxSessionStarted`, `SandboxSessionStopped` and `SandboxSessionExpiring`, plus many new `ListEventTypeName` constants.

## v0.32.0, 2026-11-19

- Breaking: payload types of `UserEvent_Payload` are renumbered. `UserEventPayload100` to `UserEventPayload125` and many later types gain or lose fields. For example `UserEventPayload100.Id` changes from `string` to `*string`, `UserEventPayload101.Cn` is removed and `UserEventPayload106.PrNumber` is removed.
- Breaking: `UserEventPayload107` loses `Next`, `Previous` and the `UserEventPayload107NextEnabled` and `UserEventPayload107PreviousEnabled` enum types. `UserEventPayload127` loses its password protection fields and enum types.
- Breaking: `UserEventPayload123` loses `Get`, `Set`, `MarshalJSON`, `UnmarshalJSON` and `AdditionalProperties`. `UserEventPayload273` loses `Set` and `UnmarshalJSON`.
- Breaking: `UserEvent_Payload.FromUserEventPayload133` and `UserEvent_Payload.MergeUserEventPayload133` are removed.
- Breaking: several nested types are removed, for example `UserEvent_Payload_134_Job`, `UserEvent_Payload_231_Factors` and `UserEvent_Payload_535_Next`.
- Breaking: `UserEventTypeProjectRollingReleaseSuggestedActionsGenerated`, `ListEventTypeNameProjectRollingReleaseSuggestedActionsGenerated` and `ListEventTypeReplacedByProjectRollingReleaseSuggestedActionsGenerated` are removed.
- Added `ListEventTypeNameAiAgentUsageBillingConsent`, `ListEventTypeNameAiGatewayInferenceHooksHeadersCleared`, `ListEventTypeNameAiGatewayInferenceHooksHeadersUpdated` and `ListEventTypeNameAiVerification`, with matching `ListEventTypeReplacedBy...` constants.
- Added the webhook event constants `...EventsPageIntegrityConnectSrcDetected`, `...HeaderChanged`, `...RuntimeWarningDetected`, `...ScriptChanged` and `...ScriptDetected` for `CreateWebhook`, `GetWebhook` and `GetWebhooks` request and response bodies.

## v0.31.0, 2026-11-18

- Added the organization directory sync group calls `ListOrganizationDsyncGroups`, `GetOrganizationDsyncGroup`, `PutOrganizationDsyncGroup`, `PutOrganizationDsyncGroupWithBody`, `DeleteOrganizationDsyncGroup`, `PutOrganizationTeamDsync` and `PutOrganizationTeamDsyncWithBody` on `Client`, with `...WithResponse` variants on `ClientWithResponses` and matching `ClientInterface` and `ClientWithResponsesInterface` methods. New types include `GetOrganizationDsyncGroupParams`, `DeleteOrganizationDsyncGroupParams` and their response types.
- Added `AuthUserResourceConfigEnableMessageboardPrivateBoards`, `ConnectConnectorUpdateResult.UninstallNeeded`, `CreateKmsIssuer201JSONResponseBodyDiscoveryLayoutIntegrations` and `ListEventTypeNameAlertGroupDetected`, `ListEventTypeNameAlertGroupInvestigationCompleted` and `ListEventTypeNameAlertGroupPublished`. Deployment responses gain `...BuilderConfigSchedulesEntrypoint` enum types.
- Breaking: `UpdateFlagSettingsJSONBody.Enabled` and `UpdateFlagSettingsJSONRequestBody.Enabled` are removed.
- Breaking: the fields and enum types of `UserEventPayload518` to `UserEventPayload525` and later payload types are removed, for example `UserEventPayload518.Enabled`, `UserEventPayload519.CiEnabled` and `UserEventPayload525Cadence`. `UserEventPayload15.Name` changes from `string` to `*string`. Several `UserEvent_Payload_531_*` and `UserEvent_Payload_532_*` types are removed.
- Breaking: the anonymous struct types of `AuthUser.ResourceConfig`, `CancelDeploymentResponse.JSON200`, `CreateIntegrationStoreDirectResponse.JSON200`, `GetBillingPlansResponse.JSON200` and `SearchVercelCiLogsResponse.JSON200` change, as do their `GetJSON200` methods.
- Breaking: the `Builder` and `Functions` fields of the deployment service types, such as `CancelDeployment200JSONResponseBodyServices1.Builder` and `GetDeployment200JSONResponseBody1Services1.Functions`, change type in the cancel, create and get deployment responses.

## v0.30.0, 2026-11-17

- Breaking: `CreateAiGatewayRule`, `UpdateAiGatewayRule`, `CreateAiGatewayVirtualModelConfig`, `UpdateAiGatewayVirtualModelConfig` and `UpdateAiGatewayVirtualModelConfigBySlug` on `Client` now take a JSON body argument (for example `CreateAiGatewayRuleJSONRequestBody`) before the editor functions. The matching `...WithResponse` methods on `ClientWithResponses` and the `ClientInterface` methods change the same way.
- Added `CreateAiGatewayRuleWithBody`, `UpdateAiGatewayRuleWithBody`, `CreateAiGatewayVirtualModelConfigWithBody`, `UpdateAiGatewayVirtualModelConfigWithBody` and `UpdateAiGatewayVirtualModelConfigBySlugWithBody`, with `...WithBodyWithResponse` variants, for raw request bodies.
- Added the body types `CreateAiGatewayRuleJSONBody`, `CreateAiGatewayRuleJSONRequestBody` and `CreateAiGatewayVirtualModelConfigJSONBody`, with their enum constants, and matching types for the update calls.
- Breaking: the `RollingReleaseGate` action, checks type, dry run and enabled enum types and constants are removed from the project responses, for example `GetProject200JSONResponseBodyRollingReleaseGateAction` and `CreateProject200JSONResponseBodyRollingReleaseGateActionPause`. `GetProjectResponse.JSON200`, `GetProjectsResponse` bodies such as `GetProjects200JSONResponseBody0` and `GetMicrofrontendsInGroupResponse.JSON200` change type.
- Breaking: about 3900 exported identifiers are removed, mostly `UserEventPayload` types, fields and methods and `UserEvent_Payload_NNN_...` types, because numbering shifted again. `UserEventPayload122` and `UserEventPayload271` lose `Set` and `UnmarshalJSON`, and `UserEvent_Payload` loses `FromUserEventPayload132` and `MergeUserEventPayload132`.
- Added about 4000 identifiers, mostly renumbered `UserEventPayload` types. `UserEventPayload123` and `UserEventPayload273` gain `Set` and `UnmarshalJSON`, and `UserEvent_Payload` gains `FromUserEventPayload131`, `MergeUserEventPayload131` and the methods for `UserEventPayload532` to `UserEventPayload541`.
- Generated from spec version 0.0.1.

## v0.29.0, 2026-11-16

- Breaking: `GetDeploymentEventsResponse.JSON200` and `GetJSON200` change from `*[]*GetDeploymentEvents200JSONResponseBody_Item` to `*[]GetDeploymentEvents200JSONResponseBody_Item`.
- Breaking: about 4700 `UserEventPayload` types, fields and methods are removed or changed because numbering shifted. For example `UserEventPayload10` loses `BoardId`, `GrantId` and `OperationId`, `UserEventPayload100.Cns` becomes `[]string` and `UserEventPayload100.Cn` is removed, and `UserEventPayload102` loses `Next`, `Previous` and its `Next...` and `Previous...` enum types. Several of these types are no longer comparable.
- Breaking: `UserEventPayload119` and `UserEventPayload268` lose `Set` and `UnmarshalJSON`, and `UserEvent_Payload` loses `FromUserEventPayload131` and `MergeUserEventPayload131`. `UserEventPayload122` and `UserEventPayload271` gain `Set` and `UnmarshalJSON`.
- Added `FromUserEventPayload` and `MergeUserEventPayload` methods on `UserEvent_Payload` for `UserEventPayload128` and `UserEventPayload528` to `UserEventPayload531`.
- Added the origin constants `AuthTokenScopes0OriginClaude` and `AuthTokenScopes1OriginClaude`.
- Added the `TierCritical` constants for project response bodies, such as `GetProject200JSONResponseBodyTierCritical` and `CreateProject200JSONResponseBodyTierCritical`.
- Added event type constants `ListEventTypeName...` and `ListEventTypeReplacedBy...` for AI Gateway inference hooks (`...AiGatewayInferenceHooksToggled`, `...EndpointUpdated`, `...SettingsUpdated`, `...Removed`), connector requests (`...ConnectApproveConnectorRequest`, `...Delete...`, `...Provision...`, `...Reject...`, `...Submit...`, `...Update...`, `...Withdraw...`) and `...VercelCiRepositoryGithubRunnersUpdated`.
- Generated from spec version 0.0.1.

## v0.28.1, 2026-11-14

- Added `UserEventPayload351.BudgetId` and `UserEventPayload351.BudgetScope`.
- Added the enum type `UserEventPayload351BudgetScope` with the constants `UserEventPayload351BudgetScopeOrganization`, `UserEventPayload351BudgetScopeProduct`, `UserEventPayload351BudgetScopeProject` and `UserEventPayload351BudgetScopeTeam`, and its `Valid` method.
- Moved generated enum definitions between `client_NNN.gen.go` files, and added `client_011.gen.go`. No exported identifiers change because of this.
- Generated from spec version 0.0.1.

## v0.28.0, 2026-11-13

- Breaking: `CreateConnectorAuthorizationRequest`, `CreateConnectorAuthorizationRequestWithBody`, `GetConnectorToken` and `GetConnectorTokenWithBody` on `Client` take a new params argument (`*CreateConnectorAuthorizationRequestParams` or `*GetConnectorTokenParams`) after the second argument. The `...WithResponse` variants on `ClientWithResponses`, both client interfaces and the `NewCreateConnectorAuthorizationRequestRequest` and `NewGetConnectorTokenRequest` builders change the same way.
- Breaking: the `CreatedBy` and `UpdatedBy` unions on `ConnectConnector` and `ConnectConnectorCreateResult` gain a third variant (`...CreatedBy2`, `...UpdatedBy2`, with `As`, `From` and `Merge` methods). The old `...CreatedBy0TypeUser`, `...CreatedBy1TypeProject` and `...CreatedBy1Environment*` types and constants are removed or renumbered, and `...TypeApp` and `...TypeUser` constants are added.
- Breaking: about 2000 `UserEventPayload` types and members are removed or changed. Numbering shifted, so `UserEventPayload267` loses `Set`, `UnmarshalJSON`, `Pattern`, `ProjectName` and `AdditionalProperties`, and `Justification` becomes `*string`. It gains `HeaderName` and `Kind`.
- Breaking: the anonymous struct types of `DeliveryStats` on `CreateDrain200JSONResponseBody0` and `...Body1`, of `JSON200` and `GetJSON200` on `CreateProjectResponse`, `DeleteProjectAvatarResponse` and `GetDrainResponse`, and the `Drains0` and `Drains1` types in `GetDrains` and `GetAllLogDrains` responses changed.
- The generated client files are regenerated from OpenAPI spec 0.0.1, with new files for added types.

## v0.27.0, 2026-11-12

- Breaking: removed `GetConfiguration200JSONResponseBody2`, its enum types and constants (`DisabledReason`, `InstallationType`, `Source`, `Status`, `Type`), and the methods `AsGetConfiguration200JSONResponseBody2`, `FromGetConfiguration200JSONResponseBody2` and `MergeGetConfiguration200JSONResponseBody2` on `GetConfiguration200JSONResponseBody`.
- Breaking: replaced the anonymous struct type of `BuyCredits200JSONResponseBody1PurchaseIntentConfiguration6.Options` with the union type `BuyCredits200JSONResponseBody_1_PurchaseIntent_Configuration_6_Options`, built from the new `...Options0` and `...Options1` types. The old `...OptionsFromPlanPlanItemPricesPriceModel` and `...OptionsPlanItemPricesPriceModel` types are removed, and `BuyCredits200JSONResponseBody1PurchaseIntentConfiguration6` is no longer comparable.
- Breaking: changed the anonymous struct types of `JSON200` and `GetJSON200` on `CreateProjectResponse`, `GetProjectResponse`, `UpdateProjectResponse`, `DeleteProjectAvatarResponse`, `UploadProjectAvatarResponse`, `UpdateMicrofrontendsResponse` and `GetMicrofrontendsInGroupResponse`, and of `GetProjects200JSONResponseBody2.Projects`.
- Breaking: `ListPromoteAliases200JSONResponseBody1.Aliases[].Status` is now the enum `ListPromoteAliases200JSONResponseBody1AliasesStatus` (`Pending`, `Completed`, `Failed`) instead of `string`.
- Breaking: reshaped `UserEventPayload36`, `UserEventPayload37`, `UserEventPayload38` and `UserEventPayload39`. `UserEventPayload36.Credential`, `UserEventPayload37.Changes`, `UserEventPayload38.Added`, `Changed` and `Removed`, and `UserEventPayload39.Enabled` are removed. `UserEventPayload36.Enabled`, `UserEventPayload38.Changes`, and `UserEventPayload39.Added`, `Changed`, `Credential` and `Removed` are added. `UserEventPayload39` is no longer comparable.
- Added `Team.DirectorySyncSource`, `Team.DirectorySyncType` and the same fields on `TeamLimited`, with the enums `TeamDirectorySyncSource` and `TeamLimitedDirectorySyncSource` (`None`, `Organization`, `Team`).
- Added the event types `ListEventTypeNameAiGatewayMemberBudgetChanges`, `ListEventTypeReplacedByAiGatewayMemberBudgetChanges` and `UserEventTypeAiGatewayMemberBudgetChanges`, plus `None` scope constants on `UserEventPayload414`.
- Added the parameter types `CreateAiGatewayByokCredentialParams`, `ListAiGatewayByokCredentialsParams`, `ListFlagLabelsParams` and `ListFlagLabelCountsParams`, and new `Valid` methods on many generated enum types.
- Generated from spec version 0.0.1.

## v0.26.0, 2026-11-11

- Breaking: added a `*GetDomainsRecordsByRecordIdParams` argument to `GetDomainsRecordsByRecordId` and `GetDomainsRecordsByRecordIdWithResponse` on `Client`, `ClientWithResponses` and both interfaces.
- Breaking: added a `*ReplaceDomainsByDomainRecordsParams` argument to `ReplaceDomainsByDomainRecords` and `ReplaceDomainsByDomainRecordsWithResponse` on the same types.
- Breaking: removed `(*UserEventPayload117).Set`, `(*UserEventPayload117).UnmarshalJSON`, `(*UserEventPayload264).Set`, `(*UserEventPayload264).UnmarshalJSON`, `(*UserEvent_Payload).FromUserEventPayload128` and `MergeUserEventPayload128`. Added the matching methods on `UserEventPayload119`, `UserEventPayload267` and `UserEventPayload126`.
- Breaking: reshaped many `UserEventPayload` types again, now up to `UserEventPayload523`, with new `From` and `Merge` methods on `UserEvent_Payload` for `UserEventPayload521` to `UserEventPayload523`. Fields and types are added and removed, for example `UserEventPayload10.GrantId`, `UserEventPayload100.Cn` and `UserEventPayload102.Next`.
- Breaking: changed the anonymous struct type of `AuthUser.AccountUpdateContext`, which gains an `OrphanSsoTeam` field, and of `CreateProjectResponse.GetJSON200` and other project response bodies.
- Added the event types `ListEventTypeNameFlagsOverridesSigned`, `ListEventTypeNameAiGatewaySystemCredentialFallbackOptOutToggled` and the `ListEventTypeNameMessageboard...` grant and project constants, with their `ListEventTypeReplacedBy...` counterparts.
- Raised the minimum Go version in `go.mod` to 1.26.11, which fixes the `net/http` vulnerability GO-2026-6859 reported by govulncheck. The development image and setup docs use the same version.
- Generated from spec version 0.0.1.

## v0.25.0, 2026-11-10

- Breaking: removed `Team.DisableHardAutoBlocks` and its types `TeamDisableHardAutoBlocks0`, `TeamDisableHardAutoBlocks1`, `TeamDisableHardAutoBlocks1False`, `TeamDisableHardAutoBlocks1True` and `Team_DisableHardAutoBlocks`.
- Breaking: changed `GetSecurityFirewallEventsParams.StartTimestamp`, `EndTimestamp` and `Limit` from `*float32` to `*int`. `GetSecurityFirewallEventsSummaryParams.StartTimestamp` and `EndTimestamp` changed the same way.
- Breaking: changed the anonymous struct types of `GetDomainVerificationRecordResponse.JSON200` and `GetJSON200`, and of the `Builder` field on the `Services0` and `Services1` types of `CancelDeployment200JSONResponseBody`, `CreateDeployment200JSONResponseBody1` and `GetDeployment200JSONResponseBody1`.
- Breaking: reshaped many `UserEventPayload` types again, now up to `UserEventPayload520`. Fields and their enum types and constants are removed, for example `UserEventPayload378.SnapshotId`, `UserEventPayload381.Verified`, `UserEventPayload386.ProjectId` and `UserEventPayload389.ViaGithub`. `UserEventPayload379` and `UserEventPayload385` are no longer comparable.
- Breaking: changed field types, for example `UserEventPayload385.Uid` from `*string` to `string`, `UserEventPayload477.Reason` from `string` to `*string` and `UserEventPayload426Enabled` from `string` to `bool`.
- Breaking: renamed helper types, for example `UserEvent_Payload_384_Name` to `UserEvent_Payload_385_Name`, and removed `UserEvent_Payload_455_Next_AdditionalProperties`.
- Added the drive endpoints `ListDrivesV1`, `GetDriveV1`, `GetOrCreateDriveV1`, `ForkDriveV1` and `DeleteDriveV1` on `Client` and `ClientInterface`, with `WithBody` variants where the request has a body. `ClientWithResponses` and `ClientWithResponsesInterface` get the matching `...WithResponse` methods.
- Added the types for those endpoints, for example `ListDrivesV1Params`, `ListDrivesV1ParamsSortBy`, `GetOrCreateDriveV1JSONBody`, `GetOrCreateDriveV1JSONBodyRegion`, `ForkDriveV1JSONRequestBody` and the `...Response` types.
- Added the field `KmsKeyId` to `CreateDrainJSONBodyDelivery2`, `UpdateDrainJSONBodyDelivery2` and the `Delivery3` types in the drain response bodies, for example `GetDrain200JSONResponseBodyDelivery3.KmsKeyId`.
- Added the event type `UserEventTypeSandboxNpmCredentialsConfigured` and `ListEventTypeNameSandboxNpmCredentialsConfigured`.
- Generated from spec version 0.0.1.

## v0.24.0, 2026-11-09

- Breaking: removed `(*UserEventPayload262).Set` and `(*UserEventPayload262).UnmarshalJSON`. Added `(*UserEventPayload264).Set` and `(*UserEventPayload264).UnmarshalJSON`.
- Breaking: reshaped many `UserEventPayload` types again. Fields and their enum types and constants are removed, for example `UserEventPayload160.SrcImages`, `UserEventPayload164.EdgeConfigDigest`, `UserEventPayload168.FromAccount`, `UserEventPayload175.ProjectId` and `UserEventPayload179.Value`. `UserEventPayload162`, `UserEventPayload163`, `UserEventPayload172` and others are no longer comparable.
- Breaking: changed field types, for example `UserEventPayload167.EdgeConfigDigest` from `*string` to `string`, `UserEventPayload178.Key` from `string` to `*string`, and `UserEventPayload179.ProjectId` from `*[]string` to `*string`.
- Breaking: removed helper types such as `UserEvent_Payload_175_Target`, `UserEvent_Payload_221_Factors` and `UserEvent_Payload_347_RollbackDescription_Principal`.
- Added fields on other `UserEventPayload` types, for example `UserEventPayload160.DriveName`, `UserEventPayload161.SnapshotId` and `UserEventPayload164.ProjectName`.
- Added the event types `ListEventTypeNameDriveCreated`, `ListEventTypeNameDriveDeleted`, `ListEventTypeNameDriveSnapshotCreated` and `ListEventTypeNameDriveSnapshotDeleted`, with their `ListEventTypeReplacedBy...` counterparts.
- Added the `gzip` compression constants for log drain delivery, for example `CreateDrainJSONBodyDelivery2CompressionGzip` and `UpdateDrainJSONBodyDelivery2CompressionGzip`.
- Added status variant 12 for Vercel CI invocations, for example `GetVercelCiInvocation200JSONResponseBodyInvocationStatus12` with its `As`, `From` and `Merge` methods, and `ListVercelCiInvocationsParamsStatusAwaitingApproval`.
- Generated from spec version 0.0.1.

## v0.23.0, 2026-11-08

- Breaking: added the optional field `TokenSetKey` (`*string`) to the store secrets items in `CreateIntegrationStoreDirectResponse.JSON200`. It holds the token set key that `name` is built from and is absent for env vars outside the token set.
- Because the response uses anonymous struct types, the types of `CreateIntegrationStoreDirectResponse.JSON200` and `GetJSON200` change. Code that spells out those struct types must be updated.

## v0.22.0, 2026-11-07

- Breaking: removed `UserEvent_Payload.FromUserEventPayload126` and `MergeUserEventPayload126`. `Set` and `UnmarshalJSON` are removed from `UserEventPayload116` and `UserEventPayload260`.
- Breaking: reshaped many `UserEventPayload` types again. Fields and their enum types and constants are removed, for example `UserEventPayload100.DocumentId`, `UserEventPayload103.BuildsEnabled`, `UserEventPayload114.ClientId` and `UserEventPayload120.PasswordProtection`. `UserEventPayload116` loses `AdditionalProperties`, `Get`, `MarshalJSON` and `MetricName`. `UserEventPayload102` and `UserEventPayload117` are no longer comparable.
- Breaking: `UserEventPayload103.Configuration.Name` changed from `*string` to `string`.
- Breaking: removed helper types such as `UserEvent_Payload_127_Job`, `UserEvent_Payload_219_Factors` and `UserEvent_Payload_345_RollbackDescription_Principal`.
- Breaking: changed the anonymous struct in `JSON200` and `GetJSON200` of `CreateProjectResponse`, `GetProjectResponse`, `UpdateProjectResponse`, `UpdateMicrofrontendsResponse`, `DeleteProjectAvatarResponse` and `UploadProjectAvatarResponse`. The `GetProjects200JSONResponseBody0` element type and `GetProjects200JSONResponseBody1.Projects` and `GetProjects200JSONResponseBody2.Projects` changed too, so `AsGetProjects200JSONResponseBody0`, `FromGetProjects200JSONResponseBody0` and `MergeGetProjects200JSONResponseBody0` use a new struct shape.
- Added fields and enum constants on other `UserEventPayload` types, for example `UserEventPayload100.GitOwnerName`, `UserEventPayload115.TokenCount`, `UserEventPayload138.Initiator`, `UserEventPayload201.Configurations` and `UserEventPayload388.Url`.
- Generated from spec version 0.0.1.

## v0.21.0, 2026-11-06

- Breaking: removed `UserEvent_Payload.AsUserEventPayload125`, `FromUserEventPayload125` and `MergeUserEventPayload125`. `Set` and `UnmarshalJSON` are removed from `UserEventPayload113` and `UserEventPayload257`.
- Breaking: reshaped many `UserEventPayload` types again. Fields and their enum types and constants are removed, for example `UserEventPayload10.ChannelId`, `UserEventPayload100.BuildsEnabled`, `UserEventPayload111.ProjectId`, `UserEventPayload117.PasswordProtection` and `UserEventPayload118.SsoProtection`. `UserEventPayload113` loses `AdditionalProperties`, `Get`, `MarshalJSON` and `MetricName`. `UserEventPayload101` and `UserEventPayload116` are no longer comparable.
- Breaking: changed the anonymous struct in `JSON200` and `GetJSON200` of `CreateProjectResponse`, `GetProjectResponse`, `UpdateProjectResponse`, `UpdateMicrofrontendsResponse`, `DeleteProjectAvatarResponse`, `UploadProjectAvatarResponse`, `GetMicrofrontendsInGroupResponse` and `GetProjectBoxesResponse`, and in `GetProjects200JSONResponseBody2.Projects`. Code that names these struct types must change.
- Added `crashLooping` types and constants for project boxes, for example `GetProjectBoxes200JSONResponseBodyDaemonsStatusCrashLooping` and `GetProjectBoxes200JSONResponseBodyDaemonsInstancesItemsProcessCrashLoopingTrue`.
- Added the event types `ListEventTypeNameScheduleCreated`, `ListEventTypeNameScheduleDeleted`, `ListEventTypeNameScheduleDisabled`, `ListEventTypeNameScheduleEnabled`, `ListEventTypeNameScheduleInvoked`, `ListEventTypeNameScheduleUpdated`, `ListEventTypeNameAiAgentUsageBilling` and `ListEventTypeNameProjectGitCredentialTokenMinted`, with their `ListEventTypeReplacedBy...` and `UserEventType...` counterparts.
- Added new `UserEventPayload` helper types such as `UserEvent_Payload_127_Job`, `UserEvent_Payload_219_Factors` and `UserEvent_Payload_345_RollbackDescription_Principal`.
- The rest of the diff reorders generated code across the `client_*.gen.go` files and adds `client_025.gen.go` content.
- Generated from spec version 0.0.1.

## v0.20.0, 2026-11-05

- Breaking: `UserEventPrincipal2.Email` and `UserEventVia2.Email` are removed, along with the constants `UserEventPrincipal2TypeExternal`, `UserEventPrincipal3TypeSystem`, `UserEventVia2TypeExternal` and `UserEventVia3TypeSystem`. The external variant moved to `UserEventPrincipal3` and `UserEventVia3`, which gain `Email`, `Id`, `Name` and `UserEventPrincipal3TypeExternal`, `UserEventVia3TypeExternal`.
- `UserEventPrincipal2` and `UserEventVia2` now describe integrations: new `Avatar`, `Slug`, `UserEventPrincipal2TypeIntegration` and `UserEventVia2TypeIntegration`.
- Added `UserEventPrincipal4` and `UserEventVia4` for the system variant, with `UserEventPrincipal4TypeSystem`, `UserEventVia4TypeSystem`, `UserEvent_Principal.AsUserEventPrincipal4`, `FromUserEventPrincipal4`, `MergeUserEventPrincipal4` and the matching `UserEvent_Via_Item` methods.
- Breaking: the `GetProjects200JSONResponseBody0` and `GetProjects200JSONResponseBody1.Projects` element types changed, so `GetProjects200JSONResponseBody.AsGetProjects200JSONResponseBody0`, `FromGetProjects200JSONResponseBody0` and `MergeGetProjects200JSONResponseBody0` use a new struct shape.
- Added `...ResponseHeader` condition type constants to the firewall config response and request bodies (`GetFirewallConfig200JSONResponseBody`, `PutFirewallConfig200JSONResponseBody`, `UpdateFirewallConfigJSONBody0Value` and similar).
- Added `ResponseMissing` firewall route types and values to the `GetProjects` responses, for example `GetProjects200JSONResponseBody0SecurityFirewallRoutesResponseMissingType`.
- Added `AiGatewayBudgetUpdated` webhook event types, for example `CreateWebhookJSONBodyEventsAiGatewayBudgetUpdated`.
- Added `ListBillingChargesParams.OrgId`.

## v0.19.0, 2026-11-05

- Development image package installation uses HTTPS and bounded retries for signed snapshot indexes and package downloads.
- Breaking: regenerated Vercel specification 0.0.1. Numbered UserEventPayload types and their union helpers changed with the upstream event list. Consumers using these variants must select the current generated types rather than relying on earlier numeric suffixes.
- Added AI Gateway rule models and deployment route fallback fields.

## v0.18.0, 2026-11-03

- Removed and reshaped many `UserEventPayload` types. `UserEventPayload122` is removed, along with `UserEvent_Payload.FromUserEventPayload122` and `MergeUserEventPayload122`. `Set` and `UnmarshalJSON` are removed from `UserEventPayload114` and `UserEventPayload256`, and `UserEventPayload114` also loses `AdditionalProperties`, `Get`, `MarshalJSON` and `MetricName`.
- Removed fields and enum types from `UserEventPayload102` through `UserEventPayload125` and neighbouring payloads, for example `UserEventPayload102.BuildsEnabled`, `UserEventPayload112.ClientId`, `UserEventPayload118.PasswordProtection`, `UserEventPayload119.SsoProtection` and `UserEventPayload124.DeploymentId`, with their `...True`, `...False` and other constants. `UserEventPayload113` and `UserEventPayload124` are no longer comparable. `UserEventPayload100.Configuration.Name` changes from `string` to `*string`.
- Changed the type of `UserEvent_Payload_183_ConfigVersion` from a union struct to `float32`.
- Changed the anonymous struct in `JSON200` and `GetJSON200` of `CreateProjectResponse`, `GetProjectResponse`, `UpdateProjectResponse`, `UpdateMicrofrontendsResponse`, `DeleteProjectAvatarResponse`, `UploadProjectAvatarResponse`, `GetMicrofrontendsInGroupResponse` and `CreateIntegrationStoreDirectResponse`, and `GetProjects200JSONResponseBody2.Projects`. Code that names these struct types must change.
- Added the `integration-tokens-grant` policy variant for KMS issuers: types such as `CreateKmsIssuerJSONBodyPolicy2` and `CreateKmsIssuerPolicy201JSONResponseBody2`, with `From...`, `Merge...` and `As...` methods on the matching policy union types.
- Added credential type types for integration stores, such as `CreateIntegrationStoreDirect200JSONResponseBodyStoreCredentialTypes` with `Oidc` and `Static` variants and transition types.
- Added `DefaultForNextjsTracing` to the drain and log drain source types, and `CreateProject200JSONResponseBodyRollbackDescriptionPrincipal0` types.
- Added many new `UserEventPayload` types and fields. Most of the rest of the diff reorders and renumbers generated code across the `client_*.gen.go` files.
- Generated from spec version 0.0.1.

## v0.17.0, 2026-11-02

- Added the flags project connection endpoints: `CreateFlagsProjectConnection` and `CreateFlagsProjectConnectionWithBody`, `DeleteFlagsProjectConnection` and `GetFlagsProjectConnections` on `Client` and `ClientInterface`, and `CreateFlagsProjectConnectionWithResponse`, `CreateFlagsProjectConnectionWithBodyWithResponse`, `DeleteFlagsProjectConnectionWithResponse` and `GetFlagsProjectConnectionsWithResponse` on `ClientWithResponses` and `ClientWithResponsesInterface`. Custom implementations of the two interfaces must add the new methods.
- Added the matching request builders `NewCreateFlagsProjectConnectionRequest`, `NewCreateFlagsProjectConnectionRequestWithBody`, `NewDeleteFlagsProjectConnectionRequest` and `NewGetFlagsProjectConnectionsRequest`, and the parsers `ParseCreateFlagsProjectConnectionResponse`, `ParseDeleteFlagsProjectConnectionResponse` and `ParseGetFlagsProjectConnectionsResponse`.
- Added the types `CreateFlagsProjectConnectionJSONBody`, `CreateFlagsProjectConnectionJSONRequestBody`, `CreateFlagsProjectConnectionParams`, `CreateFlagsProjectConnectionResponse`, `DeleteFlagsProjectConnectionParams`, `DeleteFlagsProjectConnectionResponse`, `GetFlagsProjectConnectionsParams`, `GetFlagsProjectConnectionsResponse` and `GetFlagsProjectConnections200JSONResponseBody` with its `0` and `1` variants. `GetFlagsProjectConnectionsParamsRole` has the constants `GetFlagsProjectConnectionsParamsRoleConsumer` and `GetFlagsProjectConnectionsParamsRoleSource`.
- Changed the anonymous project struct in `JSON200` and `GetJSON200` of `CreateProjectResponse`, `GetProjectResponse`, `UpdateProjectResponse`, `UpdateMicrofrontendsResponse`, `DeleteProjectAvatarResponse`, `UploadProjectAvatarResponse` and `GetMicrofrontendsInGroupResponse`, and `GetProjects200JSONResponseBody2.Projects`. Code that names these struct types must change.
- Added a `HealthCheck` job to the anonymous struct of `Team.DefaultProjectJobs`, so code that names that struct type must change.
- The rest of the diff reorders generated code across the `client_*.gen.go` files and adds `client_029.gen.go`.
- Generated from spec version 0.0.1.

## v0.16.0, 2026-11-01

- Removed `UserEventPayload406.ProjectId` and `UserEventPayload406.ProjectName`.
- Changed `UserEventPayload406.DeploymentId` and `UserEventPayload406.Environment` from `string` to `*string`. Both are null for a repository's findings.
- Added `UserEventPayload406.TargetId`, `TargetKind` and `TargetName`, with the `UserEventPayload406TargetKind` type and the `UserEventPayload406TargetKindProject` and `UserEventPayload406TargetKindRepository` constants.
- The rest of the diff moves generated enum code between the `client_*.gen.go` files.
- Generated from spec version 0.0.1.

## v0.15.0, 2026-10-31

- Replaced `ConnectConnectorTypeAwsAlpha` and `ConnectConnectorCreateResultTypeAwsAlpha` with `ConnectConnectorTypeAwsOidc` and `ConnectConnectorCreateResultTypeAwsOidc`. The value changes from `aws-alpha` to `aws-oidc`.
- Added a `DiscoveryLayout` field to the KMS issuer responses: `CreateKmsIssuerResponse.JSON201`, `GetKmsIssuerResponse.JSON200`, `ListKmsIssuersResponse.JSON200`, `RevokeKmsSigningKeyResponse.JSON200` and `UpdateKmsIssuerResponse.JSON200`, with the `...DiscoveryLayout` types and `...DiscoveryLayoutConnect` and `...DiscoveryLayoutKms` constants. The anonymous struct types of these fields and their `GetJSON200` and `GetJSON201` getters change, so code that names them must change.
- Moved `Set` and `UnmarshalJSON` from `UserEventPayload255` to `UserEventPayload256`. `UserEvent_Payload` gains `FromUserEventPayload509` and `MergeUserEventPayload509`.
- Reshaped many `UserEventPayload` types from `UserEventPayload239` onward. Fields shifted between neighbouring types, for example `UserEventPayload239.ConnectionType` and `OrganizationSlug` are removed, `UserEventPayload239` gains `Next`, `Previous`, `TeamId` and `TeamName`, and `UserEventPayload240.Enforced` is removed while `UserEventPayload241.Enforced` is added. Their enum types and constants move with them.
- Changed field types on several payloads, for example `UserEventPayload248.Justification`, `UserEventPayload269.Current`, `UserEventPayload300.Next` and `UserEventPayload312.RequireVerifiedCommits`.
- Added the event type `ListEventTypeNameOrganizationTeamDsyncUpdate` with `ListEventTypeReplacedByOrganizationTeamDsyncUpdate`.
- The rest of the diff reorders generated code across the `client_*.gen.go` files and adds `client_029.gen.go`.
- Generated from spec version 0.0.1.

## v0.14.0, 2026-10-30

- Added the `DisconnectConnectorProjectEnvironment` method on `Client` and `ClientInterface`, and `DisconnectConnectorProjectEnvironmentWithResponse` on `ClientWithResponses` and `ClientWithResponsesInterface`. Also added `NewDisconnectConnectorProjectEnvironmentRequest`, `ParseDisconnectConnectorProjectEnvironmentResponse`, `DisconnectConnectorProjectEnvironmentParams`, `DisconnectConnectorProjectEnvironmentResponse` and the `DisconnectConnectorProjectEnvironmentParamsEnvironment0` and `...Environment1` types. Custom implementations of the two interfaces must add the new methods.
- Added `GitComments` and `GitProviderOptions` to `UpdateProjectJSONBody` and `UpdateProjectJSONRequestBody`, with the `UpdateProjectJSONBodyGitProviderOptionsCreateDeployments` type and its `...Disabled` and `...Enabled` constants.
- Added `CodeChannels` to `ConnectConnectorCreateData7` and `ConnectConnectorUpdateData5`.
- Reshaped many `UserEventPayload` types again. `UserEventPayload201` to `UserEventPayload216` lose most of their fields, for example `UserEventPayload201.Queries`, `UserEventPayload210.ProjectId` and `UserEventPayload216.Username`, along with their enum types. `UserEventPayload304` to `UserEventPayload313` lose fields such as `GitProvider`, `OnCommit` and `ProjectName`. `UserEventPayload300.Next` and `Previous` now hold `FunctionDefaultMemoryType`, and `UserEventPayload301.Next` and `Previous` now hold `FunctionDefaultRegions`.
- Changed field types: `UserEventPayload213.LogDrainUrl` from `string` to `*string` and `UserEventPayload311.RequireVerifiedCommits` to a pointer. `UserEventPayload203`, `UserEventPayload205` and `UserEventPayload301` are no longer comparable.
- Moved `Set` and `UnmarshalJSON` from `UserEventPayload254` to `UserEventPayload255`. `UserEvent_Payload` gains `FromUserEventPayload507`, `FromUserEventPayload508`, `MergeUserEventPayload507` and `MergeUserEventPayload508`.
- Added the event types `ListEventTypeNameAiSecurityReview`, `ListEventTypeNameIntegrationSecretRotated` and `ListEventTypeNameIntegrationPreviousSecretRevoked`, with their `ListEventTypeReplacedBy...` and `UserEventType...` counterparts.
- The rest of the diff reorders generated code across the `client_*.gen.go` files.
- Generated from spec version 0.0.1.

## v0.13.0, 2026-10-29

- Removed `GetConfiguration200JSONResponseBody0.TransferRequest` and the types behind it: `GetConfiguration200JSONResponseBody0TransferRequest0`, `GetConfiguration200JSONResponseBody0TransferRequest1` and `GetConfiguration200JSONResponseBody_0_TransferRequest`, with their `Kind` and `BillingPlan` enums and constants.
- Added the `UpdateConditionalBypass` and `UpdateConditionalBypassWithBody` methods on `Client` and `ClientInterface`, plus `UpdateConditionalBypassWithResponse` and `UpdateConditionalBypassWithBodyWithResponse` on `ClientWithResponses` and `ClientWithResponsesInterface`. Also added `NewUpdateConditionalBypassRequest`, `NewUpdateConditionalBypassRequestWithBody` and `ParseUpdateConditionalBypassResponse`, with the `UpdateConditionalBypass200JSONResponseBody...` condition `Type`, `Op` and `Neg` types and constants.
- Reshaped many `UserEventPayload` types again. `UserEventPayload407` to `UserEventPayload419` lose most of their fields, for example `UserEventPayload407.TeamId`, `UserEventPayload407.RemovedUsers` and `UserEventPayload419.NewPlan`. `UserEventPayload412.Enabled` changes from `*UserEventPayload412Enabled` to `UserEventPayload412Enabled`, `UserEventPayload413.Enabled` becomes a pointer and `UserEventPayload413Enabled` changes from `string` to `bool`. `UserEventPayload416` is no longer comparable.
- Removed `UserEvent_Payload_442_Next_AdditionalProperties` and `UserEvent_Payload_442_Previous_AdditionalProperties`.
- Added `...SourceProjectOverviewRecommendedIntegrations` types for `CreateIntegrationStoreDirectJSONBody`, `GetBillingPlansParams`, `GetConfiguration200JSONResponseBody0` to `2` and `GetConfigurations200JSONResponseBody0` and `1`.
- Added the event types `ListEventTypeNameFirewallConditionalBypassUpdated` and `ListEventTypeNameTeamRuntimeCacheUpdated`, with their `ListEventTypeReplacedBy...` counterparts.
- Generated from spec version 0.0.1.

## v0.12.0, 2026-10-29

- Changed the `Options` field of `BuyCredits200JSONResponseBody2OrbSubscriptionIntentConfiguration0` and `...Configuration1`: `ResourceIds` is removed from both.
- Added `BuyCredits200JSONResponseBody2OrbSubscriptionIntentConfiguration4` for the adjust plan item quantity intent, with its `Output` effective behavior and pricing source types, plus `AsBuyCredits200JSONResponseBody2OrbSubscriptionIntentConfiguration4`, `From...` and `Merge...` on `BuyCredits200JSONResponseBody_2_OrbSubscriptionIntent_Configuration`.
- Changed the anonymous JSON body type of `CreateAiGatewayByokCredentialResponse.JSON201`, `GetAiGatewayByokCredentialResponse.JSON200`, `ListAiGatewayByokCredentialsResponse.JSON200` and `UpdateAiGatewayByokCredentialResponse.JSON200`, and of their `GetJSON...` methods.
- Renumbered many `UserEventPayloadNNN` types. For example `UserEventPayload113` and `UserEventPayload253` lose `Set` and `UnmarshalJSON`, `UserEventPayload114` and `UserEventPayload254` gain them, and `UserEvent_Payload` loses `FromUserEventPayload123` and `MergeUserEventPayload123` but gains the `From...` and `Merge...` methods for `UserEventPayload122`, `503`, `504` and `505`.
- Changed field types on many `UserEventPayload` types, such as `UserEventPayload128.DeploymentId` (`*string` to `string`), `UserEventPayload130.Mode` and `PreviousMode` (now pointers), `UserEventPayload150.DestinationId` and `DestinationName` (now `*string`), `UserEventPayload174.Key` (now `*string`) and `UserEventPayload183.ConfigVersion`. Several types such as `UserEventPayload114`, `125` and `128` are no longer comparable.
- Moved the `Client` field from `UserEventPayload396` to `UserEventPayload397`.
- Added `UserEventPayload102.BuildsEnabled` and `UserEventPayload102.Passive`.
- Added the event types `ListEventTypeNameTeamDataCacheUserDisabledUpdated`, `ListEventTypeNameVercelAgentSecurityFindingCreated` and their `ListEventTypeReplacedBy...` counterparts.

## v0.11.0, 2026-10-28

- Added the AI Gateway BYOK credential endpoints `ListAiGatewayByokCredentials`, `GetAiGatewayByokCredential`, `CreateAiGatewayByokCredential`, `UpdateAiGatewayByokCredential` and `DeleteAiGatewayByokCredential`, plus the `WithBody` variants for create and update. They are on `Client`, `ClientInterface`, `ClientWithResponses` and `ClientWithResponsesInterface`, the latter two as `...WithResponse` methods.
- Removed the `...ResourceConfigElasticBuildMachine2` `Cores`, `Memory` and `Label` types and their `N30`, `N61440` and `Turbo` constants from the project response bodies, for both `ResourceConfig` and `DefaultResourceConfig`. This covers `CreateProject`, `GetProject`, `UpdateProject`, `DeleteProjectAvatar`, `UploadProjectAvatar`, `UpdateMicrofrontends`, `GetMicrofrontendsInGroup` and `GetProjects`. A `...ElasticBuildMachine3` variant with `From...` and `Merge...` methods is added in its place.
- Changed the `JSON200` field and `GetJSON200` method types on `CreateProjectResponse`, `GetProjectResponse`, `UpdateProjectResponse`, `DeleteProjectAvatarResponse`, `UploadProjectAvatarResponse`, `UpdateMicrofrontendsResponse` and `GetMicrofrontendsInGroupResponse`, and `GetProjects200JSONResponseBody2.Projects`. Code that assigns these to explicitly typed values must be updated.
- Changed the `Builder` field type on `Services0` and `Services1` of `CancelDeployment200JSONResponseBody`, `CreateDeployment200JSONResponseBody1` and `GetDeployment200JSONResponseBody1`. Daemon liveness probes gained `HttpGet` scheme types with `HTTP` and `HTTPS` constants.
- Reshaped many `UserEventPayload` types again, including `UserEventPayload412`, `UserEventPayload413`, `UserEventPayload495`, `UserEventPayload496`, `UserEventPayload499` and `UserEventPayload500`. Removed `UserEvent_Payload_438_Next_AdditionalProperties` and `UserEvent_Payload_438_Previous_AdditionalProperties`.
- Added the `ListEventTypeNameConnectBrandingUpdated` and `ListEventTypeReplacedByConnectBrandingUpdated` constants.
- The rest of the diff reorders generated code across the `client_*.gen.go` files and adds `client_029.gen.go`.
- Generated from spec version 0.0.1.

## v0.10.1, 2026-10-28

- Updated Semgrep in the development image to 1.182.1 and refreshed its locked dependencies. certifi 2026.10.23 drops the emSign root CAs whose intermediate keys were compromised (GHSA-6q48-6c7w-9gw2).
- Dependabot no longer opens pull requests for `mcp` or the OpenTelemetry packages in `requirements-semgrep.txt`. Semgrep pins their versions itself, so bumping one of them on its own cannot install.
- Updated kin-openapi, which the code generator uses, from 0.142.0 to 0.149.0. The newer version fixes several panics on malformed specs reported in GitHub security advisories.
- The security scan merges its two gitleaks runs into one SARIF run. GitHub code scanning rejects a report with two runs from the same tool, so no scan results had been uploaded.

## v0.10.0, 2026-10-27

- Removed the `...ResourceConfigElasticBuildMachineLabel` string type and its `...Standard`, `...Enhanced` and `...Turbo` constants from the project response bodies. This covers `CreateProject200JSONResponseBody`, `GetProject200JSONResponseBody`, `DeleteProjectAvatar200JSONResponseBody`, `GetMicrofrontendsInGroup200JSONResponseBody` and `GetProjects200JSONResponseBody0`, 1 and 2, for both `ResourceConfig` and `DefaultResourceConfig`.
- Added three machine variants in their place, for example `CreateProject200JSONResponseBodyResourceConfigElasticBuildMachine0`, `...Machine1` and `...Machine2`. Each has its own `Cores`, `Memory` and `Label` types with fixed values: 4 cores, 8192 memory and `Standard`; 8 cores, 16384 memory and `Enhanced`; 30 cores, 61440 memory and `Turbo`.
- Changed the anonymous struct types of `JSON200` and `GetJSON200` on `CreateProjectResponse`, `GetProjectResponse`, `DeleteProjectAvatarResponse` and `GetMicrofrontendsInGroupResponse`. Code that assigns these to explicitly typed values must be updated.
- Changed `GetProjects200JSONResponseBody0` and the `Projects` fields of `GetProjects200JSONResponseBody1` and `GetProjects200JSONResponseBody2`. The related `AsGetProjects200JSONResponseBody0`, `FromGetProjects200JSONResponseBody0` and `MergeGetProjects200JSONResponseBody0` methods use the new element type.
- Added the `Details` and `Summary` fields to `UserEvent`, and the `UserEventDetailsDisplay` type with the `UserEventDetailsDisplayInline` constant.
- The rest of the diff reorders generated code across the `client_*.gen.go` files.

## v0.9.1, 2026-10-27

- The development image is based on Debian (`golang:1.26.10-trixie`) instead of Alpine. Alpine keeps only the latest build of each package, so the exact pins broke the image build whenever a package was updated. System packages now come from the snapshot.debian.org date the base image was built from, which keeps them fixed for a given base image digest. jq 1.8.2, shellcheck 0.11.0 and shfmt 3.13.1 keep their versions, and Semgrep runs in its own virtual environment.

## v0.9.0, 2026-10-26

- Replaced the `V0` bool field and the `DriveV0`, `NamedSandboxV0`, `SessionV0` and `SnapshotV0` types (with their `...False` and `...True` constants) with a `WorkloadType` field and the string types `DriveWorkloadType`, `NamedSandboxWorkloadType`, `SessionWorkloadType` and `SnapshotWorkloadType`. Each has `...WorkloadTypeSandbox` and `...WorkloadTypeV0` constants.
- Removed `JSON500` and `GetJSON500` from `ListProjectConnectorConnectionsResponse`.
- Changed the anonymous struct types of `JSON200` and `GetJSON200` on `CancelDeploymentResponse`, `CreateProjectResponse`, `GetProjectResponse`, `UpdateProjectResponse`, `DeleteProjectAvatarResponse`, `UploadProjectAvatarResponse`, `UpdateMicrofrontendsResponse`, `GetMicrofrontendsInGroupResponse`, `GetDeploymentsResponse` and `GenerateRouteResponse`. Code that assigns these to explicitly typed values must be updated.
- Changed `ProjectSettings` on `CreateDeployment200JSONResponseBody1` and `GetDeployment200JSONResponseBody1`, `Projects` on `GetProjects200JSONResponseBody2`, and `CurrentRoute` on `GenerateRouteJSONBody` and `GenerateRouteJSONRequestBody`.
- Added the `GenerateRoute200JSONResponseBodyRouteCaseSensitive` bool type with `...False` and `...True` constants.
- Generated from spec version 0.0.1.

## v0.8.0, 2026-10-24

- Removed the `App` and `Integration` fields and the `...Creator1TypeApp`, `...Creator2TypeIntegration` and `...Creator3TypeSystem` types from the project creator unions in `CreateProject`, `GetProject`, `GetProjects`, `UpdateProject`, `DeleteProjectAvatar`, `UploadProjectAvatar`, `UpdateMicrofrontends` and `GetMicrofrontendsInGroup` responses. Added `From...Creator4` and `Merge...Creator4` methods on the matching `..._Creator` types.
- Reshaped the `UserEventPayload` types again. Removed `UserEventPayload112.Set`, `UserEventPayload112.UnmarshalJSON`, `UserEventPayload252.Set`, `UserEventPayload252.UnmarshalJSON`, `UserEvent_Payload.FromUserEventPayload122` and `UserEvent_Payload.MergeUserEventPayload122`, plus many other `UserEventPayloadNNN` types and their `As`, `From` and `Merge` methods.
- Changed field types on many `UserEventPayload` types, for example `UserEventPayload127.DeploymentId` from `*string` to `string`, `UserEventPayload129.Mode` and `PreviousMode` to pointers, `UserEventPayload149.DestinationId` and `DestinationName` from `string` to `*string`, and `UserEventPayload175.Target` to `*[]UserEventPayload175Target`.
- Added `JSON500` and `GetJSON500` to the connector responses `DeleteConnectorResponse`, `DeleteConnectorProjectConnectionResponse`, `GetConnectorResponse`, `GetConnectorProjectConnectionResponse`, `ListConnectorsResponse`, `ListConnectorProjectConnectionsResponse`, `ListProjectConnectorConnectionsResponse`, `ReplaceConnectorTriggerDestinationsResponse` and `UpsertConnectorProjectConnectionResponse`.
- Added webhook event type constants `ListEventTypeNameMessageboardProjectChannelCreated`, `ListEventTypeNameMessageboardProjectPrivateChannelCreated`, `ListEventTypeNameProjectGitCredentialAttestationCreated`, `ListEventTypeNameProjectGitCredentialAttestationDeleted`, `ListEventTypeNameProjectGitCredentialGrantAttested` and `ListEventTypeNameProjectGitCredentialGrantAttestationRevoked`, plus the matching `ListEventTypeReplacedBy...` constants.
- Generated from spec version 0.0.1.

## v0.7.0, 2026-10-23

- Added `UpdateApiKeyQuota` and `UpdateApiKeyQuotaWithBody` on `Client` and `ClientInterface`, and `UpdateApiKeyQuotaWithResponse` and `UpdateApiKeyQuotaWithBodyWithResponse` on `ClientWithResponses` and `ClientWithResponsesInterface`. Added `NewUpdateApiKeyQuotaRequest`, `NewUpdateApiKeyQuotaRequestWithBody`, `ParseUpdateApiKeyQuotaResponse`, `UpdateApiKeyQuotaJSONBody` and `UpdateApiKeyQuotaJSONBodyAlertThresholds`.
- Added `UserId` and `GroupId` to `CountEvents200JSONResponseBodyData0`, `CountPageviews200JSONResponseBodyData0` and the `Data_1_Item` types of `AggregateEvents` and `AggregatePageviews`. `AggregateEvents200JSONResponseBodyData0` and `AggregatePageviews200JSONResponseBodyData0` changed type, as did their `As`, `From` and `Merge` methods.
- Added webhook event type constants `ListEventTypeNameStartupTermsAccepted`, `ListEventTypeNameMessageboardProjectGranted`, `ListEventTypeNameMessageboardProjectRevoked`, `ListEventTypeNameMessageboardPrivateProjectGranted` and `ListEventTypeNameMessageboardPrivateProjectRevoked`, plus the matching `ListEventTypeReplacedBy...` constants.
- `UserEventPayload` types were renumbered and reshaped again. `UserEventPayload121` and its `AsUserEventPayload121`, `FromUserEventPayload121` and `MergeUserEventPayload121` methods are removed. `UserEventPayload119`, `UserEventPayload498`, `UserEventPayload499`, `UserEventPayload500` and their `As`, `From` and `Merge` methods on `UserEvent_Payload` are added. Many `UserEventPayloadNNN` types lost fields, for example `UserEventPayload108`, `UserEventPayload104` and `UserEventPayload106`, and many `UserEvent_Payload_N_...` helper types were renamed. `UserEventPayload103.Host` changed from `string` to `*string`.
- `PutProjectDaemonInstancesJSONBody` and `PutProjectDaemonInstancesJSONRequestBody` changed from `map[string]int` to `map[string]*int`.
- The `JSON200` field and `GetJSON200` method changed type on `CreateProjectResponse`, `DeleteProjectAvatarResponse`, `GetProjectResponse`, `UpdateProjectResponse`, `UploadProjectAvatarResponse`, `UpdateMicrofrontendsResponse`, `GetMicrofrontendsInGroupResponse`, `CreateIntegrationStoreDirectResponse`, `CreateStorageStoresBlobResponse` and `GetStorageStoresByIdResponse`. `GetProjects200JSONResponseBody2.Projects` changed type too.
- Added `SecretsOutdated` types and a `True` constant under the project metadata of the `CreateIntegrationStoreDirect`, `CreateStorageStoresBlob` and `GetStorageStoresById` responses.
- Generated from spec version 0.0.1.

## v0.6.0, 2026-10-22

- Added `IncludeDeliveryStats` to `GetDrainParams`, `GetDrainsParams` and `GetAllLogDrainsParams`. Drain responses from `GetDrain`, `GetDrains`, `GetAllLogDrains`, `CreateDrain` and `UpdateDrain` gained a `DeliveryStats` field with `Healthy`, `Failing` and `Unknown` state constants and a `N24h` window constant.
- `GetDrainResponse.JSON200` and `GetJSON200` changed from `*GetDrain200JSONResponseBody` to an inline struct, so the `GetDrain200JSONResponseBody0`, `GetDrain200JSONResponseBody1` types and their `Delivery`, `FilterV2`, `Sampling`, `Source` and `Status` enum types are removed. `GetDrain200JSONResponseBodyDisabledReason` and its constants replace the old per-variant ones.
- The `Drains0` and `Drains1` types of `GetAllLogDrains200JSONResponseBody1` and `GetDrains200JSONResponseBody` changed type, as did the matching `As...`, `From...` and `Merge...` methods.
- The `BuildMachine` type under `ResourceConfig` in the `CancelDeployment` and `CreateDeployment` responses is now split into `BuildMachine0` (elastic selection) and `BuildMachine1` (fixed selection). The old purchase type, machine selection type and selection source types and constants are removed and replaced per variant. `N14cpu28gb` is a new purchase type constant.
- `CancelDeployment` `Services0` and `Services1` builder configs gained `DaemonBindings` format and type constants.
- Added `AppHome` and `RichPreviews` to `ConnectConnectorCreateData7`, `ConnectConnectorUpdateData5`.
- Added `ListEventTypeNameOrganizationSsoDeleted` and `ListEventTypeReplacedByOrganizationSsoDeleted`.
- `UserEventPayload` types were renumbered and reshaped. `UserEventPayload119`, `AsUserEventPayload119`, `FromUserEventPayload119` and `MergeUserEventPayload119` are removed, and `UserEventPayload118`, `UserEventPayload496`, `UserEventPayload497` and their `As`, `From` and `Merge` methods on `UserEvent_Payload` are added. Many `UserEvent_Payload_N_...` helper types were renamed to new numbers, and many `UserEventPayload` fields and enum types were added, removed or changed type.
- The `JSON200` field and `GetJSON200` method changed type on `GenerateFirewallRuleResponse`, `GetConnectorTokenResponse` and `CancelDeploymentResponse`.
- Generated from spec version 0.0.1.

## v0.5.0, 2026-10-21

- Added flag label endpoints `ListFlagLabels`, `ListFlagLabelCounts` and `LookupFlagLabels` (with `WithBody`) on `Client` and `ClientWithResponses`, with their `New...Request` builders, `Parse...Response` functions, `ListFlagLabelsParams`, `ListFlagLabelCountsParams`, `LookupFlagLabelsParams`, `LookupFlagLabelsJSONBody` and response types.
- Added webhook event type constants `ListEventTypeNameMessageboardChannelCreated`, `ListEventTypeNameMessageboardChannelUpdated`, `ListEventTypeNameMessageboardPrivateChannelCreated` and `ListEventTypeNameMessageboardPrivateChannelUpdated`, plus the matching `ListEventTypeReplacedBy...` constants.
- Removed the messageboard space constants `ListEventTypeNameMessageboardSpaceCreated`, `ListEventTypeNameMessageboardSpaceUpdated`, `ListEventTypeNameMessageboardPrivateSpaceCreated` and `ListEventTypeNameMessageboardPrivateSpaceUpdated`, and their `ListEventTypeReplacedBy...` counterparts. Vercel renamed spaces to channels.
- The `GetProjectBoxes` response renamed daemon replicas to instances. The `...DaemonsConfigConfiguredReplicas` and `...DaemonsConfigReplicas` types and the `...DaemonsReplicasItemsAlive` enum are removed, and `...DaemonsConfigConfiguredInstances`, `...DaemonsConfigInstances` and `...DaemonsInstancesItemsAlive` replace them. `GetProjectBoxesResponse.JSON200` and `GetJSON200` changed type.
- Check run source selection: the `Selection3` types are removed from the `CreateDeploymentCheckRun`, `GetDeploymentCheckRun`, `ListCheckRuns`, `ListDeploymentCheckRuns` and `UpdateDeploymentCheckRun` response bodies, along with their `As`, `From` and `Merge` methods. `Selection2.Job` changed from `string` to a typed enum with `FailIfNoMatch` and `Job` constants, so `Selection2` is no longer comparable with `==`.
- `BuyCredits200JSONResponseBody1PurchaseIntentConfiguration6.Options` gained `PlanItemPrices` and `FromPlan.AdditionalSubscriptions` and `FromPlan.PlanItemPrices`, which changed its type.
- The `JSON200` field and `GetJSON200` method changed type on `CreateProjectResponse`, `DeleteProjectAvatarResponse`, `GetProjectResponse`, `UpdateProjectResponse`, `UploadProjectAvatarResponse`, `UpdateMicrofrontendsResponse` and `GetMicrofrontendsInGroupResponse`. `GetProjects200JSONResponseBody2.Projects` changed type too.
- The module now requires Go 1.26.10 in `go.mod`, up from 1.26.9, to pick up the fix for GO-2026-6809 in `crypto/x509`. The development image uses the same toolchain.
- Generated from spec version 0.0.1.

## v0.4.0, 2026-10-20

- Added `GetProjectBoxes`, `PutProjectDaemonInstances` (with `WithBody`) and `RestartProjectDaemonInstance` on `Client` and `ClientWithResponses`, with their `New...Request` builders, `Parse...Response` functions, `GetProjectBoxesParams`, `PutProjectDaemonInstancesParams`, `RestartProjectDaemonInstanceParams` and response types.
- Added `ListEventTypeNameXaaUpdated` and `ListEventTypeReplacedByXaaUpdated`, and a new `UserEvent_Payload` variant with `FromUserEventPayload495` and `MergeUserEventPayload495`.
- `UserEventPayload488` lost `App`, `AppName`, `AtTTL`, `AuthMethod`, `Geolocation`, `GrantType`, `Ip`, `SessionId`, `TokenPrefix`, `UserAgent` and other fields. It gained `Next` and `Previous`, and `Scope` changed from `string` to `UserEventPayload488Scope`. The type is no longer comparable with `==`.
- `UserEventPayload489`, `UserEventPayload490` and `UserEventPayload491` lost fields such as `Domain`, `ProjectId`, `AppName`, `Policy`, `After` and `Before`, along with their enum types.
- `UserEventPayload492` lost all its fields and enum types, and is no longer comparable with `==`. `UserEventPayload493` lost `ActorTokenId`, `Expired`, `Leaked`, `LogoutSource`, `Reason`, `Revoked` and `TokenType`, and its `Origin` and `Scope` fields changed from pointers to plain values. `UserEventPayload494` lost `DeletedCount`.
- The `Builder` field on the `Services0` and `Services1` types for `CancelDeployment200JSONResponseBody`, `CreateDeployment200JSONResponseBody1` and `GetDeployment200JSONResponseBody1` changed type, as did their `Functions` fields.
- The `JSON200` field and `GetJSON200` method changed type on `CancelDeploymentResponse`, `CreateProjectResponse`, `DeleteProjectAvatarResponse`, `GetProjectResponse`, `UpdateProjectResponse`, `UploadProjectAvatarResponse`, `UpdateMicrofrontendsResponse` and `GetMicrofrontendsInGroupResponse`. `GetProjects200JSONResponseBody2.Projects` and `Team.DefaultDeploymentProtection` changed type too.
- Generated from spec version 0.0.1.

## v0.3.0, 2026-10-19

- `RunSessionCommandParams.CmdId` is removed. `RunSessionCommand`, `RunSessionCommandWithResponse` and their `WithBody` variants no longer send a `cmdId` query parameter, and code that still sets that field no longer compiles.
- `UserEventPayload79.Data` changed from a plain struct to a union type, `UserEvent_Payload_79_Data`. It now holds either `UserEventPayload79Data0` (`PlanSlug` of `v0_business` or `v0_teams`, with an optional `Reason` of `non-payment`) or `UserEventPayload79Data1` (`PlanSlug` of `hobby`, no `Reason`). Removed `UserEventPayload79DataPlanSlug`, `UserEventPayload79DataPlanSlugV0Business`, `UserEventPayload79DataPlanSlugV0Teams`, `UserEventPayload79DataReason` and `UserEventPayload79DataReasonNonPayment`. `UserEventPayload79` is no longer comparable with `==`.
- The invoice returned by `GetInvoice` and `GetInvoiceWithResponse` gained four optional fields: `OutstandingTotal`, `PaidTotal`, `PendingRefundTotal` and `RefundedTotal`. The doc comments on `RefundReason`, `RefundTotal`, `RefundedAt` and `State` on the same type were rewritten to describe how refunds, outstanding amounts and state interact.
- The doc comments on `WriteSessionCommandStdin`, `WriteSessionCommandStdinWithBody` and their `WithResponse` variants dropped the note about resend safety when a response omits `bytesWritten`.

## v0.2.0, 2026-10-17

- Added organization management: `CreateOrganization`, `GetOrganization`, `ListOrganizations`, `UpdateOrganization`, `AddOrganizationTeam`, `ListOrganizationTeams` and `RemoveOrganizationTeam`, each with a `WithBody` and a `WithResponse` variant on `Client` and `ClientWithResponses`. Added the backing types `Organization`, `OrganizationTeam` and `OrganizationTeamListItem`.
- Added three webhook event types: `connect-cancel-mcp-event-subscription`, `connect-create-mcp-event-subscription` and `organization-name-update`, with matching `ListEventTypeName` and `ListEventTypeReplacedBy` constants and a new `UserEventPayload494` payload.
- Those three new entries sit inside Vercel's webhook payload union, so every generated `UserEventPayloadNNN` type after them now carries a different number than in v0.1.3. Code that names a `UserEventPayloadNNN` type directly, for example in a type switch on `UserEvent_Payload`, needs the new number.
- Removed `(*UserEventPayload247).Set` and `(*UserEventPayload247).UnmarshalJSON` along with that type; the same payload is now generated as `UserEventPayload248`.
- Some payload fields changed between required and optional as part of the same renumbering, for example `UserEventPayload240.Justification` is now a plain `string` instead of `*string`. Check any field you read directly against the regenerated type rather than assuming its old number or shape still applies.

## v0.1.3, 2026-10-17

- Documentation only. The agent skill explains how to look up every endpoint, parameter and model with `go doc` or on pkg.go.dev, and declares its license.
- The skill no longer lists the API credentials under OpenClaw's `requires.env`, which kept OpenClaw from loading it until they were set. It requires only `go`; the credentials are still documented as what your program reads.
- The README points to the full API reference, and the examples in the README and the skill were checked against the current code.

## v0.1.2, 2026-10-17

- Documentation only. The README and `AGENTS.md` describe the daily regeneration workflow: what it checks, how it fixes failing checks, how it picks the next version and which paths a fix may not touch.

## v0.1.1, 2026-10-16

- `make sec` skips semgrep's `go-unsafe-deserialization-interface` rule. oapi-codegen emits `json.Unmarshal` into `interface{}` for schemas with free-form `additionalProperties`, so the rule failed every scan of the generated client.
- Pinned `shfmt` to 3.13.1-r3 in the development image, because Alpine removed the earlier revision.

## v0.1.0, 2026-10-16

- Added `vercel`, a REST client generated with oapi-codegen from Vercel's OpenAPI document (OpenAPI 3.0.3, spec version 0.0.1, 332 paths).
- `make generate` downloads the current spec from `https://openapi.vercel.sh/`, patches the parts oapi-codegen can't generate with `scripts/patch-spec.sh`, and regenerates the client. The spec is not committed.
- Added the `go-vercel` agent skill: `claude plugin install go-vercel@psyb0t`, `codex plugin add go-vercel@psyb0t`, `openclaw skills install @psyb0t/go-vercel`.
