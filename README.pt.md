# Traffic Beyond Range

Ver aviões para lá do alcance do EuroScope.

[English](README.md) · **Português** · [Descarregar](download) · [Manual em PDF](manual/Traffic-Beyond-Range-Manual-PT.pdf)

![Traffic Beyond Range](images/traffic-beyond-range.png)

## Instalar e usar, em resumo

1. Descarrega [`Traffic-Beyond-Range-Setup.exe`](download/Traffic-Beyond-Range-Setup.exe?raw=true), fecha o EuroScope e abre o instalador. Escolhe a pasta **Plugins** do pacote da tua vACC.
2. Abre o EuroScope: **OTHER SET** > **Plug-ins...** > **Load** > **Traffic-Beyond-Range.dll**. Na mesma janela, passa os teus ecrãs para a lista **Allowed to draw on types**.
3. A janela aparece no radar. Escreve `.LFRTRF 315` e carrega em <kbd>Enter</kbd> para a fechar ou voltar a abrir.

## Introdução

### O que é

O **Traffic Beyond Range** desenha os aviões que estão fora do alcance da tua ligação, com os dados públicos da rede.

### Para que serve

- Ver o tráfego que vem de longe.

### O que é preciso

- O EuroScope 3.2 (Windows) com o pacote da tua vACC a funcionar.

## Instalar

### O que há para descarregar

Está tudo na página do projeto, na pasta [`download`](download). Escolhe **um** destes ficheiros:

| Ficheiro | Para que serve |
|---|---|
| [`Traffic-Beyond-Range-Setup.exe`](download/Traffic-Beyond-Range-Setup.exe?raw=true) | Instalador. É a maneira mais fácil. |
| [`Traffic-Beyond-Range.zip`](download/Traffic-Beyond-Range.zip?raw=true) | O plugin, este manual e as licenças, para copiar à mão. |
| [`Traffic-Beyond-Range.dll`](download/Traffic-Beyond-Range.dll?raw=true) | Só o plugin. |

### Com o instalador

1. Fecha o EuroScope.
2. Abre **Traffic-Beyond-Range-Setup.exe**. Se o Windows disser «O Windows protegeu o PC», clica em **Mais informações** e depois em **Executar mesmo assim**: o programa não tem uma assinatura paga.
3. Escolhe a pasta **Plugins** do pacote da tua vACC, dentro da pasta do EuroScope (por exemplo, `EuroScope\LPPC\Plugins`).
4. Carrega em **Install** e espera pelo fim.

### À mão

1. Fecha o EuroScope.
2. Copia **Traffic-Beyond-Range.dll** para a pasta **Plugins** do pacote da tua vACC. Não mudes o nome do ficheiro: é o nome que diz ao plugin que parte tem de ligar.

### Ligar o plugin no EuroScope

1. Abre o EuroScope e carrega em **OTHER SET** e depois em **Plug-ins...**
2. Carrega em **Load** e escolhe **Traffic-Beyond-Range.dll**.
3. Clica em **Traffic Beyond Range** na lista de cima. Em baixo, passa os ecrãs onde o queres ver (por exemplo, **Standard ES radar screen**) da lista **Forbidden to draw on types** para a lista **Allowed to draw on types**, com o botão **<<**.
4. Carrega em **Close**. Ao fechar o EuroScope, aceita guardar o perfil.

> [!TIP]
> Podes ter várias partes ligadas ao mesmo tempo: juntam-se sozinhas e não se atrapalham. Se quiseres todas de uma vez, usa o projeto **Radar-Tools**, que traz tudo num só ficheiro.

### Atualizar e tirar

**Atualizar:** fecha o EuroScope e instala por cima, ou troca o **Traffic-Beyond-Range.dll** pelo novo. As posições das janelas ficam guardadas.

**Tirar:** em **OTHER SET** > **Plug-ins...**, escolhe **Traffic Beyond Range**, carrega em **Unload** e apaga o ficheiro. O EuroScope volta a ficar como estava: nenhum ficheiro dele é mudado.

## A janela

### O radar com os aviões de fora do alcance

![O radar com os aviões de fora do alcance](images/traffic-beyond-range-numbered.png)

| N.º | O que é |
|---|---|
| **1** | Avião fora do alcance: igual aos outros, mas só para ver. |

## Passo a passo

### Escolher os níveis

1. `.LFRTRF 315` mostra até FL315.
2. `.LFRTRF 100 315` mostra só entre FL100 e FL315.
3. `.LFRTRF 0` não mostra nenhum.

### Ver um avião

1. Para o rato em cima: aparece a caixa com os dados.
2. Clica no tipo de avião para ver a rota com as horas. Clica outra vez para a tirar.

> [!NOTE]
> Estes aviões vêm da internet e atrasam-se alguns segundos. Não servem para separar tráfego.

## Comandos

| Comando | O que faz |
|---|---|
| `.LFRTRF 315` | Nível mais alto que se vê; 0 desliga. |

## Se algo correr mal

| Problema | O que fazer |
|---|---|
| Não aparece nada no radar. | Em **OTHER SET** > **Plug-ins...** confirma que o ecrã que estás a usar está na lista **Allowed to draw on types**. |
| O EuroScope diz que não consegue carregar o plugin. | Botão direito no ficheiro `.dll` > **Propriedades** > visto em **Desbloquear** > **OK**. O Windows bloqueia ficheiros que vêm da internet. |

Se nada disto resolver, abre um **Issue** na página do projeto (https://github.com/pmlgdfp/Traffic-Beyond-Range/issues) e diz a versão do EuroScope, o que fizeste e o que apareceu. Uma imagem do ecrã ajuda muito.

## Código

O código está em [`src`](src). Todas as ferramentas saem do mesmo código: o nome da DLL diz que parte se liga (a tabela está em `mod199.h`).

Para compilar: Python 3 com `pip install ziglang`, o ficheiro `EuroScopePlugIn.h` (ficheiros de desenvolvimento de plugins do EuroScope) na pasta `src/inc`, e depois

```
bash src/build.sh Traffic-Beyond-Range
```

## Licença

GPL-3.0: [LICENSE](LICENSE). O trabalho de outras pessoas está em [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Só para simulação de voo.
