# Traffic Beyond Range

Ver aviões para lá do alcance do EuroScope.

[English](README.md) · **Português** · [Descarregar](https://github.com/pmlgdfp/Traffic-Beyond-Range/releases/latest) · [Manual em PDF](manual/Traffic-Beyond-Range-Manual-PT.pdf)

![Downloads](https://img.shields.io/github/downloads/pmlgdfp/Traffic-Beyond-Range/total?label=downloads)

![Traffic Beyond Range](images/traffic-beyond-range.png)

## Instalar e usar, em resumo

1. Descarrega [`Traffic-Beyond-Range-Quick.exe`](https://github.com/pmlgdfp/Traffic-Beyond-Range/releases/latest/download/Traffic-Beyond-Range-Quick.exe), fecha o EuroScope e dá-lhe dois cliques. Ele instala tudo sozinho.
2. Abre o EuroScope: já está ligado.
3. A janela aparece no radar. Escreve `.LFRTRF 315` e carrega em <kbd>Enter</kbd> para a fechar ou voltar a abrir.

Também há o instalador normal, o `.zip` e os ficheiros soltos: está tudo em [Instalar](#instalar).

## Introdução

### O que é

O **Traffic Beyond Range** desenha os aviões que estão fora do alcance da tua ligação, com os dados públicos da rede.

### Para que serve

- Ver o tráfego que vem de longe.

### O que é preciso

- O EuroScope 3.2 (Windows) com o pacote da tua vACC a funcionar.

## Instalar

### O que há para descarregar

Está tudo na página do projeto, nos [Releases](https://github.com/pmlgdfp/Traffic-Beyond-Range/releases/latest). Escolhe **um** destes ficheiros:

| Ficheiro | Para que serve |
|---|---|
| [`Traffic-Beyond-Range-Quick.exe`](https://github.com/pmlgdfp/Traffic-Beyond-Range/releases/latest/download/Traffic-Beyond-Range-Quick.exe) | Rápido. Dois cliques e fica pronto: encontra o EuroScope, instala e liga. Com mais dois cliques, tira. |
| [`Traffic-Beyond-Range-Setup.exe`](https://github.com/pmlgdfp/Traffic-Beyond-Range/releases/latest/download/Traffic-Beyond-Range-Setup.exe) | Normal. Instalador em que escolhes a pasta. |
| [`Traffic-Beyond-Range.zip`](https://github.com/pmlgdfp/Traffic-Beyond-Range/releases/latest/download/Traffic-Beyond-Range.zip) | O plugin, este manual e as licenças, para copiar à mão. |
| [`Traffic-Beyond-Range.dll`](https://github.com/pmlgdfp/Traffic-Beyond-Range/releases/latest/download/Traffic-Beyond-Range.dll) | Só o plugin. |

### Rápido

1. Fecha o EuroScope.
2. Dá dois cliques em **Traffic-Beyond-Range-Quick.exe** e aceita o pedido de permissão do Windows. Se o Windows disser «O Windows protegeu o PC», clica em **Mais informações** e depois em **Executar mesmo assim**: o programa não tem uma assinatura paga.
3. Quando disser **Feito**, abre o EuroScope: o **Traffic Beyond Range** já está ligado em todos os perfis do pacote da tua vACC.

> [!TIP]
> Para tirar, abre outra vez o **Traffic-Beyond-Range-Quick.exe** e responde **Sim**. Se a vACC mandar um pacote novo e a ferramenta deixar de aparecer, abre-o também: volta a ligá-la.

### Normal, com o instalador

1. Fecha o EuroScope.
2. Abre **Traffic-Beyond-Range-Setup.exe**.
3. Escolhe a pasta **Plugins** do pacote da tua vACC, dentro da pasta do EuroScope (por exemplo, `EuroScope\LPPC\Plugins`).
4. Carrega em **Install** e espera pelo fim. Depois liga o plugin no EuroScope, como está mais abaixo.

### À mão

1. Fecha o EuroScope.
2. Copia **Traffic-Beyond-Range.dll** para a pasta **Plugins** do pacote da tua vACC. Não mudes o nome do ficheiro: é o nome que diz ao plugin que parte tem de ligar.

### Ligar o plugin no EuroScope

Só no modo normal e à mão. O rápido já faz isto.

1. Abre o EuroScope e carrega em **OTHER SET** e depois em **Plug-ins...**
2. Carrega em **Load** e escolhe **Traffic-Beyond-Range.dll**.
3. Clica em **Traffic Beyond Range** na lista de cima. Em baixo, passa os ecrãs onde o queres ver (por exemplo, **Standard ES radar screen**) da lista **Forbidden to draw on types** para a lista **Allowed to draw on types**, com o botão **<<**.
4. Carrega em **Close**. Ao fechar o EuroScope, aceita guardar o perfil.

> [!TIP]
> Podes ter várias partes ligadas ao mesmo tempo: juntam-se sozinhas e não se atrapalham. Se quiseres todas de uma vez, usa o projeto **Radar-Tools**, que traz tudo num só ficheiro.

### Atualizar e tirar

**Atualizar:** abre o **Traffic-Beyond-Range-Quick.exe** da versão nova, ou fecha o EuroScope e instala por cima. As posições das janelas ficam guardadas.

**Tirar:** abre o **Traffic-Beyond-Range-Quick.exe** outra vez e responde **Sim**. À mão: em **OTHER SET** > **Plug-ins...**, escolhe **Traffic Beyond Range**, carrega em **Unload** e apaga o ficheiro. O EuroScope volta a ficar como estava.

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

O código está em [`src`](src). Todas as ferramentas saem do mesmo código: o nome da DLL diz que parte se liga (a tabela está em `core/parts.h`).

Para compilar: Python 3 com `pip install ziglang`, o ficheiro `EuroScopePlugIn.h` (ficheiros de desenvolvimento de plugins do EuroScope) na pasta `src/inc`, e depois

```
bash src/build.sh Traffic-Beyond-Range
```

Os instaladores estão em [`installer`](installer) (NSIS). O [`plugon.cpp`](installer/plugon.cpp) é o que liga os plugins nos perfis do EuroScope.

## Licença

GPL-3.0: [LICENSE](LICENSE). O trabalho de outras pessoas está em [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Só para simulação de voo.
