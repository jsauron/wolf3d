# Wolf3D

A Wolfenstein 3D-like engine written from scratch in **C** with **SDL2**, using **raycasting**.
Built at 42 School.

<img src="ressources/img/wolf3d_demo.gif" width="500" alt="Wolf3D demo">

## Features

- Raycasting 3D engine with textured walls and floor
- Player movement and rotation
- Minimap and on-screen interface
- Maps loaded from simple text files

## Built with

C · SDL2 (ttf, image) · Raycasting · [libft](https://github.com/jsauron/Libft)

## Installation

```sh
git clone https://github.com/jsauron/wolf3d.git
cd wolf3d
brew install sdl2 sdl2_ttf sdl2_image
make
```

## Usage

```sh
./wolf3d maps/map1
```

## Map format

The first line gives the map size (`width height`), then one value per block:

| Value | Block |
|---|---|
| 0 | Empty |
| 1 | Wall |
| 2 | Player spawn |

Example:

```
4 4
1 1 1 1
1 0 0 1
1 2 0 1
1 1 1 1
```

## See also

[Doom](https://github.com/jsauron/doom), the follow-up project with enemies, keys, doors and a map editor.

## License

[MIT](LICENSE)

<p align="center"><a href="https://github.com/jsauron">Made with 🤍 by Jeanne Sauron</a></p>
