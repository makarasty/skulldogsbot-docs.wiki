## Что?
**Modifiers** это набор функций и классов которые вмести дают вам возможность использовать внутреннюю информацию которая есть у бота. Вы можете использовать её где угодно где есть поддержка любого из **Modifiers**. Например если вы знаете что в ваших полях поддерживается **Modifier** - **User** вы можете с лёгкостью получить имя пользователя с помощью `{user-display-name}` - что будит заменено на имя пользователя, к примеру это очень полезно для сообщений приветствия и т.д.

## Полезное
- Если вы видите информацию в `[]` это значит что **вы можете её редактировать** для того чтоб получить нужный вам результат!
- Например: `{user-dynamic-banner-x[256]}` - Вернет **ссылку** на картинку в качестве `265x256`,
- Но можно улучшить качество изображения вплоть до `4096x4096` следуя примеру:
- `{user-dynamic-banner-x[4096]}` - Вернет **ссылку** на картинку в качестве `4096x4096`, Это прям **4K** 😸
- Все доступные размеры картинок:
- `16`, `32`, `64`, `128`, `256`, `512`, `1024`, `2048`, `4096` - Обычно **советуется** использовать `128` для маленьких и `256`+ для больших.

## Modifiers
<details>
<summary>User - Пользователь</summary>

`{user-accent-color}` - `[string | #7289DA]`, Возвращает шестнадцатеричное значение цвета акцента для пользователя Discord, если таковой имеется. Цвет акцента — это цвет, который пользователи могут установить в качестве визуального акцента своего профиля в Discord.
<br><br>
`{user-created-at}` - `[string]`, Дата создания аккаунта пользователя.
<br><br>
`{user-created-timestamp}` - `[string]`, Дата создания аккаунта пользователя в формате Discord.
<br><br>
`{user-default-avatar}` - `[url]`, Базовый аватар пользователя Discord с логотипом Discord.
<br><br>
`{user-discriminator}` - `[sint | 0]`, Если полный тег пользователя — MaKarastY#6177, то user-discriminator будет 6177, иначе если тег пользователя MaKarastY вернет 0. 
<br><br>
`{user-display-name}` - `[string]`, Имя пользователя отображаемое в профиле.
<br><br>
`{user-id}` - `[string]`, Id пользователя.
<br><br>
`{user-tag}` - `[string]`, Тег пользователя.
<br><br>
`{user-mention}` - `[string]`, Возвращает `<@{userId}>` что является упоминаниям пользователя. 
<br><br>
`{user-static-avatar-[x256]}` - `[url | NullImg]`, Статичный аватар пользователя.
<br><br>
`{user-dynamic-avatar-[x256]}` - `[url | NullImg]`, Анимированный аватар пользователя.
<br><br>
`{user-avatar-decoration-[x256]}` - `[url | NullImg]`, Украшения аватара пользователя.
<br><br>
`{user-static-banner-[x256]}` - `[url | NullImg]`, Статичный баннер пользователя.
<br><br>
`{user-dynamic-banner-[x256]}` - `[url | NullImg]`, Анимированный баннер пользователя.
<br><br>
`{user-bot}` - `[✅ | ❌]`, Является ли пользователь ботом.
<br><br>
`{user-dm-channel}` - `[✅ | ❌]`, Открытье ли у пользователя личные сообщения с ботом.
<br><br>
`{user-system}` -  `[✅ | ❌]`, Является ли пользователь системным пользователем Discord.
</details>
<details>
<summary>Guild - Гильдия</summary>

### Все доступные типы guild banner:
[shield](https://discord.com/api/guilds/81384788765712384/widget.png?style=shield), 
[banner1](https://discord.com/api/guilds/81384788765712384/widget.png?style=banner1), 
[banner2](https://discord.com/api/guilds/81384788765712384/widget.png?style=banner2), 
[banner3](https://discord.com/api/guilds/81384788765712384/widget.png?style=banner3), 
[banner4](https://discord.com/api/guilds/81384788765712384/widget.png?style=banner4)
<br><br><br>
`{guild-name}` - `[int]`, Названия гильдии.
<br><br>
`{guild-acronym}` - `[int]`, Акроним гильдии.
<br><br>
`{guild-afk-channel}` - `[string]`, Возвращает `<@{channelId}>` что является упоминаниям канала в который будит перекинут пользователь после неактивности в голосовом канале.
<br><br>
`{guild-approximate-members-count}` - `[int]`, Примерное количество участников сервера, полезно для того чтоб понять какого размера эта гильдия.
<br><br>
`{guild-approximate-presences-count}` - `[int]`, Примерное количество участников сервера в сети, полезно для того чтоб понять какого размера эта гильдия.
<br><br>
`{guild-bans-count}` - `[int]`, Количество всех банов.
<br><br>
`{guild-channel-count}` - `[int]`, Количество всех каналов.
<br><br>
`{guild-threads-count}` - `[int]`, Количество всех веток.
<br><br>
`{guild-commands-count}` - `[int]`, Количество всех команд.
<br><br>
`{guild-emojis-count}` - `[sint]`, Количество всех эмодзи.
<br><br>
`{guild-roles-count}` - `[sint]`, Количество всех ролей.
<br><br>
`{guild-stickers-count}` - `[sint]`, Количество всех стикеров.
<br><br>
`{guild-created-at}` - `[string]`, Дата создания гильдии.
<br><br>
`{guild-created-timestamp}` - `[string]`, Дата создания гильдии в формате Discord.
<br><br>
`{guild-description}` - `[string]`, Описания гильдии.
<br><br>
`{guild-invites-count}` - `[int]`, Количество созданных приглашений.
<br><br>
`{guild-member-count}` - `[int]`, Точное количество участников сервера на данный момент.
<br><br>
`{guild-users-count}` - `[int]`, Точное количество пользователей на сервере на данный момент.
<br><br>
`{guild-bots-count}` - `[int]`, Точное количество ботов на сервере на данный момент.
<br><br>
`{guild-premium-subscription-count}` - `[sint]`, Сколько усилений на данный момент есть у гильдии.
<br><br>
`{guild-vanity-URL-uses}` - `[int]`, Столько раз было использовано уникальное приглашения (если есть).
<br><br>
`{guild-users-presence-offline}` - `[int]`, Количество пользователей статус которых - `Оффлайн`.
<br><br>
`{guild-users-presence-online}` - `[int]`, Количество пользователей статус которых - `Онлайн`.
<br><br>
`{guild-users-presence-idle}` - `[int]`, Количество пользователей статус которых - `Не активен`.
<br><br>
`{guild-users-presence-dnd}` - `[int]`, Количество пользователей статус которых - `Не беспокоить`.
<br><br>
`{guild-bots-presence-offline}` - `[int]`, Количество ботов статус которых - `Оффлайн`.
<br><br>
`{guild-bots-presence-online}` - `[int]`, Количество ботов статус которых - `Онлайн`.
<br><br>
`{guild-bots-presence-idle}` - `[int]`, Количество ботов статус которых - `Не активен`.
<br><br>
`{guild-bots-presence-dnd}` - `[int]`, Количество ботов статус которых - `Не беспокоить`.
<br><br>
`{guild-id}` - `[string]`, Id гильдии.
<br><br>
`{guild-banner-[shield]}` - `[url | NullImg]`, Баннер, в котором находиться бытования информация о гильдии, в зависимости от типа.
<br><br>
`{guild-dynamic-splash-x[256]}` - `[url | NullImg]`, Анимированный splash.
<br><br>
`{guild-static-splash-x[256]}` - `[url | NullImg]`, Статичный splash.
<br><br>
`{guild-dynamic-banner-x[256]}` - `[url | NullImg]`, Анимированный баннер.
<br><br>
`{guild-static-banner-x[256]}` - `[url | NullImg]`, Статичный баннер.
<br><br>
`{guild-dynamic-icon-x[256]}` - `[url | NullImg]`, Анимированная иконка.
<br><br>
`{guild-static-icon-x[256]}` - `[url | NullImg]`, Статичная иконка.
<br><br>
`{guild-application}` - `[✅ | ❌]`, Создана ли эта гильдия с помощью бота Discord?
<br><br>
`{guild-available}` - `[✅ | ❌]`, Смог ли бот получить доступ к этой гильдии.
</details>
<details>
<summary>Member - Участник сервера</summary>

`{member-nickname}` - `[string]`, Имя пользователя в гильдии.
<br><br>
`{member-id}` - `[string]`, Id пользователя в гильдии, (такое же как и обычное Id).
<br><br>
`{member-joined-at}` - `[string]`, Время когда пользователь присоединился к участникам гильдии, в формате строки.
<br><br>
`{member-joined-timestamp}` - `[string]`, Время когда пользователь присоединился к участникам гильдии, в формате Discord.
<br><br>
`{member-boost-at}` - `[string]`, Время когда пользователь присоединился к бустерам гильдии, (дал буст серверу), в формате строки.
<br><br>
`{member-boost-timestamp}` - `[string]`, Время когда пользователь присоединился к бустерам гильдии, (дал буст серверу), в формате Discord.
<br><br>
`{member-communication-disabled-at}` - `[string]`, Время когда пользователь присоединился к аутсайдерам сервера у которых нету доступа к коммуникации на сервере (timeout), в формате строки.
<br><br>
`{member-communication-disabled-timestamp}` - `[string]`, Время когда пользователь присоединился к аутсайдерам сервера у которых нету доступа к коммуникации на сервере (timeout), в формате discord.
<br><br>
`{member-display-color}` - `[string | #7289DA]`, Отображаемый цвет пользователя на этом сервере, если такой иметься.
<br><br>
`{member-display-name}` - `[string]`, Отображаемое имя пользователя в гильдии.
<br><br>
`{member-mention}` - `[string]`, Упоминания пользователя в формате `<@{memberId}>`.
<br><br>
`{member-roles-count}` - `[sint]`, Количество ролей которые есть у пользователя на этой гильдии.
<br><br>
`{member-static-avatar-x[256]}` - `[url | NullImg]`, Статичный аватар который пользователь выбрал для этой гильдии.
<br><br>
`{member-dynamic-avatar-x[256]}` - `[url | NullImg]`, Анимированный аватар который пользователь выбрал для этой гильдии.
<br><br>
`{member-in-voice}` - `[✅ | ❌]`, Находиться ли пользователь на момент проверки в голосовом канале.
<br><br>
`{member-presence}` - `[✅ | ❌]`, Есть ли у пользователя какой-то статус?
<br><br>
`{member-bannable}` - `[✅ | ❌]`, Есть ли у бота возможность заблокировать пользователя.
<br><br>
`{member-kickable}` - `[✅ | ❌]`, Есть ли у бота возможность выкинуть пользователя.
<br><br>
`{member-manageable}` - `[✅ | ❌]`, Есть ли у бота возможность управлять пользователем.
<br><br>
`{member-moderatable}` - `[✅ | ❌]`, Может ли пользователь модерировать других участников гильдии.
<br><br>
`{member-pending}` - `[✅ | ❌]`, Прошел ли пользователь начальное меню при заходе в гильдию, если такое иметься.

</details>
<details>
<summary>Bot - Сам бот</summary>

`{bot-network-status}` - `[string]`, Статус подключения бота к discord API
<br><br>
`{bot-started-at}` - `[string]`, Время когда бот начал работать, или последний раз был reinitialize, в формате строки.
<br><br>
`{bot-started-timestamp}` - `[string]`, Время когда бот начал работать, или последний раз был reinitialize, в формате Discord.
<br><br>
`{bot-music-players}` - `[sint]`, Сколько проигрывателей музыки активно на момент проверки.
<br><br>
`{bot-guilds-configs-count}` - `[int]`, Количество гильдий для который созданная конфигурация.
<br><br>
`{bot-commands-count}` - `[sint]`, Количество команд которые есть в боте.
<br><br>
`{bot-users-count}` - `[int]`, Количество пользователей которые есть у бота, со всех гильдий.
<br><br>
`{bot-emojis-count}` - `[int]`, Количество эмодзи которые есть у бота, со всех гильдий.
<br><br>
`{bot-channels-count}` - `[int]`, Количество каналов которые есть у бота, со всех гильдий.
<br><br>
`{bot-guilds-count}` - `[sint]`, Количество гильдий которые есть у бота.
<br><br>
`{bot-coldowns-count}` - `[int]`, Количество действий\сучностей которые находиться в задержке, например спам командами и т.д.
<br><br>
`{bot-ping}` - `[sint]`, Задержка соединения бота с серверами Discord API.
<br><br>
`{bot-memory-heap}` - `[string]`, Количество оперативной памяти используемой ботом.
<br><br>
`{bot-memory-rrs}` - `[string]`, Количество оперативной памяти зарезервированной процессом бота.
<br><br>
`{bot-memory-free}` - `[string]`, Количество свободной оперативной памяти .

</details>
<details>
<summary>Role - Роль с гильдии</summary>

`{role-everyone-id}` - `[string]`, ID роли everyone, используется для задания прав для всех пользователей в гильдии
<br><br>
`{role-highest-id}` - `[string]`, ID роли которая находиться веще всех в списке ролей сервера
<br><br>
`{role-premium-subscriber-id}` - `[string]`, ID роли которая будит выдана участнику при бусте сервера
<br><br>
`{role-[{roleId}]-users-count}` - `[int]`, Количество участников с определенной ролью например: `{role-[1090928583482036275]-count}` замениться на `3`, потому что участников с ролью ID которой `1090928583482036275` равно `3` на момент выполнения данной функции.
</details>
<details>
<summary>Permissions : Role - Настройки доступа</summary>

Наследует класс Role, имеет все функции **Modifier** - **Role**
<br><br>
`{actioned-user-id}`- `[string]`, ID Пользователя, например если это создания временного голосового канала, это будит равно ID пользователя который пытается создать канал.
</details>