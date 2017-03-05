# Dirty documentation

`!chatgiveaway <action> <giveawayID> (ExtraArgs)`

## Actions

### `AddGiveaway <giveawayID>`

Adds giveaway to ArchiBoT's database, giveaway must be invite-only, running, with you being the creator.

Example: `!chatgiveaway AddGiveaway ABCDE`

### `ConnectGiveawayWithChat <giveawayID> <chatID> <ruleType> (ExtraRuleArgs)`

Connects `giveawayID` to `chatID` on `ruleType` rule. `chatID` can be 64-bit steamID or known chat name, like for chat relay.

**One chat/rule per command**, you can execute this multiple times for multiple chats/rules if needed.

#### Rules

Rule | Description
| --- | --- |
GroupMembersOnly | Once set, only group members are eligible for giveaway.
ChatMessagesCount `<count>` | Member must write in total `<count>` messages on the chat.

Examples:

`!chatgiveaway ConnectGiveawayWithChat ABCDE 110338190878500667 ChatMessagesCount 20` - We share the same giveaway with two chats, those members will need to write 20 messages in total.

`!chatgiveaway ConnectGiveawayWithChat ABCDE 2hu ChatMessagesCount 10` - Touhou chat members will need to write 10 messages in total.

`!chatgiveaway ConnectGiveawayWithChat ABCDE 2hu GroupMembersOnly` - But we restrict 2hu chat to group-members only

### `EnableGiveaway <giveawayID>`

Enables given giveaway as available for claiming, starts tracking messages and everything else.

Example: `!chatgiveaway EnableGiveaway ABCDE`

## More examples

Complete 3 commands for adding giveaway `ABCDE` for all chat users of Touhou Giveaways that posted at least 2 messages (including non-group members):

```
!chatgiveaway AddGiveaway ABCDE
!chatgiveaway ConnectGiveawayWithChat ABCDE 2hu ChatMessagesCount 2
!chatgiveaway EnableGiveaway ABCDE
```