s# Changelog View

---

## Safi 4.2 Updates

**4.2.2**
- Last.fm is gone. Everything runs on **ListenBrainz** and **Libre.fm**. Saved Last.fm names stay in the data file but are no longer read.
- Everything named `listen`, `lastfm`, `lf` or `lb` is now **`nowfm`**. The shortcuts `,fm cc`, `,fm color` and the rest still work. `,nowfm` on its own shows now playing. The help module is now **NowFM**.
- `,wk` and the guess games are back (`guesslyric`, `guessartist`, `guessalbum`, `guesshigher`, `guessodd`, `guesstop`, `songquiz`, `iceberg`). Play counts come from each person's all-time top 1000.
- Fixed the Last.fm icon that kept coming back. Two files set it again at every start.
- `/ta`, `/tt` and `/tb` use the new data.

**4.2.1**
- **Two scrobblers! ** `,lbz login` / `,lbz logout` (ListenBrainz) and `,lbfm login` / `,lbfm logout` (Libre.fm). Also `/fm login` and `/fm logout`.
- `,fm` uses both. If one fails or comes back empty, the other takes over and `,fm` stays on it.
- `,lfm` shows Libre.fm only. `,zfm` shows ListenBrainz only. Neither falls back.
- `,disable lfm|zfm` and `,enable lfm|zfm` switch a service off or on, and if one is disabled the other one takes over.
- **`/fm style`:** a button panel (Embed Type, Description, Thumbnail, Button, Author, Edit All, Preview, Save, Reset). `{none}` removes the thumbnail.
- Saved styles: `,save fm style \`Name\``, `,delete style \`Name\``, `,style default`, `,style \`Name\``, `,style list`. A name with spaces needs backticks.
- `/nowplaying service: embed_type:` (embed type can be a saved style name).
- Variables for styles (on description): `{song.track}` `{song.link}` `{artist}` `{artist.link}` `{album}` `{scrooble}` `{playcount}` `{artist.profile}` `{lower{..}}` `{huge{..}}`, buttons `{button{apple.music}}` `{button{spotify}}` `{default}`, author `{author.pic}` `{user}` `{account}` `{name: joe}`.
- `,customise` fixed (the sub-commands were never matched). It now opens a panel with **Edit Success / Error / Warn** colour buttons (hex).
- The wrong-usage card (for example `,k`) has left, right, search and trash buttons.
- New emojis and colours everywhere: warn `#F9CB5B`, correct `#8CF455`, x `#FF4A4A`. Pagers and voicelab buttons use them. The DM emoji is used on login.

**4.2.0**
- Last update slashes bugs are just fixed.
- we lowk didn't fix all cus it was hard
---

## 4.1: the big slash update

**4.1.10**
- **Fun Pack** is off by default. All Fun commands are locked until `/safi setup fun enable`.
- `/safi setup fun | filter | voicelab` (enable or disable).
- `/uwufy add | remove | protect`.
- `/autorole humans` and `/autorole bots`.
- `/define`, `/bc` (bot and human count).
- `/changelog view | channel | new | edit | delete`. `new`, `edit` and `delete` are for the bot team in the support server, and `new` posts to every server's changelog channel.
- **AFK:** `/afk set | mention | remove`. `,afk <reason>` still works. Safi says "I have removed your afk status".
- **Catcher (honeypot):** `/catcher setup | off | status`. Bots are banned and members are softbanned. It has a live count and `{counts}` `{server}` variables.
- **Birthdays:** `/birthday config | list | set | view | channel | role | message | visibility`. The list has pages and search, and there is a birthday role.
- **Channels:** `/channel copyperms | firstmessage | hide | show | info | moveall`.
- **Role dropdowns:** `/dropdown role add | remove | choices | panel`.
- **Prank:** `/fake kick | ban` (goodbye message plus a timeout, 3 minutes by default).
- **Fake permissions:** `/fakepermissions` (add, remove, clear, list, check, compare, copy, permissions, reset, sync, test, whohas, user add/remove/clear/list). Roles or members can use Safi's moderation commands without the real permission.
- `{none}` removes the picture in level, vanity, welcome and goodbye.
- `author_name` and `author_img` for embeds and scripts.
- **User-app commands:** `/quote`, `/tz`, `/findmusic`, `/userinfo` (work in DMs too).
- Slash groups merged to stay under Discord's 100-command limit: `/autoresponder`, `/messagetrigger`, `/suggest`, `/sticky`, `/starboard`, `/confess`, `/reminder`, `/vanity`, `/safety`.

---

## 3.9: Setups, help and customising

**3.9.030**
- `,customise name | pfp | banner | bio | success | error | warn | reset`.
- `,welcome` and `,goodbye` groups: channel add/list/remove, message set/preview/remove, test, variables, and welcome DM enable/disable/status.
- Status colours use each server's own success, warning and error colours.

**3.9.024: Chess Update**
- Chess: `,nf3` works again (lowercase piece letters are accepted).

**3.9.022 / 3.9.023**
- `,namestyle` fixes: Official Discord name style sender works now. Tho some font, style wouldn't work, we still fixing it. 
- `,namestyle debug` is also a thing btw

**3.9.020 / 3.9.021**
- **Setups & prefix update** `,setup`, `,fun pack setup`, `,filter setup`, `,voicelab setup` (enable or disable).
- Welcome DM when Safi is added to a server.
- `,help` is now a module menu (dropdown, ◀ ▶, search). `,h` still shows the old help.
- `,namestyle`: Safi's own name style per server (font, colour, effect).
- `@safi afk sleeping`: mentioning Safi works as the prefix.
- Wrong-usage card, like other big bots.
- Three-word command names work.

---

## 3.8: ListenBrainz era cus lastfm is pro now to get api

- **ListenBrainz replaces Last.fm.** Private login by DM.
- New fm looks (Component, Text, Rich Embed) and fm settings.
- Album covers from **Deezer** (not sponsored).
- Chess accepts plain moves.
- `,tz` box and time zone fixes.
- New pager symbolsss

---

## 3.7: last.fm customising and games

- **3.7:** `,weather <city>`, `,translate <language> <text>`. fm customisation panel (`,fm settings`, `/settings`).
- **3.7.002:** `,chess @user` with Move buttons or `,chess e2e4`.
- **3.7.003:** custom now-playing commands (`cc`) with a dropdown menu.
- **3.7.004:** `,hide tz`, `,unhide tz`, `,tz list`, `,tz most`, `,tz comp`. `/logs` reports deleted and edited messages. The help pager has buttons and a jump-to-page box.
she knew » shiniu - adele

---

## 3.6: premium and server tools upd

- **3.6:** `/self prefix` (user app) free btw.
- **3.6.003:** economy and utilities: give, work, richest, shop, counting, timestamp, inrole, boosters, choose, pickwinner, notes, roleall, rolehumans, rolebots.
- **3.6.004:** `,role channels`, `,remove role chan`, `,edit permission role`. `/verification setup | panel | delete`.
- **3.6.008:** `,break @user` (DM with Yes/No) and `,back`.

---

## 3.5: scripts and funsies (furries)

- **3.5:** scripting: `,fmscript` (your own fm layout), `,script`, buttons inside scripts.
- **3.5.08:** more prefix commands. Every reply is a Container V2 card (yellow = warning, green = done).
- **3.5.11:** `,alias add | remove | list | builtin`. `,dm @user` for admins. `,emoji`.
- **3.5.12:** `,fm voice on|off` (show the song Safi plays in voice). `,ms remind`.
- **3.5.15:** `,br` (boosters make their own role). `,rps`. **VoiceLab** (join-to-create voice rooms). `,embedded mode`. `,remote` (Spotify remote card). HD album covers. `,restart` and `,reset` per server.
- **3.5.16:** `,marry` `,divorce` `,family` `,tag` `,steal` `,invites`. `/search spotify track` and `,sptrack`. Coin games: `,slots` `,blackjack` `,duel` `,bomb` `,connect4` `,wordle` `,hangman` `,trivia` `,lottery` `,fish` `,hunt`. Security: jail, antinuke, lockdown, verification, hardban, forcenick, nuke, hide/unhide, imageonly.
- **3.5.17:** short help commands (`,mod` for Moderation, `,van` for Vanity, and so on).

---

## we lowk forgot da rest but trust it's good (stream nicole kidman)
