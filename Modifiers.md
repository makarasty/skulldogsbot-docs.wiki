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
`{guild-afk-channel}` - `[string]`,
<br><br>
`{guild-application}` - `[✅ | ❌]`,
<br><br>
`{guild-approximate-members-count}` - `[int]`,
<br><br>
`{guild-approximate-presences-count}` - `[int]`,
<br><br>
`{guild-available}` - `[✅ | ❌]`,
<br><br>
`{guild-bans-count}` - `[int]`,
<br><br>
`{guild-channel-count}` - `[int]`,
<br><br>
`{guild-threads-count}` - `[int]`,
<br><br>
`{guild-commands-count}` - `[int]`,
<br><br>
`{guild-emojis-count}` - `[sint]`,
<br><br>
`{guild-roles-count}` - `[sint]`,
<br><br>
`{guild-stickers-count}` - `[sint]`,
<br><br>
`{guild-created-at}` - `[string]`,
<br><br>
`{guild-created-timestamp}` - `[string]`,
<br><br>
`{guild-description}` - `[string]`,
<br><br>
`{guild-invites-count}` - `[int]`,
<br><br>
`{guild-member-count}` - `[int]`,
<br><br>
`{guild-users-count}` - `[int]`,
<br><br>
`{guild-bots-count}` - `[int]`,
<br><br>
`{guild-premium-subscription-count}` - `[sint]`,
<br><br>
`{guild-vanity-URL-uses}` - `[int]`,
<br><br>
`{guild-users-presence-offline}` - `[int]`,
<br><br>
`{guild-users-presence-online}` - `[int]`,
<br><br>
`{guild-users-presence-idle}` - `[int]`,
<br><br>
`{guild-users-presence-dnd}` - `[int]`,
<br><br>
`{guild-bots-presence-offline}` - `[int]`,
<br><br>
`{guild-bots-presence-online}` - `[int]`,
<br><br>
`{guild-bots-presence-idle}` - `[int]`,
<br><br>
`{guild-bots-presence-dnd}` - `[int]`,
<br><br>
`{guild-mention}` - `[string]`,
<br><br>
`{guild-id}` - `[string]`,
<br><br>
`{guild-banner-[shield]}` - `[url | NullImg]`,
<br><br>
`guild-dynamic-splash-x[256]` - `[url | NullImg]`,
<br><br>
`guild-static-splash-x[256]` - `[url | NullImg]`,
<br><br>
`guild-dynamic-banner-x[256]` - `[url | NullImg]`,
<br><br>
`guild-static-banner-x[256]` - `[url | NullImg]`,
<br><br>
`guild-dynamic-icon-x[256]` - `[url | NullImg]`,
<br><br>
`guild-static-icon-x[256]` - `[url | NullImg]`,

</details>
