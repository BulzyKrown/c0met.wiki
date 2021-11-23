```md
GET imgedit/spin
```
Genera una animación de imagen giratoria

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
  --url 'https://c0met.xyz/imgedit/spin?avatar=https://cdn.discordapp.com/avatars/401946440332476426/a_12f282fc05d08ed65dd01001731fa9f8.gif?size=4096' \
  --header 'Token: TU-TOKEN-TEMPORAL'
```
## NPM
```js
const Comet = new (require('c0met'))('TOKEN');
const Discord = require('discord.js');
const client = new Discord.Client();

client.on('message', async (msg) => {

	if (msg.content == 'spin') {

		let img = await Comet.Spin(msg.author.displayAvatarURL({ format: 'png' }));
		msg.channel.send(new Discord.MessageAttachment(img, 'comet.gif'));

	}

});
```

### Respuesta (200): 
![Nashe](https://cdn.discordapp.com/attachments/844006142824546332/912530505356935178/ae58fac5-8699-4682-bd04-df799ae823e8.gif)