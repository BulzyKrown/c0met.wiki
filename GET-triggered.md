```md
GET imgedit/triggered
```
Genera una imagen con efecto Triggered

# Parametros

|Query / Header|Nombre|Tipo|Requerido|
|--|--|--|--|
|Header|Token|String|✅|
|Query|avatar|String|✅|

# Respuesta
- 🟢**200**: OK, Retorna Buffer de la imagen.
- 🔴**400**: Retorna error con respecto al input.

# Ejemplo

## Petición directa
```md
curl --request GET \
  --url 'https://c0met.xyz/imgedit/triggered?avatar=https://cdn.discordapp.com/avatars/401946440332476426/a_12f282fc05d08ed65dd01001731fa9f8.gif?size=4096' \
  --header 'Token: TU-TOKEN-TEMPORAL'
```
## NPM
```js
const Comet = new (require('c0met'))('TOKEN');
const Discord = require('discord.js');
const client = new Discord.Client();

client.on('message', async (msg) => {

	if (msg.content == 'triggered') {

		let img = await Comet.Triggered(msg.author.displayAvatarURL({ format: 'png' }));
		// A diferencia de los otros comandos, este devuelve un OUTPUT de tipo gif.
		msg.channel.send(new Discord.MessageAttachment(img, 'comet.gif'));

	}

});
```

### Respuesta (200): 
![Nashe](https://cdn.discordapp.com/attachments/844006142824546332/912529300358561863/271f6b30-2a87-41c5-a3e3-147edc6babb7.gif)