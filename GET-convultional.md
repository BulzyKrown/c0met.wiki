```md
GET imgedit/convultional
```

# Parametros

|Query / Header|Nombre|Tipo|Requerido|
|--|--|--|--|
|Header|Token|String|✅|
|Query|avatar|String|✅|
|Query|filter|String|✅|

# Respuesta
- 🟢**200**: OK, Retorna Buffer de la imagen.
- 🔴**400**: Retorna error con respecto al input.

# Ejemplo

Documentate para más detalles: [Aquí](https://docs.gimp.org/2.8/en/plug-in-convmatrix.html)

## Petición directa
```md
curl --request GET \
  --url 'https://c0met.xyz/imgedit/convolutional?avatar=https%3A%2F%2Fcdn.discordapp.com%2Favatars%2F461071138127347713%2F644d79a4211da2e1cd6fe465f56f8c04.png%3Fsize%3D4096&filter=0%2C1%2C0%2C1%2C-4%2C1%2C0%2C1%2C0' \
  --header 'Token: TU-TOKEN-TEMPORAL'
```
## NPM
```js
const Comet = new (require('c0met'))('TOKEN');
const Discord = require('discord.js');
const client = new Discord.Client();

client.on('message', async (msg) => {

	if (msg.content == 'convultional') {

		let img = await Comet.Convultional(msg.author.displayAvatarURL({ format: 'png' }), '0,1,0,1,-4,1,0,1,0');
		msg.channel.send(new Discord.MessageAttachment(img, 'comet.png'));

	}

});
```

### Respuesta (200): 
![Nashe](https://cdn.discordapp.com/attachments/800530430301306882/917022934424494101/AxalziU3mLJoAAAAAElFTkSuQmCC.png)

<details>

- Original

![Original](https://cdn.discordapp.com/attachments/800530430301306882/916899308698222652/Z.png)

</details>