# API documentation

## Endpoints

- [Index `GET`](#index-get)
- [Docs `GET`](#docs-get)
- [Signup `GET`](#signup-get)
- [Signup processor `POST`](#signup-processor-post)
- [Login `GET`](#login-get)
- [Login processor `POST`](#login-processor-post)
- [Logout `GET`](#logout-get)
- [Search `GET`](#search-get)
- [Snapshots `GET`](#snapshots-get)
- [Snapshot diff `GET`](#snapshot-diff-get)
- [Snapshot diff side by side `GET`](#snapshot-diff-side-by-side-get)
- [User `GET`](#user-get)
- [Public bookmarks `GET`](#public-bookmarks-get)
- [Snapshot `GET`](#snapshot-get)
- [Download snapshot `GET`](#download-snapshot-get)
- [Snapshot details `GET`](#snapshot-details-get)
- [Page info `POST`](#page-info-post)
- [Add bookmark `POST`](#add-bookmark-post)
- [Add resource `POST`](#add-resource-post)
- [Check bookmark `GET`](#check-bookmark-get)
- [Bookmark `GET`](#bookmark-get)
- [API `GET`](#api-get)
- [Oauth `GET`](#oauth-get)
- [Oauth verification `GET`](#oauth-verification-get)
- [Check token `POST`](#check-token-post)
- [ActivityPub inbox `POST`](#activitypub-inbox-post)
- [ActivityPub outbox `GET`](#activitypub-outbox-get)
- [ActivityPub webfinger `GET`](#activitypub-webfinger-get)
- [Profile `GET`](#profile-get)
- [Profile page `POST`](#profile-page-post)
- [Generate addon token `GET`](#generate-addon-token-get)
- [Delete addon token `POST`](#delete-addon-token-post)
- [Create bookmark form `GET`](#create-bookmark-form-get)
- [Create bookmark `POST`](#create-bookmark-post)
- [My bookmarks `GET`](#my-bookmarks-get)
- [Feeds `GET`](#feeds-get)
- [Edit feed form `GET`](#edit-feed-form-get)
- [Feed search `GET`](#feed-search-get)
- [Edit feed `POST`](#edit-feed-post)
- [Delete feed `POST`](#delete-feed-post)
- [Archive items `POST`](#archive-items-post)
- [Add feed `POST`](#add-feed-post)
- [Edit bookmark `GET`](#edit-bookmark-get)
- [Save bookmark `POST`](#save-bookmark-post)
- [Delete snapshot `POST`](#delete-snapshot-post)
- [Delete bookmark `POST`](#delete-bookmark-post)
- [Add tag `POST`](#add-tag-post)
- [Delete tag `POST`](#delete-tag-post)
- [edit collection form `GET`](#edit-collection-form-get)
- [save collection `POST`](#save-collection-post)

### Index `GET`

`GET /`

Landing page

---

### Docs `GET`

`GET /docs/*page`

Documentation & help

---

### Signup `GET`

`GET /signup`

Signup page

---

### Signup processor `POST`

`POST /signup`

Signup form processor

#### Arguments

|Name|Type|Required|Description|
|----|----|--------|-----------|
|**username**|`string`|`true`|Username of the new account|
|**email**|`string`|`true`|Email address of the new account|

---

### Login `GET`

`GET /login`

Login page

---

### Login processor `POST`

`POST /login`

Login form processor

#### Arguments

|Name|Type|Required|Description|
|----|----|--------|-----------|
|**username**|`string`|`true`|Username or email address of the new account|

---

### Logout `GET`

`GET /logout`

Destroys user session

---

### Search `GET`

`GET /search`

Global search

#### Arguments

|Name|Type|Required|Description|
|----|----|--------|-----------|
|**q**|`string`|`false`|Search terms|

---

### Snapshots `GET`

`GET /snapshots`

Search in snapshots by URL

#### Arguments

|Name|Type|Required|Description|
|----|----|--------|-----------|
|**query**|`string`|`false`|Search term to filter snapshots|

---

### Snapshot diff `GET`

`GET /snapshot_diff`

Compare two snapshots and display the differences

#### Arguments

|Name|Type|Required|Description|
|----|----|--------|-----------|
|**s1**|`string`|`true`|ID of the first snapshot|
|**s2**|`string`|`true`|ID of the second snapshot|

---

### Snapshot diff side by side `GET`

`GET /snapshot_diff_side_by_side`

Display two snapshots and their differences side by side

#### Arguments

|Name|Type|Required|Description|
|----|----|--------|-----------|
|**s1**|`string`|`true`|ID of the first snapshot|
|**s2**|`string`|`true`|ID of the second snapshot|

---

### User `GET`

`GET /users/:username`

User profile page

---

### Public bookmarks `GET`

`GET /bookmarks`

List public bookmarks with optional filters

#### Arguments

|Name|Type|Required|Description|
|----|----|--------|-----------|
|**query**|`string`|`false`|Search term to filter bookmarks by title|
|**owner**|`string`|`false`|Search term to filter bookmarks by username|
|**tag**|`string`|`false`|Search term to filter bookmarks by tag|
|**domain**|`string`|`false`|Search term to filter bookmarks by domain|
|**from**|`date`|`false`|Display only newer bookmarks. (Format: YYYY.MM.DD)|
|**to**|`date`|`false`|Display only older bookmarks. (Format: YYYY.MM.DD)|
|**search_in_snapshots**|`boolean`|`false`|Query parameter also applied to snapshot content. (Values: 0, 1)|
|**search_in_notes**|`boolean`|`false`|Query parameter also applied to bookmark notes. (Values: 0, 1)|

---

### Snapshot `GET`

`GET /snapshot`

Displays snapshots details with additional bookmark properties

#### Arguments

|Name|Type|Required|Description|
|----|----|--------|-----------|
|**sid**|`string`|`true`|Snapshot key|
|**bid**|`int`|`true`|Bookmark ID|

---

### Download snapshot `GET`

`GET /download_snapshot`

Download a self contained single file version of a snapshot

#### Arguments

|Name|Type|Required|Description|
|----|----|--------|-----------|
|**sid**|`string`|`true`|Snapshot key|

---

### Snapshot details `GET`

`GET /snapshot_details`

View snapshot details and resources

#### Arguments

|Name|Type|Required|Description|
|----|----|--------|-----------|
|**sid**|`string`|`true`|Snapshot key|

---

### Page info `POST`

`POST /page_info`

View information about a given webpage - mainly used by the addon

#### Arguments

|Name|Type|Required|Description|
|----|----|--------|-----------|
|**token**|`string`|`true`|Extension token. It can be found on the profile page|
|**text**|`string`|`false`|Page text. Returning all the matching tags if specified|

---

### Add bookmark `POST`

`POST /add_bookmark`

Add new bookmark

#### Arguments

|Name|Type|Required|Description|
|----|----|--------|-----------|
|**token**|`string`|`true`|Extension token. It can be found on the profile page|
|**url**|`URL`|`true`|URL of the bookmark|
|**title**|`string`|`true`|Title of the bookmark|
|**notes**|`string`|`false`|Bookmark notes|
|**favicon**|`string`|`false`|Data URL encoded favicon (https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/Data_URIs)|
|**public**|`boolean`|`false`|Marks bookmark as public|
|**tags**|`string`|`false`|Comma separated list of tags|
|**snapshot_title**|`string`|`false`|Title of the snapshot|
|**snapshot_text**|`string`|`false`|Text content of the snapshot|
|**snapshot**|`multipart file`|`false`|Snapshot file|

---

### Add resource `POST`

`POST /add_resource`

Add new resource to a snapshot

#### Arguments

|Name|Type|Required|Description|
|----|----|--------|-----------|
|**token**|`string`|`true`|Extension token. It can be found on the profile page|
|**sid**|`string`|`true`|Snapshot ID|
|**meta**|`JSON string`|`true`|List of resource metadata containing objects with mimetype, extension and filename information|
|**resource[0-9]+**|`multipart files`|`true`|Resource files|

---

### Check bookmark `GET`

`GET /check_bookmark`

Checks if a bookmark is already exists

#### Arguments

|Name|Type|Required|Description|
|----|----|--------|-----------|
|**token**|`string`|`true`|Extension token. It can be found on the profile page|
|**url**|`URL`|`true`|URL of the bookmark|

---

### Bookmark `GET`

`GET /bookmark`

Displays all details of a bookmark

#### Arguments

|Name|Type|Required|Description|
|----|----|--------|-----------|
|**id**|`int`|`true`|Bookmark ID|

---

### API `GET`

`GET /api`

Displays API documentation (this page)

---

### Oauth `GET`

`GET /oauth`

Creates OAuth requests

#### Arguments

|Name|Type|Required|Description|
|----|----|--------|-----------|
|**provider**|`string`|`true`|Oauth provider name|

---

### Oauth verification `GET`

`GET /oauth_redirect_handler`

Verifies OAuth requests

---

### Check token `POST`

`POST /check_token`

Verifies addon tokens

#### Arguments

|Name|Type|Required|Description|
|----|----|--------|-----------|
|**token**|`string`|`true`|Addon token|

---

### ActivityPub inbox `POST`

`POST /inbox/:username`

Inbox for ActivityPub messages

#### Arguments

|Name|Type|Required|Description|
|----|----|--------|-----------|
|**message**|`JSON`|`true`|ActivityPub message|

---

### ActivityPub outbox `GET`

`GET /outbox/:username`

Outbox of ActivityPub messages

---

### ActivityPub webfinger `GET`

`GET /.well-known/webfinger`

Webfinger response for ActivityPub

#### Arguments

|Name|Type|Required|Description|
|----|----|--------|-----------|
|**resource**|`string`|`true`|ActivityPub resource|

---

### Profile `GET`

`GET /profile`

Displays the user profile page

#### Authentication required

---

### Profile page `POST`

`POST /profile`

Displays the profile page with addon tokens

#### Authentication required

---

### Generate addon token `GET`

`GET /generate_addon_token`

Creates a new addon token

#### Authentication required

---

### Delete addon token `POST`

`POST /delete_addon_token`

Deletes an addon token

#### Authentication required

#### Arguments

|Name|Type|Required|Description|
|----|----|--------|-----------|
|**id**|`int`|`true`|Token ID|

---

### Create bookmark form `GET`

`GET /create_bookmark`

Show create bookmark form

#### Authentication required

---

### Create bookmark `POST`

`POST /create_bookmark`

Create new bookmark from webapp

#### Authentication required

#### Arguments

|Name|Type|Required|Description|
|----|----|--------|-----------|
|**url**|`string`|`true`|URL of the bookmark|
|**title**|`string`|`true`|Title of the bookmark|
|**notes**|`string`|`false`|Bookmark notes|
|**public**|`boolean`|`false`|Bookmark is publicly accessible|

---

### My bookmarks `GET`

`GET /my_bookmarks`

Displays bookmarks belongs to the current user with optional filters

#### Authentication required

#### Arguments

|Name|Type|Required|Description|
|----|----|--------|-----------|
|**query**|`string`|`false`|Search term to filter bookmarks by title|
|**tag**|`string`|`false`|Search term to filter bookmarks by tag|
|**domain**|`string`|`false`|Search term to filter bookmarks by domain|
|**from**|`date`|`false`|Display only newer bookmarks. (Format: YYYY.MM.DD)|
|**to**|`date`|`false`|Display only older bookmarks. (Format: YYYY.MM.DD)|
|**is_public**|`boolean`|`false`|Display only public bookmarks. (Values: 0, 1)|
|**is_private**|`boolean`|`false`|Display only private bookmarks. (Values: 0, 1)|
|**search_in_snapshots**|`boolean`|`false`|Query parameter also applied to snapshot content. (Values: 0, 1)|
|**search_in_notes**|`boolean`|`false`|Query parameter also applied to bookmark notes. (Values: 0, 1)|

---

### Feeds `GET`

`GET /feeds`

List feeds

#### Authentication required

---

### Edit feed form `GET`

`GET /edit_feed`

Edit feed form

#### Authentication required

#### Arguments

|Name|Type|Required|Description|
|----|----|--------|-----------|
|**id**|`string`|`true`|User feed ID|

---

### Feed search `GET`

`GET /feed_search`

Search for feed items

#### Authentication required

#### Arguments

|Name|Type|Required|Description|
|----|----|--------|-----------|
|**q**|`string`|`false`|Search Query|
|**include_read_items**|`bool`|`false`|Include read items in the results|
|**feed_id**|`int`|`false`|Limit search results to the specified feed|

---

### Edit feed `POST`

`POST /edit_feed`

Edit feed

#### Authentication required

#### Arguments

|Name|Type|Required|Description|
|----|----|--------|-----------|
|**id**|`string`|`true`|User feed ID|
|**name**|`string`|`true`|User feed name|

---

### Delete feed `POST`

`POST /delete_feed`

Delete feed

#### Authentication required

#### Arguments

|Name|Type|Required|Description|
|----|----|--------|-----------|
|**id**|`string`|`true`|User feed ID|

---

### Archive items `POST`

`POST /archive_items`

Mark unread items as read

#### Authentication required

#### Arguments

|Name|Type|Required|Description|
|----|----|--------|-----------|
|**bids**|`string`|`false`|Comma separated list of bookmark IDs|
|**fids**|`string`|`false`|Comma separated list of feed item IDs|

---

### Add feed `POST`

`POST /add_feed`

Add new feed

#### Authentication required

#### Arguments

|Name|Type|Required|Description|
|----|----|--------|-----------|
|**name**|`string`|`true`|Feed name|
|**url**|`string`|`true`|Feed URL|

---

### Edit bookmark `GET`

`GET /edit_bookmark`

Displays a bookmark with all the editable properties

#### Authentication required

#### Arguments

|Name|Type|Required|Description|
|----|----|--------|-----------|
|**id**|`int`|`true`|Bookmark ID|

---

### Save bookmark `POST`

`POST /save_bookmark`

Saves an edited bookmark

#### Authentication required

#### Arguments

|Name|Type|Required|Description|
|----|----|--------|-----------|
|**id**|`int`|`true`|Bookmark ID|
|**title**|`string`|`true`|Title of the bookmark|
|**notes**|`string`|`false`|Bookmark notes|
|**public**|`boolean`|`false`|Bookmark is publicly accessible. (Omit this argument in case of private bookmarks)|

---

### Delete snapshot `POST`

`POST /delete_snapshot`

Deletes a snapshot

#### Authentication required

#### Arguments

|Name|Type|Required|Description|
|----|----|--------|-----------|
|**bid**|`int`|`true`|Bookmark ID|
|**sid**|`int`|`true`|Snapshot ID|

---

### Delete bookmark `POST`

`POST /delete_bookmark`

Deletes a bookmark

#### Authentication required

#### Arguments

|Name|Type|Required|Description|
|----|----|--------|-----------|
|**id**|`int`|`true`|Bookmark ID|

---

### Add tag `POST`

`POST /add_tag`

Add tag to a bookmark

#### Authentication required

#### Arguments

|Name|Type|Required|Description|
|----|----|--------|-----------|
|**bid**|`int`|`true`|Bookmark ID|
|**tag**|`string`|`true`|Tag string|

---

### Delete tag `POST`

`POST /delete_tag`

Delete tag's bookmark

#### Authentication required

#### Arguments

|Name|Type|Required|Description|
|----|----|--------|-----------|
|**bid**|`int`|`true`|Bookmark ID|
|**tid**|`int`|`true`|Tag ID|

---

### edit collection form `GET`

`GET /edit_collection`

View to create or edit collections

#### Authentication required

#### Arguments

|Name|Type|Required|Description|
|----|----|--------|-----------|
|**collection_id**|`int`|`false`|collection id|

---

### save collection `POST`

`POST /edit_collection`

Create or edit collections

#### Authentication required

#### Arguments

|Name|Type|Required|Description|
|----|----|--------|-----------|
|**collection_id**|`int`|`false`|collection id|

---
