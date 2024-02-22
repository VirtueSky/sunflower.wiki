## Use
- Use ObjectPooling to play audio
### AudioManager
- Manage play, pause, resume, stop, finish, volume change of sound
- Attaches the `AudioManager` to the game object contained in the scene. The declarations in the AudioManager will be automatically generated and appended

![audio](https://github.com/VirtueSky/sunflower/assets/102142404/d497cd85-0152-4420-8fd0-31adf2e3e7b7)

- If AudioManager is missing declarations, you can reset it to get it back or open the Audio tab in `Sunflower Control Panel` to create and drag it in

![audio2](https://github.com/VirtueSky/sunflower/assets/102142404/f1732725-4108-48a0-85a8-fc1dfcc615ec)

### SoundComponent
- Create a prefab `SoundComponent`

![SoundComponent](https://github.com/VirtueSky/sunflower/assets/102142404/df13ed17-5854-42ac-bc3e-60f031f59374)

- Drag the `SoundCompoent` into the created `SoundComponentPool` and attach it to the `AudioManager`