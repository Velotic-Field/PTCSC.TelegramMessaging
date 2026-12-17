# PTCSC.TelegramMessaging

This ThingWorx building block sends alert and scheduled messages to a Telegram chat. It includes a Manager for bot configuration and a Thing Shape for enabling notifications on individual Things.

[Release v1.0.0](https://github.com/Velotic-Field/PTCSC.TelegramMessaging/releases/tag/v1.0.0) · [User manual](https://github.com/Velotic-Field/PTCSC.TelegramMessaging/releases/download/v1.0.0/PTCSC.TelegramMessagingAppV1.0.0_UserManual.docx)

## Requirements

The manual documents ThingWorx 9.3.4 and Common Building Blocks and Solution Framework 1.2.0. You also need a Telegram bot and a test chat where the bot can post.

## Install and send a test message

1. Install the base building blocks and import `PTCSC.TelegramMessaging_V1.0.0.xml` using Composer.
2. On `PTCSC.TelegramMessaging.Manager`, configure the bot URL and token in `BotConfiguration`.
3. Send a test message in the intended Telegram chat. Run `GetUpdates` on the Manager and use the chat ID from the returned JSON.
4. Run `SendTextMsg` on the Manager with that chat ID and a short test message.

## Configure alerts and scheduled messages

Apply `PTCSC.TelegramMessaging.ModelLogic_TS` to the Thing that will send notifications and set `enableMessaging` to `true`.

- Use `TelegramAlertGroup` to map Thing alerts to chats.
- Use `TelegramPropertySchedulerConfig` to map scheduled events and Thing properties to messages. The block includes sample Timer and Scheduler Things.

See the manual for the optional message formatting and topic settings.

Author: Ewerton Moreira.

<!-- VELOTIC-LEGAL-START (INTERIM) -->
### Disclaimer
This sample code is not a Velotic product, is not supported by Velotic, and has not been reviewed for security. Velotic will not accept support cases for it and has no obligation to maintain, update or fix it. It was written for specific product versions at a specific point in time and may not work with other versions. You assume all risk of using it, including security risk.

### License
Licensed under the MIT License (see LICENSE). Copyright © 2026 InnovatePro Management USA LLC d/b/a Velotic.
<!-- VELOTIC-LEGAL-END -->
