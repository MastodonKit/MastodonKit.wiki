Below a list of resources implemented by MastodonKit. All the methods are documented and their descriptions are available via option+click on Xcode:

![documentation](https://cloud.githubusercontent.com/assets/19753339/25175832/83191756-24fc-11e7-9ca8-8f63e0c76b3c.png)

### Accounts

Fetches an account:

```swift
public struct Accounts {
    public static func account(id: Int) -> AccountResource
}
```

Gets the current user:

```swift
public struct Accounts {
    public static func currentUser() -> AccountResource
}
```

Gets an account's followers:

```swift
public struct Accounts {
    public static func followers(id: Int) -> AccountsResource
}
```

Gets who account is following:

```swift
public struct Accounts {
    public static func following(id: Int) -> AccountsResource
}
```

Gets an account's statuses:

```swift
public struct Accounts {
    public static func statuses(id: Int) -> TimelineResource
}
```

Follows an account:

```swift
public struct Accounts {
    public static func follow(id: Int) -> AccountResource
}
```

Unfollow an account:

```swift
public struct Accounts {
    public static func unfollow(id: Int) -> AccountResource
}
```

Blocks an account:

```swift
public struct Accounts {
    public static func block(id: Int) -> RelationshipResource
}
```

Unblocks an account:

```swift
public struct Accounts {
    public static func unblock(id: Int) -> RelationshipResource
}
```

Mutes an account:

```swift
public struct Accounts {
    public static func mute(id: Int) -> RelationshipResource
}
```

Unmutes an account:

```swift
public struct Accounts {
    public static func unmute(id: Int) -> RelationshipResource
}
```

Gets an account's relationships:

```swift
public struct Accounts {
    public static func relationships(id: Int) -> RelationshipsResource
}
```

Searches for accounts:

```swift
public struct Accounts {
    public static func search(query: String, limit: Int = default) -> AccountsResource
}
```

### Applications

Registers an application:

```swift
public struct Applications {
    public static func registerClient(name: String,
                                      redirectURI: String = default,
                                      scopes: [AccessScope],
                                      website: String? = default) -> RegisteredApplicationResource
}
```

### Blocks

Fetches a user's blocks:

```swift
public struct Blocks {
    public static func all() -> AccountsResource
}
```

### Favourites

Fetches a user's favourites:

```swift
public struct Favourites {
    public static func all() -> TimelineResource
}
```

### Follow Requests

Fetches a list of follow requests:

```swift
public struct FollowRequests {
    public static func all() -> AccountsResource
}
```

Authorizes a follow request:

```swift
public struct FollowRequests {
    public static func authorize(id: Int) -> AccountResource
}
```

Rejects a follow request:

```swift
public struct FollowRequests {
    public static func reject(id: Int) -> AccountResource
}
```

### Instances

Gets instance information:

```swift
public struct Instances {
    public static func current() -> InstanceResource
}
```

### Mute

Fetches a user's mute:

```swift
public struct Mutes {
    public static func all() -> AccountsResource
}
```

### Notifications

Fetches a user's notifications:

```swift
public struct Notifications {
    public static func all() -> NotificationsResource
}
```

Gets a single notification:

```swift
public struct Notifications {
    public static func notification(id: Int) -> NotificationResource
}
```

### Reports

Fetches a user's reports:

```swift
public struct Reports {
    public static func all() -> ReportsResource
}
```

Reports a user:

```swift
public struct Reports {
    public static func report(accountID: Int, statusID: Int, reason: String) -> ReportResource
}
```

### Search

Searches for content:

```swift
public struct Search {
    public static func search(query: String, resolve: Bool = default) -> ResultsResource
}
```

### Statuses

Fetches a status:

```swift
public struct Statuses {
    public static func status(id: Int) -> StatusResource
}
```

Gets a status context:

```swift
public struct Statuses {
    public static func context(id: Int) -> ContextResource
}
```

Gets a card associated with a status:

```swift
public struct Statuses {
    public static func card(id: Int) -> CardResource
}
```

Gets who reblogged a status:

```swift
public struct Statuses {
    public static func rebloggedBy(id: Int) -> AccountsResource
}
```

Gets who favourited a status:

```swift
public struct Statuses {
    public static func favouritedBy(id: Int) -> AccountsResource
}
```

Posts a new status:

```swift
public struct Statuses {
    public static func create(status: String,
                              replyToID: Int? = default,
                              sensitive: Bool? = default,
                              spoilerText: String? = default,
                              visibility: VisibilityType = default) -> StatusResource
}
```

Deletes a status:

```swift
public struct Statuses {
    public static func delete(id: Int) -> StatusResource
}
```

Reblogs a status:

```swift
public struct Statuses {
    public static func reblog(id: Int) -> StatusResource
}
```

Unreblogs a status:

```swift
public struct Statuses {
    public static func unreblog(id: Int) -> StatusResource
}
```

Favourites a status:

```swift
public struct Statuses {
    public static func favourite(id: Int) -> StatusResource
}
```

Unfavourites a status:

```swift
public struct Statuses {
    public static func unfavourite(id: Int) -> StatusResource
}
```

### Timelines

Retrieves the home timeline:

```swift
public struct Timelines {
    public static func home() -> TimelineResource
}
```

Retrieves the public timeline:

```swift
public struct Timelines {
    public static func `public`() -> TimelineResource
}
```

Retrieves a tag timeline:

```swift
public struct Timelines {
    public static func tag(_ hashtag: String) -> TimelineResource
}
```