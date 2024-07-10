# VLC Media Player setup
## Follow the below instruction:
---

- Open `VLC Media Player` (if you don't have it, you need to install it first from their official site).
- From the top menu bar, click on the `Tools` option to open a pop-up menu.

![image](https://github.com/xenoncolt/vlc-discord-rpc/assets/81591350/f216b608-e071-425e-8bcc-2a0b1f020d18)

- Click on `Preferences` as shown in the above image (you can use `Ctrl+P` to open it directly).
- In the `Preferences` menu, at the bottom-left under `Show settings`, select the `All` option (as shown in the image below).

![image](https://github.com/xenoncolt/vlc-discord-rpc/assets/81591350/b12b194b-7642-43d2-b2f8-b45dff14bb4e)

- This will open `Advanced Preferences`. Scroll down and select `Interface` to expand it (as shown in the image below).

![image](https://github.com/xenoncolt/vlc-discord-rpc/assets/81591350/c3c3ce5e-31ec-4ca6-a7e0-7a01830a0299)

- Under `Interface`, find and click `Main interfaces` and select `Lua interpreter` & `Web` (as shown in the image below).

![image](https://github.com/xenoncolt/vlc-discord-rpc/assets/81591350/13ee0d8a-aadd-43af-ba54-3991b05ea58b)

- After expanding `Main interfaces`, you will see `Lua`. Under `Lua`, enter the following:

```
Lua interface
rc
Lua interface configuration
rc={host='127.0.0.1:9090'}
Port
9090
```

![image](https://github.com/xenoncolt/vlc-discord-rpc/assets/81591350/06753b96-f62b-4080-a79c-31dd88abea38)

- Click on the `Save` icon at the bottom-right.
- After completing all the instructions, you can open `vlc-discord-rpc.exe`.

---
