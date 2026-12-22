# [SHMAX](https://github.com/SHMAX-Project/SHMAX)

Клиент спрашивает в MAX, готов ли заказ. В Telegram вы видите сообщение в теме этого клиента. Отвечаете там же, и клиент получает ответ в MAX. Ему не нужно переходить в Telegram, а сотрудникам можно обойтись без MAX на личных телефонах.

<picture>
  <source media="(max-width: 700px)" srcset="https://raw.githubusercontent.com/SHMAX-Project/SHMAX/main/docs/assets/conversation-mobile.ru.svg">
  <img src="https://raw.githubusercontent.com/SHMAX-Project/SHMAX/main/docs/assets/conversation.ru.svg" width="100%" alt="Клиент спрашивает в MAX о заказе. Анна отвечает в теме Telegram. Клиент видит ответ в MAX. Вымышленный пример.">
</picture>

SHMAX работает на вашем сервере с Debian 13 amd64. К одному аккаунту MAX можно подключить несколько закрытых групп Telegram. Если отделы не должны видеть переписку друг друга, создайте для них разные группы. В SHMAX вы выбираете, кто может отвечать в MAX. Кто читает историю, зависит от состава группы и настроек Telegram.

Для первого входа владельцу нужен доступ к номеру MAX. Иногда для настройки двухфакторной защиты понадобится официальное приложение. В администраторский обзор могут попасть личные чаты. Сообщения проходят через оба сервиса.

[v0.2.2](https://github.com/SHMAX-Project/SHMAX/releases/tag/v0.2.2) · [Первый разговор](https://github.com/SHMAX-Project/SHMAX/blob/main/docs/ru/quick-start.md) · [Установка](https://github.com/SHMAX-Project/SHMAX/blob/main/docs/ru/installation.md) · [Группы и права](https://github.com/SHMAX-Project/SHMAX/blob/main/docs/ru/multi-group.md) · [Интерфейс](https://github.com/SHMAX-Project/SHMAX#интерфейс)

При обновлении с 0.2.1 сделайте [резервную копию](https://github.com/SHMAX-Project/SHMAX/blob/main/docs/ru/backups.md), затем выполните `sudo shmax update` на сервере. Обновите открытую вкладку и [проверьте доставку](https://github.com/SHMAX-Project/SHMAX/blob/main/docs/ru/updates.md) в обе стороны.

## English

A customer asks in MAX whether their order is ready. Your team sees the question in a Telegram topic. Reply there and the customer gets the answer in the same MAX chat.

<picture>
  <source media="(max-width: 700px)" srcset="https://raw.githubusercontent.com/SHMAX-Project/SHMAX/main/docs/assets/conversation-mobile.en.svg">
  <img src="https://raw.githubusercontent.com/SHMAX-Project/SHMAX/main/docs/assets/conversation.en.svg" width="100%" alt="An example exchange between a customer in MAX and Anna in a Telegram topic.">
</picture>

Run SHMAX on your own Debian 13 amd64 server. Connect one MAX account to one or more private Telegram groups. Use separate groups when teams need different access to conversations. SHMAX controls who can reply to MAX. Telegram controls who can read the group’s history.

The owner needs access to the MAX phone number and may need the official app to set up two-factor authentication. The administrator overview can include personal chats. Messages pass through both services.

[v0.2.2](https://github.com/SHMAX-Project/SHMAX/releases/tag/v0.2.2) · [See SHMAX](https://github.com/SHMAX-Project/SHMAX/blob/main/README.en.md) · [Set up a chat](https://github.com/SHMAX-Project/SHMAX/blob/main/docs/en/quick-start.md) · [Group permissions](https://github.com/SHMAX-Project/SHMAX/blob/main/docs/en/multi-group.md)

SHMAX не связан с компаниями MAX и Telegram. SHMAX is independent of MAX and Telegram. [AGPL-3.0-or-later](https://github.com/SHMAX-Project/SHMAX/blob/main/LICENSE).

To upgrade from 0.2.1, [back up SHMAX](https://github.com/SHMAX-Project/SHMAX/blob/main/docs/en/backups.md) and run `sudo shmax update` on the server. Reload the dashboard and [check delivery](https://github.com/SHMAX-Project/SHMAX/blob/main/docs/en/updates.md) in both directions.
