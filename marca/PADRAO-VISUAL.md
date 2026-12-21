# Padrão visual · Corrêa Sales (posts do Instagram e Facebook)

Este é o padrão oficial dos posts. Qualquer pessoa ou agente que for criar arte segue este arquivo.

<!-- DIRETRIZES-INICIO -->
## 0. Diretrizes de conteúdo da semana (Líder de marketing, 21/12/2026)

Valem para posts, cards de compartilhar e Reels de 21 a 31/12. Atualizadas toda segunda pela rotina "Líder de marketing".
- Públicos e temas, nesta ordem: quem pensa em trocar de contador em janeiro (5 documentos até qui 31/12), Lucro Presumido e a CBS (janeiro ou março: conferir o STF na manhã do post e escrever "ainda não decidido" se não houver decisão) e a Agenda de janeiro (qui 31/12). MEI (desenquadramento de 4 a 29/01) só em story.
- Dias: terça a quinta (qua e qui deram 21 e 32 contas; seg e sex, 6 e 3). Sem post em 24, 25 e 26/12. Carrossel às 12h; Reels às 18h30.
- Gancho: público + prazo na 1ª linha. O 1º card já traz a resposta ("Ainda é janeiro") e o último é checklist para salvar (3 itens com data e dia da semana): 0 salvamento em 15 posts seguidos.
- Hashtags: só as 5 de cidade. Legenda até 600 caracteres.
- REELS: o único formato que passou de 100 contas (5x2, 30/11: 122) e não sai há 3 semanas porque espera o áudio. A partir de agora a versão padrão é SÓ TEXTO NA TELA, sem narração e sem música em alta; a narração entra só se o áudio já estiver no repositório na hora de gerar o vídeo. Nunca deixar o Reels parado em "aguardando_audio".
- Reels da semana (qua 23/12, 18h30, 15 a 20 s, texto grande na tela). Tema: trocar de contador em janeiro. Gancho de 3 s: "Vai trocar de contador em janeiro? Separe 5 documentos até 31/12." Cenas: 1) por que agora: janeiro tem o fechamento do ano e sem os arquivos a troca atrasa; 2) os 5 documentos na tela, um por segundo (balancete e livros de 2026; guias pagas e parcelamentos; folha, eSocial e FGTS; procurações no e-CAC e na prefeitura; certificado digital); 3) "Manda DIAGNÓSTICO no direct: em 45 minutos a gente confere o que falta."
- Teste da semana: Reels só texto contra o Reels narrado de 30/11. Medir contas alcançadas e envios 48 h depois; passou se tiver mais de 50 contas (3 vezes a média de 15,5 dos carrosséis).
- Agenda de janeiro (qui 31/12): última linha da legenda "Salve para conferir no dia 20"; é o post para fixar no perfil.
- Evitar: superlativos, promessas, preços e comparação com outros escritórios, inclusive em "trocar de contador" (falar do processo, nunca do contador anterior) (NBC PG 01); nome de cliente ou contato (repositório público).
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
