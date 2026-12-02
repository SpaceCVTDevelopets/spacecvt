# spacecvt

![Banner do SpaceCVT](Images/banner.png)

[![Unity](https://img.shields.io/badge/Unity-6000.3.10f1-black?logo=unity)](https://unity.com/)
[![Plataforma](https://img.shields.io/badge/Plataforma-Meta%20Quest%203-1f6feb?logo=meta)](https://www.meta.com/quest/quest-3/)
[![Gênero](https://img.shields.io/badge/G%C3%AAnero-Puzzle-f2c94c)](#sobre-o-projeto)
[![Git LFS](https://img.shields.io/badge/Git%20LFS-configurado-f05032?logo=git)](https://git-lfs.com/)

## Sobre o projeto

O SpaceCVT é um jogo educacional desenvolvido na plataforma Unity que utiliza a realidade virtual como recurso tecnológico com o objetivo de tornar o aprendizado de Astronomia e Astronáutica mais dinâmico e interativo. 
O projeto busca aproximar os conteúdos trabalhados nas oficinas em uma experiência prática, na qual os conhecimentos adquiridos podem ser aplicados na resolução de desafios.
Como um projeto tecnológico e científico de evolução contínua, novos módulos, otimizações de código e refinamentos visuais são incorporados constantemente pelas equipes de bolsistas e pesquisadores.

**Público-alvo:** Jovens e adolescentes.

**Status atual:** Em desenvolvimento.

## Requisitos

- **Unity:** `6000.3.10f1`
- **Plataforma-alvo:** Meta Quest 3
- **Gênero:** Puzzle
- **Sistema operacional recomendado para desenvolvimento:** Windows
- **Espaço em disco necessário:** Mínimo de 18GB

## Imagens do jogo

| Tela ou recurso | Imagem |
| --- | --- |
| Auditório do CLBI | ![a](Images/spaceCvt-1.jpeg) |
| Lab Alpha | ![b](Images/spaceCvt-2.jpeg)|
| Cenário CLBI | ![c](Images/spaceCvt-3.jpeg) |
| Lab Alpha | ![c](Images/spaceCvt-4.jpeg) |

## Dependências e pacotes

As dependências do projeto são gerenciadas pelo arquivo [`GameCVT/Packages/manifest.json`](GameCVT/Packages/manifest.json).

| Pacote ou SDK | Versão | Finalidade |
| --- | --- | --- |
| Meta XR SDK Interaction OVR | 205.0.0 | Interações VR, controladores e integração com Meta Quest |
| Meta XR SDK Movement | Git no commit `77274f138974087ba2909bab2723fc` | Recursos de movimento compatíveis com Meta XR |
| XR Interaction Toolkit | 3.3.1 | Interações de objetos, sockets e teleportação em XR |
| XR Hands | 1.7.3 | Rastreamento e representação das mãos em XR |
| XR Management | 4.5.4 | Gerenciamento e configuração dos provedores XR |
| OpenXR | 1.16.1 | Provedores e interfaces XR multiplataforma |
| Universal Render Pipeline | 17.3.0 | Renderização de cenas e materiais |
| Input System | 1.18.0 | Entradas de headset, controladores e teclado/mouse |

## Como clonar

O repositório utiliza Git LFS para arquivos binários, modelos, texturas, áudios e outros assets grandes.

```bash
git lfs install
git clone https://github.com/SpaceCVTDevelopets/SpaceCVT.git
cd SpaceCVT
git lfs pull
```

Caso o Git LFS ainda não esteja instalado, siga as instruções em [git-lfs.com](https://git-lfs.com/).

## Como executar

1. Instale a versão exata da Unity: `6000.3.10f1`.
2. Clone o repositório e baixe os arquivos rastreados pelo Git LFS.
3. Abra o Unity Hub e selecione **Add > Add project from disk**.
4. Importe a pasta do projeto:

	```text
	SpaceCVT/GameCVT/
	```

5. Aguarde a importação dos assets e a compilação dos scripts.
6. Abra a cena principal em `GameCVT/Assets/Scenes/CVT-E.unity`.
7. Execute o projeto pelo botão **Play** ou faça o build para o Meta Quest 3.

## Testes no Meta Quest 3

### Usando o dispositivo físico

1. Ative o modo desenvolvedor no Meta Quest 3.
2. Conecte o headset ao computador por USB ou Air Link.
3. Autorize o acesso de depuração quando solicitado no headset.
4. No Unity, selecione o dispositivo Meta Quest 3 como destino de execução.
5. Execute o projeto pelo editor ou instale um build de desenvolvimento.

### Usando o XR Device Simulator

O projeto utiliza o **XR Device Simulator**, disponibilizado como amostra do pacote XR Interaction Toolkit, para testar interações sem conectar o Meta Quest 3.

1. Abra o projeto pela Unity `6000.3.10f1`.
2. Confirme no Package Manager se o pacote **XR Interaction Toolkit** e a amostra **XR Device Simulator** estão instalados.
3. Abra a cena `GameCVT/Assets/Scenes/CVT-E.unity`.
4. Na janela **Hierarchy**, localize o objeto **XR Device Simulator** e ative-o, caso esteja desativado.
5. Execute a cena pelo botão **Play** e use teclado e mouse para simular headset, mãos e controladores.

Os controles estão definidos em [`XR Device Simulator Controls.inputactions`](GameCVT/Assets/Samples/XR%20Interaction%20Toolkit/3.0.10/XR%20Device%20Simulator/XR%20Device%20Simulator%20Controls.inputactions):

| Ação | Controle |
| --- | --- |
| Mover o dispositivo simulado nos eixos X, Z e Y | `A/D`, `W/S` e `Q/E` |
| Manipular a mão esquerda/direita | `Shift` / `Space` |
| Manipular a cabeça | Botão direito do mouse |
| Alternar manipulação da mão esquerda/direita/corpo | `T` / `Y` / `U` |
| Alternar modo mão/controlador | `H` |
| Alternar dispositivo simulado | `Tab` |
| Rotacionar com o mouse | Movimento do mouse; segure `Ctrl` para substituir o modo de rotação |
| Restringir movimento aos eixos X, Y ou Z | `X` / `C` / `Z` |
| Resetar a posição | `V` |
| Parar a manipulação atual | `Esc` |

## Estrutura de pastas

```text
SpaceCVT/
├── Assets/                 # Documentação e recursos auxiliares do repositório
├── GameCVT/                # Projeto Unity
│   ├── Assets/
│   │   ├── Content/        # Arte, áudio, modelos, materiais, texturas e UI
│   │   ├── Oculus/         # Recursos relacionados ao ecossistema Oculus/Meta
│   │   ├── Plugins/        # Pacotes e plugins externos
│   │   ├── Resources/      # Recursos carregados em tempo de execução
│   │   ├── Samples/        # Amostras necessárias para plugins XR
│   │   ├── Scenes/         # Cenas do jogo
│   │   ├── Scripts/        # Scripts desenvolvidos pela equipe
│   │   ├── Settings/       # Configurações do projeto Unity
│   │   └── XR/             # Configurações e recursos de realidade virtual
│   ├── Packages/           # Manifesto e lockfile de pacotes Unity
│   └── ProjectSettings/    # Configurações do projeto Unity
├── Images/banner.png       # Banner do README
├── structure.md            # Convenções e arquitetura de pastas
└── .gitattributes          # Configuração do Git LFS e merge de arquivos Unity
```

**OBS:** Para mais detalhes, consulte o arquivo structure.md

## Assets da Unity Asset Store

| Asset ou pacote | Fornecedor | Uso no projeto |
| --- | --- | --- |
| Ciconia Studio | Ciconia Studio | Recursos visuais externos utilizados no projeto |
| Polytope Studio | Polytope Studio | Arte e materiais externos para cenários |
| PurePoly | PurePoly | Modelos e recursos de ambiente em baixa complexidade |
| Real Stars Skybox | Fornecedor indicado no diretório | Céu e fundo visual das cenas |
| TextMesh Pro | Unity Technologies | Texto e interface de usuário |

## Equipe e créditos

| Foto | Integrante | GitHub |
| --- | --- | --- |
| ![Texto alternativo](https://avatars.githubusercontent.com/u/178482463?v=4) | Ana Flávia Lima de Sousa | https://github.com/anaflasousa |
| ![Texto alternativo](https://avatars.githubusercontent.com/u/86565090?v=4) | Credson Isaac Lopes dos Santos | https://github.com/credson-isaac |
| ![Texto alternativo](https://avatars.githubusercontent.com/u/106078291?v=4) | Danilo Lima Gomes | https://github.com/Danzz0 |
| ![Texto alternativo](https://avatars.githubusercontent.com/u/137062464?v=4)| Gustavo Andrey Diolindo dos Santos | https://github.com/GustavoAndreyIF |
| ![Texto alternativo](https://avatars.githubusercontent.com/u/160485578?v=4) | Kislan de Lima Souza | https://github.com/Kislan |
| ![Texto alternativo](https://avatars.githubusercontent.com/u/178612929?v=4) | Mayalle Moreira da Silva | https://github.com/Mayalle05 |
| ![Texto alternativo](https://avatars.githubusercontent.com/u/128859182?v=4) | Thiago Freitas Costa | https://github.com/thifre09 |


## Contato
- **EMAIL:** space.cvte@gmail.com
- **INSTAGRAM:** @space.cvte
