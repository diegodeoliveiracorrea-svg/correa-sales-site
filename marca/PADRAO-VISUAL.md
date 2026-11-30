# Padrão visual · Corrêa Sales (posts do Instagram e Facebook)

Este é o padrão oficial dos posts. Qualquer pessoa ou agente que for criar arte segue este arquivo.

<!-- DIRETRIZES-INICIO -->
## 0. Diretrizes de conteúdo da semana (Líder de marketing, 30/11/2026)

Valem para posts, cards de compartilhar e Reels de 30/11 a 06/12. Atualizadas toda segunda pela rotina "Líder de marketing".

- Público: quem tem funcionário (2ª parcela do 13º até sex 18/12; escala 5x2 em qua 16/12), empresas do Simples (fim do regime de caixa em 2027) e do Lucro Presumido (LC 239). MEI já sai na ter 01/12: não repetir na semana.
- Legenda CURTA, no máximo 600 caracteres: gancho + 3 linhas + "o que fazer" + CTA. Base legal só no último card. Dado: legendas curtas (16 e 17/11) alcançaram 23 a 25 contas com 2 envios; as longas (24 a 26/11) ficaram em 8 a 16 com 1.
- Salvamento está em 0 desde 16/11: todo carrossel fecha com um card "checklist para salvar" (3 itens com data e dia da semana) e pede "Salve" já no 2º card.
- Gancho: 2ª pessoa citando o público ("Tem funcionário?", "Vende parcelado no Simples?"). Sem siglas na capa.
- Pilares que faltam no mês: Dúvida de 1 minuto e Quem cuida da sua empresa (sócios, rotina do escritório, sem depoimento de cliente). Pelo menos 1 de cada nesta semana.
- Horário: posts às 12h (seg a qui); Reels às 18h30; story do post às 13h, nunca à noite.
- Reels da semana (qui 03/12, 18h30, até 30 s, legenda na tela): 2ª parcela do 13º. Gancho de 3 s: "A 2ª parcela do 13º vence antes do dia 20." Cenas: 1) pague até sex 18/12, porque o dia 20 cai num domingo; 2) nesta parcela saem o INSS e o IR (ex.: salário de R$ 3.000); 3) demissão em dezembro: FGTS do 13º vai junto com a rescisão. Fecho: "Manda DIAGNÓSTICO no direct."
- Teste da semana: legenda curta nos posts de qua 02/12 e qui 03/12 contra a média de 11,75 contas dos posts longos de 24 a 26/11. Medir alcance, envios e salvamentos 48 h depois.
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
