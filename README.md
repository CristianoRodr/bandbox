# BandBox

Jogo musical interativo kawaii em um único arquivo HTML.

## Acessar online

[Abrir BitBand](https://cristianorodr.github.io/bandbox/)

Em telas pequenas, deslize os temas e personagens horizontalmente. Use as setas ao lado do elenco para percorrer os personagens.

## Gravar um som

1. Clique em **Gravar meu som** e permita o acesso ao microfone.
2. Grave até 6 segundos e clique em **Parar gravação** (ou aguarde o limite).
3. Use **Ouvir** para pré-escutar e clique no personagem **Meu Som** para adicioná-lo ao palco. Ele está disponível em todos os mundos e toca no primeiro tempo do compasso.

A gravação fica somente na memória da página e não é enviada; ela é apagada ao atualizar ou fechar a página. O acesso ao microfone requer uma conexão segura, como o site publicado em HTTPS ou `localhost`.

## Missões e segredos musicais

O palco reage ao número de personagens tocando: o brilho aumenta conforme a banda cresce e diminui quando todos são silenciados. As missões propõem desafios simples, como montar um trio, misturar quatro papéis e preencher os sete espaços. Troque de missão quando quiser; não há respostas erradas.

Descubra três combinações: batida ou percussão com baixo e melodia; acordes com melodia e efeitos; ou uma banda completa com sete personagens ativos. Missões concluídas e segredos encontrados ficam registrados apenas enquanto a página estiver aberta.

## Bichos do Beat

O mundo **Bichos do Beat** traz sete personagens originais com batida, percussão, baixo, acordes, melodia, efeitos e voz. Cada um tem animação e timbre próprios; a música usa um groove sincopado novo, sincronizado pelo sequenciador.

## Executar localmente

```powershell
npm run dev
```

Acesse `http://localhost:4173`.
