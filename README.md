# Art Book Next para ArcherOS (R36S, 640×480) — 2.5

## Instalar
Substitua a pasta `ArtBookNext-ArcherOS` em `archr-launcher/themes/`
(Samba: compartilhamento `config`; SSH: `/storage/.config/archr-launcher/themes/`).
Depois: Configurações > Aparência > Tema > Art Book Next (ArcherOS).

## Onde mudar (Configurações > Aparência)
- **Visualização** (tela de jogos; vale para todos os sistemas):
  Art Book, Grade de capas, Fileira (row), Lista completa, Roda, Cinema,
  Estante, TV. Todas tocam o vídeo do jogo (com "Vídeo de prévia" ligado).
- **Opções do tema**:
  - Tema e fundo: Estrelas, Escuro, Claro, Mosaico, Mosaico claro,
    Videogames claro e Ondas.
  - Cor dos desenhos do fundo: Original ou outra cor (só nos fundos com desenho).
  - Espaço entre imagens: Padrão, Menor, Super compacto.
  - Ocultar relógio: Sim (padrão) ou Não.
  - Ocultar bateria: Sim ou Não (padrão).
  - Estilo do menu: Art Book (padrão) ou Console pixelado.
  - Informações do jogo: Ligadas (padrão) ou Desligadas.
- **Fundo** (opção do próprio ArcherOS): deixe "Do tema" ou escolha qualquer
  cor. Ela aparece por baixo dos desenhos do tema.

## Trocar imagens
- `arts/`: imagens dos sistemas (202×480, recorte diagonal).
- `logos/<id>.png` (424×106). `fundos/*.png` (640×480; branco com transparência,
  colorido pelo tema).
- Archer Player: `Archer Player.png` e `archer-player.png`. Files: `arquivos.png` e `files.png`.

## Observações
- Testado no PC com o launcher 0.18.7 (ArcherOS 3.3.1) e 0.20.2; não testado no aparelho.
- O app Files só existe a partir do launcher 0.20.0.

## Créditos e licença
Art Book Next, de Anthony Caccese (anthonycaccese/art-book-next-es), e o port para ArkOS
(nkahoang/es-theme-art-book-next-arkos). Licença CC BY-NC-SA: manter os créditos,
uso não comercial e compartilhar sob a mesma licença.
Logos originais de Dan Patrick; fontes Oxygen (Vernon Adams) e Changa One (Eduardo Tunni).
Imagens de jogos e marcas pertencem aos respectivos donos.
Adaptações: conversão para theme.toml, opções e visualizações, fundos, artes e logos de Archer Player e Files, ícones de bateria.

## Créditos das imagens pixeladas
- `arts-pixel/`: pixel art desenhada para este tema (controles e aparelhos
  de cada sistema, fundo em cor sólida), mesma licença CC BY-NC-SA 4.0.
