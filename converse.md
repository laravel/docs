# Laravel Converse

- [Introduction](#introduction)
- [Installation](#installation)
- [Configuration](#configuration)
    - [Webhooks](#webhooks)
    - [Queues](#queues)
    - [Rate Limits](#rate-limits)
    - [Database, Cache, and Storage](#database-and-cache)
- [Platforms](#platforms)
    - [Slack](#slack)
    - [Telegram](#telegram)
    - [GitHub](#github)
    - [Microsoft Teams](#microsoft-teams)
- [Defining Bots](#defining-bots)
    - [Chatting From the Terminal](#chatting-from-the-terminal)
    - [Debouncing Messages](#debouncing-messages)
    - [Middleware](#middleware)
- [AI Agents](#ai-agents)
    - [Agent Bots](#agent-bots)
    - [Agent Tools](#agent-tools)
    - [Tool Approvals](#tool-approvals)
    - [Scheduled Turns](#scheduled-turns)
    - [Prompting Agents](#prompting-agents)
- [Handlers](#handlers)
    - [Creating Handlers](#creating-handlers)
    - [Bot Events](#bot-events)
    - [Linking Platform Accounts](#linking-platform-accounts)
    - [Subscriptions](#subscriptions)
    - [Batched Messages](#batched-messages)
    - [Combining Agents and Handlers](#combining-agents-and-handlers)
- [Threads](#threads)
    - [Sending Messages](#sending-messages)
    - [Editing, Deleting, and Reacting](#editing-deleting-and-reacting)
    - [Typing Indicators](#typing-indicators)
    - [Thread Metadata](#thread-metadata)
    - [Message History](#message-history)
    - [Channels and Direct Messages](#channels-and-direct-messages)
    - [Capabilities](#capabilities)
- [Cards](#cards)
    - [Handling Button Clicks](#handling-button-clicks)
    - [Menus](#menus)
    - [Link Buttons](#link-buttons)
    - [Raw Platform Payloads](#raw-platform-payloads)
- [Attachments](#attachments)
- [Web Chat](#web-chat)
    - [Rendering the Chat](#rendering-the-chat)
    - [Running Web Turns](#running-web-turns)
    - [Paginating Messages](#paginating-messages)
    - [Starting New Threads](#starting-new-threads)
    - [Sending Messages From the Browser](#sending-messages-from-the-browser)
    - [Sending Files From the Browser](#sending-files-from-the-browser)
    - [Approving Tools in the Browser](#approving-tools-in-the-browser)
    - [Reacting to the Chat](#reacting-to-the-chat)
    - [Handling Errors](#handling-errors)
    - [Identifying Web Users](#identifying-web-users)
    - [Allowing Guests](#allowing-guests)
    - [Building Your Own Chat](#building-your-own-chat)
- [Custom Drivers](#custom-drivers)
- [Pruning Threads](#pruning-threads)
- [Testing](#testing)
    - [Testing Web Chats](#testing-web-chats)

<a name="introduction"></a>
## Introduction

[Laravel Converse](https://github.com/laravel/converse) gives you a unified API for building chat bots that communicate across Slack, Telegram, GitHub, Microsoft Teams, and your own application's web pages. You write your bot once, and Converse handles each platform's webhooks, threads, and message formats.

For example, you might build a support bot that answers questions in your team's Slack channels, replies to new GitHub issues, and chats with customers on your application's help page. Converse also integrates with the [Laravel AI SDK](/docs/{{version}}/ai-sdk), so an AI agent can answer your bot's messages while Converse manages conversation memory, typing indicators, [tools](#agent-tools), and [tool approvals](#tool-approvals).

If you're starting a new agent project from scratch, check out [Agent Kit](/docs/{{version}}/agent-kit), which ships with Converse and the AI SDK already configured.

<a name="installation"></a>
## Installation

Converse requires PHP 8.4 or higher. Install it in your application with Composer:

```shell
composer require laravel/converse
```

Next, run the `converse:install` Artisan command:

```shell
php artisan converse:install
```

This command publishes `config/converse.php`, `routes/bot.php`, and the Converse and AI SDK migrations. It also generates an `Assistant` agent in `app/Ai/Agents`, registers it as the `assistant` bot, and offers to run your database migrations.

During installation, the command asks whether you plan to build a web chat. Answering yes registers the `assistant` bot on the `web` connection and, in an Inertia application using Vue or React, scaffolds the chat page described in the [web chat guide](#web-chat). Answering no leaves `assistant` without platform connections until you add them in `routes/bot.php`. You may skip this prompt by passing `--without-web`.

The `Assistant` agent uses the AI SDK's default provider, so add your provider's credentials, such as `OPENAI_API_KEY`, to `.env`. To configure another provider, check out the [AI SDK configuration guide](/docs/{{version}}/ai-sdk#configuration).

Once Converse is installed, test the `assistant` bot right in your terminal with `php artisan converse:chat assistant`. To learn more about terminal chat options, check out [chatting from the terminal](#chatting-from-the-terminal).

> [!WARNING]
> Converse processes messages from chat platforms and web chats on your queue, so your bots reply only while a [queue worker](/docs/{{version}}/queues#running-the-queue-worker) is running.

<a name="configuration"></a>
## Configuration

Converse keeps its settings in `config/converse.php`. Its `connections` array pairs each driver with the credentials for a single platform account, and starts with one connection for every supported platform:

```php
'connections' => [
    'slack' => [
        'driver' => 'slack',
        'bot_token' => env('SLACK_BOT_TOKEN'),
        'webhook_secret' => env('SLACK_WEBHOOK_SECRET'),
    ],

    'telegram' => [
        'driver' => 'telegram',
        'bot_token' => env('TELEGRAM_BOT_TOKEN'),
        'bot_username' => env('TELEGRAM_BOT_USERNAME'),
        'webhook_secret' => env('TELEGRAM_WEBHOOK_SECRET'),
    ],

    'github' => [
        'driver' => 'github',
        'app_id' => env('GITHUB_APP_ID'),
        'private_key' => env('GITHUB_PRIVATE_KEY'),
        'webhook_secret' => env('GITHUB_WEBHOOK_SECRET'),
    ],

    'teams' => [
        'driver' => 'teams',
        'client_id' => env('TEAMS_CLIENT_ID'),
        'client_secret' => env('TEAMS_CLIENT_SECRET'),
        'tenant_id' => env('TEAMS_TENANT_ID'),
    ],

    'web' => [
        'driver' => 'web',
        // ...
    ],
],
```

Because each connection represents one account, you may define multiple connections using the same driver, such as two Slack connections for separate Slack workspaces. To learn about the `web` connection's options, check out [running web turns](#running-web-turns).

<a name="webhooks"></a>
### Webhooks

Each bot receives webhooks for its connections at this URL:

```text
{APP_URL}/converse/{bot}/{connection}
```

For example, a bot named `support` receives Slack webhooks at `/converse/support/slack`. Converse verifies and acknowledges every incoming webhook immediately, then processes the event on your queue.

A bot accepts webhooks only for connections [registered on that bot](#defining-bots) in `routes/bot.php`. Converse returns a `404` status code for webhooks sent to any unregistered connection, including a platform's verification request. Register the bot on its connection before configuring the platform.

<a name="queues"></a>
### Queues

Converse uses your application's default queue connection and queue name unless you override them with `CONVERSE_QUEUE_CONNECTION` and `CONVERSE_QUEUE_NAME`:

```ini
CONVERSE_QUEUE_CONNECTION=redis
CONVERSE_QUEUE_NAME=converse
```

Queued jobs that answer your bots' messages time out after 60 seconds by default. If your agents call several slow tools, raise the limit with `CONVERSE_TURN_TIMEOUT`, keeping your queue connection's [`retry_after`](/docs/{{version}}/queues#job-expiration) value higher than the timeout:

```ini
CONVERSE_TURN_TIMEOUT=180
```

This timeout also applies to web chat turns, as covered in [running web turns](#running-web-turns).

<a name="rate-limits"></a>
### Rate Limits

When Slack, Telegram, GitHub, or Microsoft Teams rate-limits an API request, Converse waits for the duration the platform asks for before retrying. For short waits, up to 5 seconds by default, Converse pauses the job and retries the request in place. You may adjust that threshold by adding `rate_limit_wait` to the `turns` array in `config/converse.php`:

```php
'turns' => [
    // ...
    'rate_limit_wait' => 10,
],
```

For longer waits, Converse releases the job back onto your [queue](#queues) so it runs again once the wait expires, and it releases rate-limited actions, reactions, and commands back onto the queue too. Each job gets up to 3 attempts by default, which you may change with `max_attempts` in the `turns` array. Once attempts run out, Converse drops the turn without sending a failure message. Because the `sync`, `deferred`, and `background` queue drivers can't delay jobs, a rate-limited job on those drivers fails immediately, and Converse re-processes its messages when the next message arrives.

A retried handler runs from the beginning, so it resends any messages it sent before hitting the rate limit. For an agent bot, Converse caches the finished reply and sends it on the next attempt without prompting the agent again, unless a new message arrived in the meantime.

Outside a turn, such as in your own queued jobs, a rate-limited request throws `RateLimitedException`. Call its `retryAfter` method to get the number of seconds to wait:

```php
use Laravel\Converse\Exceptions\RateLimitedException;

try {
    $thread->send('Your deployment finished.');
} catch (RateLimitedException $exception) {
    $this->release($exception->retryAfter());
}
```

<a name="database-and-cache"></a>
### Database, Cache, and Storage

Converse stores threads and messages on your application's default database connection, and uses your default cache store to lock each thread while a bot answers it. The cache store must support [atomic locks](/docs/{{version}}/cache#atomic-locks), and if you run queue workers across multiple servers, every worker must share the same cache store. Set `CONVERSE_DB_CONNECTION` and `CONVERSE_CACHE_STORE` to choose a different database connection or cache store:

```ini
CONVERSE_DB_CONNECTION=pgsql
CONVERSE_CACHE_STORE=redis
```

Converse saves [files users send](#attachments) to your application's default filesystem disk. Because a queue worker stores each file while handling the message and your web server may later serve it to the browser, both processes must be able to reach the same disk. When your queue workers run on separate servers from your web server, as on [Laravel Cloud](https://cloud.laravel.com), store attachments in object storage such as an S3 bucket.

<a name="platforms"></a>
## Platforms

Converse ships with drivers for Slack, Telegram, GitHub, and Microsoft Teams. Each platform requires its own credentials and sends webhooks to a public HTTPS URL, such as your [Laravel Cloud](https://cloud.laravel.com) domain or a tunnel from [Laravel Herd](https://herd.laravel.com), [Expose](https://expose.dev), or [Ngrok](https://ngrok.com/).

Run the `converse:setup` Artisan command to connect a platform and write its credentials to your local `.env` file. If the webhook URL points at a deployed environment, copy those variables into your production environment as well. You may re-run `converse:setup` whenever your URL changes, and pass `--bot` when several bots share a connection.

<a name="slack"></a>
### Slack

The fastest way to connect a Slack bot is `converse:setup`. Make sure you've [registered your bot on the `slack` connection](#webhooks) first, then run:

```shell
php artisan converse:setup slack
```

The command creates the Slack App with an app configuration token that you can generate under **Your App Configuration Tokens** at [api.slack.com/apps](https://api.slack.com/apps). Converse doesn't save that token. After you install the app and paste its bot token, the command writes `SLACK_BOT_TOKEN` and `SLACK_WEBHOOK_SECRET` to `.env` and points the app at your webhook URL, which Slack verifies right away.

<a name="configuring-slack-manually"></a>
#### Configuring Slack Manually

If you'd rather create the Slack App yourself, make sure your application is reachable at a public HTTPS URL and your bot is [registered on the `slack` connection](#webhooks) first, because Slack sends a verification request as soon as you create the app. While developing locally, expose your application with a tunnel such as [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/), [Expose](https://expose.dev), or [Ngrok](https://ngrok.com/).

Open [api.slack.com/apps](https://api.slack.com/apps), click **Create New App**, choose **From a manifest**, and select your workspace. Paste the manifest below, replacing `support` with your bot's name and each URL with your bot's [webhook URL](#webhooks):

```json
{
    "display_information": {
        "name": "support"
    },
    "features": {
        "app_home": {
            "home_tab_enabled": false,
            "messages_tab_enabled": true,
            "messages_tab_read_only_enabled": false
        },
        "bot_user": {
            "display_name": "support",
            "always_online": true
        },
        "agent_view": {
            "agent_description": "Answers questions from the support team."
        },
        "slash_commands": [
            {
                "command": "/support",
                "url": "https://example.com/converse/support/slack",
                "description": "Talk to the support bot",
                "should_escape": false
            }
        ]
    },
    "oauth_config": {
        "scopes": {
            "bot": [
                "app_mentions:read",
                "assistant:write",
                "channels:history",
                "channels:read",
                "chat:write",
                "chat:write.public",
                "commands",
                "files:read",
                "files:write",
                "groups:history",
                "groups:read",
                "im:history",
                "im:read",
                "im:write",
                "mpim:history",
                "mpim:read",
                "reactions:read",
                "reactions:write",
                "users:read"
            ]
        },
        "pkce_enabled": false
    },
    "settings": {
        "event_subscriptions": {
            "request_url": "https://example.com/converse/support/slack",
            "bot_events": [
                "app_mention",
                "message.channels",
                "message.groups",
                "message.im",
                "message.mpim",
                "reaction_added",
                "reaction_removed"
            ]
        },
        "interactivity": {
            "is_enabled": true,
            "request_url": "https://example.com/converse/support/slack"
        },
        "org_deploy_enabled": false,
        "socket_mode_enabled": false,
        "token_rotation_enabled": false,
        "is_mcp_enabled": false
    }
}
```

Once you create the Slack App, Slack warns that the request URL isn't verified yet. That's expected, because Converse rejects Slack's verification request until you configure the signing secret.

Install the Slack App in your workspace, then copy the "Bot User OAuth Token" from **Install App** and the "Signing Secret" from **Basic Information** into your environment variables:

```ini
SLACK_BOT_TOKEN=xoxb-your-bot-token
SLACK_WEBHOOK_SECRET=your-signing-secret
```

Redeploy your application, then click **Click here to verify** in the warning on the **App Manifest** page. Slack resends the verification challenge and Converse confirms the endpoint.

Next, invite the bot to every channel it should read by sending `/invite @support` in each channel. The bot receives direct messages without an invitation. Reinstall the Slack App in your workspace whenever you change its scopes.

Your bot answers the manifest's `/support` slash command only when its [handler](#creating-handlers) implements `HandlesCommands`, because agent bots don't answer slash commands on their own. If you don't need slash commands, remove the `slash_commands` block from the manifest.

<a name="telegram"></a>
### Telegram

The fastest way to connect a Telegram bot is `converse:setup`. Make sure you've [registered your bot on the `telegram` connection](#webhooks) first, then run:

```shell
php artisan converse:setup telegram
```

The command walks you through creating the bot with [@BotFather](https://t.me/botfather), writes `TELEGRAM_BOT_TOKEN`, `TELEGRAM_BOT_USERNAME`, and `TELEGRAM_WEBHOOK_SECRET` to `.env`, and registers your bot's webhook URL with Telegram.

<a name="configuring-telegram-manually"></a>
#### Configuring Telegram Manually

If you'd rather configure the bot yourself, send `/newbot` to [@BotFather](https://t.me/botfather). Add the bot's token, its username without the `@`, and a random webhook secret to `.env`. Telegram allows letters, numbers, underscores, and hyphens in the secret:

```ini
TELEGRAM_BOT_TOKEN=123456789:your-bot-token
TELEGRAM_BOT_USERNAME=support_bot
TELEGRAM_WEBHOOK_SECRET=your-random-secret
```

Next, register the bot's webhook URL and secret with Telegram, substituting your bot token, webhook URL, and secret:

```shell
curl -X POST "https://api.telegram.org/bot<your-bot-token>/setWebhook" \
    -d "url=https://example.com/converse/support/telegram" \
    -d "secret_token=<your-webhook-secret>" \
    -d "allowed_updates=[\"message\",\"edited_message\",\"channel_post\",\"edited_channel_post\",\"callback_query\",\"message_reaction\"]"
```

By default, Telegram's privacy mode limits a bot to group messages aimed directly at it, such as commands and replies to the bot. To receive every message in a group, send `/setprivacy` to BotFather, choose "Disable", then remove the bot from each group and add it back. Telegram also delivers reaction events only to bots that are group administrators.

On Telegram, each chat is a channel. In a group with topics enabled, each topic is its own thread. Otherwise, the entire chat is a single thread.

<a name="github"></a>
### GitHub

On GitHub, a repository is a channel, each issue or pull request is a thread, and each comment is a message. Your bot posts comments as a GitHub App.

The fastest way to connect a GitHub bot is `converse:setup`. Make sure you've [registered your bot on the `github` connection](#webhooks) first, then run:

```shell
php artisan converse:setup github
```

The command opens a GitHub page prefilled with the permissions, events, and webhook URL your bot needs. Once you confirm on GitHub, the command writes `GITHUB_APP_ID`, `GITHUB_PRIVATE_KEY`, `GITHUB_WEBHOOK_SECRET`, `GITHUB_CLIENT_ID`, and `GITHUB_CLIENT_SECRET` to `.env` and prints a link to install the app.

<a name="configuring-github-manually"></a>
#### Configuring GitHub Manually

If you'd rather create the GitHub App yourself, open **Settings > Developer settings > GitHub Apps** for your user or organization, click **New GitHub App**, and configure these settings:

<div class="content-list" markdown="1">

- **Webhook URL**: Your bot's [webhook URL](#webhooks), such as `https://example.com/converse/support/github`.
- **Webhook secret**: A random string that Converse uses to verify each webhook.
- **Repository permissions**: "Read and write" for **Issues** and **Pull requests**, and "Read-only" for **Metadata**.
- **Subscribe to events**: **Issues**, **Issue comment**, **Pull request**, and **Pull request review comment**.
- **Where can this GitHub App be installed?**: "Any account" if the app should serve accounts other than your own.

</div>

Once you create the app, copy its "App ID" and click **Generate a private key**. Install the app on the repositories your bot serves, then add the App ID, private key, and webhook secret to `.env`. Wrap the key in double quotes so it can span multiple lines, or pass a `file://` URL pointing to the key file:

```ini
GITHUB_APP_ID=123456
GITHUB_WEBHOOK_SECRET=your-random-secret
GITHUB_PRIVATE_KEY="-----BEGIN RSA PRIVATE KEY-----
MIIEpAIBAAKCAQEA...
-----END RSA PRIVATE KEY-----"

# Or...
GITHUB_PRIVATE_KEY=file:///path/to/your-app.private-key.pem
```

For repositories hosted on GitHub Enterprise Server, add a `base_url` option with your instance's API URL to the `github` connection in `config/converse.php`:

```php
'github' => [
    'driver' => 'github',
    // ...
    'base_url' => 'https://github.example.com/api/v3',
],
```

<a name="github-platform-differences"></a>
#### GitHub Platform Differences

The body of an issue or pull request is the first message in its thread. Comments on a pull request's **Files changed** tab form separate threads, so your bot's reply appears under the review comment it answers. Converse treats both `@{slug}` and `@{slug}[bot]` as mentions, where `{slug}` is your GitHub App's slug.

GitHub renders comments as GitHub Flavored Markdown. Converse posts plain strings as literal text, so Markdown characters are escaped and `@` handles don't notify anyone. To format a comment or mention a user, send a [`Markdown` instance](#sending-messages). Converse also renders [cards](#cards) as Markdown, turning link buttons into links and other controls into bold labels.

Because GitHub doesn't support interactive buttons, [tool approval](#tool-approvals) requests ask the user to reply with a word such as `approve` or `reject`. The reply may mention the bot, as in `@support approve`.

On GitHub, an event's [user](#bot-events) `id` method returns the author's GitHub login, such as `taylorotwell`.

Your bot may add and remove the eight reactions GitHub supports, which map to these `Emoji` enum cases: `ThumbsUp`, `ThumbsDown`, `Laugh`, `Thinking`, `Heart`, `Party`, `Rocket`, and `Eyes`. GitHub doesn't deliver reaction events to your bot, and while your bot may edit an issue or pull request body, it can't delete it. To check which other features GitHub supports, check out the [capabilities](#capabilities) table.

<a name="microsoft-teams"></a>
### Microsoft Teams

On Microsoft Teams, a personal chat with your bot is a direct message, and a group chat is a channel with a single thread. In a Teams channel, each post and its replies form a thread, so your bot answers in the reply chain where it was mentioned.

The fastest way to connect a Teams bot is `converse:setup`. Make sure you've [registered your bot on the `teams` connection](#webhooks) first, then run:

```shell
php artisan converse:setup teams
```

You'll need a Microsoft 365 account that may upload custom Teams apps. The command can't set the bot's messaging endpoint for you, so it shows your webhook URL and walks you through creating the bot in the [Teams Developer Portal](https://dev.teams.microsoft.com/bots). Once you paste the bot ID, client secret, and tenant ID, the command checks them with Microsoft Entra and writes `TEAMS_CLIENT_ID`, `TEAMS_CLIENT_SECRET`, and `TEAMS_TENANT_ID` to `.env`.

<a name="configuring-microsoft-teams-manually"></a>
#### Configuring Microsoft Teams Manually

If you'd rather configure the bot yourself, open **Tools > Bot management** in the [Teams Developer Portal](https://dev.teams.microsoft.com/bots) and create a new bot. Under **Configure**, choose **HTTPS endpoint** and enter your bot's [webhook URL](#webhooks), such as `https://example.com/converse/support/teams`. Under **Client secrets**, add a secret and copy its value. Then add the bot ID, the secret, and your Microsoft Entra tenant ID to `.env`:

```ini
TEAMS_CLIENT_ID=00000000-0000-0000-0000-000000000000
TEAMS_CLIENT_SECRET=your-client-secret
TEAMS_TENANT_ID=00000000-0000-0000-0000-000000000000
```

To message the bot, add it to a Teams app under **Apps > App features > Bot** in the Developer Portal and choose **Preview in Teams**.

> [!WARNING]
> When `TEAMS_TENANT_ID` is empty, the bot is multi-tenant and accepts messages from any Microsoft 365 organization that installs it. Set the tenant ID to limit the bot to your own organization.

<a name="microsoft-teams-platform-differences"></a>
#### Microsoft Teams Platform Differences

By default, Teams sends your bot only the channel and group chat messages that mention it. Converse removes the bot's own mention from the message text, and turns mentions of other people into `@Name`.

On Teams, an event's [user](#bot-events) `id` method returns the person's Microsoft Entra object ID, or their Teams user ID when Teams doesn't send one. Converse posts plain strings as plain text. To format a message or mention a user, send a [`Markdown` instance](#sending-messages).

Converse renders [cards](#cards) as Adaptive Cards, so buttons, menus, and [tool approvals](#tool-approvals) work as they do on Slack. Teams bots can't add reactions or send ephemeral messages, and Converse doesn't download files users send on Teams. To check which other features Teams supports, check out the [capabilities](#capabilities) table.

<a name="github-installation-tokens"></a>
#### GitHub Installation Tokens

Sometimes another GitHub client, such as GitHub's MCP server, should act as your bot. Instead of signing a GitHub App token yourself, you may ask the GitHub driver for an installation access token using the `installationToken` method. Since `Converse::connection` may return any driver, check for the `GithubDriver` before calling it:

```php
use Laravel\Converse\Drivers\Github\GithubDriver;
use Laravel\Converse\Facades\Converse;

$github = Converse::connection('github');

if ($github instanceof GithubDriver) {
    $token = $github->installationToken('laravel/converse');
}
```

By default, the token can only reach the repository you name, which makes it safe to hand to an agent's tools. If the client needs every repository your GitHub App's installation serves, set the `scoped` argument to `false`. Converse then returns the same token it uses for its own GitHub requests:

```php
$token = $github->installationToken('laravel/converse', scoped: false);
```

GitHub installation tokens expire after an hour. Converse caches each token and replaces it before it expires, so you should call `installationToken` each time you need a token instead of storing the value yourself.

<a name="defining-bots"></a>
## Defining Bots

You register bots in `routes/bot.php` with the `Converse` facade. Running `converse:install` already registers the `assistant` bot there:

```php
use App\Ai\Agents\Assistant;
use Laravel\Converse\Facades\Converse;

Converse::agent('assistant', Assistant::class)
    ->connections([
        'web',
        // 'slack',
        // 'telegram',
    ]);
```

Every bot has a name, one or more [connections](#configuration), and either an AI agent or a handler that answers incoming messages:

<div class="content-list" markdown="1">

- An **agent bot** answers messages with an [AI agent](#ai-agents) and is registered with `Converse::agent`. Choose an agent bot for open-ended conversations, such as answering support questions.
- A **handler bot** answers messages with a PHP [handler](#handlers) class you write and is registered with `Converse::bot`. Choose a handler bot for predictable commands and workflows, such as running a deployment when someone types `/deploy`.

</div>

An agent bot can also pair with a handler for specific events such as slash commands. To learn how they work together, check out [combining agents and handlers](#combining-agents-and-handlers).

Generate an agent with `php artisan make:bot SupportAgent --agent`, or a handler with `php artisan make:bot DeployBot`. To learn how to customize each class, check out [agent bots](#agent-bots) and [creating handlers](#creating-handlers). Register them in `routes/bot.php` using `connection` for one or more connection names, or `connections` for an array:

```php
use App\Ai\Agents\SupportAgent;
use App\Bots\DeployBot;
use Laravel\Converse\Facades\Converse;

Converse::agent('support', SupportAgent::class)
    ->connection('slack', 'telegram');

Converse::bot('deploy', DeployBot::class)
    ->connection('slack');
```

Each time a bot answers new messages in a thread is called a "turn". Converse runs at most one turn per thread at a time.

To inspect every registered bot and its connections, run the `converse:list` Artisan command:

```shell
php artisan converse:list
```

<a name="chatting-from-the-terminal"></a>
### Chatting From the Terminal

While building a bot, you can chat with it locally in your terminal using `converse:chat`:

```shell
php artisan converse:chat support
```

To chat as one of your application's users, pass the user's ID to `--user`. Converse loads the user through the guard configured on the bot's `web` connection, or your application's default guard, and runs it through your [user resolver](#identifying-web-users) if you've defined one. Each bot event's `user` method returns that user, and an agent bot receives them as its [`$participant`](#agent-bots), as on the `web` connection:

```shell
php artisan converse:chat support --user=1
```

Terminal chat runs synchronously in your shell, so it doesn't need a chat platform, a deployment, or a queue worker. For agent bots, it also prints each tool call the agent makes.

Every line you type arrives as a direct message. If a handler implements `HandlesMentions` without implementing `HandlesDirectMessages` or `HandlesMessages`, Converse delivers terminal messages to `handleMention`, so the handler generated by `make:bot` answers them out of the box.

Lines starting with `/` arrive as slash commands, except for built-in terminal chat commands, which you can list by typing `/help`. Type `exit` or press Escape to leave the chat. The command prints the thread's ID so you can resume the conversation later with `--thread`. When resuming a user conversation, pass the same `--user` ID you started with.

You may omit the bot name when your application defines only one bot. You may also pass a message as the second argument to send a single prompt, print the reply, and exit:

```shell
php artisan converse:chat support "Where is my order?"
```

<a name="debouncing-messages"></a>
### Debouncing Messages

People often send several short messages in a row instead of one paragraph. Call `debounce` to wait a few seconds after a message arrives before starting a turn, so Converse groups follow-up messages into the same turn:

```php
use App\Ai\Agents\SupportAgent;
use Laravel\Converse\Facades\Converse;

Converse::agent('support', SupportAgent::class)
    ->connection('slack')
    ->debounce(3);
```

To apply a default debounce delay to every bot, set `CONVERSE_TURN_DEBOUNCE` in `.env`.

<a name="middleware"></a>
### Middleware

Middleware let you inspect, transform, or drop incoming bot events before your bot handles them. Generate a middleware class in `app/Bots/Middleware` with `make:bot-middleware`:

```shell
php artisan make:bot-middleware EnsureUserIsEmployee
```

Call `$next($event)` to pass the event to your bot, or return `null` to drop it:

```php
<?php

namespace App\Bots\Middleware;

use Closure;
use Laravel\Converse\Contracts\BotEvent;

class EnsureUserIsEmployee
{
    /**
     * Handle an incoming bot event.
     */
    public function handle(BotEvent $event, Closure $next): mixed
    {
        if (! in_array($event->user()->id(), config('services.slack.employees', []))) {
            return null;
        }

        return $next($event);
    }
}
```

Attach middleware to a bot in `routes/bot.php` with `middleware`, which accepts class names, closures, and middleware instances:

```php
use App\Ai\Agents\SupportAgent;
use App\Bots\Middleware\EnsureUserIsEmployee;
use Laravel\Converse\Facades\Converse;

Converse::agent('support', SupportAgent::class)
    ->connection('slack')
    ->middleware(EnsureUserIsEmployee::class);
```

For example, to restrict a bot to direct messages, pass a closure that drops every other event:

```php
use App\Ai\Agents\SupportAgent;
use Closure;
use Laravel\Converse\Contracts\BotEvent;
use Laravel\Converse\Facades\Converse;

Converse::agent('support', SupportAgent::class)
    ->connection('slack')
    ->middleware(function (BotEvent $event, Closure $next) {
        return $event->isDirectMessage() ? $next($event) : null;
    });
```

When Converse [batches](#batched-messages) messages that arrive mid-turn into the next turn, your middleware runs once for each message in the batch. A message your middleware drops is left out of the turn, and the newest message that passes drives it.

Middleware also runs for [scheduled](#scheduled-turns) and [prompted](#prompting-agents) turns, where the user is anonymous, so `EnsureUserIsEmployee` above would drop them. Check `$event->isScheduled()` if you want to let those turns through.

<a name="ai-agents"></a>
## AI Agents

Any agent built with the [Laravel AI SDK](/docs/{{version}}/ai-sdk) can answer a bot's messages. Converse installs the AI SDK as a dependency, and `converse:install` publishes the migrations agents need to store conversation history.

<a name="agent-bots"></a>
### Agent Bots

An agent that answers a bot's messages should use the AI SDK's [`RemembersConversations`](/docs/{{version}}/ai-sdk#remembering-conversations) trait so it keeps earlier messages from each thread in its conversation history. Running `make:bot` with `--agent` generates an agent with that trait already applied, or you may generate one with the AI SDK's `make:agent` command and add the trait yourself:

```shell
php artisan make:bot SupportAgent --agent
```

Once registered with `Converse::agent`, the agent answers mentions, direct messages, and messages in subscribed threads, and Converse shows a typing indicator while it works. Unlike a handler bot, an agent bot doesn't wait for an in-progress turn to finish: if a new message arrives mid-turn, Converse stops the current turn and starts a new one with every waiting message. Stopping a turn won't undo work that a tool has already executed.

On Slack, Telegram, and `converse:chat`, agent bots don't answer slash commands. To handle slash commands, [pair the agent with a handler](#combining-agents-and-handlers) that implements `HandlesCommands`. On the `web` connection, a message starting with `/` is treated as a slash command only when the bot's handler implements `HandlesCommands`. Otherwise, it reaches the agent as a regular message.

By default, an agent bot subscribes to every thread where someone mentions it, so follow-up replies don't need another mention. Call `unsubscribeFromMentions` in `routes/bot.php` to require a mention on every message:

```php
use App\Ai\Agents\SupportAgent;
use Laravel\Converse\Facades\Converse;

Converse::agent('support', SupportAgent::class)
    ->connection('slack')
    ->unsubscribeFromMentions();
```

If you need to choose which agent handles a turn at runtime, pass a closure to `Converse::agent`. Converse passes the current `Thread` to the closure:

```php
use App\Ai\Agents\ConciergeAgent;
use App\Ai\Agents\SupportAgent;
use Laravel\Converse\Facades\Converse;
use Laravel\Converse\Thread;

Converse::agent('support', fn (Thread $thread) => $thread->isDirectMessage()
    ? new ConciergeAgent
    : new SupportAgent
)->connection('slack');
```

Your closure may also declare a `$message` parameter to receive the newest `BotEvent`, such as to pass the sender to your agent. On scheduled and [prompted](#prompting-agents) turns, that user is anonymous:

```php
use App\Ai\Agents\SupportAgent;
use Laravel\Converse\Contracts\BotEvent;
use Laravel\Converse\Facades\Converse;

Converse::agent('support', fn (BotEvent $message) => new SupportAgent($message->user()))
    ->connection('slack');
```

On the [`web` connection](#web-chat), or when [chatting from the terminal](#chatting-from-the-terminal) with `--user`, your closure may also declare a `$participant` parameter to receive the chat's owner. Typically, this is your application's authenticated user, so you can pass them to your agent and its tools to scope queries to their own records:

```php
use App\Ai\Agents\Assistant;
use App\Models\User;
use Laravel\Converse\Facades\Converse;

Converse::agent('assistant', fn (?User $participant) => new Assistant($participant))
    ->connection('web');
```

> [!WARNING]
> Web turns run on your queue, where no user is authenticated, so `auth()->user()` returns `null` inside your agent and its tools. Pass `$participant` to your agent instead. `$participant` is `null` for [guests](#allowing-guests) and on other connections unless you chat from the terminal with `--user`.

<a name="agent-tools"></a>
### Agent Tools

Converse gives every agent bot built-in tools for interacting with the current thread. With these tools, an agent can read thread history, look up users and channels, download attachments, add and remove reactions, and manage thread subscriptions. The tools are grouped by capability:

<div class="overflow-auto">

| Group | Tools | Enabled by Default |
| --- | --- | --- |
| `threadContext` | `ListMessages`, `ListUsers`, `GetUser`, `GetChannel`, `DownloadAttachment` | Yes |
| `reactions` | `AddReaction`, `RemoveReaction` | Yes |
| `subscriptions` | `Subscribe`, `Unsubscribe` | Yes |
| `messaging` | `SendMessage`, `EditMessage`, `DeleteMessage`, `UpdateStatus` | No |
| `cards` | `SendCard`, `EditCard` | No |

</div>

Converse registers only the tools supported in the current thread. For example, reaction tools are registered only when the platform supports [reactions](#capabilities), and `ListUsers`, `GetChannel`, `Subscribe`, and `Unsubscribe` aren't registered in direct messages. Because a web chat has a single user and no channel, agents on the `web` connection receive none of the default tools.

To disable specific default tools for an agent bot, call `withoutTools` in `routes/bot.php`:

```php
use App\Ai\Agents\SupportAgent;
use Laravel\Converse\Ai\Tools\Subscribe;
use Laravel\Converse\Facades\Converse;

Converse::agent('support', SupportAgent::class)
    ->connection('slack')
    ->withoutTools([Subscribe::class]);
```

The `messaging` and `cards` groups are disabled by default. To enable them, return them from your agent's `tools` method using `Converse::tools()`:

```php
use Laravel\Converse\Facades\Converse;

/**
 * Get the tools available to the agent.
 *
 * @return Tool[]
 */
public function tools(): iterable
{
    return [
        ...Converse::tools()->messaging(),
        ...Converse::tools()->cards(),
    ];
}
```

The `cards` tools let an agent send interactive [cards](#cards) with buttons. Clicking one of those buttons starts a new turn for the agent. To handle button clicks with your own PHP code instead, [pair the agent with a handler](#combining-agents-and-handlers) that implements [`HandlesActions`](#handling-button-clicks). Converse still handles tool approval buttons automatically.

On Slack, you may also return `SendEphemeralMessage` from your agent's `tools` method to send a reply visible only to the user who started the turn. Unlike the grouped tools, `SendEphemeralMessage` [requires approval](#tool-approvals) by default. Call `withoutApproval` if the agent should send ephemeral messages without asking:

```php
use Laravel\Converse\Ai\Tools\Slack\SendEphemeralMessage;

/**
 * Get the tools available to the agent.
 *
 * @return Tool[]
 */
public function tools(): iterable
{
    return [
        (new SendEphemeralMessage)->withoutApproval(),
    ];
}
```

Your own [AI SDK tools](/docs/{{version}}/ai-sdk#tools) run alongside Converse's tools. To register a custom tool conditionally based on the thread, add a `shouldRegister` method to the tool. Converse passes the current `Thread`, injects any other type-hinted dependencies from the [service container](/docs/{{version}}/container), and registers the tool only when the method returns `true`:

```php
use Laravel\Converse\Enums\Capability;
use Laravel\Converse\Thread;

/**
 * Determine if the tool should be registered for the given thread.
 */
public function shouldRegister(Thread $thread): bool
{
    return $thread->supports(Capability::EditMessage);
}
```

Converse calls `shouldRegister` only when a bot is answering a thread. If you prompt the agent directly, as in `(new SupportAgent)->prompt('...')`, your custom tool is always registered, while the groups returned by `Converse::tools()` are empty because they require an active thread.

<a name="using-the-current-thread-in-tools"></a>
#### Using the Current Thread in Tools

Your custom tools can also act on the current thread, such as sending a card. Resolve `Laravel\Converse\ThreadContext` from the [service container](/docs/{{version}}/container) and call its `thread` method, which returns `null` when you prompt the agent directly outside a bot:

```php
use App\Models\Order;
use Laravel\Ai\Tools\Request;
use Laravel\Converse\Cards\Card;
use Laravel\Converse\Cards\Text;
use Laravel\Converse\ThreadContext;
use Stringable;

/**
 * Execute the tool.
 */
public function handle(Request $request): Stringable|string
{
    $thread = app(ThreadContext::class)->thread();

    if ($thread === null) {
        return 'This tool may only be used in a chat.';
    }

    $order = Order::findOrFail($request['order_id']);

    $thread->send(
        Card::make("Order #{$order->id}")
            ->withChildren(Text::make("**Total:** {$order->total}"))
            ->withFallback("Order #{$order->id}"),
    );

    return 'The order card was sent.';
}
```

<a name="tool-approvals"></a>
### Tool Approvals

Whenever an agent bot calls a tool that [requires approval](/docs/{{version}}/ai-sdk#human-tool-approval), Converse pauses the turn and sends a card with **Approve** and **Reject** buttons. Once the user responds, Converse resumes the turn. Your own tools that require approval work automatically with no extra configuration.

> [!NOTE]
> Tool approvals require an agent that uses the `RemembersConversations` trait.

Converse's built-in tool groups don't require approval by default. To require approval for specific tools, pass their class names to `requireApproval` on the tool group:

```php
use Laravel\Converse\Ai\Tools\SendMessage;
use Laravel\Converse\Facades\Converse;

/**
 * Get the tools available to the agent.
 *
 * @return Tool[]
 */
public function tools(): iterable
{
    return [
        ...Converse::tools()->messaging()->requireApproval(SendMessage::class),
    ];
}
```

Calling `requireApproval` with no arguments requires approval for every tool in that group that supports it. The `threadContext` tools and `UpdateStatus` never require approval.

Only the user whose message started the turn can answer the approval request. On [scheduled](#scheduled-turns) and [prompted](#prompting-agents) turns, where no user started the turn, anyone in the thread can answer.

Users can answer by clicking a button or replying with a single word such as `yes`, `approve`, `no`, or `reject`. On platforms without buttons, such as [GitHub](#github-platform-differences), replying with text is the only option.

The approval card shows all of the tool's arguments in full. If the arguments are too large for the platform to display, Converse refuses to run the tool and notifies the user in the thread that the request was too large to review.

On chat platforms, pending approvals expire after one hour by default. To change that duration, add `approval_ttl` in seconds to the `turns` array in `config/converse.php`:

```php
'turns' => [
    // ...
    'approval_ttl' => 7200,
],
```

Converse dispatches `ApprovalRequested` and `ApprovalResolved` [events](/docs/{{version}}/events) on chat platforms as approvals are requested and decided. Register listeners in the `boot` method of `AppServiceProvider` to audit or log each decision:

```php
use Illuminate\Support\Facades\Event;
use Illuminate\Support\Facades\Log;
use Laravel\Converse\Events\ApprovalResolved;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Event::listen(function (ApprovalResolved $event) {
        Log::info('Tool approval resolved.', ['approved' => $event->isApproved()]);
    });
}
```

On the `web` connection, the browser renders and submits approval requests instead, and Converse dispatches `WebApprovalRequested` and `WebApprovalResolved`. To handle approvals in your frontend, check out [approving tools in the browser](#approving-tools-in-the-browser).

<a name="scheduled-turns"></a>
### Scheduled Turns

An agent bot can run on a schedule through Laravel's [task scheduler](/docs/{{version}}/scheduling). In `routes/bot.php`, call `schedule` with a prompt and an optional schedule name, call `in` to choose a destination, and chain any [scheduler frequency method](/docs/{{version}}/scheduling#schedule-frequency-options):

```php
use App\Ai\Agents\SupportAgent;
use Laravel\Converse\Facades\Converse;

Converse::agent('support', SupportAgent::class)
    ->connection('slack')
    ->schedule('Summarize yesterday and flag anything unusual.', 'daily-summary')
    ->in('slack', '#general')
    ->weekdays()
    ->dailyAt('09:00');
```

The optional second argument names the schedule so you can trigger it with `converse:schedule:run`. Because the name defaults to the bot's name, give each schedule a unique name when a bot defines more than one.

The `in` method accepts a channel ID or name such as `#general`, and on Slack it also accepts a username such as `@taylor` to send a direct message. You may chain `in` multiple times to target several destinations, after calling `connection`.

If the agent decides there's nothing to report, such as when asked to post failed deployments and none failed, Converse sends no message. When the agent does post, users can reply in that thread without mentioning the bot.

Schedules use your application's timezone by default. Set `CONVERSE_SCHEDULES_TIMEZONE` in `.env` to change the default for every schedule, or chain `timezone` onto a single schedule:

```php
->weekdays()
->dailyAt('09:00')
->timezone('Europe/Lisbon');
```

To disable all scheduled turns, such as on your local machine, set `CONVERSE_SCHEDULES_ENABLED=false` in `.env`.

List every registered schedule with `converse:schedule:list`, or dispatch one immediately to your queue with `converse:schedule:run`:

```shell
php artisan converse:schedule:list

php artisan converse:schedule:run support daily-summary
```

> [!NOTE]
> Scheduled turns require both a running [scheduler](/docs/{{version}}/scheduling#running-the-scheduler) and a queue worker.

<a name="prompting-agents"></a>
### Prompting Agents

When an event in your application should trigger an agent turn, such as a failed deployment inside an event listener or queued job, call `prompt` on a thread retrieved from the agent bot. Like scheduled turns, the prompted turn runs on your queue:

```php
use Laravel\Converse\Facades\Converse;

Converse::bot('support')
    ->thread('slack', '#deployments')
    ->prompt("Deployment {$deployment->id} failed. Find out why and tell the team.");
```

Pass a `key` argument to make the prompt idempotent. Converse ignores any subsequent prompt with the same key in the same thread, preventing a retried job from triggering duplicate turns:

```php
->prompt('Summarize the incident.', key: "incident-{$incident->id}");
```

Unlike an incoming user message, a prompted turn waits for any active turn in the thread to finish instead of interrupting it. As with scheduled turns, Converse posts nothing if the agent decides there's nothing to report.

<a name="handlers"></a>
## Handlers

Handler bots answer messages with your own PHP code instead of an AI agent. For example, a handler bot might trigger a deployment when someone runs `/deploy`, or post an interactive card when an order needs review.

<a name="creating-handlers"></a>
### Creating Handlers

Generate a new handler in `app/Bots` using the `make:bot` Artisan command:

```shell
php artisan make:bot DeployBot
```

Converse resolves handlers through the [service container](/docs/{{version}}/container), so you can type-hint any dependencies in the constructor. Implement the contract for each type of event your handler should receive:

```php
<?php

namespace App\Bots;

use Laravel\Converse\BotEvents\Message;
use Laravel\Converse\Contracts\HandlesMentions;

class DeployBot implements HandlesMentions
{
    /**
     * Handle a message that mentions the bot.
     */
    public function handleMention(Message $message): void
    {
        $message->thread()->send('Hello, '.($message->user()->name() ?? 'there').'!');
    }
}
```

Converse provides these handler contracts in `Laravel\Converse\Contracts`, listed in the order Converse checks them:

<div class="overflow-auto">

| Contract | Method | Receives |
| --- | --- | --- |
| `HandlesDirectMessages` | `handleDirectMessage` | Messages sent directly to the bot. |
| `HandlesSubscribedMessages` | `handleSubscribedMessage` | Messages in [subscribed threads](#subscriptions). |
| `HandlesMentions` | `handleMention` | Messages that mention the bot. |
| `HandlesMessages` | `handleMessage` | Any other message. |
| `HandlesMessageUpdates` | `handleMessageUpdate` | Edited messages. |
| `HandlesMessageDeletions` | `handleMessageDeletion` | Deleted messages. |
| `HandlesCommands` | `handleCommand` | Slash commands. |
| `HandlesActions` | `handleAction` | Button clicks and menu selections. |
| `HandlesReactions` | `handleReaction` | Emoji reactions. |
| `HandlesFallback` | `handleFallback` | Any event that no other method handles. |

</div>

Converse calls only the first matching method in this table, even if a message matches multiple contracts, and always ignores events triggered by your bot itself.

The handler generated by `make:bot` implements only `HandlesMentions`. In [terminal chat](#chatting-from-the-terminal) and [web chat](#web-chat), where every message is a direct message, Converse routes those messages to `handleMention` so the generated handler works out of the box.

<a name="bot-events"></a>
### Bot Events

Each handler method receives an event from `Laravel\Converse\BotEvents`, such as the `Message` event passed to `handleMention`. Every event provides a `thread` method returning the event's [`Thread`](#threads):

<div class="overflow-auto">

| Event | Methods |
| --- | --- |
| `Message` | `id`, `text`, `user`, `sentAt`, `isMention`, `isDirectMessage`, `isEdited`, `isScheduled`, `attachments`, `batch`, `others`, `addReaction`, `removeReaction` |
| `Command` | `name`, `text`, `user` |
| `Action` | `actionId`, `value`, `messageId`, `user` |
| `Reaction` | `emoji`, `is`, `isAdded`, `messageId`, `user` |
| `MessageUpdated` | `message` |
| `MessageDeleted` | `messageId`, `deletedAt` |

</div>

An event's `user` method returns a `Laravel\Converse\User` instance with `id`, `name`, `username`, `isBot`, and `isAnonymous` methods. `name` and `username` return `null` when the platform doesn't supply them, and `isAnonymous` returns `true` for guests and scheduled turns.

On a `Command` event, `name` returns the command name without its leading slash:

```php
use App\Jobs\DeployApplication;
use Laravel\Converse\BotEvents\Command;

/**
 * Handle a slash command.
 */
public function handleCommand(Command $command): void
{
    match ($command->name()) {
        'deploy' => DeployApplication::dispatch($command->thread()),
        default => $command->thread()->send("Unknown command [/{$command->name()}]."),
    };
}
```

Because each platform names emoji differently, compare reactions against cases of the `Emoji` enum using `is`:

```php
use Laravel\Converse\BotEvents\Reaction;
use Laravel\Converse\Enums\Emoji;

/**
 * Handle an emoji reaction.
 */
public function handleReaction(Reaction $reaction): void
{
    if ($reaction->is(Emoji::ThumbsUp) && $reaction->isAdded()) {
        // ...
    }
}
```

<a name="linking-platform-accounts"></a>
### Linking Platform Accounts

Every platform assigns its own user ID, such as `U0123456789` on Slack, so the same person has a different ID on each platform. Converse can link each platform account to one of your application's users. First, publish and run the migration that stores the links:

```shell
php artisan vendor:publish --tag=converse-account-migrations

php artisan migrate
```

The migration stores the application user in a `morphs` column. If your users have UUID or ULID keys, change it to `uuidMorphs` or `ulidMorphs` in the published migration before migrating.

Once a platform account is linked, the `account` method of a [bot event](#bot-events) returns the application user who owns it, or `null` if nobody has linked the account yet:

```php
public function handleMessage(Message $message): void
{
    $user = $message->account();

    // ...
}
```

Because an agent bot closure can accept both the web chat's [`$participant`](#agent-bots) and the incoming `$message`, one bot definition can resolve the application user across every connection:

```php
use App\Ai\Agents\SupportAgent;
use App\Models\User;
use Laravel\Converse\BotEvents\Message;
use Laravel\Converse\Facades\Converse;

Converse::agent('support', fn (?User $participant, Message $message) => new SupportAgent(
    $participant ?? $message->account(),
))->connection('web', 'slack', 'telegram');
```

<a name="requiring-linked-accounts"></a>
#### Requiring Linked Accounts

To answer only people who have linked their account, add the `RequireLinkedAccount` [middleware](#middleware) to your bot:

```php
use Laravel\Converse\Accounts\RequireLinkedAccount;

Converse::agent('support', SupportAgent::class)
    ->connection('slack', 'telegram', 'github')
    ->middleware(RequireLinkedAccount::class);
```

The middleware drops events from people without a linked account and sends them a link instead. Anyone who opens the link becomes the owner of the platform account, so the middleware only sends it where the sender alone can see it: in the direct message the user wrote from, as an ephemeral message on Slack, or by direct message on Telegram. When the bot cannot message a Telegram user first, it asks them to send it a direct message. Until the user links, the bot keeps offering the same link. Events from other bots and from Telegram channels cannot be linked, so the middleware drops them without sending a link. The middleware does not apply to web chat or the terminal, where the [connection's guard and guest settings](#web-chat) decide who may chat, and the `account` method returns `null` there.

The link opens a confirmation page in your application, behind the `web` and `auth` middleware. Like [Laravel Fortify](/docs/{{version}}/fortify), Converse does not ship this page, so you should tell Converse how to render it using the `linkAccountView` method, typically in the `boot` method of your application's `AppServiceProvider`. The closure receives a `PendingLink` that describes the platform account:

```php
use Laravel\Converse\Accounts\PendingLink;
use Laravel\Converse\Facades\Converse;

Converse::linkAccountView(fn (PendingLink $link) => view('accounts.link', [
    'platform' => $link->platform(),
    'handle' => $link->user()->username() ?? $link->user()->id(),
    'action' => $link->url(),
]));
```

The page should ask the signed-in user to confirm, and submit a `POST` request to the link's `url`. Someone may send a user their own link and ask them to open it, and confirming would let that person's chat account act as the user. So the page should name the platform and the account's handle, and tell the user to continue only if they asked the bot for the link. Display names may be faked, so show the handle rather than the name:

```blade
<form method="POST" action="{{ $action }}">
    @csrf

    <p>Connect the {{ $platform }} account <strong>{{ $handle }}</strong> to your account?</p>

    <p>Only continue if you asked the bot for this link yourself.</p>

    <button type="submit">Connect</button>
</form>
```

Once the user confirms, Converse links the account, dispatches the `Laravel\Converse\Events\AccountLinked` event, and redirects the browser to `/`, flashing the connection name to the session as `converse.linked`. The bot then tells the user the account is connected and answers the message the user sent before linking, so they do not need to send it again. You may change the redirect path, the middleware that guards these routes, and how many seconds a link stays valid in the `accounts` section of the `config/converse.php` configuration file.

On GitHub, every comment is public, so the bot instead posts a link that signs the user in with GitHub. Signing in proves who owns the GitHub account, so a stranger who opens the link can only link their own account. To support this, add the GitHub App's client ID and client secret to your `.env` file, and add `https://example.com/converse/accounts/github/callback` as the app's callback URL. The `converse:setup` command does both for you when it creates the app. For an app that already exists, generate a client secret and add the callback URL in the app's settings on GitHub, and if you have published the `config/converse.php` configuration file, add the `client_id` and `client_secret` options to its `github` connection:

```ini
GITHUB_CLIENT_ID=Iv1.0123456789abcdef
GITHUB_CLIENT_SECRET=your-client-secret
```

GitHub logins may change, and a new user may later take a login that someone else gave up. For this reason, Converse links each GitHub account by its numeric ID, which it reads from each comment's webhook, so a link never follows a login to a new owner.

<a name="linking-accounts-from-your-application"></a>
#### Linking Accounts From Your Application

Users may also start linking from your application, such as from a settings page. The `linkCode` method creates a short-lived code for the given user and connection:

```php
use Laravel\Converse\Facades\Converse;

$code = Converse::linkCode($request->user(), 'telegram');

$code->code(); // link-...
$code->url();  // https://t.me/your_bot?start=link-...
```

When a user sends the code to your bot in a direct message, Converse links their platform account to your user and replies that the account is connected. Anyone who sends the code first gets linked, so you should show it only to the signed-in user. Each code works once, and a code posted in a channel or group the bot can read stops working right away. A code never moves a platform account that is already linked to a different user, so that user must unlink it first. On Telegram, the `url` method returns a link that opens a chat with your bot and sends the code for the user. On GitHub, it returns the URL that signs the user in with GitHub. On Slack, `url` returns `null`, so you should show the code and ask the user to send it to your bot in a direct message.

To link, look up, or unlink an account yourself, use the `linkAccount`, `linkedAccount`, and `unlinkAccount` methods. Every link is stored as a `Laravel\Converse\Models\LinkedAccount` model, so you may add a relationship to your `User` model to list or remove a user's links:

```php
use Illuminate\Database\Eloquent\Relations\MorphMany;
use Laravel\Converse\Facades\Converse;
use Laravel\Converse\Models\LinkedAccount;

Converse::linkAccount('slack', 'U0123456789', $user);

Converse::linkedAccount('slack', 'U0123456789'); // App\Models\User

Converse::unlinkAccount('slack', 'U0123456789');

/**
 * Get the user's linked chat accounts.
 */
public function linkedAccounts(): MorphMany
{
    return $this->morphMany(LinkedAccount::class, 'account');
}
```

<a name="subscriptions"></a>
### Subscriptions

Call `subscribe` on a thread when your handler should receive every follow-up message in that thread without needing another mention. Converse routes subsequent messages in subscribed threads to `handleSubscribedMessage`:

```php
use Laravel\Converse\BotEvents\Message;

/**
 * Handle a message that mentions the bot.
 */
public function handleMention(Message $message): void
{
    $message->thread()->subscribe();
}
```

Call `unsubscribe` to stop listening to the thread, or `isSubscribed` to check whether the bot is currently subscribed.

<a name="batched-messages"></a>
### Batched Messages

Messages that arrive while a handler bot is mid-turn or [debouncing](#debouncing-messages) wait until the next turn, and Converse passes the newest message to your handler. Call `batch` to iterate through every message in the turn from oldest to newest:

```php
foreach ($message->batch() as $turnMessage) {
    // ...
}
```

Call `others` to get those same messages excluding the newest message.

<a name="combining-agents-and-handlers"></a>
### Combining Agents and Handlers

Sometimes you want an AI agent to handle open-ended conversation while your own PHP code handles specific events such as slash commands or button clicks. Pass a handler class to `handler` on your agent bot in `routes/bot.php`:

```php
use App\Ai\Agents\SupportAgent;
use App\Bots\SupportBot;
use Laravel\Converse\Facades\Converse;

Converse::agent('support', SupportAgent::class)
    ->handler(SupportBot::class)
    ->connection('slack');
```

Your handler receives every event type covered by the contracts it implements. The agent continues to receive all remaining mentions, direct messages, messages in subscribed threads and bot-started threads, button clicks, and [scheduled](#scheduled-turns) or [prompted](#prompting-agents) turns. If your handler implements `HandlesFallback`, `handleFallback` receives only events that neither the handler nor the agent claims.

Keep in mind that `HandlesMessages` catches every message not claimed by another handler contract, including mentions and direct messages. If your handler implements `HandlesMessages`, the agent will answer only button clicks and scheduled or prompted turns.

<a name="threads"></a>
## Threads

A `Laravel\Converse\Thread` represents one conversation thread on a platform, such as a Slack thread or a GitHub issue. Inside an AI tool, access the active thread through the [thread context](#using-the-current-thread-in-tools).

To post outside a turn, such as from a queued job, fetch a thread with `thread` on any bot. Pass the connection name, a channel ID or name, and an optional thread ID. Without a thread ID, Converse posts directly to the channel, which GitHub doesn't support:

```php
use Laravel\Converse\Facades\Converse;

$channel = Converse::bot('support')->thread('slack', '#support');

$thread = Converse::bot('support')->thread('slack', '#support', '1712345678.000100');

$issue = Converse::bot('support')->thread('github', 'laravel/converse', '42');
```

`Converse::bot` returns any registered bot, whether it's an agent bot or a handler bot. As with `in` on a [scheduled turn](#scheduled-turns), `thread` resolves channel names such as `#support` to their platform ID.

To reply to a thread later, such as when a long-running job completes, store the thread's `connection`, `channel()->id()`, and `id` values and pass them back to `thread`:

```php
$order->update([
    'chat_connection' => $thread->connection(),
    'chat_channel' => $thread->channel()->id(),
    'chat_thread' => $thread->id(),
]);

Converse::bot('support')
    ->thread($order->chat_connection, $order->chat_channel, $order->chat_thread)
    ->send('Your order has shipped.');
```

<a name="sending-messages"></a>
### Sending Messages

Call `send` with a string, a `Markdown` instance, or a [card](#cards). It returns a `SentMessage` instance:

```php
use Laravel\Converse\Markdown;

$thread->send('Deployment complete.');

$thread->send(Markdown::make('**Deployed**. See the [release notes](https://example.com).'));
```

To mention a user, interpolate `$thread->mention($user)` inside a `Markdown` message:

```php
$thread->send(Markdown::make('Reviewed by '.$thread->mention($message->user())));
```

Call `sendEphemeral` to send a message visible only to the user who triggered the event. On platforms without ephemeral messages, Converse sends the user a direct message instead, and inside a direct message it sends a regular reply. Outside a turn, pass the recipient as the second argument:

```php
$message->thread()->sendEphemeral('Only you can see this message.');

$thread->sendEphemeral('Only you can see this message.', $userId);
```

Because GitHub supports neither ephemeral messages nor direct messages, `sendEphemeral` throws `UnsupportedCapabilityException` on GitHub.

<a name="editing-deleting-and-reacting"></a>
### Editing, Deleting, and Reacting

You can edit, delete, and react to the `SentMessage` returned by `send`:

```php
use Laravel\Converse\Enums\Emoji;

$sent = $thread->send('Working on it...');

$sent->edit('All done!');
$sent->addReaction(Emoji::ThumbsUp);
$sent->removeReaction(Emoji::ThumbsUp);
$sent->delete();
```

You can also react directly to an incoming `Message` in a handler, such as to acknowledge that your bot received it:

```php
$message->addReaction(Emoji::Eyes);
```

When you only have a message's ID, such as `$action->messageId()` from an `Action` or `Reaction` event, call `edit`, `delete`, `addReaction`, or `removeReaction` on the thread:

```php
$thread->edit($messageId, 'All done!');

$thread->addReaction($messageId, Emoji::ThumbsUp);
```

Alongside `Emoji` enum cases, reaction methods accept an emoji character or shortcode such as `'👀'` or `'eyes'`. Each platform limits which reactions bots can use. `ThumbsUp`, `ThumbsDown`, `Heart`, `Party`, and `Eyes` work across Slack, Telegram, and GitHub.

> [!NOTE]
> Telegram allows one reaction per message from your bot, so adding a new reaction replaces the previous one.

<a name="typing-indicators"></a>
### Typing Indicators

Call `updateStatus` to show the platform's typing indicator and `clearStatus` to hide it. Slack and `converse:chat` also display the status text you pass, defaulting to "is thinking..." when omitted. Slack shows status text only inside threads, Telegram and Teams ignore the text, and on platforms without typing indicators such as GitHub, both methods do nothing:

```php
$thread->updateStatus('Searching the docs...');

$thread->clearStatus();
```

<a name="thread-metadata"></a>
### Thread Metadata

Each thread can persist key-value metadata in your database so your bot can keep state across turns:

```php
$thread->putMeta('step', 'awaiting-order-number');

$step = $thread->meta('step', 'start');

$thread->forgetMeta('step');
```

Pass a default value as the second argument to `meta` when the key might not exist yet.

<a name="message-history"></a>
### Message History

Call `messages` to retrieve up to 500 messages from the thread, newest first. Pass the oldest message ID you've read as `cursor` to page further back. On platforms without a history API, such as Telegram and Teams, Converse returns the messages stored in your database for that thread instead:

```php
foreach ($thread->messages(limit: 20) as $message) {
    // ...
}

$older = $thread->messages(limit: 20, cursor: $message->id());
```

Call `users` to list the human participants in the thread, excluding bots, and `attachments` to list every attachment Converse stored for the thread. Call `getUser` to look up a user's details, which returns `null` on platforms that don't support user lookups:

```php
$user = $thread->getUser($userId);
```

<a name="channels-and-direct-messages"></a>
### Channels and Direct Messages

To post in the parent channel instead of replying inside the thread, call `forChannel`, which returns a `Thread` targeting the channel itself. Because every GitHub comment lives on an issue or pull request, channel threads aren't available on GitHub:

```php
$thread->forChannel()->send('Deployment v2.0 is live.');
```

Call `channel` to get a `Channel` instance with `id`, `name`, `memberCount`, and `isDirectMessage` methods. Any field the platform doesn't supply is `null`.

To start a direct message with a user, call `directMessage` on the bot:

```php
use Laravel\Converse\Facades\Converse;

Converse::bot('support')
    ->directMessage('slack', $userId)
    ->send('Your export is ready.');
```

On Telegram, your bot can send a direct message only to a user who has already started a chat with it.

<a name="capabilities"></a>
### Capabilities

Each platform supports a different set of features. Converse throws `UnsupportedCapabilityException` if you edit, delete, react, send an attachment, send an ephemeral message, or open a direct message on a platform that doesn't support it. Check support ahead of time with `supports` and the `Capability` enum:

```php
use Laravel\Converse\Enums\Capability;

if ($thread->supports(Capability::EditMessage)) {
    $sent->edit('Updated.');
}
```

This table shows which platforms support the most common `Capability` enum cases:

<div class="overflow-auto">

| Capability | Slack | Telegram | GitHub | Teams |
| --- | --- | --- | --- | --- |
| `EditMessage` | Yes | Yes | Yes | Yes |
| `DeleteMessage` | Yes | Yes | Yes | Yes |
| `AddReaction` | Yes | Yes | Yes | No |
| `RemoveReaction` | Yes | Yes | Yes | No |
| `UpdateStatus` | Yes | Yes | No | Yes |
| `SendAttachment` | Yes | Yes | No | No |
| `DownloadAttachment` | Yes | Yes | No | No |
| `SendEphemeralMessage` | Yes | No | No | No |
| `OpenDirectMessage` | Yes | Yes | No | No |
| `ListMessages` | Yes | No | Yes | No |
| `GetUser` | Yes | No | Yes | No |
| `GetChannel` | Yes | Yes | Yes | No |

</div>

<a name="cards"></a>
## Cards

Cards are structured messages that each driver renders natively. Slack receives Block Kit blocks, Telegram receives formatted text with an inline keyboard, GitHub receives GitHub Flavored Markdown, and Microsoft Teams receives Adaptive Cards. On the `web` connection, cards render only their fallback text without buttons or menus:

```php
use Laravel\Converse\Cards\Actions;
use Laravel\Converse\Cards\Button;
use Laravel\Converse\Cards\Card;
use Laravel\Converse\Cards\Field;
use Laravel\Converse\Cards\Fields;
use Laravel\Converse\Cards\Text;

$thread->send(
    Card::make('Refund request')
        ->withChildren(
            Text::make('**Order #1042** on the _Pro_ plan'),
            Fields::make(Field::make('Amount', '$49.00')),
            Actions::make(
                Button::make('approve-refund')
                    ->withLabel('Approve')
                    ->withValue('1042')
                    ->primary(),
                Button::make('deny-refund')
                    ->withLabel('Deny')
                    ->withValue('1042')
                    ->danger(),
            ),
        )
        ->withFallback('Refund request for order #1042'),
);
```

Slack shows the fallback text in notifications, while other platforms use it when a card has no visible content. If you omit fallback text, Converse falls back to the card's title. The `Laravel\Converse\Cards` namespace provides these elements:

<div class="overflow-auto">

| Element | Description |
| --- | --- |
| `Text` | A block of Markdown text. |
| `Image` | An image with optional alt text. |
| `Fields` and `Field` | Pairs of labels and values. |
| `Table` | Headers, rows, and an optional caption. |
| `Section` | A group of elements. |
| `Divider` | A separator. |
| `Link` | A link. |
| `Actions` | A row of controls. |
| `Button` | A button that sends an action to your bot. |
| `LinkButton` | A button that opens a URL. |
| `Select` and `RadioSelect` | A menu of options. |

</div>

Cards and their elements are immutable. Methods such as `withLabel` and `primary` return a new instance, so chain them or assign the returned instance to a variable.

Converse throws `InvalidCardException` when a card exceeds platform limits, such as more than 25 controls in an `Actions` row or more than 100 options in a `Select`.

<a name="handling-button-clicks"></a>
### Handling Button Clicks

When a user clicks a `Button`, Converse passes an `Action` event to your handler's `handleAction` method, provided your handler implements `HandlesActions`. Call `actionId` to read the button's ID and `value` to read its value. Typically, you'll edit the card after handling the click so the buttons can't be clicked again:

```php
use App\Models\Order;
use Laravel\Converse\BotEvents\Action;

/**
 * Handle a button click or menu selection.
 */
public function handleAction(Action $action): void
{
    if ($action->actionId() !== 'approve-refund') {
        return;
    }

    Order::findOrFail($action->value())->refund();

    if ($action->messageId() !== null) {
        $action->thread()->edit($action->messageId(), "Refund for order #{$action->value()} approved.");
    }
}
```

To forward clicks to another application instead of handling them in your bot, call `withCallbackUrl` with a public HTTPS URL. Converse posts each click from a queued job, and chaining `once` delivers only the first click:

```php
use Laravel\Converse\Cards\Button;

Button::make('approve-refund')
    ->withLabel('Approve')
    ->withCallbackUrl('https://example.com/webhooks/refunds')
    ->once();
```

Each callback request sends a JSON body containing `type`, `actionId`, `value`, `user`, `threadId`, `messageId`, and `deliveryId`. The `deliveryId` value, which also appears in the `Converse-Delivery` header, stays identical across retries so you can deduplicate deliveries.

Converse caches callback buttons for 30 days. After the first click on a `once` button, or once a button expires, clicks fall back to your bot as normal `Action` events, so `handleAction` should ignore action IDs it doesn't expect.

Converse signs every callback request using `CONVERSE_CALLBACKS_SIGNING_SECRET`, which must be set to a dedicated random secret. Sending a callback button without this secret throws `InvalidActionCallbackException`. If the receiving application also uses Converse, attach the `converse.signed` middleware to the endpoint. `converse.signed` responds with `403` when the signature is invalid, the timestamp is more than five minutes off, or a nonce is replayed. Define the route in `routes/api.php`, or exempt it from CSRF protection, because Converse doesn't send a CSRF token:

```php
use Illuminate\Support\Facades\Route;

Route::post('/webhooks/refunds', function () {
    // ...
})->middleware('converse.signed');
```

Pass a number of seconds as a middleware parameter to tighten or extend the timestamp window:

```php
->middleware('converse.signed:60');
```

If the receiving application doesn't use Converse, store the shared secret in a configuration value such as `services.converse.signing_secret` and verify `Converse-Signature` yourself. The header holds `v1=` followed by the HMAC SHA-256 hash of `Converse-Timestamp`, `Converse-Nonce`, and the raw request body joined by periods. Reject requests whose `Converse-Timestamp` is too old:

```php
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Route;

Route::post('/webhooks/refunds', function (Request $request) {
    $payload = $request->header('Converse-Timestamp').'.'.$request->header('Converse-Nonce').'.'.$request->getContent();

    $signature = 'v1='.hash_hmac('sha256', $payload, config('services.converse.signing_secret'));

    abort_unless(hash_equals($signature, (string) $request->header('Converse-Signature')), 403);
    abort_unless(abs(time() - (int) $request->header('Converse-Timestamp')) <= 300, 403);

    // ...
});
```

<a name="menus"></a>
### Menus

`Select` and `RadioSelect` elements also send an `Action` event when a user chooses an option. `actionId` returns the menu's ID, and `value` returns the selected option's value:

```php
use Laravel\Converse\Cards\Actions;
use Laravel\Converse\Cards\Select;

Actions::make(
    Select::make('priority')
        ->withPlaceholder('Choose a priority')
        ->option('High', 'high')
        ->option('Low', 'low'),
);
```

Slack renders `Select` as a dropdown menu and `RadioSelect` as radio buttons. Telegram renders each option as a button, Teams renders `Select` as a dropdown and `RadioSelect` as radio buttons with a submit button, and GitHub renders the options as text.

<a name="link-buttons"></a>
### Link Buttons

Use `LinkButton` when a button should open a URL directly in the user's browser instead of sending an `Action` event to your bot:

```php
use Laravel\Converse\Cards\LinkButton;

LinkButton::make('View the order', 'https://example.com/orders/1042');
```

<a name="raw-platform-payloads"></a>
### Raw Platform Payloads

When you need platform-specific formatting beyond what `Card` provides, pass the driver name and raw payload to `withRaw`. Other platforms still render the standard card:

```php
use Laravel\Converse\Cards\Card;
use Laravel\Converse\Cards\Text;

Card::make('Release notes')
    ->withChildren(Text::make('Version 2.0 has shipped.'))
    ->withRaw('slack', ['blocks' => [
        ['type' => 'section', 'text' => ['type' => 'mrkdwn', 'text' => '*Version 2.0* has shipped.']],
    ]]);
```

For GitHub, put the comment's Markdown in the raw payload's `body` key:

```php
->withRaw('github', ['body' => "> [!TIP]\n> **Version 2.0** has shipped."]);
```

For Microsoft Teams, pass the Adaptive Card itself as the raw payload:

```php
->withRaw('teams', [
    'type' => 'AdaptiveCard',
    'version' => '1.5',
    'body' => [['type' => 'TextBlock', 'text' => '**Version 2.0** has shipped.', 'wrap' => true]],
]);
```

<a name="attachments"></a>
## Attachments

Before passing a message to your bot, Converse downloads and stores each attached file on your configured attachment disk. Read stored files with `$message->attachments()`:

```php
foreach ($message->attachments() as $attachment) {
    $name = $attachment->name();
    $mimeType = $attachment->mimeType();
    $contents = $attachment->contents();

    $attachment->store('exports/'.$name);
}
```

By default, Converse accepts up to 5 files per message, up to 10 MB each, restricted to images, PDFs, plain text, and CSV files. Converse verifies each file's MIME type from its contents rather than its filename. Adjust these limits under `attachments` in `config/converse.php`, where `mime_types` accepts wildcards such as `image/*`. The same limits apply to uploads on the [`web` connection](#web-chat), which rejects messages over those limits with a `422` response.

Files that fail these checks aren't stored. Inspect skipped files with `unavailableAttachments` and read why each was rejected with `unavailable`:

```php
foreach ($message->unavailableAttachments() as $attachment) {
    $message->thread()->send(
        "I skipped {$attachment->name()}: {$attachment->unavailable()}."
    );
}
```

GitHub doesn't send attachments to bots, so `attachments` always returns an empty collection on GitHub.

> [!WARNING]
> Because users upload these files, Converse refuses to store them on a public disk. When your queue workers run on separate servers from your web server, use [object storage](#database-and-cache) such as S3 so both processes can access the files.

To send a file from your bot, pass an `Attachment` instance and an optional caption to `sendAttachment`:

```php
use Laravel\Converse\Attachment;

$thread->sendAttachment(Attachment::fromStorage('reports/summary.pdf'), "This month's summary.");

$thread->sendAttachment(Attachment::fromPath(storage_path('app/exports/orders.csv')));

$thread->sendAttachment(Attachment::fromContents($csv, 'export.csv', 'text/csv'));
```

<a name="web-chat"></a>
## Web Chat

Converse can also power a chat directly inside your application's web pages. A web chat pairs a bot registered on the `web` connection with the `Chat` component from `@laravel/converse-react` or `@laravel/converse-vue`.

Answering yes to the web chat prompt during `converse:install` scaffolds everything for you: it registers `assistant` on the `web` connection, publishes the web chat migration, publishes a chat page and its components, adds the `/chat` routes, and offers to install and build the frontend package.

The installer publishes the chat page to `resources/js/pages` and its components to `resources/js/components/converse`, where you can customize them freely. Re-running `converse:install` never overwrites published files unless you pass `--force`.

<a name="rendering-the-chat"></a>
### Rendering the Chat

To wire up web chat manually, start by publishing and running the web chat migration, which creates the tables that store each web turn and its events:

```shell
php artisan vendor:publish --tag=converse-web-migrations

php artisan migrate
```

Next, register your bot on the `web` connection in `routes/bot.php`:

```php
use App\Ai\Agents\Assistant;
use Laravel\Converse\Facades\Converse;

Converse::agent('assistant', Assistant::class)
    ->connection('web');
```

Any agent on the `web` connection must use the AI SDK's `RemembersConversations` trait, because Converse reads the browser's message transcript from the agent's stored conversation.

Handler bots work on the `web` connection too. Every web message arrives as a direct message, and a handler that implements neither `HandlesDirectMessages` nor `HandlesMessages` receives them in `handleMention`.

The `web` connection registers routes for sending messages, streaming events, downloading attachments, and cancelling turns. Those routes apply every middleware listed under `middleware` in `config/converse.php`, defaulting to `['web']`. Your [bot middleware](#middleware) runs on web turns as well.

Next, pass the chat props to your Inertia page with `Converse::chat`. Those props include the authenticated user's latest thread with the bot and the URLs for the bot's endpoints. Protect the page route with `auth` middleware so a signed-in user owns the chat. Unless you [allow guests](#allowing-guests), calling `Converse::chat` without an authenticated user throws `AuthenticationException` and the bot's routes respond with `401`:

```php
use Illuminate\Support\Facades\Route;
use Inertia\Inertia;
use Laravel\Converse\Facades\Converse;

Route::get('/chat', function () {
    return Inertia::render('Chat', [
        'chat' => Converse::chat('assistant'),
    ]);
})->middleware('auth')->name('chat');
```

Install the frontend package for your framework:

```shell tab=React
npm install @laravel/converse-react
```

```shell tab=Vue
npm install @laravel/converse-vue
```

Finally, render the `Chat` component with the `chat` prop from your page. Its render prop or slot exposes the thread's `messages`, a `composer` for the user's draft, and `isAwaitingContent`. Calling `composer.submit` sends and clears the draft, while `composer.clear` empties it without sending. `isAwaitingContent` returns `true` while a reply has started with no content yet, so you can show a "Thinking..." indicator:

```tsx tab=React
import { Chat } from "@laravel/converse-react";
import type { ChatPayload } from "@laravel/converse-react";

export default function ChatPage({ chat }: { chat: ChatPayload }) {
    return (
        <Chat chat={chat}>
            {({ messages, composer, isAwaitingContent }) => (
                <>
                    {messages.map((message) => (
                        <div key={message.key}>
                            <strong>{message.role}</strong>
                            <p>{isAwaitingContent(message) ? "Thinking..." : message.content}</p>
                        </div>
                    ))}

                    <form
                        onSubmit={(event) => {
                            event.preventDefault();
                            composer.submit();
                        }}
                    >
                        <input
                            value={composer.draft}
                            onChange={(event) => composer.setDraft(event.target.value)}
                        />

                        <button type="submit">Send</button>
                    </form>
                </>
            )}
        </Chat>
    );
}
```

```vue tab=Vue
<script setup lang="ts">
import { Chat } from "@laravel/converse-vue";
import type { ChatPayload } from "@laravel/converse-vue";

defineProps<{ chat: ChatPayload }>();
</script>

<template>
    <Chat :chat v-slot="{ messages, composer, isAwaitingContent }">
        <div v-for="message in messages" :key="message.key">
            <strong>{{ message.role }}</strong>
            <p>{{ isAwaitingContent(message) ? "Thinking..." : message.content }}</p>
        </div>

        <form @submit.prevent="composer.submit()">
            <input v-model="composer.draft" />

            <button type="submit">Send</button>
        </form>
    </Chat>
</template>
```

Each message's `content` property holds its full text. When a turn includes tool calls or reasoning, render `message.parts` instead to display each piece in the order it arrived. Unlike `isAwaitingContent`, `isAwaitingNextPart` also returns `true` after a tool call finishes while the model prepares its next part, so you can keep a "Thinking..." indicator visible below the parts until the reply resumes.

Tools run by the AI provider itself, such as `WebSearch` or `WebFetch`, appear as a single `provider-tool` part per call. `toolName` holds the tool's name, `state` transitions from `running` to `complete` or `error`, and `data` carries the provider's latest details such as the search query.

Each message's `citations` array lists every cited source once. Each entry provides `title`, `url`, and `host`, such as `laravel.com`, so you can display citations below the reply.

To scroll each new prompt to the top of the transcript as the reply streams in, check out [scrolling the transcript](#scrolling-the-transcript).

The chat's `status` value tracks the current state: `ready`, `submitted`, `streaming`, `resuming`, or `error`. For example, show a status message while `status` is `submitted` or `streaming`:

```tsx tab=React
<Chat chat={chat}>
    {({ messages, composer, status }) => (
        <>
            {/* ... */}

            {(status === "submitted" || status === "streaming") && <p>Answering...</p>}
        </>
    )}
</Chat>
```

```vue tab=Vue
<Chat :chat v-slot="{ messages, composer, status }">
    <!-- ... -->

    <p v-if="status === 'submitted' || status === 'streaming'">Answering...</p>
</Chat>
```

Because messages sent mid-turn are [queued automatically](#sending-messages-from-the-browser), you don't need to disable the input while the bot is replying.

A message's `id` updates to the persisted database ID once the turn finishes, while `key` stays constant. Always key rendered messages by `message.key` so React or Vue doesn't remount them at the end of a turn.

Converse streams Markdown to the browser rather than HTML. While a reply is streaming, its Markdown can be temporarily incomplete, such as an unclosed link. Pass `message.content` to `renderStreamingMarkdown`, which escapes unsafe input and returns HTML safe for `dangerouslySetInnerHTML` in React or `v-html` in Vue:

```tsx tab=React
import { renderStreamingMarkdown } from "@laravel/converse-react";

{messages.map((message) => (
    <div
        key={message.key}
        dangerouslySetInnerHTML={{ __html: renderStreamingMarkdown(message.content) }}
    />
))}
```

```vue tab=Vue
<script setup lang="ts">
import { renderStreamingMarkdown } from "@laravel/converse-vue";
</script>

<template>
    <div
        v-for="message in messages"
        :key="message.key"
        v-html="renderStreamingMarkdown(message.content)"
    />
</template>
```

<a name="scrolling-the-transcript"></a>
#### Scrolling the Transcript

Like most AI chat interfaces, `Chat` can scroll each new user prompt to the top of the transcript and anchor it there while the reply streams below it. The user reads the answer from its first line rather than chasing the bottom of the screen.

To enable this behavior, attach `composer.container` as the `ref` on your scrollable transcript element, add `promptAttribute` to every user message element, and place an empty element with `composer.spacerStyle` at the end of the transcript. The spacer creates enough room at the bottom for the newest prompt to scroll to the top.

Because the transcript container scrolls instead of the page, full-page chats place the scrollable container above the form in a flex column filling the viewport. The chat scaffolded by `converse:install` already uses this layout:

```tsx tab=React
import { promptAttribute } from "@laravel/converse-react";

<div className="flex h-dvh flex-col">
    <div ref={composer.container} className="flex min-h-0 flex-1 flex-col gap-6 overflow-y-auto">
        {messages.map((message) => (
            <div key={message.key} {...(message.role === "user" ? { [promptAttribute]: "" } : {})}>
                {message.content}
            </div>
        ))}

        <div style={composer.spacerStyle} />
    </div>

    <form>{/* ... */}</form>
</div>
```

```vue tab=Vue
<script setup lang="ts">
import { promptAttribute } from "@laravel/converse-vue";
</script>

<template>
    <div class="flex h-dvh flex-col">
        <div :ref="composer.container" class="flex min-h-0 flex-1 flex-col gap-6 overflow-y-auto">
            <div
                v-for="message in messages"
                :key="message.key"
                v-bind="message.role === 'user' ? { [promptAttribute]: '' } : {}"
            >
                {{ message.content }}
            </div>

            <div :style="composer.spacerStyle" />
        </div>

        <form><!-- ... --></form>
    </div>
</template>
```

Inside a layout that renders a header, such as a starter kit's app layout, size the column to fill the space below the header instead of the full viewport.

By default, `Chat` anchors each new prompt 24 pixels below the top of the scrollable container. Change that offset with `scroll-padding-top` on the scrollable element. Because `Chat` reads the property for each new prompt, the offset can respond to breakpoints:

```tsx tab=React
<div ref={composer.container} className="overflow-y-auto scroll-pt-6 md:scroll-pt-12">
```

```vue tab=Vue
<div :ref="composer.container" class="overflow-y-auto scroll-pt-6 md:scroll-pt-12">
```

You may also pass a pixel number to the `anchorOffset` prop on `Chat`, which overrides the CSS property:

```tsx tab=React
<Chat chat={chat} anchorOffset={48}>
```

```vue tab=Vue
<Chat :chat :anchor-offset="48">
```

Whether you use `scroll-padding-top` or `anchorOffset`, leave at least that much gap between messages so the previous message stays out of view. The `gap-6` utility above matches the default 24-pixel offset.

To disable prompt anchoring altogether, such as in a compact sidebar chat, pass `false` to the `anchorPrompts` prop on `Chat`.

<a name="running-web-turns"></a>
### Running Web Turns

The `web` connection is configured in `config/converse.php`:

```php
'web' => [
    'driver' => 'web',
    'middleware' => ['web'],
    'guard' => env('CONVERSE_WEB_GUARD'),
    'guests' => env('CONVERSE_WEB_GUESTS', false),
    'transport' => env('CONVERSE_WEB_TRANSPORT', 'stream'),
],
```

By default, Converse dispatches each web turn to your queue, so a [queue worker](/docs/{{version}}/queues#running-the-queue-worker) must be running. Each turn can run for up to `CONVERSE_TURN_TIMEOUT` seconds, unless you override it per connection with `run_timeout`.

> [!WARNING]
> Your queue connection's [`retry_after`](/docs/{{version}}/queues#job-expiration) value must be greater than this timeout. Otherwise, Converse throws an exception when a user sends a message.

When your application uses the `sync` queue driver, Converse runs the turn after sending the HTTP response, so no queue worker is required. That doesn't work under `php artisan serve`, because the built-in PHP server can't finish a response early. Locally, use [Laravel Herd](https://herd.laravel.com) instead. The turn timeout isn't enforced for turns running after the response.

<a name="streaming-and-polling"></a>
#### Streaming and Polling

By default, the browser reads each turn's events over a server-sent event stream, holding a PHP worker open while the turn runs. To avoid tying up PHP workers during long turns, switch to polling with `CONVERSE_WEB_TRANSPORT`:

```ini
CONVERSE_WEB_TRANSPORT=poll
```

With polling, the browser checks for new events every 2 seconds, or every `poll_interval` seconds if configured on the connection, so answers arrive in short chunks instead of token by token. You can also set the transport for a single bot in `routes/bot.php` with `poll` or `stream`, passing an optional interval in seconds:

```php
use App\Ai\Agents\Assistant;
use Laravel\Converse\Facades\Converse;

Converse::agent('assistant', Assistant::class)
    ->connection('web')
    ->poll(5);
```

Converse limits each user to following a thread's stream 10 times per minute so one visitor can't tie up workers by repeatedly reopening streams. Polling and catch-up requests aren't rate-limited. To adjust this limit, define the `converse-stream` [rate limiter](/docs/{{version}}/routing#rate-limiting) in the `boot` method of `AppServiceProvider`:

```php
use Illuminate\Cache\RateLimiting\Limit;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\RateLimiter;

RateLimiter::for('converse-stream', function (Request $request) {
    return $request->boolean('follow', true)
        ? Limit::perMinute(5)->by(($request->user()?->id ?: $request->ip()).'|'.$request->route('thread'))
        : Limit::none();
});
```

Your limiter runs on every stream request, so return `Limit::none()` for catch-up requests where `follow` is `false`.

<a name="limiting-turns"></a>
#### Limiting Turns

Because every turn can call your AI provider, Converse limits each user to 10 turns per minute per bot across all of their threads. Because a [guest](#allowing-guests) could start a new session to reset their per-session counter, Converse also caps all guests sharing an IP address at 30 turns per minute per bot. Rejected requests, such as duplicates or messages sent while a thread is locked, don't count against this limit. To customize the limit, define the `converse-send` [rate limiter](/docs/{{version}}/routing#rate-limiting) in the `boot` method of `AppServiceProvider`:

```php
use Illuminate\Cache\RateLimiting\Limit;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\RateLimiter;

RateLimiter::for('converse-send', function (Request $request) {
    return Limit::perMinute(30)->by(($request->user()?->id ?: $request->ip()).'|'.$request->route('bot'));
});
```

Keying the limit by user and bot gives each bot a separate quota. If your `web` connection uses a custom [`guard`](#identifying-web-users), read the user from that guard, such as `$request->user('admin')`. Return `Limit::none()` to disable turn rate limiting. Because Converse checks the limit before a turn produces a response, `converse-send` doesn't support `after` limits.

You may also return multiple limits together. For example, combine a per-minute limit to stop bursts with a daily limit to cap per-user AI spend:

```php
RateLimiter::for('converse-send', function (Request $request) {
    $key = ($request->user()?->id ?: $request->ip()).'|'.$request->route('bot');

    return [
        Limit::perMinute(10)->by($key),
        Limit::perDay(200)->by($key),
    ];
});
```

When a user exceeds the limit, Converse responds with `429`. The chat sets [`errorCode`](#handling-errors) to `rate_limited` and populates `error` with how many seconds to wait. `Chat` automatically re-queues that message along with any messages sent while waiting, then sends them once the cooldown ends. `waitingUntil` holds the end timestamp in epoch milliseconds, and `waitingSeconds` counts down each second so you can display a live countdown:

```tsx tab=React
{waitingSeconds !== null && <p>Sending again in {waitingSeconds}s.</p>}
```

```vue tab=Vue
<p v-if="waitingSeconds !== null">Sending again in {{ waitingSeconds }}s.</p>
```

Converse also caps each user at 3 concurrent running turns per bot across all of their threads, responding with `429` and the `concurrent_turn_limit` error code beyond that cap. Change the cap with `concurrent_turns` on your `web` connection in `config/converse.php`:

```php
'web' => [
    'driver' => 'web',
    // ...
    'concurrent_turns' => 5,
],
```

Set `concurrent_turns` to `0` to allow unlimited concurrent turns. Don't add Laravel's `throttle` middleware to the `web` connection's `middleware` array, because it would also throttle stream, cancellation, and file download requests.

<a name="paginating-messages"></a>
### Paginating Messages

In an [Inertia](https://inertiajs.com) application, `Converse::chat` loads the newest 50 messages as an Inertia scroll prop. Change the page size with `perPage`:

```php
'chat' => Converse::chat('assistant')->perPage(20),
```

To load older messages as the user scrolls up, spread `infiniteScrollProps` onto Inertia's `InfiniteScroll` component, wrapping only the messages inside it:

```tsx tab=React
import { InfiniteScroll } from "@inertiajs/react";

<Chat chat={chat}>
    {({ messages, infiniteScrollProps }) => (
        <InfiniteScroll {...infiniteScrollProps!}>
            {messages.map((message) => (
                <article key={message.key}>{message.content}</article>
            ))}
        </InfiniteScroll>
    )}
</Chat>
```

```vue tab=Vue
<script setup lang="ts">
import { InfiniteScroll } from "@inertiajs/vue3";
</script>

<template>
    <Chat :chat v-slot="{ messages, infiniteScrollProps }">
        <InfiniteScroll v-bind="infiniteScrollProps!">
            <article v-for="message in messages" :key="message.key">
                {{ message.content }}
            </article>
        </InfiniteScroll>
    </Chat>
</template>
```

Outside Inertia, `infiniteScrollProps` is `null` and the chat props include only the newest page of messages. Because the `ChatProps` object returned by `Converse::chat` implements `Arrayable` and `Jsonable`, you can also pass it to a Blade view or return it as JSON from a route.

<a name="starting-new-threads"></a>
### Starting New Threads

Pass `new: true` to `Converse::chat` to start a fresh thread instead of resuming the user's latest one. To build a "New conversation" button, add a POST route that flashes `new_conversation` to the session and redirects back to the chat, then forward that session flag to `Converse::chat`:

```php
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Route;
use Inertia\Inertia;
use Laravel\Converse\Facades\Converse;

Route::get('/chat', function (Request $request) {
    return Inertia::render('Chat', [
        'chat' => Converse::chat('assistant', new: $request->session()->has('new_conversation')),
    ]);
})->middleware('auth')->name('chat');

Route::post('/chat/new', function () {
    return to_route('chat')->with('new_conversation', true);
})->middleware('auth')->name('chat.new');
```

Because the flashed value lasts for one request, the redirect opens a single new thread. Once the user sends a message in it, reloading the page resumes that new thread.

On Inertia pages, wrap the button in Inertia's `Form` component and reset `chat.messages` on submission. Otherwise, `InfiniteScroll` retains its scroll state across same-page visits and shows older messages from the previous thread:

```tsx tab=React
import { Form } from "@inertiajs/react";

<Form action="/chat/new" method="post" options={{ reset: ["chat.messages"] }}>
    <button type="submit">New conversation</button>
</Form>
```

```vue tab=Vue
<script setup lang="ts">
import { Form } from "@inertiajs/vue3";
</script>

<template>
    <Form action="/chat/new" method="post" :options="{ reset: ['chat.messages'] }">
        <button type="submit">New conversation</button>
    </Form>
</template>
```

<a name="sending-messages-from-the-browser"></a>
### Sending Messages From the Browser

Besides using `composer`, you can send a message programmatically with the chat's `send` function. By default, messages sent while a turn is running wait in the browser until that turn finishes. `queued` exposes those pending messages, and reloading the page discards them because they live only in browser memory.

Control how mid-turn messages behave with the `queue` prop on `Chat`:

<div class="content-list" markdown="1">

- `queue`: Hold the message until the current turn finishes. This is the default.
- `drop`: Discard the message.
- `interrupt`: Stop the current turn and send the new message.

</div>

For example, to interrupt an in-progress reply whenever the user sends a new message:

```tsx tab=React
<Chat chat={chat} queue="interrupt">
```

```vue tab=Vue
<Chat :chat queue="interrupt">
```

`send` resolves to `false` when a message is dropped. Interrupted turns stop at the next streamed event, though your AI provider still bills for tokens already generated.

To let users stop a reply manually, call `cancel`. Any partial answer already streamed stays visible on screen.

A web chat reads updates from the server only while a turn is running, so messages sent from another browser tab or device normally appear on the next send or reload. To pull updates sooner, call `sync` through a ref on `Chat`, such as when a [broadcast event](/docs/{{version}}/broadcasting) arrives:

```tsx tab=React
import { Chat, type ChatPayload, type ChatRef } from "@laravel/converse-react";
import { useRef } from "react";

export default function ChatPage({ chat }: { chat: ChatPayload }) {
    const conversation = useRef<ChatRef>(null);

    function onThreadChanged() {
        conversation.current?.sync();
    }

    return <Chat chat={chat} ref={conversation}>{/* ... */}</Chat>;
}
```

```vue tab=Vue
<script setup lang="ts">
import { Chat, type ChatPayload } from "@laravel/converse-vue";
import { useTemplateRef } from "vue";

defineProps<{ chat: ChatPayload }>();

const conversation = useTemplateRef("conversation");

function onThreadChanged() {
    conversation.value?.sync();
}
</script>

<template>
    <Chat ref="conversation" :chat>
        <!-- ... -->
    </Chat>
</template>
```

Converse dispatches `WebTurnAccepted` and `WebTurnFinished` as turns start and complete. Both events expose `thread` and `owner`, so you can broadcast a lightweight ping on the owner's private channel without sending any payload, since `sync` fetches the new events directly from the thread stream:

```php
use App\Models\User;
use Illuminate\Support\Facades\Broadcast;
use Illuminate\Support\Facades\Event;
use Laravel\Converse\Events\WebTurnAccepted;
use Laravel\Converse\Events\WebTurnFinished;

Event::listen(function (WebTurnAccepted|WebTurnFinished $event) {
    $owner = $event->owner();

    if ($owner instanceof User) {
        Broadcast::private("App.Models.User.{$owner->id}")->as('ChatUpdated')->send();
    }
});
```

Listen for `.ChatUpdated` with Laravel Echo on your page and call `onThreadChanged`. Because `$event->owner()` returns `null` for guests, this example broadcasts only to signed-in users.

On `WebTurnAccepted`, `isFirstTurn()` returns `true` for the first message in a brand-new thread, which is useful when you want to refresh a sidebar list of conversations.

<a name="sending-files-from-the-browser"></a>
### Sending Files From the Browser

The composer can attach files alongside a message draft. Call `composer.addFiles` when the user picks or pastes files, `composer.removeFile` to detach one, and read `composer.files` to render the pending attachments. Submitting the composer sends the attached files with the draft:

```tsx tab=React
<form
    onSubmit={(event) => {
        event.preventDefault();
        composer.submit();
    }}
>
    <input
        type="file"
        multiple
        accept={composer.accept}
        onChange={(event) => {
            composer.addFiles(event.target.files ?? []);
            event.target.value = "";
        }}
    />

    {composer.files.map((file, index) => (
        <button
            key={`${file.name}-${index}`}
            type="button"
            onClick={() => composer.removeFile(file)}
        >
            Remove {file.name}
        </button>
    ))}

    <input
        value={composer.draft}
        onChange={(event) => composer.setDraft(event.target.value)}
    />

    <button type="submit">Send</button>
</form>
```

```vue tab=Vue
<script setup lang="ts">
function pickedFiles(event: Event): File[] {
    const input = event.target as HTMLInputElement;
    const files = Array.from(input.files ?? []);

    input.value = "";

    return files;
}
</script>

<template>
    <form @submit.prevent="composer.submit()">
        <input
            type="file"
            multiple
            :accept="composer.accept"
            @change="composer.addFiles(pickedFiles($event))"
        />

        <button
            v-for="(file, index) in composer.files"
            :key="`${file.name}-${index}`"
            type="button"
            @click="composer.removeFile(file)"
        >
            Remove {{ file.name }}
        </button>

        <input v-model="composer.draft" />

        <button type="submit">Send</button>
    </form>
</template>
```

Clearing the file input after each selection lets the user pick the same file again.

`composer.accept` provides the allowed MIME types for the file input's `accept` attribute. The composer also validates files against your [attachment limits](#attachments) as they're added so invalid files are caught before upload, listing rejected files and their reasons in `composer.rejectedFiles`:

```tsx tab=React
{composer.rejectedFiles.map(({ file, reason }, index) => (
    <p key={`${file.name}-${index}`}>
        {file.name}: {reason}
    </p>
))}
```

```vue tab=Vue
<p
    v-for="({ file, reason }, index) in composer.rejectedFiles"
    :key="`${file.name}-${index}`"
>
    {{ file.name }}: {{ reason }}
</p>
```

Because browsers infer MIME types from filenames alone, the composer lets text files and files without a reported MIME type pass to the server, where Converse inspects the file contents.

You may also pass files directly to `send`, and a message may contain files with no text:

```ts
send("Here is the receipt.", { files: [file] });
```

Attached files appear immediately on the user's message as `file` parts. Their `url` property holds a browser object URL for newly sent files and a signed download URL for stored files. Signed URLs are accessible only to the thread's owner and expire after one day by default, or after `url_ttl` seconds in the `attachments` array of `config/converse.php`. Browsers display images, audio, and video inline and download other file types.

Converse saves browser uploads to your attachment disk alongside [attachments from other platforms](#attachments). Handlers read them via `$message->attachments()`, and [agents](#ai-agents) receive them as prompt attachments. Because your queue worker writes each file while your web server serves it back to the browser, configure [object storage](#database-and-cache) such as S3 when they run on separate servers.

The server enforces your [attachment limits](#attachments) as well, rejecting invalid uploads with a `422` response. `validationErrors` lists per-file errors under `files.0`, `files.1`, and so on, and whole-upload errors such as exceeding the file count under `files`. Because only regular messages may carry files, attaching files to an [approval response](#approving-tools-in-the-browser) or slash command fails validation with a `422` response too.

The browser submits messages with files as multipart requests. PHP drops files larger than `upload_max_filesize`, while PHP's `post_max_size` and your web server's body limit, such as Nginx's `client_max_body_size`, reject oversized requests with `413`. Make sure those server limits are at least as large as the maximum file and message size you allow in `config/converse.php`.

<a name="approving-tools-in-the-browser"></a>
### Approving Tools in the Browser

When an agent pauses for [tool approval](#tool-approvals), its message status becomes `awaiting_approval` and `message.approvals` lists every waiting tool call. Render the pending approvals on that message and wire **Approve** and **Reject** buttons to `approve` and `reject`:

```tsx tab=React
<Chat chat={chat}>
    {({ messages, can, approve, reject, streaming }) =>
        messages.map((message) => (
            <article key={message.key}>
                <p>{message.content}</p>

                {can.approve &&
                    message.approvals.map((approval) => (
                        <div key={approval.id}>
                            <p>{approval.tool}</p>
                            {approval.reason && <p>{approval.reason}</p>}

                            <button disabled={streaming} onClick={() => approve(approval.id)}>
                                Approve
                            </button>

                            <button disabled={streaming} onClick={() => reject(approval.id)}>
                                Reject
                            </button>
                        </div>
                    ))}
            </article>
        ))
    }
</Chat>
```

```vue tab=Vue
<Chat :chat v-slot="{ messages, can, approve, reject, streaming }">
    <article v-for="message in messages" :key="message.key">
        <p>{{ message.content }}</p>

        <template v-if="can.approve">
            <div v-for="approval in message.approvals" :key="approval.id">
                <p>{{ approval.tool }}</p>
                <p v-if="approval.reason">{{ approval.reason }}</p>

                <button :disabled="streaming" @click="approve(approval.id)">Approve</button>
                <button :disabled="streaming" @click="reject(approval.id)">Reject</button>
            </div>
        </template>
    </article>
</Chat>
```

Because handler bots never pause for tool approval, `can.approve` is `false` for handler bots.

The chat's `pendingApprovals` value also exposes the approvals on the newest awaiting message, so you can render an approval prompt outside the transcript, such as above the message form.

When a turn pauses on multiple tool calls at once, `approve` and `reject` collect each decision in `decisions` keyed by approval ID and send all decisions together once every tool call has an answer. Use `decisions` to show which items the user has already answered:

```tsx tab=React
{decisions[approval.id] && <p>Waiting for the other approvals...</p>}
```

```vue tab=Vue
<p v-if="decisions[approval.id]">Waiting for the other approvals...</p>
```

To submit every decision in a single call, pass a map of approval IDs to `respond`:

```ts
await respond({
    "call-1": { action: "approve" },
    "call-2": { action: "reject" },
});
```

Converse dispatches `WebApprovalRequested` when a web turn pauses for approval and `WebApprovalResolved` when the browser submits its decisions. Both events expose `thread` and `approvals`, and `WebApprovalResolved` provides `decisionFor` to inspect the decision for a specific approval.

<a name="reacting-to-the-chat"></a>
### Reacting to the Chat

The `onToolResult` callback on `Chat` fires as soon as a tool call returns its result. When an agent's tool modifies application data, use `onToolResult` to refresh the affected Inertia props:

```tsx tab=React
<Chat chat={chat} onToolResult={() => router.reload({ only: ["todos"] })}>
```

```vue tab=Vue
<Chat :chat :on-tool-result="() => router.reload({ only: ['todos'] })">
```

The callback receives the tool call part with `toolName`, `input`, `output`, `errorText`, and `state`, which is `complete`, `error`, or `denied`. For tools that require [approval](#approving-tools-in-the-browser), `onToolResult` runs after the user resolves the approval.

The `onFinish` callback receives the bot's message at the end of each turn. Because pausing for approval also ends the current turn, `message.status` may be `awaiting_approval`:

```tsx tab=React
<Chat chat={chat} onFinish={(message) => console.log(message.content)}>
```

```vue tab=Vue
<Chat :chat :on-finish="(message) => console.log(message.content)">
```

Both callbacks also fire for turns sent from another tab or device once the chat reads them, such as after calling [`sync`](#sending-messages-from-the-browser). If a tab reconnects after those events were [pruned](#pruning-threads), the chat catches up from the stored transcript without invoking either callback.

For lower-level integrations, `onEvent` receives every raw AG-UI event as it streams in.

<a name="handling-errors"></a>
### Handling Errors

When a request fails, the user's message stays on screen and `error` holds the error message. Call `retry` to resend the failed request or `clearError` to dismiss it. Because handler bots don't replay failed turns, check `can.retry` before rendering a retry button:

```tsx tab=React
<Chat chat={chat}>
    {({ messages, composer, error, can, retry, clearError }) => (
        <>
            {/* ... */}

            {error && (
                <div>
                    <p>{error}</p>

                    {can.retry && <button onClick={() => retry()}>Retry</button>}

                    <button onClick={() => clearError()}>Dismiss</button>
                </div>
            )}
        </>
    )}
</Chat>
```

```vue tab=Vue
<Chat :chat v-slot="{ messages, composer, error, can, retry, clearError }">
    <!-- ... -->

    <div v-if="error">
        <p>{{ error }}</p>

        <button v-if="can.retry" @click="retry()">Retry</button>

        <button @click="clearError()">Dismiss</button>
    </div>
</Chat>
```

Alongside `error`, `errorCode` provides a machine-readable code such as `approval_mismatch` when a user answers an approval that's no longer pending. When the server rejects a request with `422`, such as an upload exceeding your [attachment limits](#attachments), `validationErrors` holds the errors keyed by field name. Calling `clearError` resets all three values.

To run side effects whenever a request fails, pass an `onError` callback to `Chat`:

```tsx tab=React
<Chat chat={chat} onError={(error) => console.error(error)}>
```

```vue tab=Vue
<Chat :chat :on-error="(error) => console.error(error)">
```

<a name="identifying-web-users"></a>
### Identifying Web Users

By default, Converse associates each web chat with the user signed into your application's default authentication guard. To use another guard, such as an admin panel guard, set `guard` on the `web` connection in `config/converse.php` and protect your chat page route with matching middleware such as `auth:admin`:

```php
'guard' => 'admin',
```

If a web chat should be scoped to something other than the `User` model, such as a `TeamMember`, register a closure with `Converse::resolveUsersUsing` in the `boot` method of `AppServiceProvider`. The closure receives the incoming `Request` and the web connection's name:

```php
use App\Models\TeamMember;
use Illuminate\Http\Request;
use Laravel\Converse\Facades\Converse;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Converse::resolveUsersUsing(function (Request $request, string $connection): ?TeamMember {
        return $request->user()?->currentTeamMember;
    });
}
```

Your resolver must return an Eloquent model or an object with an `id` property, and it should return only a participant the current request is authorized to chat as. Once a resolver is registered, Converse ignores the connection's `guard` option, so read the user from whichever guard you need inside the closure, such as `$request->user('admin')`.

Your resolver also runs during [terminal chat](#chatting-from-the-terminal) with `--user`. In that case, Converse passes the terminal connection name and a request whose `user` method returns the user loaded from that guard.

On the `web` connection, every bot event's `user` method returns a `Laravel\Converse\User` built from the resolved model's key and `name` attribute. To customize those fields, define `toConverseUser` on your `User` model or on the model returned by your resolver:

```php
use Laravel\Converse\User as ConverseUser;

/**
 * Get the Converse representation of the user.
 */
public function toConverseUser(): ConverseUser
{
    return new ConverseUser(
        id: (string) $this->getKey(),
        name: $this->name,
        username: $this->email,
    );
}
```

<a name="allowing-guests"></a>
### Allowing Guests

By default, Converse blocks web chat requests from visitors who aren't signed in. To allow guests on the `web` connection, set `guests` to `true` in `config/converse.php` or set `CONVERSE_WEB_GUESTS=true` in `.env`:

```php
'guests' => true,
```

Because guest chats run your agent for any visitor, Converse automatically applies the [`converse-send` rate limiter](#limiting-turns) at 10 turns per minute per session and 30 turns per minute per IP address. You can tighten those limits in `converse-send` or lower `concurrent_turns` on the connection.

Remove `auth` and `verified` middleware from your chat page route so guests can load the page. Converse scopes each guest's threads to their session, and every bot event's `user` method returns an anonymous user.

To allow guests for a single bot without opening the whole connection, call `allowGuests` in `routes/bot.php`. This takes precedence over the connection's `guests` option:

```php
use App\Ai\Agents\SalesAgent;
use Laravel\Converse\Facades\Converse;

Converse::agent('sales', SalesAgent::class)
    ->connection('web')
    ->allowGuests();
```

Pass `false` to block guests on a specific bot even when the connection allows them:

```php
use App\Ai\Agents\BillingAgent;
use Laravel\Converse\Facades\Converse;

Converse::agent('billing', BillingAgent::class)
    ->connection('web')
    ->allowGuests(false);
```

Because each web connection registers separate routes and options, you can also define a dedicated `guest` connection with tighter limits, such as fewer concurrent turns, while signed-in users stay on `web`:

```php
'guest' => [
    'driver' => 'web',
    'middleware' => ['web'],
    'guests' => true,
    'concurrent_turns' => 1,
],
```

Register your bot on both connections in `routes/bot.php`, and pass `connection: 'guest'` to `Converse::chat` on public pages:

```php
Converse::agent('sales', SalesAgent::class)
    ->connection('web', 'guest');
```

```php
'chat' => Converse::chat('sales', connection: 'guest'),
```

<a name="building-your-own-chat"></a>
### Building Your Own Chat

The `Chat` component is the recommended way to render web chat. Under the hood, it wraps the `useChat` hook in React and composable in Vue, which expose the same chat state and actions without rendering markup. Call `useChat` directly when you want full control over your component structure, wiring up the composer and [transcript scrolling](#scrolling-the-transcript) yourself:

```tsx tab=React
import { useChat, type ChatPayload } from "@laravel/converse-react";

export default function ChatPage({ chat }: { chat: ChatPayload }) {
    const { messages, send, status } = useChat(chat);

    // ...
}
```

```vue tab=Vue
<script setup lang="ts">
import { useChat, type ChatPayload } from "@laravel/converse-vue";

const props = defineProps<{ chat: ChatPayload }>();

const { messages, send, status } = useChat(() => props.chat);
</script>
```

In Vue, pass the chat payload as a getter so partial Inertia reloads and older message pages update the transcript reactively. To explore every option `useChat` accepts, check out the [React package README](https://github.com/laravel/converse/tree/1.x/packages/react#readme) or [Vue package README](https://github.com/laravel/converse/tree/1.x/packages/vue#readme).

<a name="custom-drivers"></a>
## Custom Drivers

To integrate another chat platform, register a custom driver with `Converse::extend` in the `boot` method of `AppServiceProvider`:

```php
use App\Bots\Drivers\DiscordDriver;
use Laravel\Converse\Facades\Converse;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Converse::extend('discord', fn ($app, array $config) => new DiscordDriver($config));
}
```

Then configure a connection using that driver in `config/converse.php`:

```php
'connections' => [
    'discord' => [
        'driver' => 'discord',
        'bot_token' => env('DISCORD_BOT_TOKEN'),
    ],
],
```

Extend `Laravel\Converse\Drivers\Driver` and implement `events`, which turns an incoming webhook payload into bot events, and `sendMessage`. To accept webhooks, also implement `ReceivesWebhooks` and verify request authenticity in `verify`:

```php
<?php

namespace App\Bots\Drivers;

use Illuminate\Http\Request;
use Laravel\Converse\Cards\Card;
use Laravel\Converse\Contracts\Drivers\ReceivesWebhooks;
use Laravel\Converse\Drivers\Driver;
use Laravel\Converse\Markdown;
use Laravel\Converse\SentMessage;
use Laravel\Converse\Thread;

class DiscordDriver extends Driver implements ReceivesWebhooks
{
    /**
     * Determine if the incoming webhook is authentic.
     */
    public function verify(Request $request): bool
    {
        // ...
    }

    /**
     * Convert the webhook payload into bot events.
     */
    public function events(array $payload): iterable
    {
        // ...
    }

    /**
     * Send a message to the given thread.
     */
    public function sendMessage(Thread $thread, Card|Markdown|string $content): SentMessage
    {
        // ...
    }
}
```

The driver's connection configuration is available on `$this->config`.

In `events`, yield one bot event per incoming message. Attach the platform's message ID with `withId` and event ID with `withEventId` so Converse can deduplicate repeated webhooks, and pass `isSelf: true` on `User` for messages sent by the bot itself so Converse ignores them:

```php
use DateTimeImmutable;
use Laravel\Converse\BotEvents\Message;
use Laravel\Converse\Thread;
use Laravel\Converse\User;

/**
 * Convert the webhook payload into bot events.
 */
public function events(array $payload): iterable
{
    $author = $payload['author'];

    yield Message::make(
        new Thread($this->connection(), $payload['channel_id']),
        $payload['content'],
        new User($author['id'], name: $author['username'], isSelf: $author['id'] === $this->config['bot_id']),
        new DateTimeImmutable($payload['timestamp']),
    )->withId($payload['id'])->withEventId($payload['event_id']);
}
```

Implement the corresponding interfaces in `Laravel\Converse\Contracts\Drivers` for every feature your platform supports. Each interface enables its matching [capability](#capabilities), such as `SupportsEditMessages` enabling `Capability::EditMessage`. Two additional interfaces customize webhook and agent behavior:

<div class="content-list" markdown="1">

- `SupportsCreateInlineResponses`: Return an immediate HTTP response from `createInlineResponse` for webhooks that require one, such as a platform verification challenge.
- `SuppliesAgentHistory`: Tell Converse that agents already receive their message history elsewhere, such as from stored conversations, so Converse doesn't register the `ListMessages` tool.

</div>

You may also implement `ProvidesSetup` so `php artisan converse:setup` can configure your platform interactively. Its `setup` method receives a `Laravel\Converse\Setup` helper and can use [Laravel Prompts](/docs/{{version}}/prompts) to collect credentials:

```php
use Laravel\Converse\Setup;

use function Laravel\Prompts\password;

/**
 * Connect the platform to the bot.
 */
public function setup(Setup $setup): void
{
    $token = password('Bot token', required: true);

    $setup->writeEnvironment([
        'bot_token' => $token,
        'webhook_secret' => $setup->webhookSecret(),
    ]);

    // Register $setup->webhookUrl() with the platform using $token...
}
```

`$setup->webhookUrl()` prompts for your application's public URL and returns the bot's webhook URL. `$setup->webhookSecret()` returns the configured secret or generates a new random one. `$setup->writeEnvironment()` writes each changed value to `.env` using the connection and key name, such as `DISCORD_BOT_TOKEN`, and updates the runtime configuration array, though the current driver instance keeps its original `$this->config`.

<a name="pruning-threads"></a>
## Pruning Threads

Converse retains threads and web chat events for `CONVERSE_STORAGE_RETENTION` days, defaulting to 60. Any thread with no active subscription and no activity for that many days becomes eligible for pruning along with its messages and stored attachments. Converse doesn't prune the separate conversations stored by the AI SDK.

Both `Thread` and `ThreadEvent` are [prunable Eloquent models](/docs/{{version}}/eloquent#pruning-models). Because `model:prune` discovers models only under `app/Models`, pass Converse's models explicitly when scheduling pruning in `routes/console.php`. If your application doesn't use [web chat](#web-chat), pass only `Thread::class`:

```php
use Illuminate\Support\Facades\Schedule;
use Laravel\Converse\Models\Thread;
use Laravel\Converse\Models\ThreadEvent;

Schedule::command('model:prune', [
    '--model' => [ThreadEvent::class, Thread::class],
])->daily();
```

<a name="testing"></a>
## Testing

In your test suite, you don't want bots hitting real Slack or Telegram APIs. Call `Converse::fake()` to capture outgoing messages in memory, dispatch an incoming event with `Converse::incoming()`, and assert against the fake.

Because Converse persists incoming messages to your database and runs turns on your queue, use `RefreshDatabase` and the `sync` queue driver in your tests:

```php tab=Pest
use Laravel\Converse\BotEvents\Message;
use Laravel\Converse\Facades\Converse;
use Laravel\Converse\Thread;
use Laravel\Converse\User;

test('the bot replies to a mention', function () {
    $fake = Converse::fake();

    Converse::incoming('deploy', Message::make(
        new Thread('slack', 'C0123456789'),
        'Hello @deploy',
        new User('U0000001', name: 'Jane'),
        now()->toDateTimeImmutable(),
    )->withMention());

    $fake->assertSent('Hello, Jane!');
});
```

```php tab=PHPUnit
use Laravel\Converse\BotEvents\Message;
use Laravel\Converse\Facades\Converse;
use Laravel\Converse\Thread;
use Laravel\Converse\User;

public function test_the_bot_replies_to_a_mention(): void
{
    $fake = Converse::fake();

    Converse::incoming('deploy', Message::make(
        new Thread('slack', 'C0123456789'),
        'Hello @deploy',
        new User('U0000001', name: 'Jane'),
        now()->toDateTimeImmutable(),
    )->withMention());

    $fake->assertSent('Hello, Jane!');
}
```

The bot must already be registered on the event's connection. String assertions match any recorded message containing the given text, cards match against their fallback text, attachments match against their caption or filename when there's no caption, and ephemeral messages are recorded as sent messages. The fake provides these assertions:

```php
use Laravel\Converse\Enums\Emoji;

// Assert a message was sent...
$fake->assertSent('Hello, Jane!');
$fake->assertSentCount(1);
$fake->assertNothingSent();

// Assert a message was edited or deleted...
$fake->assertEdited('approved');
$fake->assertDeleted();

// Assert a reaction was added or removed...
$fake->assertReactionAdded(Emoji::Eyes);
$fake->assertReactionRemoved(Emoji::Eyes);

// Assert an attachment or a direct message was sent...
$fake->assertAttachmentSent();
$fake->assertDirectMessageSent('slack', 'U0000001');

// Assert a typing indicator status was shown...
$fake->assertStatus('Searching the docs...');

// Assert a tool approval was requested or resolved...
$fake->assertApprovalRequested();
$fake->assertApprovalRequested('SendMessage');
$fake->assertApprovalResolved(approved: true);
```

Most assertions also have negated counterparts, including `assertNotSent`, `assertNotEdited`, `assertNotDeleted`, `assertReactionNotAdded`, `assertAttachmentNotSent`, and `assertNoApprovalRequested`.

For finer assertions, pass a closure to `assertSent`, `assertNotSent`, `assertEdited`, `assertNotEdited`, `assertAttachmentSent`, `assertAttachmentNotSent`, or `assertDirectMessageSent`. The closure receives the message content, which may be a string, `Markdown`, or `Card`, along with the target `Thread`:

```php
use Laravel\Converse\Cards\Card;
use Laravel\Converse\Thread;

$fake->assertSent(function (mixed $content, Thread $thread) {
    return $content instanceof Card && $thread->channel()->id() === 'C0123456789';
});
```

To test an agent bot without calling your AI provider, [fake the agent](/docs/{{version}}/ai-sdk#testing-agents) before sending the event:

```php
use App\Ai\Agents\SupportAgent;
use Laravel\Converse\BotEvents\Message;
use Laravel\Converse\Facades\Converse;
use Laravel\Converse\Thread;
use Laravel\Converse\User;

SupportAgent::fake(['Hello, Jane!']);

$fake = Converse::fake();

Converse::incoming('support', Message::make(
    new Thread('slack', 'C0123456789'),
    'Hello @support',
    new User('U0000001', name: 'Jane'),
    now()->toDateTimeImmutable(),
)->withMention());

$fake->assertSent('Hello, Jane!');
```

To test a button click, send an `Action` event to a bot whose handler implements `HandlesActions`, such as `SupportBot` from the [combined agent and handler example](#combining-agents-and-handlers):

```php
use Laravel\Converse\BotEvents\Action;
use Laravel\Converse\Facades\Converse;
use Laravel\Converse\Thread;
use Laravel\Converse\User;

Converse::incoming('support', new Action(
    new Thread('slack', 'C0123456789'),
    'approve-refund',
    new User('U0000001', name: 'Jane'),
    value: '1042',
    messageId: '1712345678.000100',
));

$fake->assertEdited('approved');
```

When an agent's tools look up users or download attachments, seed the fake with `withUsers` and `withAttachmentContents`. `withUsers` and `withChannels` also supply the `@user` and `#channel` destinations resolved by [scheduled turns](#scheduled-turns):

```php
use Laravel\Converse\Channel;
use Laravel\Converse\Facades\Converse;
use Laravel\Converse\User;

$fake = Converse::fake()
    ->withUsers(new User('U0000001', name: 'Jane', username: 'jane'))
    ->withChannels(new Channel('C0123456789', '#support'))
    ->withAttachmentContents('F0000001', 'Invoice contents');
```

<a name="testing-web-chats"></a>
### Testing Web Chats

Because a [web chat](#web-chat) receives messages over HTTP, test it by posting to the bot's `web` route as an authenticated user and reading the resulting messages from `Converse::chat`:

```php tab=Pest
use App\Ai\Agents\Assistant;
use App\Models\User;
use Laravel\Converse\Facades\Converse;

test('the assistant answers in the web chat', function () {
    Assistant::fake(['Hello, Jane!']);

    $this->actingAs(User::factory()->create());

    $this->postJson('/converse/assistant/web', [
        'messages' => [['id' => 'message-1', 'role' => 'user', 'content' => 'Hello']],
    ])->assertAccepted();

    $messages = collect(Converse::chat('assistant')->toArray()['messages']);

    expect($messages->firstWhere('role', 'assistant')['content'])->toBe('Hello, Jane!');
});
```

```php tab=PHPUnit
use App\Ai\Agents\Assistant;
use App\Models\User;
use Laravel\Converse\Facades\Converse;

public function test_the_assistant_answers_in_the_web_chat(): void
{
    Assistant::fake(['Hello, Jane!']);

    $this->actingAs(User::factory()->create());

    $this->postJson('/converse/assistant/web', [
        'messages' => [['id' => 'message-1', 'role' => 'user', 'content' => 'Hello']],
    ])->assertAccepted();

    $messages = collect(Converse::chat('assistant')->toArray()['messages']);

    $this->assertSame('Hello, Jane!', $messages->firstWhere('role', 'assistant')['content']);
}
```

With the `sync` queue driver, the turn finishes before the HTTP request returns.
