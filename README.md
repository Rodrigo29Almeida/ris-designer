# RIS ε<sub>r</sub> Designer

Aplicação em Python (PySide6 + matplotlib) para o estudo teórico de uma **RIS (Reconfigurable Intelligent Surface)** em que cada célula é um dielétrico de espessura fixa *h* sobre um plano de massa, e **só a permitividade ε<sub>r</sub> varia de célula para célula**. A app calcula a distribuição de fase, converte-a em ε<sub>r</sub> por célula e valida o resultado no **CST Studio Suite**.

É a versão Python da app MATLAB App Designer `Theoretical_RIS_Phase_calculator.mlapp`.

## O que faz

1. **Fase ideal** de cada célula pela lei de Snell generalizada:
   φ(x, y) = −k [x (u<sub>i</sub> + u<sub>r</sub>) + y (v<sub>i</sub> + v<sub>r</sub>)], com u = cos El · sin Az e v = sin El.
2. **Casos** contínuo e quantizados a 1, 2, 3 e 4 bits. A constante de fase global δ pode ser **Automática** (maximiza η = |Σ A·e<sup>j(φ<sub>r</sub>−φ<sub>i</sub>)</sup>|² / (MN)², preferindo em empate menos células ajustadas e o menor ε<sub>r</sub> máximo), **Desligada** (δ = 0°) ou **Manual** (valor fixo em graus), selecionável no painel superior *RIS Characteristics*.
3. **Fase → ε<sub>r</sub>** através da curva fase–ε<sub>r</sub> da célula unitária, obtida por simulação Floquet no CST (ver a secção «Curvas fase–εr» abaixo).
4. **Diagramas teóricos** (fator de rede × √(cos θ<sub>i</sub> · cos θ<sub>r</sub>), RCS por conservação de potência / ótica física): corte em azimute, mapa 2D Az × El, lóbulo principal, SLL e lóbulo espelho de 1 bit.
5. **Validação no CST** (**Run CST Simulation**): simula a RIS com o dielétrico real (ε<sub>r</sub> por célula) e sobrepõe o resultado do CST à teoria, normalizado ao contínuo ou em RCS [dBsm ou dB(mm²)].

## Requisitos

- Windows
- Python 3.11 (ou mais recente)
- CST Studio Suite (para as curvas fase–ε<sub>r</sub> e para a validação; com as curvas já feitas, o cálculo teórico funciona sem o CST)

```
py -3.11 -m pip install -r requirements.txt
```

## Como usar

```
py -3.11 eris_app.py
```

1. Introduz M × N, o tamanho da célula (Lx, Ly, em metros), a frequência, a espessura h e os ângulos de incidência e de reflexão.
2. Se ainda não houver curva fase–ε<sub>r</sub> para essa frequência, h e ângulo de incidência, carrega em **Simular curva εr–fase (CST)** (a app avisa quando falta).
3. Carrega em **Calculate**. Para validar no CST, marca antes **Run CST Simulation** e escolhe o caso (1 a 4 bits ou contínuo).

Os resultados aparecem nos separadores: distribuição de fase, curva fase–ε<sub>r</sub>, RIS Info (ε<sub>r</sub> por célula de cada caso), diagrama de radiação e mapa 2D, e o resumo em baixo.

O cálculo também pode ser usado sem interface:

```python
import ris_core as rc
R = rc.calcular(rc.Params(M=10, N=10, Px=0.03843, Py=0.03843, Freq=3.9, h_mm=1.524, Az_r=30))
print(R.res[2].er)      # matriz de εr do caso de 2 bits
```

## Curvas fase–εr

A curva é lida de `Phase/<f>_h<h>[_th<ângulo>].txt` (colunas ε<sub>r</sub>, fase [°] e |S11|) e é escolhida pela frequência, pela espessura e pelo ângulo de incidência:

| Exemplo | Ficheiro |
|---|---|
| 3,9 GHz, h = 1,524 mm, incidência normal | `3_9_h1p524.txt` |
| incidência de 30° no plano do azimute (pol. horizontal = TM) | `3_9_h1p524_th30.txt` |
| incidência de 30° no plano da elevação (pol. horizontal = TE) | `3_9_h1p524_th30_elev.txt` |

Se faltar a curva para um ângulo oblíquo mas existir a de incidência normal, a app usa essa e avisa que os ε<sub>r</sub> são uma aproximação.

O botão **Simular curva εr–fase (CST)** cria a curva no CST. A simulação corre neste PC e demora cerca de 25 min (45 pontos de ~10–40 s); pode ser cancelada entre pontos.

- **Modelo**: célula unitária Lx × Ly com o dielétrico de espessura h sobre um plano de massa PEC.
- **Fronteiras**: *unit cell* em x e y (com o ângulo de incidência), *electric* em baixo e *open (add space)* em cima, com uma porta Floquet; Frequency Domain solver.
- **Resultado**: fase de S11 do modo TE(0,0) ou TM(0,0), referida à superfície do dielétrico.
- **Pontos**: cerca de 45 valores de ε<sub>r</sub>, de 1 até ~3,8× a ressonância de λ/4 (√ε<sub>r</sub>·h = λ/4); para 3,9 GHz e h = 1,524 mm isso é até ε<sub>r</sub> ≈ 600. Os valores são escolhidos com uma estimativa de linha de transmissão, para ficarem espaçados de ~8° na fase.
- **Ficheiros**: o projeto fica em `Estudo_Er/Curvas_Er_Fase/Celula_<curva>_P<Lx>x<Ly>mm_<data>.cst` e a curva é gravada em `Phase/` com o nome normal. Uma curva que já exista com esse nome é substituída (a app pede confirmação).

O nome da curva não inclui o tamanho da célula. Para um dielétrico homogéneo a fase não depende do período, desde que não haja modos de Floquet de ordem superior a propagar (período < λ/(1 + sin θ)).

## Validação no CST (Run CST Simulation)

Com **Run CST Simulation** marcado, o Calculate cria a RIS completa no CST (um material por ε<sub>r</sub>, onda plana com a incidência escolhida, monitor de campo distante) e lê o corte e o mapa 2D da RCS. Se já existir uma simulação com as mesmas características, a app pergunta se a usa ou se simula de novo. Os resultados ficam gravados em `.mat` ao lado do projeto e são carregados automaticamente no Calculate seguinte, sem abrir o CST.

As opções do solver estão no início da secção "Run CST Simulation" de `ris_cst.py`:

| Opção | Valor atual | Significado |
|---|---|---|
| `DIEL_SOLVER` | `"FD"` | Frequency Domain (`"TD"`: Time Domain; `"IE"`: I-solver) |
| `DIEL_REMOTO` | `True` | corre na máquina remota do CST Distributed Computing; `False` para correr neste PC |
| `DIEL_SIMETRIA` | `True` | usa simetria em y (metade do modelo) quando a RIS e a onda são simétricas |
| `FD_ORDEM`, `FD_SOLVER_LINEAR`, `FD_GPU` | `"Second"`, `"Direct"`, `True` | ordem dos elementos, solver linear e aceleração por GPU do FD |

O FD com ε<sub>r</sub> alto precisa de muita memória: uma RIS 10 × 10 com λ/2 de período pode ultrapassar os 32 GB.

## Estrutura

| Ficheiro / pasta | Conteúdo |
|---|---|
| `eris_app.py` | Interface (separadores de fase, curva, RIS Info, diagrama de radiação, mapa 2D e resumo) |
| `ris_core.py` | Cálculo: fase, δ ótimo, ε<sub>r</sub>, diagramas, lóbulos, RCS, curvas fase–ε<sub>r</sub>, leitura e gravação de resultados |
| `ris_cst.py` | Ligação ao CST por COM (pywin32): célula unitária, RIS com o dielétrico real, simulação e leitura do campo distante |
| `Phase/` | Curvas fase–ε<sub>r</sub> da célula unitária (`.txt`) |
| `Estudo_Er/Curvas_Er_Fase/` | Projetos CST da célula unitária `Celula_*.cst` (não estão no repositório) |
| `Estudo_Er/Validacao_CST/` | Projetos CST da RIS `ValDiel_*.cst` e resultados `.mat` (não estão no repositório) |

Para usar uma pasta `Estudo_Er` noutro sítio (por exemplo, uma que já tenha simulações), define a variável de ambiente `ERIS_PASTA_ESTUDO_ER` com o caminho dessa pasta.

## Notas

- A polarização é sempre horizontal.
- Os resultados CST (`.mat`) têm o mesmo formato da app MATLAB (struct `reg`), por isso as duas apps partilham as simulações.
- Os nomes dos projetos CST da RIS incluem o caso, M × N, o tamanho da célula, a frequência, h, a direção de reflexão e a data/hora, por exemplo `ValDiel_2bits_10x10_P25x25mm_3_9GHz_h1p524_Az30_El0_20261123_105932.cst`.
- O código ainda tem a validação com impedâncias de superfície (IBC, projetos `Val_*.cst`, I-solver), mas ela já não aparece na interface.
