# Meta Graph API research — Facebook Pages

**Research date:** 2026-12-05  
**Purpose:** Validate the initial Facebook Page integration and record constraints that affect architecture.  
**Documentation observed:** Meta Graph API reference pages displaying v27.0. Treat the API version as a configuration decision and re-check Meta's changelog before implementation.

## 1. Authentication and Page discovery

Meta's Graph API uses access tokens to identify the app, user and granted access. The application must not request or store a Facebook password.

The initial login flow should:
- Send the user through Meta OAuth.
- Validate the OAuth `state` value on callback.
- Exchange the authorization code server-side.
- Request only permissions required for the selected features.
- Discover Pages the user can access through the user accounts edge.
- Store the Page ID, Page name, granted Page tasks and Page access token securely.
- Handle revoked, expired or invalid tokens and require reauthorization when necessary.

Relevant references:
- [Graph API overview](https://developers.facebook.com/docs/graph-api/overview)
- [Get started with Graph API](https://developers.facebook.com/docs/graph-api/get-started)
- [User accounts / Pages the person can access](https://developers.facebook.com/docs/graph-api/reference/user/accounts)
- [Access token debugging](https://developers.facebook.com/docs/facebook-login/guides/access-tokens/debugging)

## 2. Initial permission candidates

The initial permission request should be minimized and mapped to features:

| Capability | Candidate permission / Page task | Notes |
|---|---|---|
| Discover Pages | `pages_show_list` | User must authorize the app and have Page access. |
| Publish Page posts | `pages_manage_posts` | Requires appropriate Page task, such as `CREATE_CONTENT`. |
| Read Page-owned content and engagement | `pages_read_engagement` | Confirm exact endpoint requirements. |
| Read user-generated Page content/comments | `pages_read_user_content` | Required where the endpoint and requested content demand it. |
| Reply to comments | `pages_manage_engagement` | Publishing comments requires a Page access token and `MODERATE` Page task. |

These are permission candidates, not a promise that all will be granted in Development mode or without App Review. Confirm Advanced Access, business verification and review requirements in the Meta App Dashboard for the actual app and use case.

## 3. Page publishing

The Page Feed edge supports publishing to a Page. Current documentation states that Page publishing requires a Page access token, `pages_manage_posts`, `pages_read_engagement` and `pages_show_list`, and the person must have a Page task such as `CREATE_CONTENT`.

Endpoint pattern:
- `POST /{page-id}/feed`

The integration should use HTTPS, a configured Graph API version, structured request/response models, pagination handling and normalized provider errors.

Reference:
- [Page Feed endpoint](https://developers.facebook.com/docs/graph-api/reference/page/feed)

## 4. Image publishing

The Page Photos edge supports publishing a single photo and uploading an unpublished photo. The documentation describes the `published` and `scheduled_publish_time` parameters for Page photos. When an uploaded photo is used as media in a scheduled post, Meta's documentation notes that `temporary=true` must be used in the relevant upload flow.

The implementation must distinguish:
- Upload-and-publish a single photo.
- Upload an unpublished photo for attachment to a Page post.
- Attach one or more uploaded photos to a Page feed post.

Do not assume a temporary photo ID is durable application media storage. Keep the original media in durable application-controlled storage until provider publication is confirmed and the retention policy permits cleanup.

Reference:
- [Page Photos endpoint](https://developers.facebook.com/docs/graph-api/reference/page/photos)

## 5. Native scheduled publishing — important architecture finding

Meta's Page Feed endpoint supports scheduled Page posts. Current documentation states:
- Use `published=false`.
- Supply `scheduled_publish_time` as a Unix timestamp.
- The documented time window is between 10 minutes and 75 days from the API request.
- The Page Feed publishing endpoint returns a post ID.
- Page scheduled posts can be read from `GET /{page-id}/scheduled_posts`.
- A Page access token is required to read the scheduled-posts edge.
- The scheduled-posts edge itself is read-only; creation happens through the Page Feed publishing endpoint.

References:
- [Page Feed endpoint](https://developers.facebook.com/docs/graph-api/reference/page/feed)
- [Page Scheduled Posts edge](https://developers.facebook.com/docs/graph-api/reference/page/scheduled_posts)
- [Page Post reference](https://developers.facebook.com/docs/graph-api/reference/page-post)

### Architecture consequence

For Facebook, use Meta-native scheduling rather than a local worker that wakes up at the due time and publishes the post. Keep a local normalized schedule record for ownership, user experience, auditing and reconciliation. A database-backed worker may periodically reconcile provider state, but it is not the primary Facebook publishing clock.

For a future provider without native scheduling, the scheduling service may use a database-backed worker behind the same provider-neutral contract.

### Unresolved provider behavior

Before implementing edit, reschedule and cancel operations, verify:
- Whether a scheduled Page post can be updated in place.
- Whether a scheduled Page post can be deleted/cancelled through the Page Post endpoint.
- Required permissions and Page tasks for those operations.
- Whether provider status changes can be observed reliably through polling or webhooks.

Do not implement local-only cancellation that leaves the actual Meta scheduled post active.

## 6. Comments and replies

The Page Post comments edge supports reading comments. Reading requires the same permissions needed to view the parent object. Access to comment IDs may require the user to perform the Page `MODERATE` task; Page Public Content Access alone may not expose comment IDs.

Publishing a comment or reply uses:
- `POST /{object-id}/comments`
- A Page access token.
- `pages_manage_engagement`.
- A person with the `MODERATE` task on the Page.

Check the comment's `can_comment` field before attempting a reply.

References:
- [Page Post Comments](https://developers.facebook.com/docs/graph-api/reference/page-post/comments)
- [Object Comments](https://developers.facebook.com/docs/graph-api/reference/object/comments)

## 7. Token lifecycle and errors

Meta documents token debugging through `debug_token`. Tokens can become invalid before an expected expiry because of security events, logout, password changes or authorization revocation. The application must handle OAuth error code 190 and require reauthorization when appropriate.

Never assume that a token will remain valid for the lifetime of a scheduled post. A scheduled post accepted by Meta can be published by Meta after the application user's interactive session ends, but later local management and reconciliation calls still need valid authorized access.

Reference:
- [Access token debugging and error handling](https://developers.facebook.com/docs/facebook-login/guides/access-tokens/debugging)

## 8. Implementation checklist

- [ ] Create/configure Meta developer app and Facebook Login product.
- [ ] Configure exact OAuth redirect URI(s), app domains and HTTPS deployment.
- [ ] Confirm app mode and test users/roles.
- [ ] Verify Page discovery and Page access token retrieval.
- [ ] Verify required permissions and Page tasks for each operation.
- [ ] Confirm Graph API version and set it in configuration.
- [ ] Test Page text publishing.
- [ ] Test single-photo publishing and unpublished photo attachment flow.
- [ ] Test native scheduled text and image posts within Meta's allowed window.
- [ ] Verify scheduled post listing, edit, reschedule and cancellation behavior.
- [ ] Test comments read and reply with required Page task.
- [ ] Verify App Review and Advanced Access requirements before onboarding external users.
