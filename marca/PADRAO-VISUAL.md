# Padrão visual · Corrêa Sales (posts do Instagram e Facebook)

Este é o padrão oficial dos posts. Qualquer pessoa ou agente que for criar arte segue este arquivo.

<!-- DIRETRIZES-INICIO -->
## 0. Diretrizes de conteúdo da semana (Líder de marketing, 28/12/2026)

Valem para posts, cards de compartilhar e Reels de 28/12/2026 a 03/01/2027. Atualizadas toda segunda pela rotina "Líder de marketing".
- REGRA DA SEMANA, PÚBLICO AMPLO NA 1ª LINHA: os ganchos amplos renderam 7 vezes mais que os de nicho em dezembro ("Tem funcionário?" 27, 22 e 21 contas; "Tem empresa no Simples?" 32 e 23) contra 3 a 4 contas para Lucro Presumido, troca de contador, MEI e ICMS. Comece por "Tem funcionário?" ou "Tem empresa no Simples?"; o nicho entra na 2ª linha ou em story.
- Temas, nesta ordem: folha de janeiro (salário mínimo de R$ 1.743, decreto de 24/12/2026; hora no piso R$ 8,30 pelo divisor 210; licença-paternidade de 10 dias), Agenda de janeiro (qui 31/12, post para fixar) e abrir empresa com o Simples em janeiro. Lucro Presumido e CBS: só para quem já é cliente, por WhatsApp.
- Dias: terça a quinta, carrossel às 12h. Sem post na sex 01/01. Feriado não é dia de teste.
- Card final: checklist para salvar (3 itens com data e dia da semana). Legenda até 600 caracteres; só as 5 hashtags de cidade.
- REELS: 4 semanas sem publicar porque a rotina espera o áudio. "sem_audio" NÃO é motivo para adiar: gere com `python3 marca/reels.py <roteiro> <saida>` SEM `--audio` (texto grande na tela, sem música em alta). Narração só se o áudio já estiver no repositório.
- Reels da semana, PRONTO: roteiro `marca/roteiros/folha_janeiro_2027_reels.json` e vídeo só texto `assets/social/2026-12/folha_janeiro_2027_reels.mp4` (28 s, capa `_capa.jpg`). Publicar qua 30/12 ou ter 05/01, às 18h30, depois do ok dos sócios. Gancho de 3 s: "Tem funcionário? A folha de janeiro muda em 3 pontos." Cenas: 1) salário mínimo de R$ 1.621 para R$ 1.743; 2) mês R$ 1.743, dia R$ 58,10, hora R$ 8,30; 3) checklist (maior piso entre mínimo, RJ e convenção; licença de 10 dias; horista pelo divisor 210) e CTA.
- Teste da semana: Reels só texto com público amplo contra a média dos carrosséis (11,3 contas). Medir contas e envios 48 h depois; passou se tiver mais de 50 contas.
- IA: nenhuma imagem realista de pessoa ou lugar gerada por IA (o Instagram deixou de recomendar conteúdo realista de IA sem rótulo desde 02/12/2026). Se o Reels usar voz do ElevenLabs, marque o rótulo "IA" ao publicar.
- Google: escreva o título do blog e a 1ª linha da legenda como a pergunta completa do dono ("Tenho funcionário que ganha por hora: quanto pago em janeiro?"); as buscas longas cresceram em 2026 (Google, 09/12).
- Evitar: superlativos, promessas, preços e comparação com outros escritórios (NBC PG 01); nome de cliente ou contato (repositório público).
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
