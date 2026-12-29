# ZombieHolocaust

A driving game inspired by the old Zombie Highway, written in C++ on DirectX 11. It has a main menu, difficulty setting, pause menu, high scores and intro video.

## Status

Finished project from 2017, not maintained. The repository holds the source only: no Visual Studio project file and no models, textures, sounds or videos, so it cannot be built and played as it is.

## Stack

C++, Direct3D 11 (legacy DirectX SDK headers `d3dx11.h` and `xnamath.h`), DirectInput, XInput, DirectShow, FMOD for audio.

## Controls

- Arrows or WASD: steer
- Enter: select in menus
- Esc: pause or back

## Layout

All sources are in `Zombie Holocaust/`. `ModelsDemo.cpp` holds the game loop and menus; the rest covers car, enemies, obstacles, collision, cameras, model loading, audio and video.

## Credits

`VideoPlayer.cpp` and `VideoPlayer.h` carry a Microsoft copyright header.

## License

GPL-3.0, see [LICENSE](LICENSE).
