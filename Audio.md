```mermaid
flowchart LR
    AudioManager["Audio Manager"] --Object pulling--> SoundComponent(["Sound Component<br>(bring audio source)"])
    SoundData[("Sound Data<br> (contains audio clip)")] --> EventPlaySfx & EventPlayMusic
    subgraph Event
    EventPlaySfx{Play Sound Fx Event} 
    EventPlayMusic{Play Music Event}
    end
    EventPlaySfx & EventPlayMusic  --Raise--> AudioManager
```

## Use
- Use ObjectPooling to play audio
### AudioManager
- Manage play, pause, resume, stop, finish, volume change of sound
- Attaches the `AudioManager` to the game object contained in the scene. The declarations in the AudioManager will be automatically generated and appended

<img width="758" height="687" alt="Screenshot 2025-10-22 192049" src="https://github.com/user-attachments/assets/fbec0289-015f-4741-9749-2c4c11fe7be4" />


- If AudioManager is missing declarations, you can reset it to get it back or open the Audio tab in `Magic Panel` to create and drag it in

![Screenshot 2024-09-04 173633](https://github.com/user-attachments/assets/23540d0c-946e-4706-bd4c-657936745c85)

- Do more with the Explore tab

<img width="936" height="636" alt="Screenshot 2025-10-22 191046" src="https://github.com/user-attachments/assets/091206ca-c65e-49a6-8d28-328b33cfb289" />


### SoundComponent
- Create a prefab `SoundComponent`

SoundComponent contains an AudioSource to control (play) an AudioClip

![soundcom](https://github.com/VirtueSky/sunflower/assets/102142404/4e31a0f3-66c3-46cd-a50f-2266fa9e952c)


- Drag the `SoundCompoent` into the created `SoundComponentPool` and attach it to the `AudioManager`

SoundComponentPool is responsible for spawning/despawning SoundComponent

![sound pool](https://github.com/VirtueSky/sunflower/assets/102142404/3e7cfa13-66e7-44a5-a5be-7b8c316cad10)

### SoundData

<img width="796" height="602" alt="Screenshot 2025-10-22 191716" src="https://github.com/user-attachments/assets/38de66f9-ef58-4677-97bc-a67ec574f96c" />

- `SoundData` contains `AudioClip`, and `loop`, `volume`, `fade music` parameters for customization
- Create `SoundData` from `Magic Panel`


<img width="559" height="627" alt="Screenshot 2025-10-17 171937" src="https://github.com/user-attachments/assets/f13c9d07-547e-4478-934b-9c37085190a5" />


- Note: If you drag more than one `AudioClip` into the list, `SoundData` will return a random `AudioClip` in the list
### Play Sound FX and Music Background
```csharp

using UnityEngine;
using VirtueSky.Audio;

public class PlayAudio : MonoBehaviour
{
    public PlayMusicEvent playMusicEvent;
    public PauseMusicEvent pauseMusicEvent;
    public StopMusicEvent stopMusicEvent;
    public ResumeMusicEvent resumeMusicEvent;

    public PlaySfxEvent playSfxEvent;
    public PauseSfxEvent pauseSfxEvent;
    public ResumeSfxEvent resumeSfxEvent;
    public FinishSfxEvent finishSfxEvent;
    public StopSfxEvent stopSfxEvent;
    public StopAllSfxEvent stopAllSfxEvent;

    public SoundData musicGame;
    public SoundData soundPlayer;

    private SoundCache sfxCache;

    public void PlayMusicGame()
    {
        playMusicEvent.Raise(musicGame);
    }


    public void PauseMusicGame()
    {
        pauseMusicEvent.Raise();
    }


    public void ResumeMusicGame()
    {
        resumeMusicEvent.Raise();
    }

    public void StopMusicGame()
    {
        stopMusicEvent.Raise();
    }

    public void PlaySoundPlayer()
    {
        sfxCache = playSfxEvent.Raise(soundPlayer);
    }

    public void PauseSoundPlayer()
    {
        pauseSfxEvent.Raise(sfxCache);
    }

    public void ResumeSoundPlayer()
    {
        resumeSfxEvent.Raise(sfxCache);
    }

    public void FinishSoundPlayer()
    {
        finishSfxEvent.Raise(sfxCache);
    }

    public void StopSoundPlayer()
    {
        stopSfxEvent.Raise(sfxCache);
    }

    public void StopAllSoundFX()
    {
        stopAllSfxEvent.Raise();
    }
}
```
