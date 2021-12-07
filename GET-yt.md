```md
GET information/yt
```
Obten información de un video de YouTube.

# Parametros

|Query / Header|Nombre|Tipo|Requerido|
|--|--|--|--|
|Header|Token|String|✅|
|Query|id|String|✅|

# Respuesta
- 🟢**200**: OK, Retorna Buffer de la imagen.
- 🔴**400**: Retorna error con respecto al input.

# Ejemplo

## Petición directa
```md
curl --request GET \
  --url 'https://c0met.xyz/information/yt?id=https%3A%2F%2Fyoutu.be%2FBi5As6703Jk' \
  --header 'Token: TU-TOKEN-TEMPORAL'
```
## NPM
```js
const Comet = new (require('c0met'))('TOKEN');
const Discord = require('discord.js');
const client = new Discord.Client();

client.on('message', async (msg) => {

	if (msg.content == 'yt') {

		let inf = await Comet.YT('https://youtu.be/Bi5As6703Jk');
		msg.channel.send(inf);

	}

});
```

### Respuesta (200): 
```js
{
  "code": 200,
  "title": "KAZUHA【和葉】~ ☯Japanese Trap & Bass Type Beat ☯ Trapanese  Hip Hop Mix ~",
  "descrition": "KAZUHA【和葉】~ ☯Japanese Trap & Bass Type Beat ☯ Trapanese  Hip Hop Mix ~ \nhttps://youtu.be/Bi5As6703Jk\n\n ------------------------------------------------------------\n✔️ Artist : Update..\n✔️ Link Videos :https://steamcommunity.com/sharedfiles/filedetails/?id=2571196150\n------------------------------------------------------------\n👉 Follow One Star:\n➤Youtube: https://bit.ly/3dERFxy\n➤Facebook: https://bit.ly/39QP96d\n\nTrack list\n00:00 - 03:07 [FREE] Naruto Type Beat - \"Tsunade\"\n03:07 - 06:25 [FREE] 21 Savage Type Beat - \"Knifed\"\n06:25 - 09:55 [FREE] Asian Type Beat - \"Nani\"\n09:55 - 13:43 [FREE] Japanese Trap Beat - \"Banzai!\"\n13:43 - 16:29 [FREE] Naruto Sad Piano Type Beat - \"Hinata\"\n16:29 - 18:59 [FREE] Naruto Dark Type Beat - \"Edo Tensei\"\n18:59 - 22:40 [FREE] Naruto Type Beat - \"Ninja\"\n22:40 - 26:13 [FREE] The Witcher Type Beat - \"GERALT\" - Ethnic | Folk | Slavic Trap Instrumental\n26:13 - 29:30 [FREE] Japanese Type Beat - \"Goro\" - Yakuza Trap Type Instrumental\n29:30 - 32:38 [FREE] Naruto 90s OldSchool Boom Bap Type Beat - \"Asuma\"\n32:38 - 34:50 [FREE] Boruto Type Beat - \"Mitsuki\"\n34:50 - 37:24 [FREE] The Witcher Type Beat - \"Tavern\" - Ethnic | Folk Instrumental\n37:24 - 40:16 [FREE] Club Banger Type Beat - \"Sexy Jutsu\"\n40:16 - 44:22 [FREE] Scarlxrd x XXXTENTACION Type Beat - \"Scxrn\"\n44:22 - 48:54 [FREE] Japenese Type Beat - \"Jishin\"\n48:54 - 52:14 [FREE] Emotional Piano Type Beat - \"Kushina\" - Naruto Trap Instrumental\n52:14 - 55:10 [FREE] Japenese Type Beat - \"Shogun\"\n55:10 - 58:52 [FREE] Japenese Type Beat - \"Sekiro\"\n58:52 - 01:01:37 Free Naruto Type Beat - \"Arigatō Gozaimasu\" [100k Subs Special!]\n01:01:37 - 01:06:20 [FREE] Naruto Type Beat - \"Gaara\"\n\n\n------------------------------------------------------------------------------------------------------------\n\nCollection of the best songs by vote\nBUSUJIMA【毒島】☯ ~ Trap & Bass Japanese Type Beat ☯ Lofi HipHop Mix\nhttps://www.youtube.com/watch?v=4QESsBl_2JY&t=74s\nMIKASA☯~ Trap & Bass Japanese Type Beat ☯ Lofi HipHop Mix~\nhttps://www.youtube.com/watch?v=rfk6w4jP_wU&t=856s\nUZUMAKI【 うずまき】 ☯ ~ Trap & Bass Japanese Type Beat ☯ Lofi HipHop Mix by Gravy Beats & SENZO\nhttps://www.youtube.com/watch?v=Havox-gz4GQ&t=4s\nACKERMAN ☯ ~Trap & Bass Japanese Type Beat ☯ Lofi HipHop Mix ~ \nhttps://youtu.be/e-0WQVX_JyQ\nHANABI 【 花火】 ☯ ~ Trap & Bass Japanese Type Beat ☯ Lofi HipHop Mix ~\nhttps://www.youtube.com/watch?v=kDGYEqrHv00&t=634s\nSUKUNA 【スクナ 】☯  ~ Trap & Bass Japanese Type Beat ☯ Lofi HipHop Mix\nhttps://youtu.be/dAQsrRr6hW8\nKATANA ONI【刀鬼】~ ☯Japanese Trap & Bass Type Beat ☯ Trapanese Hip Hop Mix\nhttps://www.youtube.com/watch?v=DuPaYZiGOEw&t=188s\n\n© Follow GravyBeats: \n🙏 Become a Patron → https://www.patreon.com/GravyBeats​\n➤ Exclusive Patreon Beats\n➤ Discounts on Beat Store\n➤ Access to [FREE] Beats\n\n👉 Follow me on:\n✔ Youtube → https://www.youtube.com/channel/UCaaC...​\n✔ Beat Stars → https://www.beatstars.com/gravybeats/...​\n✔ Patreon → https://www.patreon.com/GravyBeats​\n✔ Soundcloud → https://soundcloud.com/gravybeats​\n✔ Facebook → https://www.facebook.com/GravyBeats/​\n✔ Twitter → https://twitter.com/GravyRapBeats​\n✔ Instagram → https://www.instagram.com/gravybeats/​\n✔ Spotify → https://artists.spotify.com/c/artist/...​\n\n© Follow Shuno \n➤Youtube:https://bit.ly/3vawPNV\n➤Instagram : @shuno1\n➤Facebook : facebook.com/shuno121\n\n© Follow Soulker\n➤ Second Channel (Chill Beats) : https://www.youtube.com/channel/UC0l0...​\n➤  Drum-kits/Loop-kits : https://www.beatstars.com/soulker/sou...​\n➤  Instagram: @soulker_\n➤   Beatstore : http://www.soulkerbeats.com/\n\n© Follow SENZO\n✔ spotify  →https://open.spotify.com/artist/53S6AU9AAWc63yMMg2jnfN\n✔ Youtube → https://www.youtube.com/channel/UCtwl6iasvN8dA-5fHL-h_kA\n✔ soundcloud → https://soundcloud.com/user-351501667\n✔ instagram  https://www.instagram.com/senzo_beats/\n▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬▬\n♦ All rights belong to their respective owners. If any owner of track/background used in this mix is unhappy,please do not report us,take your time to contact us via mail \n✉ ♦ onestar@rubymedia.studio ♦ ✉\nWe will provide you proper credits or remove the video if you demand.\n\n◢Please Share this Mix on Social sites (Facebook, Google +, Twitter etc.) to more person could listen it!\n#trapanese ​#lofi​ #relax​ #music​ #onestar​ #japanese",
  "views": "199370",
  "duration": {
    "days": 0,
    "hours": 1,
    "minutes": 5,
    "seconds": 29,
    "milliseconds": 0,
    "microseconds": 0,
    "nanoseconds": 0
  },
  "author": "One Star"
}
```