```md
GET imgedit/rip
```
Genera una imagen de una tumba con el mensaje que quieras.

# Parametros

|Query / Header|Nombre|Tipo|Requerido|
|--|--|--|--|
|Header|Token|String|✅|
|Query|avatar|String|✅|
|Query|name|String|❌|
|Query|year|String|❌|


# Respuesta
- 🟢**200**: OK, Retorna Buffer de la imagen.
- 🔴**400**: Retorna error con respecto al input.

# Ejemplo

## Petición directa
```md
curl --request GET \
  --url 'https://c0met.xyz/imgedit/rip?avatar=https://cdn.discordapp.com/attachments/862319744987037736/917634980019052614/c4249b3c5acf3f537b025bb0359a8731.png&name=hyuu&year=2019-2021' \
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