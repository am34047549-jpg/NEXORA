# NEXORA
# Database Schema

**Document Version:** 1.0  
**Project:** NEXORA  
**Status:** Proposed Database Design

---

## 1. Database Overview

NEXORA will use Cloud Firestore as its proposed primary database.

The database will organize user accounts, profiles, connections, conversations, messages and notifications.

The design will prioritize security, efficient queries, data consistency and future expansion.

## 2. Database Collections

The proposed database will contain these collections:

| Collection | Purpose |
|---|---|
| users | User account profiles |
| usernames | Unique username records |
| connectionRequests | Connection requests |
| connections | Accepted connections |
| conversations | One-to-one conversation records |
| messages | Individual messages |
| userInbox | Conversation lists for users |
| blocks | Blocked users |
| reports | User reports |
| deviceTokens | Notification device records |

## 3. Users Collection

Document ID: Firebase Authentication User ID.

Proposed fields:

| Field | Data Type | Description |
|---|---|---|
| uid | String | Unique user ID |
| username | String | Unique username |
| displayName | String | Public display name |
| email | String | Email address, if provided |
| phoneNumber | String | Phone number, if provided |
| photoURL | String | Profile image reference |
| bio | String | Short biography |
| createdAt | Timestamp | Account creation time |
| updatedAt | Timestamp | Last profile update |
| accountStatus | String | Account status |
| privacySettings | Map | User privacy preferences |

Private authentication credentials will remain under Firebase Authentication and will not be stored as plain text in Firestore.

## 4. Usernames Collection

Purpose: Ensure every username is unique.

Document ID: Normalized username.

Proposed fields:

- username
- uid
- createdAt

Username creation and modification must be protected against duplicate registrations and unauthorized changes.

## 5. Connection Requests Collection

Purpose: Store requests between users.

Proposed fields:

- requestId
- senderId
- receiverId
- status
- createdAt
- updatedAt

Possible statuses:

- pending
- accepted
- rejected
- cancelled

Only authorized users may create or respond to relevant requests.

## 6. Connections Collection

Purpose: Store accepted connections.

Proposed fields:

- connectionId
- userIds
- createdAt
- status

Both users must have an authorized relationship before the connection is considered active.

## 7. Conversations Collection

Purpose: Store information about private one-to-one conversations.

Proposed fields:

- conversationId
- participantIds
- createdAt
- updatedAt
- lastMessageAt
- lastMessagePreview
- conversationStatus

Each conversation must have exactly two participants in Generation 1.

## 8. Messages Collection

Messages will be stored in a subcollection under each conversation.

Proposed path:

`conversations/{conversationId}/messages/{messageId}`

Proposed fields:

- messageId
- senderId
- messageType
- text
- mediaReference
- createdAt
- updatedAt
- deliveryStatus

Supported message types:

- text
- image
- voice

Messages must only be readable by authorized conversation participants.

## 9. User Inbox Collection

Purpose: Provide each user with an efficient conversation list.

Proposed path:

`userInbox/{userId}/conversations/{conversationId}`

Proposed fields:

- conversationId
- otherParticipantId
- lastMessagePreview
- lastMessageAt
- unreadCount
- isArchived
- updatedAt

Inbox records must not grant access to conversations by themselves.

## 10. Blocks Collection

Purpose: Record blocked relationships.

Proposed fields:

- blockerId
- blockedUserId
- createdAt

Blocking must prevent prohibited interactions according to NEXORA privacy rules.

## 11. Reports Collection

Purpose: Record reports involving abuse, spam or inappropriate behavior.

Proposed fields:

- reportId
- reporterId
- reportedUserId
- conversationId
- messageId
- reason
- description
- status
- createdAt

Reports must only be accessible to authorized reporting and moderation processes.

## 12. Device Tokens Collection

Purpose: Support push notifications.

Proposed fields:

- tokenId
- uid
- deviceType
- deviceToken
- createdAt
- updatedAt

Notification tokens must be protected and associated with their authenticated user.

## 13. Media Storage

Images and voice recordings will be stored in cloud storage rather than directly inside Firestore documents.

The database will store secure media references and metadata.

Proposed media categories:

- profile images
- message images
- voice recordings

File size, file type, upload permissions and download permissions must be validated.

## 14. Data Security Rules

The database must enforce:

1. Authentication before private data access.
2. User ownership of private profile fields.
3. Unique username protection.
4. Authorized connection operations.
5. Conversation participant verification.
6. Message sender verification.
7. Restricted access to reports.
8. Restricted access to device tokens.
9. Secure media access.
10. Protection against unauthorized data modification.

Security rules must be tested before production use.

## 15. Data Consistency

The system must prevent:

- Duplicate usernames.
- Duplicate active connections.
- Unauthorized connection requests.
- Messages from unauthorized users.
- Invalid conversation participants.
- Unauthorized profile changes.

Sensitive multi-document operations may require trusted server-side processing.

## 16. Data Retention and Account Deletion

NEXORA must provide a documented account deletion process.

Account deletion must address:

- User profile records.
- Username availability.
- Messages and conversations.
- Uploaded media.
- Device tokens.
- Reports and records that must be retained for legitimate safety or legal reasons.

The final retention policy will be defined before public release.

## 17. Future Database Expansion

The database may later support:

- Group conversations.
- Communities.
- Business accounts.
- Voice and video calls.
- Premium subscriptions.
- Additional social features.

Future collections must be introduced without compromising existing data security.

---

**NEXORA — Connect Beyond Boundaries.**