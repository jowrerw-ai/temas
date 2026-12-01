# Temas extras · addon de temas para o Azul Groove Music

30 temas de cores para o Azul Groove Music. É um addon do tipo `temas`: **só muda as cores do app**, não roda nenhum programa e não acessa a internet. Novos temas entram por aqui, sem precisar de um app novo.

A imagem `previa-temas.png` mostra como cada tema deve ficar (é uma simulação feita com a mesma conta de cores do app; no app, os detalhes podem variar um pouco).

## Instalar (o jeito mais simples)
1. Abra o `manifest.json` deste addon no Bloco de Notas e copie **tudo** (Ctrl+A, Ctrl+C).
2. No app: Configurações → **Addons** → cole na caixa → **Instalar** → confirme.
3. Depois: Configurações → **Aparência** → cor de destaque/temas → clique no tema para aplicar na hora.

## Instalar pelo GitHub (para receber atualizações)
1. Suba esta pasta num repositório (ex.: `usuario/azulgroove-temas`).
2. Crie um **Release** (qualquer tag, como `v1.0.0`) e anexe o `manifest.json` nele.
3. No app, cole `usuario/azulgroove-temas` em Configurações → Addons → Instalar.
4. Para publicar temas novos: aumente a `versao` no manifest, crie um release novo com o manifest anexado e use **Procurar atualização** no app.

## Os temas
Pôr do sol, Floresta, Oceano profundo, Rosa neon, Roxo galáxia, Vinho, Dourado, Menta, Lava, Preto puro, Grafite, Cyberpunk, Aurora boreal, Café, Cereja, Lavanda, Esmeralda, Safira, Tangerina, Limão, Gelo ártico, Sakura, Matrix, Vaporwave, Brasil, Meia-noite, Carmesim, Cobre, Neblina e Hortelã gelada.

## Criar ou mudar um tema
Cada tema é um bloco na lista `temas` do `manifest.json`:

```json
{ "id": "meu-tema", "nome": "Meu tema", "cor1": "#FF6B35", "cor2": "#FFC857", "fundo": "#7B3FE4", "escuro": 0.8 }
```

| Campo | O que é |
|---|---|
| `id` | letras minúsculas, números e hífen (até 30). Não pode repetir dentro do addon |
| `nome` | nome mostrado no app (até 30 letras) |
| `cor1` | destaque principal: botões, barras, chaves liga/desliga. Formato `#RRGGBB` |
| `cor2` | destaque claro: letras de destaque e brilhos. Escolha uma cor clara, para dar leitura no fundo escuro |
| `fundo` | (opcional) cor que dá o **tom** do fundo. Sem ela, o fundo usa a `cor1` |
| `escuro` | (opcional) de 0,2 a 1. Menor = fundo mais escuro; 1 = igual ao fundo normal do app |

Dicas:
- Do `fundo`, o app aproveita só o **matiz e a saturação**, não o brilho: o brilho vem do `escuro`. Cor bem saturada dá um fundo bem colorido; cinza (`#808080`) dá um fundo neutro. É assim que o "Preto puro" fica quase preto (`escuro` 0,2).
- Para o fundo ter uma cor diferente dos botões (como no "Brasil": verde e amarelo com fundo azul), use `fundo`.
- Máximo de 40 temas por addon.
- Depois de editar, aumente a `versao` (ex.: 1.0.1) e instale de novo. Colando o JSON, o app atualiza o addon que já existe.

## Capa
O manifest traz uma capa (campo `capa`: uma grade com as cores de nove temas) que aparece no cartão do addon em Configurações → Addons. Para usar outra foto, converta a imagem para base64 e cole no campo (veja **Capa do addon** no `ADDONS.md`).

## Remover
Configurações → Addons → Remover. Se o tema em uso era deste addon, o app volta para a cor de destaque normal.
