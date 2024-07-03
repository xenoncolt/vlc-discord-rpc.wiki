# VLC Media Player setup
## Follow the below instruction:
---

- Open `VLC Media Player` (if you don't have it, you need to install it first from their official site).
- From the top menu bar, click on the `Tools` option to open a pop-up menu.

![preview](https://media.discordapp.net/attachments/832180255103385650/1258057363185995876/image.png?ex=6686a8b8&is=66855738&hm=e040be41ae9e5da506fe3c2ec52375c9d82971481c41e7c03c6bec212bd30a37&=&format=webp&quality=lossless&width=664&height=499)

- Click on `Preferences` as shown in the above image (you can use `Ctrl+P` to open it directly).
- In the `Preferences` menu, at the bottom-left under `Show settings`, select the `All` option (as shown in the image below).

![preview](https://media.discordapp.net/attachments/832180255103385650/1258056802390773830/image.png?ex=6686a833&is=668556b3&hm=9341c3da4ece057eec72eb91891d62826f96ae05dc035a713c569895eaffeafb&=&format=webp&quality=lossless&width=395&height=350)

- This will open `Advanced Preferences`. Scroll down and select `Interface` to expand it (as shown in the image below).

![preview](https://media.discordapp.net/attachments/832180255103385650/1258057517502824589/image.png?ex=6686a8dd&is=6685575d&hm=23f8dcfa2b7c1d2e1a559736eed979854467f95ba5059b772bb71c6f329335de&=&format=webp&quality=lossless&width=546&height=499)

- Under `Interface`, find and click `Main interfaces` and select `Lua interpreter` & `Web` (as shown in the image below).

![preview](https://media.discordapp.net/attachments/832180255103385650/1258057727264030740/image.png?ex=6686a90f&is=6685578f&hm=74faf47b7b0208094f415bed8368709119f9374a812f4ad4384736be900e132a&=&format=webp&quality=lossless&width=539&height=499)

- After expanding `Main interfaces`, you will see `Lua`. Under `Lua`, enter the following:

```
Lua interface
rc
Lua interface configuration
rc={host='127.0.0.1:9090'}
Port
9090
```

![preview](https://media.discordapp.net/attachments/832180255103385650/1258058058840670300/image.png?ex=6686a95e&is=668557de&hm=630fdbdfc8c9e247f304cb667f35db5b0a6ffa53d38d1ef3f4cd04d5bd2d799d&=&format=webp&quality=lossless&width=549&height=499)

- Click on the `Save` icon at the bottom-right.
- After completing all the instructions, you can open `vlc-discord-rpc.exe`.

---
