# Keycloak GraphAPI extensions

This repository provides custom Keycloak extensions that enable integration with the Microsoft Graph API.

## Keycloak compatibility

| Extension version | Built against Keycloak | Tested with Keycloak |
|---|---|---|
| 1.4.0 | 26.8.3 | [keycloak-compatibility.json](keycloak-compatibility.json) |
| 1.3.1 | 26.4.7 | 26.1.5, 26.2.5, 26.3.5, 26.4.7 |
| 1.3.0 | 26.4.7 | 26.1.5, 26.2.5, 26.3.5, 26.4.7 |
| 1.2.2 | 26.3.5 | 26.1.5, 26.2.5, 26.3.5, 26.4.7 |
| 1.2.1 | 26.3.5 | 26.1.5, 26.3.5 |
| 1.2.0 | 26.3.5 | 26.1.5, 26.3.5 |
| 1.0.0 – 1.1.17 | 26.1.2 | 26.1.2 |

From 1.4.0 on, the supported Keycloak versions are the ones listed for the extension version in `keycloak-compatibility.json`. Use 1.3.1 with older Keycloak versions.

The workflow *Keycloak compatibility* runs the integration tests of the latest released extension on each new Keycloak release. If they pass, it adds the Keycloak version to the list, and no new release is needed. If they don't, it opens a pull request that builds against the new version, or an issue when that doesn't pass the tests either. Start it by hand to test a certain Keycloak version.

Tested means that the integration tests pass against the Keycloak version. To run them against another version, first build the jar against the Keycloak version in `gradle.properties`, as it is released, and then run the tests with the other version as a property, excluding the jar task so that the jar is not rebuilt against that version, for example:

```
./gradlew clean jar
./gradlew test -x jar -PkeycloakVersion=26.1.5
```

The tests deploy every jar in `build/libs`. `clean` removes jars of other extension versions from there.

## Configuration

The extension is configured with the following optional environment variables in Keycloak:

| Variable | Default | Description |
|---|---|---|
| `GRAPH_API_URL` | `https://graph.microsoft.com/v1.0` | Microsoft Graph API base URL |
| `GRAPH_API_CONNECT_TIMEOUT_SECONDS` | `5` | Timeout for opening a connection to Graph API |
| `GRAPH_API_REQUEST_TIMEOUT_SECONDS` | `15` | Timeout for a single Graph API request |

If Graph API request fails or times out, login continues and the existing user data is kept.

The user's groups are read from all pages that Graph API returns (`@odata.nextLink`), up to 999 groups per page. If any page cannot be read, group memberships are not changed. Next page links are only followed when they point to the configured `GRAPH_API_URL`.

## Group mappings

The Graph API Groups mapper maps Azure groups to Keycloak groups by Azure group display name. A mapping key can be either the display name as is (`Finance Group`) or URL-encoded (`Finance+Group`). Versions up to 1.1.5 matched only the plain display name and versions 1.1.6 – 1.2.0 only the URL-encoded one; from 1.2.1 both work, so mappings configured for any earlier version keep working.

On every login, the mapper adds the user to the mapped Keycloak groups of the user's Azure groups and removes the user from the other Keycloak groups in the mapping. Keycloak groups that are not in the mapping are not changed.

The setting *Keep groups when all would be removed* (disabled by default and when not set) keeps the user in the mapped Keycloak groups when a login would remove the user from all of them without adding any. It is meant for an Entra that may return an incomplete group list, for example an empty one, and prevents the user from losing all permissions because of it. Removals from some of the groups are always applied. When the setting is enabled and a user really is removed from all mapped Azure groups, the Keycloak groups need to be removed manually. In versions 1.2.1 – 1.3.0 the setting was enabled by default and also when not set; from 1.3.1 a mapper without the setting removes the groups, and a mapper saved with the setting enabled keeps them.

The group sync is skipped for a login, leaving group memberships and the group names attributes unchanged, when the Graph API access token cannot read group names: its `scp` claim contains none of `GroupMember.Read.All`, `GroupMember.ReadWrite.All`, `Group.Read.All`, `Group.ReadWrite.All`, `Directory.Read.All`, `Directory.ReadWrite.All` or `Directory.AccessAsUser.All`, or Graph API returns the user's groups without any display names. Graph API returns group memberships with ids only in that case, so the groups cannot be mapped. A warning `Graph API group sync skipped [...]` with the reason is logged.

## Diagnostic logging

On every login where the user's groups are fetched, the extension logs:

| Level | Message | Content |
|---|---|---|
| INFO | `Graph API user groups [...]` | Identity provider, brokered user, Entra tenant id (`tid`), object id (`oid`) and scopes (`scp`) of the access token, Graph API `request-id`, number of groups received, filtered locally (Microsoft 365 and Teams groups), without a display name and used for mapping, `@odata.count` and the number of pages read |
| WARN | `Graph API user groups may be incomplete [reasons=...]` | Same as above and the Graph API response body (max 20 000 characters). Logged when there are no groups (`no-groups`), groups without a display name (`groups-without-display-name`) or more groups than received (`more-groups-available`) |
| INFO | `Graph API group mapping [...]` | Keycloak user, identity provider, matched Azure groups, managed groups before the login, and groups joined and left |
| WARN | `Graph API group sync skipped, group memberships and group names are not changed [reason=...]` | Login details, when the access token cannot read group names (`missing-group-read-permission`) or Graph API returned groups without display names (`groups-without-display-name`) |
| WARN | `Graph API group mapping would remove user from all managed groups, keeping the groups [...]` | Same as above, when the user would be removed from all managed groups without joining any and is kept in the groups because *Keep groups when all would be removed* is enabled |
| WARN | `Graph API group mapping removes user from all managed groups [...]` | Same as above, when the user is removed from all managed groups without joining any (*Keep groups when all would be removed* is not enabled) |

Failed Graph API requests are logged as ERROR with the identity provider, user, HTTP status, `request-id` and the error response body. The access token itself is never logged. Microsoft support can trace a request with its `request-id`.

## License

[Apache License, Version 2.0](https://www.apache.org/licenses/LICENSE-2.0)
  
---

<div id="metatavu-custom-footer"><div align="center">
    <img src="https://metatavu.fi/wp-content/uploads/2024/02/cropped-metatavu-favicon.jpg" alt="Organization Logo" width="100">
    <p>© 2025 Metatavu. All rights reserved.</p>
    <p>
        <a href="https://www.metatavu.fi">Website</a> | 
        <a href="https://twitter.com/metatavu">Twitter</a> | 
        <a href="https://fi.linkedin.com/company/metatavu">LinkedIn</a>
    </p>
</div></div>
