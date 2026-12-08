<p align="right">
  <strong>Português</strong> · <a href="README.en-US.md">English</a>
</p>

<p align="center">
  <img src="https://skillicons.dev/icons?i=cpp,linux,githubactions" alt="C++, Linux e GitHub Actions" />
</p>

<h1 align="center">Flappy Bird Cover</h1>

<p align="center">
  Jogo 2D de desviar de canos em C++17 + SFML 3, feito como projeto de estudo de game loop, física e arquitetura. O pássaro cai pela gravidade e sobe a cada toque; cada par de canos ultrapassado vale um ponto. Toda a lógica (estados, física de passo fixo, colisão, pontuação e recorde) fica num núcleo em C++ puro, testável sem janela nem SFML.
</p>

<p align="center">
  <a href="https://github.com/luisgazola/flappy-bird-cover/actions/workflows/ci.yml"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/luisgazola/flappy-bird-cover/ci.yml?branch=main&style=flat-square&label=CI&logo=githubactions&logoColor=white"></a>
  <img alt="Em desenvolvimento" src="https://img.shields.io/badge/estado-em%20desenvolvimento-orange?style=flat-square">
  <a href="LICENSE"><img alt="MIT no código" src="https://img.shields.io/badge/licen%C3%A7a-MIT%20(s%C3%B3%20c%C3%B3digo)-16a34a?style=flat-square"></a>
  <img alt="C++17" src="https://img.shields.io/badge/C%2B%2B-17-00599C?style=flat-square&logo=cplusplus&logoColor=white">
  <img alt="SFML 3" src="https://img.shields.io/badge/SFML-3-8CC445?style=flat-square&logo=sfml&logoColor=white">
  <img alt="Linux" src="https://img.shields.io/badge/plataforma-Linux-FCC624?style=flat-square&logo=linux&logoColor=black">
</p>

<p align="center">
  <a href="#-começando">Começando</a> ·
  <a href="#️-executando-os-testes">Testes</a> ·
  <a href="#-implantação">Implantação</a> ·
  <a href="#️-construído-com">Construído com</a> ·
  <a href="#️-colaborando">Colaborando</a> ·
  <a href="#-licença">Licença</a>
</p>

<p align="center">
  <img src="docs/images/partida.png" alt="Partida em andamento" width="640" />
</p>

> [!IMPORTANT]
> **Projeto de estudo, não afiliado ao Flappy Bird original.** O código está sob MIT, mas os sprites e a fonte em `resources/` têm origem e licença desconhecidas e **não** estão cobertos pela licença do projeto ([NOTICE.md](NOTICE.md)). Validado apenas no Gentoo Linux com SFML 3.0.1.

## 🚀 Começando

Essas instruções permitirão que você obtenha uma cópia do projeto em operação na sua máquina local para fins de desenvolvimento e teste.

Consulte **[Implantação](#-implantação)** para saber como distribuir o jogo. O guia técnico completo (arquitetura, princípios, roadmap e solução de problemas) está em [`docs/GUIA.md`](docs/GUIA.md).

### 📋 Pré-requisitos

Compilador C++17, GNU Make, `pkg-config`, sessão gráfica (X11 ou XWayland) e **SFML 3** (o SFML 2.x é recusado pelo `make`).

Gentoo (validado):

```bash
sudo emerge --ask media-libs/libsfml
```

Arch (não validado; confirme que o pacote `sfml` está na versão 3):

```bash
sudo pacman -S --needed base-devel pkgconf sfml
```

Distribuições sem SFML 3 empacotado, como o Ubuntu 24.04 — instale as dependências de compilação para gerar o SFML localmente:

```bash
sudo apt install build-essential cmake pkg-config libx11-dev libxrandr-dev libxcursor-dev libxi-dev libudev-dev libgl1-mesa-dev libegl1-mesa-dev libfreetype-dev
```

### 🔧 Instalação

Clone o repositório:

```bash
git clone https://github.com/luisgazola/flappy-bird-cover.git
cd flappy-bird-cover
```

Somente se o sistema não tiver SFML 3, compile-o localmente (sem `sudo`):

```bash
./scripts/build-sfml.sh .deps/sfml
```

Compile o jogo:

```bash
make                                   # SFML do sistema
make SFML_PREFIX="$PWD/.deps/sfml"     # SFML local
```

E jogue, a partir da raiz do projeto:

```bash
make run
```

| Tecla ou ação | Efeito |
| :--- | :--- |
| `Espaço`, `↑`, `W` ou clique | Inicia, bate as asas ou reinicia |
| `P` | Pausa ou continua |
| `F3` | Mostra ou oculta o contador de FPS |
| `Esc` | Sai |

<table>
<tr>
<td><img src="docs/images/tela-inicial.png" alt="Tela inicial" width="400"></td>
<td><img src="docs/images/game-over.png" alt="Game over" width="400"></td>
</tr>
<tr>
<td align="center">Tela inicial</td>
<td align="center">Game over</td>
</tr>
</table>

<details>
<summary><strong>Erros conhecidos</strong></summary>

| Mensagem | Causa | Solução |
| :--- | :--- | :--- |
| `Erro: SFML 3 (sfml-graphics >= 3.0) não encontrado` | SFML ausente ou na versão 2 | Instalar o SFML 3 ou usar `scripts/build-sfml.sh` |
| `Erro: Falha ao carregar o recurso: resources/...` | Executável iniciado fora da raiz | Executar a partir da raiz ou com `make run` |
| `Aviso: não foi possível salvar o recorde em ...` | Sem permissão de escrita | Verificar `XDG_DATA_HOME`; o jogo continua sem persistir |

O recorde fica em `$XDG_DATA_HOME/flappy-bird-cover/highscore.txt` (ou `~/.local/share/...`). O jogo não coleta nem envia dados pessoais.

</details>

## ⚙️ Executando os testes

Os testes cobrem o núcleo (`src/core/`) e não precisam de SFML nem de servidor gráfico:

```bash
make test
```

A saída esperada termina com `15 testes, 0 verificações falharam`. A CI ([`.github/workflows/ci.yml`](.github/workflows/ci.yml)) roda os testes e a compilação completa com SFML 3.0.1 no Ubuntu 24.04 a cada push e pull request.

### 🔩 Analise os testes de ponta a ponta

Os testes incluem um piloto automático que joga uma partida inteira no núcleo: atravessa canos e verifica que a pontuação sobe de um em um, que a colisão encerra a partida e que a dificuldade aumenta. Como a semente aleatória é injetada em `World`, o resultado é reproduzível.

```bash
make test
```

A camada SFML (`src/app/`) não tem testes automatizados; ela é validada em partidas reais.

### ⌨️ E testes de estilo de codificação

O projeto compila com avisos estritos e deve compilar **sem nenhum aviso**, para pegar conversões implícitas, sombreamento de variáveis e código não portátil:

```bash
make clean && make    # -Wall -Wextra -Wpedantic -Wshadow -Wconversion
```

## 📦 Implantação

O jogo é distribuído como código-fonte: compile com `make` na máquina de destino e execute `./flappy` a partir da raiz do projeto, que é onde ficam os `resources/`. Não há instalador nem pacote binário ainda.

## 🛠️ Construído com

* [C++17](https://isocpp.org/) - Linguagem do núcleo e da apresentação
* [SFML 3](https://www.sfml-dev.org/) - Janela, entrada, gráficos e texto
* [GNU Make](https://www.gnu.org/software/make/) + [pkg-config](https://www.freedesktop.org/wiki/Software/pkg-config/) - Build
* [GitHub Actions](https://github.com/features/actions) - Integração contínua

Decisões de arquitetura em [`docs/adr/`](docs/adr/0001-separar-nucleo-e-apresentacao.md); parâmetros de jogabilidade em [`GameConfig.hpp`](src/core/GameConfig.hpp).

## 🖇️ Colaborando

Por favor, leia o [CONTRIBUTING.md](CONTRIBUTING.md) para obter detalhes sobre o nosso [código de conduta](CODE_OF_CONDUCT.md) e o processo para nos enviar pull requests. Em resumo: Conventional Commits, teste para toda mudança em `src/core/`, build sem avisos e `src/core/` sem dependência de SFML.

## 📌 Versão

Nós usamos [SemVer](https://semver.org/lang/pt-BR/) para controle de versão. Para as versões disponíveis, observe as [tags neste repositório](https://github.com/luisgazola/flappy-bird-cover/tags).

## ✒️ Autores

* **Luís Fernando Gazola** - *Criação e manutenção* - [luisgazola](https://github.com/luisgazola)

Você também pode ver a lista de todos os [colaboradores](https://github.com/luisgazola/flappy-bird-cover/graphs/contributors) que participaram deste projeto. Responsabilidades em [MAINTAINERS.md](MAINTAINERS.md).

## 📄 Licença

O **código-fonte** está sob a licença MIT - veja o arquivo [LICENSE](LICENSE) para detalhes. Os arquivos de `resources/` (sprites e fonte) não estão cobertos; veja [NOTICE.md](NOTICE.md). "Flappy Bird" é marca de seus titulares.

## 🎁 Expressões de gratidão

* Deixe uma ⭐ se o código te ajudou a estudar game loop;
* Conte a outras pessoas sobre este projeto 📢;
* Compartilhe o seu recorde 🏆;
* Um agradecimento publicamente 🫂.

---

<p align="center">
  ⌨️ com ❤️ por <a href="https://github.com/luisgazola">Luís Fernando Gazola</a> 😊
</p>
