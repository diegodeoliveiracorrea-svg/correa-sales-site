# Padrão visual · Corrêa Sales (posts do Instagram e Facebook)

Este é o padrão oficial dos posts. Qualquer pessoa ou agente que for criar arte segue este arquivo.

<!-- DIRETRIZES-INICIO -->
## 0. Diretrizes de conteúdo da semana (Líder de marketing, 07/12/2026)

Valem para posts, cards de compartilhar e Reels de 07 a 13/12. Atualizadas toda segunda pela rotina "Líder de marketing".
- Públicos: quem tem funcionário (escala 5x2 na qua 16/12; 2ª parcela do 13º até sex 18/12), comércio com ICMS atrasado no RJ (pedido até qua 23/12) e quem pensa em trocar de contador em janeiro.
- Gancho: AFIRMAÇÃO com prazo em dias ou valor em reais, sem abrir com pergunta. Dado de 30/11 a 03/12: "Faltam 16 dias" fez 122 contas (Reels) e a Agenda, 15; os 4 que abriram com pergunta fizeram de 3 a 13.
- Hashtags: NO MÁXIMO 5, só #saojoaodemeriti #duquedecaxias #belfordroxo #baixadafluminense #riodejaneiro (limite de 5 por post noticiado desde dez/2025; usávamos 10 ou 11). O tema vai escrito na 1ª linha da legenda.
- Legenda até 600 caracteres: não aumentou o alcance (13 e 3 contas), mas fica pela clareza. Último card = checklist para salvar, 3 itens com data e dia da semana.
- Pilares: Faz a conta (13º) e Quem cuida da sua empresa (documentos para trocar de contador em janeiro). Prazo que vale dinheiro já tem 2 posts (07 e 08/12): não repetir.
- Ritmo: seg, ter, qua, qui e sex; não deixar 3 dias sem post. Carrossel às 12h; Reels às 18h30; story do post às 13h.
- Teste da semana: 1 carrossel às 18h30 (sex 11/12, conta do 13º) contra a média de 8,5 contas dos 4 das 12h. Medir alcance, envios e salvamentos 48 h depois.
- Reels (qui 10/12, 18h30, 20 a 30 s, legenda na tela). Gancho de 3 s: "Faltam 6 dias: a hora extra da sua equipe vai ficar mais cara." Cenas: 1) qua 16/12, até 42 h por semana e 2 folgas; 2) salário de R$ 3.000, 10 horas extras: de R$ 204,55 para R$ 214,29; 3) refaça a escala e o divisor da folha (220 para 210). Fecho: "Manda DIAGNÓSTICO no direct." Pedir o áudio na terça.
- Antes de publicar 5x2, confira a notícia do dia: o STF pode julgar antes de 16/12. Se mudar, o Reels vira a conta da 2ª parcela do 13º. Não recomendar o dia de 8h24 (liminar provisória).
- Evitar: superlativos, promessas, preços e comparação com outros escritórios (NBC PG 01).
<!-- DIRETRIZES-FIM -->

## 1. Logo (regra que não muda)

- Use **somente** os arquivos oficiais. Nunca redesenhe, digite ou recrie a logo (nada de "CS" escrito em fonte).
  - `assets/logo-dark-bg.png`: para fundo **escuro** (letras claras).
  - `assets/logo-light-bg.png`: para fundo **claro** (letras marinho).
- Não distorça, não mude as cores da logo, não aplique sombra ou contorno.
- Posição nos cards: canto superior esquerdo, 228 px de largura (arte de 1080 x 1350). No card final, centralizada e grande (340 px).
- Variações permitidas: só as duas versões acima (fundo claro e fundo escuro). Uma versão nova da logo precisa ser aprovada antes e salva em `assets/`.

## 2. Cores

As cores podem mudar; a logo não. As paletas ficam em `marca/carrossel.py` (`PALETAS`).

| Paleta | Escuro | Claro | Dourado | Dourado em fundo claro |
|---|---|---|---|---|
| `padrao` (posts publicados) | #242833 | #F5EFE4 | #C8A472 | #8f6f42 |
| `site` | #102742 | #F6F2EB | #B08A57 | #8a6a3f |

Para usar outra cor: crie uma paleta nova com nome, mostre a prévia e só use depois de aprovada.

## 3. Fontes

- Títulos: **Cormorant Garamond** (regular), com a parte de destaque em *itálico dourado*.
- Textos, etiquetas, botões: **Montserrat**.
- Os arquivos estão em `marca/fontes/` (licença OFL, uso livre).

## 4. Estrutura do carrossel (1080 x 1350)

- Topo: logo à esquerda e numeração "01 / 08" à direita, em dourado.
- Etiqueta: fio dourado + texto em caixa alta espaçada (ex.: "—— QUANDO E COMO").
- Título grande em serifa, com destaque em itálico.
- Blocos: caixa com rótulo, caixa dourada (o ponto mais importante), tabela marinho com destaque dourado à direita, nota pequena.
- Rodapé: "@correasalesassessoria" à esquerda e "ARRASTE →" à direita.
- Card final: logo grande centralizada, título, botão "MANDA DIAGNÓSTICO NO DIRECT", site, frase de rodapé centralizada ("Salve e envie para...").
- Alterne fundo escuro e claro entre os cards.

## 5. Como gerar

```
python3 marca/carrossel.py roteiro.json pasta_de_saida/
```

O roteiro segue o formato descrito no topo de `carrossel.py`. Exemplo completo: `marca/exemplos/perdao_mei.json` (post de 05/11/2026).
O script avisa se algum texto passou do espaço. Depois de gerar, confira cada imagem antes de enviar para aprovação.

## 5a. Reels narrados (1080 x 1920, até 30 s)

```
python3 marca/reels.py roteiro.json --texto                 # texto para a voz no ElevenLabs
python3 marca/reels.py roteiro.json saida/ --audio voz.mp3  # vídeo final
```

- Mesmo padrão dos carrosséis: logo oficial, Cormorant Garamond com destaque em itálico dourado, Montserrat, paleta `padrao`, fundo escuro e claro alternados, card final com "MANDA DIAGNÓSTICO NO DIRECT".
- Voz: ElevenLabs, "Paulo Rovéglia - Jovem Carioca" (voice_id cYJOoH13XCtPQ5VT5HAE), modelo eleven_v4, 1 versão por vídeo.
- O script acha as pausas da narração e troca de cena nelas. Exemplo: `marca/roteiros/escala_5x2_reels.json`.
- A narração (MP3) chega pela pasta do Google Drive "Reels · narração (Corrêa Sales)", com o nome `<nome do roteiro>.mp3`.

## 6. Regras de publicação

- Nada é publicado ou agendado sem aprovação do Diego ou da Tatiana.
- Imagens aprovadas vão para `assets/social/AAAA-MM/` para ter link público no Metricool.
- Informação legal ou de prazo só depois de conferida em fonte oficial.
