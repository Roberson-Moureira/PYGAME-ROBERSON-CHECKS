# Colinha de Pygame (consulta da prova)

> **Só colinha de funções e comandos.** Não tem código de exercícios nem de checks (a regra da prova proíbe).
> Todo bloco abaixo (menos o resumo, que tem lugares para preencher) foi **executado de verdade** (pygame-ce 2.5.8, Python 3.14) e o resultado conferido.
> Atalho: aperte a tecla `.` na página do repositório no GitHub para abrir no modo VS Code.

## ⚡ Resumo de 1 página (olhe aqui primeiro)

> Não roda como está: `x`, `y`, `cor`... são **lugares para você preencher**. Cada linha tem a seção com os detalhes.

```python
import pygame
pygame.init()                                              # sempre antes de usar
window = pygame.display.set_mode((800, 600))               # (largura, altura): parêntese DUPLO
pygame.display.set_caption("Título")
fonte = pygame.font.Font(None, 40)                         # fonte: UMA vez, ANTES do loop
clock = pygame.time.Clock()
game = True
while game:
    delta_t = clock.tick(60) / 1000                        # segundos desde o último quadro
    for event in pygame.event.get():                       # 1º eventos
        if event.type == pygame.QUIT:                      # X da janela
            game = False
        if event.type == pygame.MOUSEBUTTONDOWN:           # clique: event.pos = (x, y)
            if pygame.Rect(x, y, larg, alt).collidepoint(event.pos):
                print("clicou")
        if event.type == pygame.KEYDOWN:                   # tecla: event.key
            if event.key == pygame.K_SPACE:
                print("espaço")
    window.fill((R, G, B))                                 # 2º fundo
    pygame.draw.rect(window, cor, (x, y, larg, alt))       # 3º desenho (espessura 0 = cheio; N = borda)
    pygame.draw.circle(window, cor, (cx, cy), raio)
    pygame.draw.line(window, cor, (x1, y1), (x2, y2), esp)
    pygame.draw.polygon(window, cor, [(x1, y1), (x2, y2), (x3, y3)])
    img = fonte.render("texto", True, cor)                 # texto: render...
    window.blit(img, (x, y))                               # ...e blit
    window.blit(img, img.get_rect(center=(cx, cy)))        # centralizado
    pygame.display.update()                                # 4º mostrar
pygame.quit()                                              # DEPOIS do while
```

| Preciso de... | Use | Seção |
|---|---|---|
| lista de objetos (dicionários) | `for o in lista:` e `o["chave"]`; crie a lista **antes** do loop | [8](#8-lista-de-dicionários-desenhar-vários-objetos) |
| sortear / somar | `random.sample(lista, 3)` · `sum(o["v"] for o in lista)` | [8](#8-lista-de-dicionários-desenhar-vários-objetos) |
| número no texto | `str(numero)` | [4](#4-texto) |
| código em funções | `inicializa`, `recebe_eventos` (ou `atualiza_estado`), `desenha`, `game_loop` | [9](#9-código-em-funções) |
| mover | `x += vx * delta_t` (teclado muda `vx`) | [10](#10-movimento-tempo-delta_t-e-colisão) |
| colisão | `a.colliderect(b)` · `rect.collidepoint(pos)` | [10](#10-movimento-tempo-delta_t-e-colisão) |
| deu erro | tabela de erros | [11](#11-erros-comuns) |

---

## Índice
1. [Esqueleto: janela + loop](#1-esqueleto-janela--loop)
2. [Cores RGB e coordenadas](#2-cores-rgb-e-coordenadas)
3. [Formas](#3-formas)
4. [Texto](#4-texto)
5. [Imagens (extra)](#5-imagens-extra)
6. [Clique do mouse](#6-clique-do-mouse)
7. [Teclado](#7-teclado)
8. [Lista de dicionários](#8-lista-de-dicionários-desenhar-vários-objetos)
9. [Código em funções](#9-código-em-funções)
10. [Movimento, tempo (`delta_t`) e colisão](#10-movimento-tempo-delta_t-e-colisão)
11. [Erros comuns](#11-erros-comuns)
12. [Anexo de estudo: cena completa](#12-anexo-de-estudo-cena-completa)
13. [Anexo de estudo: checks, ordem e dicas](#13-anexo-de-estudo-checks-ordem-e-dicas)

**Como rodar:** `python arquivo.py` no terminal (de dentro da pasta do projeto). Em **notebook Jupyter** o `while` do jogo **trava a célula** até você fechar a janela; feche no X e rode de novo.

---

## 1. Esqueleto: janela + loop

**Ordem obrigatória:** `import` → `pygame.init()` → `set_mode` → `set_caption` → loop → `pygame.quit()`.
Dentro do loop, **sempre nesta ordem:** eventos → `fill` (limpa) → desenha → `display.update()`.

```python
# ===== EX01 - Janela + loop principal (esqueleto de TODO jogo pygame) =====
import pygame                                   # 1) importa

pygame.init()                                   # 2) liga o pygame (sempre antes de usar)

window = pygame.display.set_mode((640, 480))    # 3) cria a janela: (largura, altura) -> DOIS parênteses
pygame.display.set_caption("Minha janela")      # 4) título da barra da janela

clock = pygame.time.Clock()                     # (opcional) controla os FPS
game = True                                     # 5) "o jogo está rodando?"

while game:                                     # ===== LOOP PRINCIPAL =====
    for event in pygame.event.get():            # a) pega TODOS os eventos do quadro
        if event.type == pygame.QUIT:           #    clicou no X da janela?
            game = False                        #    -> sai do while na próxima volta

    window.fill((30, 30, 30))                   # b) pinta o fundo (apaga o quadro anterior)
    # ... desenhe aqui (formas, texto, imagens) ...
    pygame.display.update()                     # c) MOSTRA o quadro na tela
    clock.tick(60)                              # d) no máximo 60 quadros por segundo

pygame.quit()                                   # 6) fecha o pygame ao sair do loop
```

Variante `while True` + `exit()` (estilo do notebook):

```python
# ===== EX01b - Mesma ideia, estilo "while True" + exit() =====
# (estilo mais curto; em notebook o while True TRAVA a célula até fechar a janela)
import pygame
from sys import exit

pygame.init()
window = pygame.display.set_mode((640, 480))
pygame.display.set_caption("while True")

while True:
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            pygame.quit()                       # fecha o pygame
            exit()                              # encerra o programa (sai do while True)

    window.fill((0, 0, 0))
    pygame.display.update()
```

| Comando | O que faz |
|---|---|
| `pygame.init()` | liga o pygame (sempre antes de usar) |
| `pygame.display.set_mode((L, A))` | cria a janela e **devolve a `Surface`** (`window`). Argumento = **uma tupla** `(largura, altura)` |
| `pygame.display.set_caption("x")` | título da janela |
| `pygame.event.get()` | lista de todos os eventos desde a última chamada |
| `event.type == pygame.QUIT` | clicou no X de fechar. **O pygame não fecha sozinho**: você muda `game = False` |
| `window.fill((R, G, B))` | pinta a janela inteira |
| `pygame.display.update()` | mostra o quadro desenhado |
| `pygame.time.Clock().tick(60)` | limita a 60 quadros por segundo |
| `pygame.quit()` | desliga o pygame |

---

## 2. Cores RGB e coordenadas

- **Cor** = tupla `(R, G, B)`, cada valor de `0` a `255`. `(0,0,0)` = preto, `(255,255,255)` = branco.
- **Origem `(0, 0)` = canto SUPERIOR ESQUERDO.** `x` cresce para a **direita**, `y` cresce para **baixo**.
- **Retângulo** = `(x, y, largura, altura)`, onde `(x, y)` é o canto superior esquerdo dele.
  Ex.: vértices (20,30), (30,30), (30,70), (20,70) → `pygame.Rect(20, 30, 10, 40)`.
- Centro da janela: `(LARGURA // 2, ALTURA // 2)`. Metade direita: `Rect(LARGURA // 2, 0, LARGURA // 2, ALTURA)`.

### ⚠️ O retângulo: `(x, y, largura, altura)` — SEMPRE nesta ordem

| posição | o que é | responde a |
|---|---|---|
| 1º `x` | coluna do canto de **cima à esquerda** (0 = borda esquerda) | "quanto pra direita?" |
| 2º `y` | linha do canto de **cima à esquerda** (0 = borda de cima) | "quanto pra baixo?" |
| 3º `largura` | quanto o retângulo **mede** de lado a lado | "quão largo?" |
| 4º `altura` | quanto o retângulo **mede** de cima a baixo | "quão alto?" |

- Os **dois primeiros** dizem **onde começa**. Os **dois últimos** dizem **quanto mede**. O 3º e o 4º **não** são onde termina.
- `x` vem **antes** de `y` (primeiro anda pro lado, depois desce). `x` é coluna, `y` é linha.
- Onde termina: lado direito = `x + largura`; lado de baixo = `y + altura`; centro = `(x + largura // 2, y + altura // 2)`.
- Tenho o início e o fim? `largura = fim_x - x` e `altura = fim_y - y`.
- Ex.: `Rect(100, 80, 150, 100)` começa em (100, 80) e termina em (250, 180).
- Mesma ordem em `janela.fill(cor, (x, y, larg, alt))` e `pygame.draw.rect(janela, cor, (x, y, larg, alt))`. O que muda é só onde vai a cor (e a janela, no `draw.rect`).
- **Antes de digitar:** escreva no rascunho os 4 números (x, y, largura, altura) de cada retângulo. Só depois passe para o código.

| Cor | Tupla | Cor | Tupla |
|---|---|---|---|
| preto | `(0, 0, 0)` | branco | `(255, 255, 255)` |
| vermelho | `(255, 0, 0)` | verde | `(0, 255, 0)` |
| azul | `(0, 0, 255)` | amarelo | `(255, 255, 0)` |
| ciano | `(0, 255, 255)` | magenta | `(255, 0, 255)` |
| laranja | `(255, 165, 0)` | roxo | `(128, 0, 128)` |
| cinza | `(128, 128, 128)` | marrom | `(139, 69, 19)` |
| rosa | `(255, 192, 203)` | azul-céu | `(135, 206, 235)` |

```python
# ===== EX02 - Cores RGB e coordenadas =====
import pygame

pygame.init()
LARGURA = 640
ALTURA = 480
window = pygame.display.set_mode((LARGURA, ALTURA))
pygame.display.set_caption("Cores e coordenadas")

# Cor = tupla (R, G, B), cada valor de 0 a 255
PRETO = (0, 0, 0)
BRANCO = (255, 255, 255)
VERMELHO = (255, 0, 0)
VERDE = (0, 255, 0)
AZUL = (0, 0, 255)
AMARELO = (255, 255, 0)
CIANO = (0, 255, 255)
MAGENTA = (255, 0, 255)
LARANJA = (255, 165, 0)
ROXO = (128, 0, 128)
CINZA = (128, 128, 128)

paleta = [VERMELHO, LARANJA, AMARELO, VERDE, CIANO, AZUL, ROXO, MAGENTA]

game = True
while game:
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            game = False

    window.fill(PRETO)                                      # fundo inteiro

    # Origem (0, 0) = canto SUPERIOR ESQUERDO. x -> direita, y -> para BAIXO.
    # Retângulo = (x, y, largura, altura), onde (x, y) é o canto superior esquerdo dele.
    for i in range(len(paleta)):                            # 8 quadrados 60x60 lado a lado
        pygame.draw.rect(window, paleta[i], (20 + i * 75, 20, 60, 60))

    # fill com 2º argumento pinta SÓ aquela região: metade direita, de baixo da paleta até o fim
    window.fill(CINZA, pygame.Rect(LARGURA // 2, 100, LARGURA // 2, ALTURA - 100))

    # os 4 cantos e o centro da janela
    pygame.draw.circle(window, BRANCO, (0, 0), 12)                  # sup. esquerdo
    pygame.draw.circle(window, BRANCO, (LARGURA, 0), 12)            # sup. direito
    pygame.draw.circle(window, BRANCO, (0, ALTURA), 12)             # inf. esquerdo
    pygame.draw.circle(window, BRANCO, (LARGURA, ALTURA), 12)       # inf. direito
    pygame.draw.circle(window, VERMELHO, (LARGURA // 2, ALTURA // 2), 12)   # centro

    pygame.display.update()

pygame.quit()
```

`window.fill(cor, retangulo)` com 2º argumento pinta **só aquela região**.

---

## 3. Formas

Todas começam com `pygame.draw.` e recebem `(superficie, cor, ...)`. **Espessura `0` (padrão) = preenchido**; maior que 0 = só o contorno.

| Forma | Assinatura | Argumentos |
|---|---|---|
| retângulo | `pygame.draw.rect(window, cor, (x, y, larg, alt), espessura=0, border_radius=0)` | `(x, y)` = canto sup. esq.; `border_radius` arredonda os cantos |
| círculo | `pygame.draw.circle(window, cor, (cx, cy), raio, espessura=0)` | `(cx, cy)` = **centro**; raio = metade do diâmetro |
| linha | `pygame.draw.line(window, cor, (x1, y1), (x2, y2), espessura=1)` | ponto inicial, ponto final |
| elipse | `pygame.draw.ellipse(window, cor, (x, y, larg, alt), espessura=0)` | cabe dentro do retângulo dado |
| polígono | `pygame.draw.polygon(window, cor, [(x1, y1), (x2, y2), ...], espessura=0)` | lista de vértices **na ordem de contorno** (≥ 3) |
| objeto Rect | `pygame.Rect(x, y, larg, alt)` | tem `.center`, `.right`, `.bottom`, `.x`, `.y`, `.width`, `.height` |

```python
# ===== EX03 - Formas: rect, circle, line, ellipse, polygon =====
import pygame

pygame.init()
window = pygame.display.set_mode((640, 480))
pygame.display.set_caption("Formas")

BRANCO = (255, 255, 255)
VERMELHO = (255, 0, 0)
VERDE = (0, 200, 0)
AZUL = (0, 0, 255)
AMARELO = (255, 255, 0)
ROXO = (128, 0, 128)

game = True
while game:
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            game = False

    window.fill((20, 20, 40))

    # RETÂNGULO: pygame.draw.rect(superficie, cor, (x, y, largura, altura), espessura=0)
    pygame.draw.rect(window, VERMELHO, (30, 30, 120, 80))              # preenchido
    pygame.draw.rect(window, BRANCO, (180, 30, 120, 80), 4)            # só a borda (espessura 4)
    pygame.draw.rect(window, AZUL, (330, 30, 120, 80), 0, 20)          # cantos arredondados (raio 20)
    caixa = pygame.Rect(480, 30, 120, 80)                              # objeto Rect também serve
    pygame.draw.rect(window, VERDE, caixa)

    # CÍRCULO: pygame.draw.circle(superficie, cor, (centro_x, centro_y), raio, espessura=0)
    pygame.draw.circle(window, AMARELO, (90, 200), 50)                 # preenchido (raio 50)
    pygame.draw.circle(window, BRANCO, (240, 200), 50, 5)              # só o contorno

    # LINHA: pygame.draw.line(superficie, cor, (x1, y1), (x2, y2), espessura=1)
    pygame.draw.line(window, VERMELHO, (330, 150), (450, 250), 6)      # diagonal grossa
    pygame.draw.line(window, BRANCO, (480, 200), (600, 200))           # horizontal fina

    # ELIPSE: pygame.draw.ellipse(superficie, cor, (x, y, largura, altura), espessura=0)
    pygame.draw.ellipse(window, ROXO, (30, 290, 160, 80))              # cabe dentro do retângulo dado

    # POLÍGONO: pygame.draw.polygon(superficie, cor, [(x1, y1), (x2, y2), ...], espessura=0)
    pygame.draw.polygon(window, VERDE, [(300, 380), (360, 290), (420, 380)])             # triângulo
    pygame.draw.polygon(window, AMARELO, [(480, 290), (560, 330), (520, 400), (460, 370)])  # 4 vértices

    pygame.display.update()

pygame.quit()
```

---

## 4. Texto

Texto **também é desenhado**. A ordem certa é sempre **3 passos**:

1. **Criar a fonte** (uma vez, **antes** do loop): `pygame.font.Font(None, tamanho)` (ou `Font("arquivo.ttf", tamanho)` / `SysFont("arial", tamanho)`).
2. **Renderizar** (vira uma imagem): `fonte.render(texto, True, cor)` (4º argumento opcional = cor de fundo).
3. **Desenhar** na tela: `window.blit(imagem, (x, y))`, com `(x, y)` = canto superior esquerdo do texto.

Número precisa virar `str`: `"Pontos: " + str(pontos)`.
Centralizar: `window.blit(img, img.get_rect(center=(x, y)))`. Canto inferior direito: `img.get_rect(bottomright=(L - 10, A - 10))`.

```python
# ===== EX04 - Texto: Font -> render -> blit =====
import pygame

pygame.init()                                   # o módulo de fontes precisa do init
window = pygame.display.set_mode((640, 480))
pygame.display.set_caption("Texto")

BRANCO = (255, 255, 255)
AMARELO = (255, 255, 0)
AZUL = (0, 0, 255)

# 1) CRIAR A FONTE (uma vez, ANTES do loop): Font(arquivo_ou_None, tamanho)
fonte_grande = pygame.font.Font(None, 72)       # None = fonte padrão do pygame
fonte_pequena = pygame.font.SysFont("arial", 28)  # fonte instalada no sistema

# 2) RENDERIZAR (vira uma imagem/Surface): fonte.render(texto, suavizar, cor, fundo=None)
titulo = fonte_grande.render("HELLO WORLD", True, AMARELO)
legenda = fonte_pequena.render("x=50, y=30", True, BRANCO)
com_fundo = fonte_pequena.render("com fundo azul", True, BRANCO, AZUL)
pontos = 1500
placar = fonte_pequena.render("Pontos: " + str(pontos), True, BRANCO)   # número precisa virar str

game = True
while game:
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            game = False

    window.fill((20, 20, 40))

    # 3) DESENHAR NA TELA: window.blit(imagem_do_texto, (x, y))  -> (x, y) = canto sup. esquerdo do texto
    window.blit(legenda, (50, 30))
    window.blit(com_fundo, (50, 80))
    window.blit(placar, (400, 30))

    # CENTRALIZAR: pegue o retângulo da imagem e diga onde fica o centro dele
    ret = titulo.get_rect(center=(320, 240))
    window.blit(titulo, ret)

    # canto inferior direito: ancore pelo canto de baixo-direita
    ret2 = placar.get_rect(bottomright=(630, 470))
    window.blit(placar, ret2)

    pygame.display.update()

pygame.quit()
```

---

## 5. Imagens (extra)

`pygame.image.load("caminho")` **uma vez, antes do loop** → `Surface`. Depois `window.blit(imagem, (x, y))` dentro do loop.
`pygame.transform.scale(imagem, (larg, alt))` redimensiona. Este exemplo precisa rodar **dentro da pasta do repositório** (existe `assets/`).

```python
# ===== EX06 - Imagem e fonte de ARQUIVO (rode de DENTRO da pasta do repositório, onde existe assets/) =====
import pygame

pygame.init()
window = pygame.display.set_mode((640, 480))
pygame.display.set_caption("Imagem e fonte de arquivo")

# IMAGEM: carregue UMA vez antes do loop. load() devolve uma Surface.
nave = pygame.image.load("assets/img/playerShip1_orange.png")
nave = pygame.transform.scale(nave, (100, 75))        # redimensiona para (largura, altura)

# FONTE DE ARQUIVO .ttf
fonte = pygame.font.Font("assets/font/PressStart2P.ttf", 16)
texto = fonte.render("SCORE 0042", True, (255, 255, 255))

game = True
while game:
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            game = False

    window.fill((10, 10, 30))
    window.blit(nave, (270, 200))                      # (x, y) = canto superior esquerdo da imagem
    window.blit(texto, (20, 20))
    pygame.display.update()

pygame.quit()
```

---

## 6. Clique do mouse

O clique chega como **evento**, dentro do `for event in pygame.event.get()`. Passos:
1. `event.type == pygame.MOUSEBUTTONDOWN` (apertou um botão do mouse);
2. `event.pos` é a posição do clique: tupla `(x, y)`;
3. `retangulo.collidepoint(event.pos)` diz se o clique caiu **dentro** do retângulo (`True`/`False`).

| O que | Como |
|---|---|
| botão apertado / solto | `pygame.MOUSEBUTTONDOWN` / `pygame.MOUSEBUTTONUP` |
| qual botão | `event.button`: `1` esquerdo, `2` meio, `3` direito |
| onde clicou | `event.pos` → `(x, y)` |
| posição do mouse agora (sem evento) | `pygame.mouse.get_pos()` |
| área clicável | `pygame.Rect(x, y, larg, alt)` + `.collidepoint((x, y))` |

```python
# ===== Clique do mouse: botão que imprime quando clicado =====
import pygame

pygame.init()
window = pygame.display.set_mode((640, 480))
pygame.display.set_caption("Clique")

botao = pygame.Rect(200, 150, 240, 120)          # área clicável: (x, y, largura, altura)

game = True
while game:
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            game = False
        if event.type == pygame.MOUSEBUTTONDOWN:         # 1) apertou o mouse?
            if botao.collidepoint(event.pos):            # 2) o clique caiu dentro do botão?
                print("clicou no botão")                 # 3) faça algo (clicar fora não faz nada)

    window.fill((255, 255, 255))
    pygame.draw.rect(window, (0, 120, 255), botao)       # desenha a MESMA área que testa o clique
    pygame.display.update()

pygame.quit()
```

---

## 7. Teclado

Tecla também é **evento**, dentro do `for event in pygame.event.get()`:
- `event.type == pygame.KEYDOWN` (apertou) e `pygame.KEYUP` (soltou);
- `event.key` diz **qual** tecla: compare com `pygame.K_...`.

| Tecla | Constante | Tecla | Constante |
|---|---|---|---|
| setas | `K_LEFT` `K_RIGHT` `K_UP` `K_DOWN` | espaço | `K_SPACE` |
| letras | `K_a` `K_d` `K_w` `K_s` | Enter | `K_RETURN` |
| Esc | `K_ESCAPE` | números | `K_1` `K_2` ... |

- **Um aperto = uma ação** (atirar, pular, trocar de tela): use `KEYDOWN`.
- **Segurar = ação contínua** (andar): o teclado muda a **velocidade** (`KEYDOWN` liga, `KEYUP` zera) ou consulte `pygame.key.get_pressed()[pygame.K_LEFT]` a cada quadro (`True` enquanto estiver apertada).

```python
# ===== Teclado: KEYDOWN imprime; ESC fecha =====
import pygame

pygame.init()
window = pygame.display.set_mode((640, 480))
pygame.display.set_caption("Teclado")

game = True
while game:
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            game = False
        if event.type == pygame.KEYDOWN:                 # apertou uma tecla
            if event.key == pygame.K_SPACE:              # qual tecla?
                print("espaço")
            if event.key == pygame.K_ESCAPE:
                game = False

    window.fill((255, 255, 255))
    pygame.display.update()

pygame.quit()
```

---

## 8. Lista de dicionários (desenhar vários objetos)

Quando a prova entrega **vários objetos** (quadrados, bolas...), eles vêm como **lista de dicionários**: uma **lista** `[ ]` em que cada item é um **dicionário** `{ }`, e cada dicionário é **um objeto**.

### Anatomia

| Parte | Exemplo | Como ler |
|---|---|---|
| dicionário (um objeto) | `{"nome": "azul", "cor": (0, 80, 255), "x": 40, "y": 40}` | pares `"chave": valor`; a chave diz **o que é** o dado |
| valor de uma chave | `objeto["cor"]` → `(0, 80, 255)` | chave **entre colchetes**, com aspas |
| lista | `objetos = [ {...}, {...}, {...} ]` | itens separados por vírgula |
| um item da lista | `objetos[0]` (o 1º; a contagem começa em 0) | devolve **um dicionário** |
| um valor dentro de um item | `objetos[0]["cor"]` | primeiro o item, depois a chave |
| quantidade de itens | `len(objetos)` | `3` |
| percorrer todos | `for objeto in objetos:` | uma volta por item; `objeto` é **um** dicionário por vez |

```python
# Sem pygame: veja como a lista e o for funcionam (rode para entender)
objetos = [
    {"nome": "verde", "x": 40},
    {"nome": "azul", "x": 240},
]
print(objetos[0])             # {'nome': 'verde', 'x': 40}   -> um dicionário
print(objetos[1]["nome"])     # azul                          -> um valor
print(len(objetos))           # 2
for objeto in objetos:        # 2 voltas
    print(objeto["nome"], objeto["x"])
```

### Onde cada coisa fica no programa

| O que | Onde |
|---|---|
| criar a lista (ou chamar a função que a devolve) | **antes** do `while`, **uma vez só** |
| `for objeto in lista:` que **desenha** | **dentro** do `while`, **depois** do `fill` e antes do `update` |
| `for objeto in lista:` que **testa o clique** | dentro do `if event.type == pygame.MOUSEBUTTONDOWN` |

### Dicas

- O código dentro do `for` é escrito **uma vez** e vale para todos. Para um objeto a mais, é só uma linha na lista; o resto não muda.
- A mesma lista serve para desenhar, escrever o número e saber em qual clicou.
- Retângulo a partir do dicionário: `(o["x"], o["y"], lado, lado)`, **quatro números soltos** (não `(o["coordenada"], lado, lado)`); ou `pygame.Rect(o["x"], o["y"], o["largura"], o["altura"])`.
- Número vira texto com `str(...)`. Sortear sem repetir: `random.sample(lista, 3)`. Somar um campo: `sum(o["valor"] for o in lista)`.
- Erros típicos: `lista["x"]` em vez de `objeto["x"]` (faltou o `for`); chave com nome diferente (`KeyError`); lista criada **dentro** do `while` (os objetos mudam a cada quadro).

```python
# ===== Lista de dicionários: desenha todos e reage ao clique em cada um =====
import pygame

pygame.init()
window = pygame.display.set_mode((640, 480))
pygame.display.set_caption("Botões")
fonte = pygame.font.Font(None, 40)                       # fonte criada UMA vez, antes do loop

botoes = [                                               # lista criada UMA vez, antes do loop
    {"nome": "verde", "cor": (0, 160, 0), "x": 40, "y": 40, "largura": 160, "altura": 100},
    {"nome": "azul", "cor": (0, 80, 255), "x": 240, "y": 40, "largura": 160, "altura": 100},
    {"nome": "roxo", "cor": (140, 0, 160), "x": 140, "y": 200, "largura": 160, "altura": 100},
]

game = True
while game:
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            game = False
        if event.type == pygame.MOUSEBUTTONDOWN:
            for b in botoes:                                         # testa um por um
                area = pygame.Rect(b["x"], b["y"], b["largura"], b["altura"])
                if area.collidepoint(event.pos):
                    print("clicou no botão", b["nome"])

    window.fill((255, 255, 255))
    for b in botoes:                                                 # desenha um por um
        area = pygame.Rect(b["x"], b["y"], b["largura"], b["altura"])
        pygame.draw.rect(window, b["cor"], area)
        texto = fonte.render(b["nome"], True, (255, 255, 255))
        window.blit(texto, texto.get_rect(center=area.center))       # texto no centro do botão
    pygame.display.update()

pygame.quit()
```

---

## 9. Código em funções

É a estrutura dos handouts do curso (nível **Proficiente** da prova): o `while` fica enxuto e cada tarefa vira uma função. Só o **conteúdo** das funções muda de um jogo para outro.

| Função | Faz | Devolve |
|---|---|---|
| `inicializa()` | `pygame.init()`, cria a janela, carrega fontes/imagens **uma vez** | a janela (e os recursos, se precisar) |
| `recebe_eventos()` (ou `atualiza_estado()`) | trata os eventos do quadro | `False` se chegou o `QUIT`, senão `True` |
| `desenha(window, ...)` | `fill`, formas, texto, `display.update()` | nada |
| `game_loop(window, ...)` | `while` que chama as duas anteriores | nada |

Quem **precisa** de um dado deve **recebê-lo como parâmetro** (a função não enxerga as variáveis de fora). E é o `main` no final que liga tudo.

```python
# ===== Esqueleto em funções (troque só o conteúdo) =====
import pygame


def inicializa():
    pygame.init()
    window = pygame.display.set_mode((640, 480))
    pygame.display.set_caption("Em funções")
    return window


def recebe_eventos():
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            return False          # avisa o game_loop para parar
    return True


def desenha(window):
    window.fill((30, 30, 30))
    # ... formas, texto, imagens ...
    pygame.display.update()


def game_loop(window):
    game = True
    while game:
        game = recebe_eventos()
        desenha(window)


window = inicializa()
game_loop(window)
pygame.quit()                     # DEPOIS do loop, nunca dentro dele
```

---

## 10. Movimento, tempo (`delta_t`) e colisão

**Movimento:** posição nova = posição + velocidade × `delta_t`. A velocidade é em **pixels por segundo**; o teclado só **muda a velocidade**, quem move é o loop.
**Tempo:** `delta_t = clock.tick(60) / 1000` (segundos desde o quadro anterior; o `tick` também limita a 60 FPS). Assim a velocidade não depende do computador.
**Posição fracionária:** guarde `x` como número (pode ser decimal) e copie para o `Rect` com `round(x)`; o `Rect` só aceita inteiros.

| Colisão | Como |
|---|---|
| retângulo × retângulo | `a.colliderect(b)` (`True` se encostam/sobrepõem) |
| ponto × retângulo | `retangulo.collidepoint((x, y))` |
| círculo × círculo | `math.hypot(x1 - x2, y1 - y2) < raio1 + raio2` (`import math`) |
| bordas da tela | `rect.left < 0`, `rect.right > LARGURA`, `rect.top < 0`, `rect.bottom > ALTURA` |

```python
# ===== Movimento com delta_t + colisão (setas movem; muda de cor ao colidir) =====
import pygame

pygame.init()
window = pygame.display.set_mode((640, 480))
pygame.display.set_caption("Movimento")
clock = pygame.time.Clock()

jogador = pygame.Rect(50, 210, 60, 60)
parede = pygame.Rect(400, 150, 80, 200)
x = float(jogador.x)                       # posição "de verdade" (decimal)
vx = 0                                     # velocidade em pixels por segundo

game = True
while game:
    delta_t = clock.tick(60) / 1000        # segundos desde o último quadro

    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            game = False
        if event.type == pygame.KEYDOWN:               # teclado muda a VELOCIDADE
            if event.key == pygame.K_RIGHT:
                vx = 200
            if event.key == pygame.K_LEFT:
                vx = -200
        if event.type == pygame.KEYUP:
            if event.key in (pygame.K_LEFT, pygame.K_RIGHT):
                vx = 0

    x += vx * delta_t                      # posição = posição + velocidade * tempo
    jogador.x = round(x)                   # Rect só aceita inteiro
    if jogador.left < 0:                   # não sai pela esquerda
        jogador.left = 0
        x = float(jogador.x)

    colidiu = jogador.colliderect(parede)  # rect x rect

    window.fill((255, 255, 255))
    pygame.draw.rect(window, (0, 0, 0), parede)
    pygame.draw.rect(window, (255, 0, 0) if colidiu else (0, 120, 255), jogador)
    pygame.display.update()

pygame.quit()
```

---

## 11. Erros comuns

| Sintoma | Causa provável |
|---|---|
| `TypeError: size must be two numbers` | faltou o **parêntese duplo**: `set_mode((640, 480))` (é uma tupla) |
| `TypeError: center argument must be a pair of numbers` | o centro do círculo precisa ser tupla: `circle(window, cor, (x, y), raio)` |
| Janela abre e **fecha na hora** | o programa acabou; falta o `while` do loop |
| Janela **trava** / não fecha | tratou `QUIT` mas não saiu do `while` (`game = False` ou `exit()`) |
| Janela **preta** ou desenho some | esqueceu `pygame.display.update()`, ou desenhou **antes** do `fill` |
| Forma no lugar errado | confundiu `(x, y)` com `(y, x)`; lembre: `y` cresce **para baixo** |
| Texto não aparece | esqueceu o `blit` (só `render` não desenha), ou criou/`render`izou depois do `update` |
| `font module not available` / `No module named 'pygame.font'` | pygame instalado **sem fontes** (acontece no Python 3.14). Solução: `pip uninstall pygame` e `pip install pygame-ce` |
| `FileNotFoundError` em `assets/...` | rodou de fora da pasta do repositório; entre na pasta antes |
| `Rect` com tamanho errado | o 3º e 4º valores são **largura e altura**, não o canto oposto |
| Quadrante pintado no lugar errado / um canto ficou preto | trocou `x` e `y` no `Rect`, ou usou `meio_y` onde era `meio_x`. Coluna da esquerda: `x = 0`. Linha de baixo: `y = altura // 2` |
| Clicou e nada aconteceu | testou `collidepoint` fora do `if event.type == pygame.MOUSEBUTTONDOWN`, ou o `Rect` não é o mesmo que foi desenhado |
| `TypeError: list indices must be integers` / `KeyError` | em lista de dicionários: `lista["x"]` em vez de `objeto["x"]` (faltou o `for objeto in lista`), ou chave digitada errada |
| Os objetos mudam de lugar a cada quadro | a lista foi criada **dentro** do `while`; crie **antes** do loop |
| `NameError` dentro de uma função | a função não enxerga variáveis de fora: passe como **parâmetro** |
| O objeto não anda (velocidade pequena) | `Rect` só guarda **inteiro**: `rect.x += 0.4` não muda nada. Guarde `x` decimal e copie `rect.x = round(x)` |
| O objeto anda rápido demais / depende do computador | faltou `delta_t`: `x += vx * delta_t`, com `delta_t = clock.tick(60) / 1000` |
| `pygame.error: display Surface quit` / `Surface is not initialized` | chamou `pygame.quit()` **dentro** do loop; ele fica **depois** do `while` |


---

> **As seções 12 e 13 são só para estudar; na prova você não precisa delas.**

## 12. Anexo de estudo: cena completa

Janela + cores + formas + texto juntos (um desenho de casa):

```python
# ===== EX05 - Tudo junto: uma cena (janela + cores + formas + texto) =====
import pygame

pygame.init()
window = pygame.display.set_mode((600, 400))
pygame.display.set_caption("Minha casa")

CEU = (135, 206, 235)
GRAMA = (34, 139, 34)
PAREDE = (255, 228, 181)
TELHADO = (178, 34, 34)
PORTA = (139, 69, 19)
SOL = (255, 220, 0)
PRETO = (0, 0, 0)

fonte = pygame.font.Font(None, 48)
texto = fonte.render("Minha casa", True, PRETO)

game = True
while game:
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            game = False

    window.fill(CEU)                                              # céu
    pygame.draw.rect(window, GRAMA, (0, 300, 600, 100))           # chão: y de 300 até 400
    pygame.draw.circle(window, SOL, (520, 70), 40)                # sol
    pygame.draw.rect(window, PAREDE, (200, 180, 200, 120))        # parede: canto (200,180), 200x120
    pygame.draw.polygon(window, TELHADO, [(180, 180), (300, 100), (420, 180)])   # telhado
    pygame.draw.rect(window, PORTA, (280, 230, 40, 70))           # porta
    pygame.draw.line(window, PRETO, (0, 300), (600, 300), 3)      # linha do horizonte
    window.blit(texto, texto.get_rect(center=(300, 40)))          # título centralizado no topo

    pygame.display.update()

pygame.quit()
```

---

## 13. Anexo de estudo: checks, ordem e dicas

Fluxo oficial: **um repositório** (GitHub Classroom), o `jogo.py` vai crescendo até virar um jogo de nave. Ao concluir cada check:
commit com a mensagem **"Check N"** + `push` + mostrar a um professor. Cada check validado **antes da prova** vale **+0,1** (máx. +1,0).
> ⚠️ A página do curso mostra "Data limite: 14/04/2026 às 18h30". Confirme com o professor se esse prazo vale para a sua prova.

| # | O que pede (resumo) | Fazer depois do handout | Seção desta colinha |
|---|---|---|---|
| 1 | Janela com fundo **preto** que fecha ao clicar no X | 02. Criando uma janela | [1](#1-esqueleto-janela--loop) |
| 2 | Desenhar a **nave** (imagem), **estrelas** (círculos brancos, posição e tamanho aleatórios) e o fundo `starfield.png`; redimensionar com `transform.scale` | 03. Desenhando imagens | [3](#3-formas), [5](#5-imagens-extra), `random` |
| 3 | Texto de **vidas** no canto sup. esquerdo com a fonte `PressStart2P.ttf` (um coração por vida, 3 no início) | 03. Desenhando texto | [4](#4-texto), [5](#5-imagens-extra) |
| 4 | Texto com o **FPS** no canto inferior direito | 05. Física: lidando com o tempo | [4](#4-texto), `Clock.get_fps()` |
| 5 | **Mover a nave** com o teclado (o teclado muda a **velocidade**; a posição é atualizada pela velocidade) | 05. Física: MRU | handout 04 (eventos) |
| 6 | **Meteoros** caindo; colisão tira 1 vida; 0 vidas fecha o jogo | 06. Colisões | handout 06 |
| 7 | **Música** de fundo e **som de tiro** com ESPAÇO | 07. Som | handout 07 |
| 8 | Refatorar em **classes** e **telas** (início, jogo, game over) com `Sprite` e `Group` | 08. Classes | handout 08 |
| 9 | **Tiro** (classe `Tiro`) que destrói meteoro | todos os handouts | handouts 06 e 08 |
| 10 | **Explosão** animada (classe `Explosao`) | todos os handouts | handout 08 |

**Estrutura sugerida (opcional) para treinar sem estragar o repositório oficial:** deixe `jogo.py` como a versão "oficial" e guarde uma cópia de cada check em `checks/check_01.py`, `checks/check_02.py`... Rode com `python checks/check_01.py` **a partir da raiz do repositório** (para o caminho `assets/...` funcionar).

---
