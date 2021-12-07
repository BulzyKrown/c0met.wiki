```md
GET information/lyrics
```
Obten la letra de una canción

# Parametros

|Query / Header|Nombre|Tipo|Requerido|
|--|--|--|--|
|Header|Token|String|✅|
|Query|lyric|String|✅|

# Respuesta
- 🟢**200**: OK, Retorna Buffer de la imagen.
- 🔴**400**: Retorna error con respecto al input.

# Ejemplo

## Petición directa
```md
curl --request GET \
  --url 'https://c0met.xyz/information/lyrics?lyric=bad%20habits' \
  --header 'Token: TU-TOKEN-TEMPORAL'
```
## NPM
```js
const Comet = new (require('c0met'))('TOKEN');
const Discord = require('discord.js');
const client = new Discord.Client();

client.on('message', async (msg) => {

	if (msg.content == 'lyric') {

		let img = await Comet.Lyrics('bad habits');
		msg.channel.send(new Discord.MessageAttachment(img, 'comet.gif'));

	}

});
```

### Respuesta (200): 
```js
{
  "name": "Bad Habits",
  "author": "Ed Sheeran",
  "image": "https://s.mxmcdn.net/images-storage/albums2/1/4/1/4/1/8/57814141_350_350.jpg",
  "lyric": "Every time you come around, you know I can′t say no\nEvery time the sun goes down, I let you take control\nI can feel the paradise before my world implodes\nAnd tonight had something wonderful\n\nMy bad habits lead to late nights, endin' alone\nConversations with a stranger I barely know\nSwearin′ this will be the last, but it probably won't\nI got nothin' left to lose, or use, or do\n\nMy bad habits lead to wide eyes stare into space\nAnd I know I′ll lose control of the things that I say\nYeah, I was lookin′ for a way out, now I can't escape\nNothin′ happens after two, it's true, it′s true\nMy bad habits lead to you\n\nOoh-ooh, ooh-ooh\nMy bad habits lead to you\nOoh-ooh, ooh-ooh\nMy bad habits lead to you\n\nEvery pure intention ends when the good times start\nFallin' over everything to reach the first time′s spark\nIt started under neon lights and then it all got dark\nI only know how to go too far\n\nMy bad habits lead to late nights, endin' alone\nConversations with a stranger I barely know\nSwearin' this will be the last, but it probably won′t\nI got nothin′ left to lose, or use, or do\n\nMy bad habits lead to wide eyes stare into space\nAnd I know I'll lose control of the things that I say\nYeah, I was lookin′ for a way out, now I can't escape\nNothin′ happens after two, it's true, it′s true\nMy bad habits lead to you\n\nOoh-ooh, ooh-ooh\nMy bad habits lead to you\nOoh-ooh, ooh-ooh\n\nWe took the long way 'round\nBurned 'til the fun ran out, now\n\nMy bad habits lead to late nights, endin′ alone\nConversations with a stranger I barely know\nSwearin′ this will be the last, but it probably won't\nI got nothin′ left to lose, or use, or do\n\nMy bad habits lead to wide eyes stare into space\nAnd I know I'll lose control of the things that I say\nYeah, I was lookin′ for a way out, now I can't escape\nNothin′ happens after two, it's true, it's true\nMy bad habits lead to you\n\nOoh-ooh, ooh-ooh\nMy bad habits lead to you\nOoh-ooh, ooh-ooh\nMy bad habits lead to you",
  "code": 200
}
```