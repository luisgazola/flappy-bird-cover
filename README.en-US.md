<p align="right">
  <a href="README.md">Português</a> · <strong>English</strong>
</p>

<p align="center">
  <img src="https://skillicons.dev/icons?i=cpp,linux,githubactions" alt="C++, Linux and GitHub Actions" />
</p>

<h1 align="center">Flappy Bird Cover</h1>

<p align="center">
  2D pipe-dodging game in C++17 + SFML 3, built as a study project on game loops, physics and architecture. The bird falls with gravity and rises with each tap; every pair of pipes passed scores a point. All the logic (states, fixed-step physics, collision, scoring and high score) lives in a pure C++ core, testable without a window or SFML.
</p>

<p align="center">
  <a href="https://github.com/luisgazola/flappy-bird-cover/actions/workflows/ci.yml"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/luisgazola/flappy-bird-cover/ci.yml?branch=main&style=flat-square&label=CI&logo=githubactions&logoColor=white"></a>
  <img alt="In development" src="https://img.shields.io/badge/status-in%20development-orange?style=flat-square">
  <a href="LICENSE"><img alt="MIT for code" src="https://img.shields.io/badge/license-MIT%20(code%20only)-16a34a?style=flat-square"></a>
  <img alt="C++17" src="https://img.shields.io/badge/C%2B%2B-17-00599C?style=flat-square&logo=cplusplus&logoColor=white">
  <img alt="SFML 3" src="https://img.shields.io/badge/SFML-3-8CC445?style=flat-square&logo=sfml&logoColor=white">
  <img alt="Linux" src="https://img.shields.io/badge/platform-Linux-FCC624?style=flat-square&logo=linux&logoColor=black">
</p>

<p align="center">
  <a href="#-getting-started">Getting started</a> ·
  <a href="#️-running-the-tests">Tests</a> ·
  <a href="#-deployment">Deployment</a> ·
  <a href="#️-built-with">Built with</a> ·
  <a href="#️-contributing">Contributing</a> ·
  <a href="#-license">License</a>
</p>

<p align="center">
  <img src="docs/images/partida.png" alt="Game in progress" width="640" />
</p>

> [!IMPORTANT]
> **Study project, not affiliated with the original Flappy Bird.** The code is MIT-licensed, but the sprites and font in `resources/` have unknown origin and license and are **not** covered by the project license ([NOTICE.md](NOTICE.md)). Validated only on Gentoo Linux with SFML 3.0.1.

## 🚀 Getting started

These instructions will get you a copy of the project up and running on your local machine for development and testing purposes.

See **[Deployment](#-deployment)** for how to distribute the game. The full technical guide (architecture, principles, roadmap and troubleshooting) is in [`docs/GUIDE.en-US.md`](docs/GUIDE.en-US.md).

### 📋 Prerequisites

A C++17 compiler, GNU Make, `pkg-config`, a graphical session (X11 or XWayland) and **SFML 3** (SFML 2.x is rejected by `make`).

Gentoo (validated):

```bash
sudo emerge --ask media-libs/libsfml
```

Arch (not validated; make sure the `sfml` package is version 3):

```bash
sudo pacman -S --needed base-devel pkgconf sfml
```

Distributions without packaged SFML 3, such as Ubuntu 24.04 — install the build dependencies to build SFML locally:

```bash
sudo apt install build-essential cmake pkg-config libx11-dev libxrandr-dev libxcursor-dev libxi-dev libudev-dev libgl1-mesa-dev libegl1-mesa-dev libfreetype-dev
```

### 🔧 Installing

Clone the repository:

```bash
git clone https://github.com/luisgazola/flappy-bird-cover.git
cd flappy-bird-cover
```

Only if your system lacks SFML 3, build it locally (no `sudo`):

```bash
./scripts/build-sfml.sh .deps/sfml
```

Build the game:

```bash
make                                   # system SFML
make SFML_PREFIX="$PWD/.deps/sfml"     # local SFML
```

And play, from the project root:

```bash
make run
```

| Key or action | Effect |
| :--- | :--- |
| `Space`, `↑`, `W` or click | Start, flap or restart |
| `P` | Pause or resume |
| `F3` | Show or hide the FPS counter |
| `Esc` | Quit |

<table>
<tr>
<td><img src="docs/images/tela-inicial.png" alt="Start screen" width="400"></td>
<td><img src="docs/images/game-over.png" alt="Game over" width="400"></td>
</tr>
<tr>
<td align="center">Start screen</td>
<td align="center">Game over</td>
</tr>
</table>

<details>
<summary><strong>Known errors</strong></summary>

| Message | Cause | Fix |
| :--- | :--- | :--- |
| `Erro: SFML 3 (sfml-graphics >= 3.0) não encontrado` | SFML missing or version 2 | Install SFML 3 or use `scripts/build-sfml.sh` |
| `Erro: Falha ao carregar o recurso: resources/...` | Executable started outside the root | Run from the root or with `make run` |
| `Aviso: não foi possível salvar o recorde em ...` | No write permission | Check `XDG_DATA_HOME`; the game continues without saving |

The high score is stored in `$XDG_DATA_HOME/flappy-bird-cover/highscore.txt` (or `~/.local/share/...`). The game does not collect or send personal data.

</details>

## ⚙️ Running the tests

The tests cover the core (`src/core/`) and need neither SFML nor a graphical server:

```bash
make test
```

The expected output ends with `15 testes, 0 verificações falharam`. CI ([`.github/workflows/ci.yml`](.github/workflows/ci.yml)) runs the tests and the full build with SFML 3.0.1 on Ubuntu 24.04 on every push and pull request.

### 🔩 Break down into end to end tests

The tests include an autopilot that plays a whole game in the core: it passes pipes and checks that the score goes up one at a time, that a collision ends the game and that difficulty increases. Because the random seed is injected into `World`, the result is reproducible.

```bash
make test
```

The SFML layer (`src/app/`) has no automated tests; it is validated through real games.

### ⌨️ And coding style tests

The project builds with strict warnings and must build **without any warning**, to catch implicit conversions, variable shadowing and non-portable code:

```bash
make clean && make    # -Wall -Wextra -Wpedantic -Wshadow -Wconversion
```

## 📦 Deployment

The game is distributed as source code: build it with `make` on the target machine and run `./flappy` from the project root, where `resources/` lives. There is no installer or binary package yet.

## 🛠️ Built with

* [C++17](https://isocpp.org/) - Language for the core and presentation
* [SFML 3](https://www.sfml-dev.org/) - Window, input, graphics and text
* [GNU Make](https://www.gnu.org/software/make/) + [pkg-config](https://www.freedesktop.org/wiki/Software/pkg-config/) - Build
* [GitHub Actions](https://github.com/features/actions) - Continuous integration

Architecture decisions in [`docs/adr/`](docs/adr/0001-separar-nucleo-e-apresentacao.md); gameplay parameters in [`GameConfig.hpp`](src/core/GameConfig.hpp).

## 🖇️ Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on our [code of conduct](CODE_OF_CONDUCT.md) and the process for submitting pull requests. In short: Conventional Commits, a test for every change in `src/core/`, warning-free builds and no SFML dependency in `src/core/`.

## 📌 Versioning

We use [SemVer](https://semver.org/) for versioning. For the versions available, see the [tags on this repository](https://github.com/luisgazola/flappy-bird-cover/tags).

## ✒️ Authors

* **Luís Fernando Gazola** - *Creator and maintainer* - [luisgazola](https://github.com/luisgazola)

See also the list of [contributors](https://github.com/luisgazola/flappy-bird-cover/graphs/contributors) who participated in this project. Responsibilities in [MAINTAINERS.md](MAINTAINERS.md).

## 📄 License

The **source code** is licensed under the MIT License - see the [LICENSE](LICENSE) file for details. Files in `resources/` (sprites and font) are not covered; see [NOTICE.md](NOTICE.md). "Flappy Bird" is a trademark of its owners.

## 🎁 Acknowledgements

* Leave a ⭐ if the code helped you study game loops;
* Tell other people about this project 📢;
* Share your high score 🏆;
* Say thanks publicly 🫂.

---

<p align="center">
  ⌨️ with ❤️ by <a href="https://github.com/luisgazola">Luís Fernando Gazola</a> 😊
</p>
