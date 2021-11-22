```md
GET imgedit/delet
```
Genera una imagen eliminando la foto que añadas como **imput**.

# Parametros

|Query / Header|Nombre|Tipo|Requerido|
|--|--|--|--|
|Header|Token|String|true|
|Query|avatar|String|true|

# Respuesta
- 🟢**200**: OK, Retorna Buffer de la imagen.
- 🔴**400**: Retorna error con respecto al input.

# Ejemplo

## Petición directa
```md
curl --request GET \
  --url 'https://c0met.xyz/imgedit/delet?avatar=https://cdn.discordapp.com/avatars/401946440332476426/a_12f282fc05d08ed65dd01001731fa9f8.gif?size=4096' \
  --header 'Token: TU-TOKEN-TEMPORAL'
```
## NPM
```js
const Comet = new (require('c0met'))('TOKEN');
const Discord = require('discord.js');
const client = new Discord.Client();

client.on('message', async (msg) => {

	if (msg.content == 'delet') {

		let img = await Comet.Delet(msg.author.displayAvatarURL({ format: 'png' }));
		msg.channel.send(new Discord.MessageAttachment(img, 'comet.png'));

	}

});
```

### Respuesta (200): 
![Nashe](https://cdn.discordapp.com/attachments/844006142824546332/912392146756202558/1IAwGg8FgMBgMBsPIGIXdYDAYDAaDwWAYxfwvNIkJK7rOJdAAAAAASUVORK5CYII.png)