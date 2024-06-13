# Discord Bot Utility with JDA

## Info
- Discord bots will be automatically logged out when the file is reloaded.
- This utility makes use of JDA, which will be automatically installed into your `plugins/skript-reflect` folder.
- This is currently fairly WIP, and while it should work as intended, bugs are expected.
- You can create a discord bot at [Discord Developer Portal](https://discord.com/developers/applications/).

## Requirements
1. After creating a bot, go to the **BOT** tab and create a bot.
2. Invite it to your server under the **OAuth2** tab.
3. Go to the **BOT** tab, scroll to "Privileged Gateway Intents" and enable the 3 options.

## Registering Your Discord Bot
- **Syntax:** `login to bot named %string% with token %string%`
- **Description:** Logs into your discord bot. The name does not have to be the bot's name; it's just used in the code to identify which bot you are talking about.
- **Note:** Do not attempt to do anything with the discord bot for 5 seconds after startup, as it may cause issues since it's loaded off the main thread.

## Listening to Text with Your Discord Bot
- **Syntax:** `add text listener %section% to %string%`
- **Example:**
    ```js
    create section with {_event} stored in {_test}:
        broadcast "Event: %{_event}% - Message: %message of {_event}%"
    add text listener {_test} to "test"
    ```

## Getting Event-Values from Text Event
- **Syntax:** `(text|message) of %object%`
- **Example:**
    ```js
    create section with {_event} stored in {_test}:
        broadcast "Message: %text of {_event}%"
    add text listener {_test} to "test"
    ```

## Deleting Event-Message from Text Event
- **Syntax:** `delete message %object%`
- **Example:**
    ```js
    create section with {_event} stored in {_test}:
        broadcast "Message: %text of {_event}%"
        delete message {_event}
    add text listener {_test} to "test"
    ```

## Setting the Activity of Your Discord Bot
- **Syntax:** `set activity of %string% to (1:watching|2:listening|3:streaming|4:competing) [in] %string%`
- **Description:** Sets the activity of your bot to watching, listening, streaming, or competing.
- **Examples:**
    ```js
    set activity of "Bot1" to watching "a video"
    set activity of "Bot1" to watching "%{members}% members"
    ```

## Channel from ID
- **Syntax:** `channel (with id|from id) %string% (with|using) %string%`
- **Example:**
    ```js
    set {_channel} to channel with id "1231638330320359476" using "test"
    send "test" to channel {_channel}
    ```

## Send Message to Channel
- **Syntax:** `send [message] %string% to channel %object%`
- **Description:** Requires the word `channel` as overriding the default send effect is not possible.
- **Example:**
    ```js
    set {_channel} to channel with id "1231638330320359476" using "test"
    send "test" to channel {_channel}
    ```

## Reply to Message
- **Syntax:** `reply in %object% with %string%`
- **Description:** Replies to a message in a message event.
- **Important:** Ensure you don't make a loop where your bot replies to itself infinitely.
- **Example:**
    ```js
    create section with {_event} stored in {_test}:
        set {_authorId} to id of sender (sender of {_event})
        broadcast "%sender of {_event}% -- %{_authorId}%"
        if "%{_authorId}%" = "1248648849719820527":
            stop
        broadcast "Event: %class of {_event}% - Message: %text of {_event}%"
        reply in {_event} with "test"
    ```

## Sender of Event
- **Syntax:** `sender of %object%`
- **Example:**
    ```js
    create section with {_event} stored in {_test}:
        set {_authorId} to id of sender (sender of {_event})
        broadcast "%sender of {_event}% -- %{_authorId}%"
        if "%{_authorId}%" = "1248648849719820527":
            stop
        broadcast "Event: %class of {_event}% - Message: %text of {_event}%"
        reply in {_event} with "test"
    ```

## Sender ID
- **Syntax:** `id of sender %object%`
- **Example:**
    ```js
    create section with {_event} stored in {_test}:
        set {_authorId} to id of sender (sender of {_event})
        broadcast "%sender of {_event}% -- %{_authorId}%"
        if "%{_authorId}%" = "1248648849719820527":
            stop
        broadcast "Event: %class of {_event}% - Message: %text of {_event}%"
        reply in {_event} with "test"
    ```
