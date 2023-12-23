<details>
<summary>User</summary>

### Возможное качество изображений:
`16`, `32`, `64`, `128`, `256`, `512`, `1024`, `2048`, `4096` - То что идет после `x`, Обычно советуется использовать `256`.
<br><br><br>
`{user-accent-color}` - `[string | #7289DA]`, Возвращает шестнадцатеричное значение цвета акцента для пользователя Discord, если таковой имеется. Цвет акцента — это цвет, который пользователи могут установить в качестве визуального акцента своего профиля в Discord.
<br><br>
`{user-bot}` - `[✅ | ❌]`, Является ли пользователь ботом.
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
`{user-dm-channel}` - `[✅ | ❌]`, Открытье ли у пользователя личные сообщения с ботом.
<br><br>
`{user-id}` - `[string]`, Id пользователя.
<br><br>
`{user-system}` -  `[✅ | ❌]`, Является ли пользователь системным пользователем Discord.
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
</details>
<details>
<summary>Guild</summary>

### Возможное качество изображений:
`16`, `32`, `64`, `128`, `256`, `512`, `1024`, `2048`, `4096` - То что идет после `x`, Обычно советуется использовать `256`.
### Все доступные типы guild banner:
[shield](https://discord.com/api/guilds/81384788765712384/widget.png?style=shield), 
[banner1](https://discord.com/api/guilds/81384788765712384/widget.png?style=banner1), 
[banner2](https://discord.com/api/guilds/81384788765712384/widget.png?style=banner2), 
[banner3](https://discord.com/api/guilds/81384788765712384/widget.png?style=banner3), 
[banner4](https://discord.com/api/guilds/81384788765712384/widget.png?style=banner4)
<br><br><br>
`{guild-afk-channel}` - `[string]`, Возвращает `<@{channelId}>` что является упоминаниям канала в который будит перекинут пользователь после неактивности в голосовом канале 
<br><br>
`{guild-application}` - `[✅ | ❌]`, Создана ли эта гильдия с помощью бота Discord?
<br><br>
`{guild-approximate-members-count}` - `[int]`, Примерное количество участников сервера, полезно для того чтоб понять какого размера эта гильдия
<br><br>
`{guild-approximate-presences-count}` - `[int]`, Примерное количество участников сервера в сети, полезно для того чтоб понять какого размера эта гильдия
<br><br>
`{guild-available}` - `[✅ | ❌]`, Смог ли бот получить доступ к этой гильдии
<br><br>
`{guild-bans-count}` - `[int]`, Количество всех банов
<br><br>
`{guild-channel-count}` - `[int]`, Количество всех каналов 
<br><br>
`{guild-threads-count}` - `[int]`, Количество всех веток
<br><br>
`{guild-commands-count}` - `[int]`, Количество всех команд 
<br><br>
`{guild-emojis-count}` - `[sint]`, Количество всех эмодзи
<br><br>
`{guild-roles-count}` - `[sint]`, Количество всех ролей
<br><br>
`{guild-stickers-count}` - `[sint]`, Количество всех стикеров
<br><br>
`{guild-created-at}` - `[string]`, Дата создания гильдии.
<br><br>
`{guild-created-timestamp}` - `[string]`, Дата создания гильдии в формате Discord.
<br><br>
`{guild-description}` - `[string]`, Описания гильдии
<br><br>
`{guild-invites-count}` - `[int]`, Количество созданных приглашений 
<br><br>
`{guild-member-count}` - `[int]`, Точное количество участников сервера на данный момент
<br><br>
`{guild-users-count}` - `[int]`, Точное количество пользователей на сервере на данный момент
<br><br>
`{guild-bots-count}` - `[int]`, Точное количество ботов на сервере на данный момент
<br><br>
`{guild-premium-subscription-count}` - `[sint]`, Сколько усилений на данный момент есть у гильдии
<br><br>
`{guild-vanity-URL-uses}` - `[int]`, Столько раз было использовано уникальное приглашения (если есть)
<br><br>
`{guild-users-presence-offline}` - `[int]`, Количество пользователей статус которых - Оффлайн
<br><br>
`{guild-users-presence-online}` - `[int]`, Количество пользователей статус которых - Онлайн
<br><br>
`{guild-users-presence-idle}` - `[int]`, Количество пользователей статус которых - Не активнен
<br><br>
`{guild-users-presence-dnd}` - `[int]`, Количество пользователей статус которых - Не беспокоить
<br><br>
`{guild-bots-presence-offline}` - `[int]`, Количество ботов статус которых - Оффлайн
<br><br>
`{guild-bots-presence-online}` - `[int]`, Количество ботов статус которых - Онлайн
<br><br>
`{guild-bots-presence-idle}` - `[int]`, Количество ботов статус которых - Не активен
<br><br>
`{guild-bots-presence-dnd}` - `[int]`, Количество ботов статус которых - Не беспокоить 
<br><br>
`{guild-id}` - `[string]`, Id гильдии
<br><br>
`{guild-banner-[shield]}` - `[url | NullImg]`, Баннер, в котором находиться бытования информация о гильдии, в зависимости от типа
<br><br>
`{guild-dynamic-splash-x[256]}` - `[url | NullImg]`, Анимированный splash
<br><br>
`{guild-static-splash-x[256]}` - `[url | NullImg]`, Статичный splash
<br><br>
`{guild-dynamic-banner-x[256]}` - `[url | NullImg]`, Анимированный баннер
<br><br>
`{guild-static-banner-x[256]}` - `[url | NullImg]`, Статичный баннер
<br><br>
`{guild-dynamic-icon-x[256]}` - `[url | NullImg]`, Анимированная иконка
<br><br>
`{guild-static-icon-x[256]}` - `[url | NullImg]`, Статичная иконка
</details>
<details>
<summary>Member</summary>

### Возможное качество изображений:
`16`, `32`, `64`, `128`, `256`, `512`, `1024`, `2048`, `4096` - То что идет после `x`, Обычно советуется использовать `256`.
<br><br><br>
`{member-bannable}` - `[✅ | ❌]`,
<br><br>
`{member-kickable}` - `[✅ | ❌]`,
<br><br>
`{member-manageable}` - `[✅ | ❌]`,
<br><br>
{member-moderatable}` - `[✅ | ❌]`,
<br><br>
`{member-pending}` - `[✅ | ❌]`,
<br><br>
`{member-nickname}` - `[string]`,
<br><br>
`{member-id}` - `[string]`,
<br><br>
`{member-joined-at}` - `[string]`,
<br><br>
`{member-joined-timestamp}` - `[string]`,
<br><br>
`{member-boost-at}` - `[string]`,
<br><br>
`{member-boost-timestamp}` - `[string]`,
<br><br>
`{member-communication-disabled-at}` - `[string]`,
<br><br>
`{member-communication-disabled-timestamp}` - `[string]`,
<br><br>
`{member-display-color}` - `[string]`,
<br><br>
`{member-display-name}` - `[string]`,
<br><br>
`{member-mention}` - `[string]`,
<br><br>
`{member-presence}` - `[string]`,
<br><br>
`{member-roles-count}` - `[sint]`,
<br><br>
`{member-in-voice}` - `[✅ | ❌]`,
<br><br>
`{member-static-avatar-x[256]}` - `[url | NullImg]`,
<br><br>
`{member-dynamic-avatar-x[256]}` - `[url | NullImg]`,
</details>
<details>
<summary>Bot</summary>
`{bot-network-status}` - `[string]`,
<br><br>
`{bot-started-at}` - `[string]`,
<br><br>
`{bot-started-timestamp}` - `[string]`,
<br><br>
`{bot-music-players}` - `[sint]`,
<br><br>
`{bot-guilds-configs-count}` - `[int]`,
<br><br>
`{bot-commands-count}` - `[sint]`,
<br><br>
`{bot-users-count}` - `[int]`,
<br><br>
`{bot-emojis-count}` - `[int]`,
<br><br>
`{bot-channels-count}` - `[int]`,
<br><br>
`{bot-guilds-count}` - `[sint]`,
<br><br>
`{bot-coldowns-count}` - `[int]`,
<br><br>
`{bot-ping}` - `[sint]`,
<br><br>
`{bot-memory-heap}` - `[string]`, Количество оперативной памяти используемой ботом
<br><br>
`{bot-memory-rrs}` - `[string]`, Количество оперативной памяти зарезервированной процессом бота
<br><br>
`{bot-memory-free}` - `[string]`, Количество свободной оперативной памяти 

</details>
<details>
<summary>Role</summary>

`{role-everyone-id}` - `[string]`, ID роли everyone, используется для задания прав для всех пользователей в гильдии
<br><br>
`{role-highest-id}` - `[string]`, ID роли которая находиться веще всех в списке ролей сервера
<br><br>
`{role-premium-subscriber-id}` - `[string]`, ID роли которая будит выдана участнику при бусте сервера
<br><br>
`{role-[{roleId}]-count}` - `[int]`, Количество участников с определенной ролью например: `{role-[1090928583482036275]-count}` замениться на `3`, потому что участников с ролью ID которой `1090928583482036275` равно `3` на момент переинициализации данной функции.
</details>
<details>
<summary>Permissions : Role</summary>

</details>