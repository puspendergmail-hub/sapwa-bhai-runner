# Sapwa Bhai Fashion Runner 3D

Phone par chalne wala 2-lane 3D fashion runner: 9 characters, 8 fashion slots, 300 levels, Hindi comedy dialogue.

Chalane ke liye `index.html` ko web server ya GitHub Pages se kholo. Koi build ya library nahi chahiye.

| File | Kaam |
| --- | --- |
| `index.html` | Screens aur design |
| `engine.js` | 3D engine (WebGL2), roshni, parchhai, glow |
| `chars.js` | Characters, kapde, chaal aur bhaav |
| `world.js` | 10 duniya, gates, rukawat, 300 levels |
| `audio.js` | Music, sound effects, Hindi dialogue (`LINES`) |
| `game.js` | Gameplay, shop, wardrobe, save |

Dialogue badalne ke liye `audio.js` mein `LINES` dekho. Awaaz browser ki Hindi voice se aati hai.

## Apni awaaz lagana

`record.html` kholo, lines record karo aur zip download karo. Uski files `voice/` folder mein daalo. `voice/list.json` mein sabhi file ke naam hone chahiye.

File ka naam `kirdaar-mauka-number` hota hai, jaise `sapwa-shirt-1.wav` ya `sheru-vs-2.mp3`. Number `audio.js` ke `LINES` mein us line ki ginti hai. Jis line ki file nahi hai, wahan phone ki Hindi voice bolti hai.

`voice/auto/` mein har line ki bani-banayi Hindi awaaz hai, jo [eSpeak NG](https://github.com/espeak-ng/espeak-ng) se bani hai. `voice/` mein apni recording daalo toh game usi ko chalata hai.
