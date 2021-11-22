```md
GET imgedit/rip
```
Genera una imagen de una tumba con el mensaje que quieras.

# Parametros

|Query / Header|Nombre|Tipo|Requerido|
|--|--|--|--|
|Header|Token|String|true|
|Query|avatar|String|true|
|Query|name|String|false|
|Query|year|String|false|

# Respuesta
- 🟢**200**: OK, Retorna Buffer de la imagen.
- 🔴**400**: Retorna error con respecto al input.

# Ejemplo

## Petición directa
```md
curl --request GET \
  --url 'https://c0met.xyz/imgedit/rip?avatar=https%3A%2F%2Fcdn.discordapp.com%2Favatars%2F398321973404368927%2Fa_42c43332dfe8f84adea17581695476d0.gif%3Fsize%3D4096&name=hyuu&year=2019-2021' \
  --header 'Token: TU-TOKEN-TEMPORAL'
```
## NPM
```js
const Comet = new (require("c0met"))("TOKEN");
const Discord = require("discord.js");
const client = new Discord.Client();

client.on("message", async msg => {
  
  if (msg.content == "rip") {
    let img = await Comet.Rip(
      msg.author.displayAvatarURL({ format: 'png', size: 1024 }),
      msg.member.displayName,
			'2021-2021'
    );
    msg.channel.send(new Discord.MessageAttachment(img, "comet.png"));
  }
  
});
```

### Respuesta (200): 
![Nashe](https://cdn.discordapp.com/attachments/844006142824546332/912462915930558524/A0NqjCYhAtpTAAAAAElFTkSuQmCC.png)