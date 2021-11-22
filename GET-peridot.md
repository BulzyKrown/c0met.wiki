```md
GET imgedit/peridot
```
Genera una imagen del **peridot** admirandote.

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
  --url 'https://c0met.xyz/imgedit/peridot?avatar=%20%20%20%20https%3A%2F%2Fcdn.discordapp.com%2Fattachments%2F844006142824546332%2F912362291335401492%2Ftumblr_3961c7d5765d8a860723cd6efe34d544_65c63425_540.jpg&=' \
  --header 'Token: TU-TOKEN-TEMPORAL'
```
## NPM
```js
const Comet = new (require('c0met'))('TOKEN');
const Discord = require('discord.js');
const client = new Discord.Client();

client.on('message', async (msg) => {

	if (msg.content == 'peridot') {

		let img = await Comet.Peridot(msg.author.displayAvatarURL({ format: 'png' }));
		msg.channel.send(new Discord.MessageAttachment(img, 'comet.png'));

	}

});
```

### Respuesta (200): 
![Nashe](https://cdn.discordapp.com/attachments/844006142824546332/912460149376024596/SwWf3ZWpXzQAAAABJRU5ErkJggg.png)