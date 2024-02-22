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

SoundComponent contains an AudioSource to control (play) an AudioClip

![soundcom](https://github.com/VirtueSky/sunflower/assets/102142404/4e31a0f3-66c3-46cd-a50f-2266fa9e952c)


- Drag the `SoundCompoent` into the created `SoundComponentPool` and attach it to the `AudioManager`

SoundComponentPool is responsible for spawning/despawning SoundComponent

![sound pool](https://github.com/VirtueSky/sunflower/assets/102142404/3e7cfa13-66e7-44a5-a5be-7b8c316cad10)

### SoundData
