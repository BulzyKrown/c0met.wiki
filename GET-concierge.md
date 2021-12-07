```md
GET imgedit/concierge
```
A partir de dos imágenes, genere un de tipo conserjería.

# Parametros

|Query / Header|Nombre|Tipo|Requerido|
|--|--|--|--|
|Header|Token|String|✅|
|Query|avatar1|String|✅|
|Query|avatar2|String|✅|

# Respuesta
- 🟢**200**: OK, Retorna Buffer de la imagen.
- 🔴**400**: Retorna error con respecto al input.

# Ejemplo

## Petición directa
```md
curl --request GET \
  --url 'https://c0met.xyz/imgedit/concierge?avatar1=https://cdn.discordapp.com/attachments/862319744987037736/917634980019052614/c4249b3c5acf3f537b025bb0359a8731.png?size=4096&avatar2=https://cdn.discordapp.com/attachments/844006142824546332/912362291335401492/tumblr_3961c7d5765d8a860723cd6efe34d544_65c63425_540.jpg' \
  --header 'Token: TU-TOKEN-TEMPORAL'
```
## NPM
```js
const Comet = new (require('c0met'))('TOKEN');
const Discord = require('discord.js');
const client = new Discord.Client();

client.on('message', async (msg) => {

	if (msg.content == 'concierge') {

		let img = await Comet.Concierge(msg.author.displayAvatarURL({ format: 'png' }), 
		'https://cdn.discordapp.com/attachments/844006142824546332/912362291335401492/tumblr_3961c7d5765d8a860723cd6efe34d544_65c63425_540.jpg');
		msg.channel.send(new Discord.MessageAttachment(img, 'comet.png'));

	}

});
```

### Respuesta (200): 
![Nashe](https://cdn.discordapp.com/attachments/844006142824546332/912367784514691112/53d0abba-7392-4727-94b9-677335cb01d2.png)