<div align="center">

# Meu Treino

**Diário de treino para o celular: musculação, cardio, água, dieta e peso em um só lugar.**

Sem cadastro, sem servidor, sem instalar nada. É só abrir o link.

![Feito com](https://img.shields.io/badge/feito%20com-HTML%20%2B%20CSS%20%2B%20JS-ff6b97?style=flat-square)
![Sem dependências](https://img.shields.io/badge/depend%C3%AAncias-nenhuma-47c783?style=flat-square)
![Dados salvos no aparelho](https://img.shields.io/badge/dados-salvos%20no%20aparelho-5bb8ff?style=flat-square)
![Português](https://img.shields.io/badge/idioma-PT--BR-ffb07a?style=flat-square)

**[Abrir o app](https://cauas410.github.io/InevitavelmenteLow/)**

</div>

<br>

<div align="center">
<img src="treino.png" width="190" alt="Aba Treino">
<img src="evolucao.png" width="190" alt="Evolução de um exercício">
<img src="cardio.png" width="190" alt="Aba Cardio">
</div>

<br>

## Sobre

O Meu Treino foi feito para quem quer anotar o treino na academia sem complicação. Você monta seus treinos, registra carga e repetições de cada série, acompanha a evolução e ainda controla cardio, água, dieta e peso corporal. Tudo em um único arquivo HTML, pensado para usar no celular.

## Funcionalidades

### Treino

- Treinos **Push, Pull, Legs, Upper e Lower**, que você pode **renomear, remover e criar novos**.
- **Meta de treinos por semana**, sequência de semanas cumpridas e **planejamento da semana** (o treino do dia já abre selecionado).
- Registro de **carga e repetições por série**, com três tipos: aquecimento, preparatória e trabalho.
- **Cronômetro de descanso** (60, 90, 120 ou 180 segundos) que avisa quando acaba.
- **Cronômetro do treino** e média de duração de cada tipo de treino.
- Nota de 1 a 5 para cada exercício e campo de anotação (conexão muscular, dor, técnica).
- **Recorde** destacado com um troféu quando você bate sua melhor carga.
- Botão para **duplicar o último treino** e só ajustar o que mudou.
- Reordenação dos exercícios arrastando.
- Faixa da semana com os dias treinados e progresso do dia.
- Dicas de execução e atalhos para vídeos e fotos de cada exercício.
- **1RM estimado** de cada exercício e **som** quando o descanso termina.
- Tela **fica ligada** durante o treino e o cardio.

### Exercícios

- Biblioteca com exercícios para **10 grupos musculares**: peito, costas, ombros, bíceps, tríceps, quadríceps, posterior, glúteos, panturrilha e abdômen.
- Cadastro de novos exercícios, com a sua própria foto.
- Sem foto, o exercício mostra um **bonequinho com o músculo trabalhado destacado**.

### Evolução

- Gráfico da carga ao longo das semanas para cada exercício.
- Histórico treino a treino, comparando cada série com a do treino anterior.

### Recordes e volume

- Melhor carga de cada exercício com 1RM estimado.
- Séries de trabalho por grupo muscular na semana.

### Cardio

- Escolha o tipo (esteira, corrida, caminhada, bicicleta, elíptico ou outro) e inicie o **cronômetro**.
- **Meta semanal em minutos** e barra de progresso que enche conforme você treina.
- **Meta semanal em calorias** com a estimativa do que foi gasto.
- Registro manual para cardio feito sem o cronômetro.
- **Distância opcional** (km) com cálculo do ritmo (min/km).
- Histórico com opção de excluir.

### Calendário

- Dias de musculação aparecem preenchidos.
- Dias de cardio aparecem com uma borda azul.
- Dias com os dois ficam preenchidos **e** com a borda azul.

### Água

- Garrafa animada que enche conforme você bebe.
- Meta diária ajustável, botões rápidos (+200, +300, +500, +750 ml) e valor personalizado.
- Gráfico dos últimos 7 dias.

### Dieta

- Cinco refeições: café da manhã, almoço, lanche, janta e ceia.
- Base com mais de 50 alimentos e opção de **criar seus próprios** (valores por 100 g).
- Metas de calorias e macros calculadas pelo seu peso e objetivo (emagrecer, manter ou ganhar massa), ou editadas por você.
- Copiar as refeições de um dia anterior.
- **Alimentos favoritos** (estrela) aparecem primeiro na busca, e dá para **salvar refeições** para reutilizar com um toque.

### Peso corporal

- Registro do peso e gráfico da evolução.

### Medidas e fotos

- Cintura, peito, braço, coxa e quadril, com a variação desde o último registro.
- Fotos de progresso (até 24) com comparação entre a primeira e a última.

### Backup e tema

- Backup em **arquivo .json** (baixe e restaure escolhendo o arquivo) ou em texto, com aviso quando faz 30 dias sem backup.
- Tema escuro, claro ou automático.

<br>

<div align="center">
<img src="agua.png" width="190" alt="Aba Água">
<img src="dieta.png" width="190" alt="Aba Dieta">
<img src="calendario.png" width="190" alt="Calendário">
</div>

<br>

## Como os dados são guardados

Tudo fica salvo **no próprio navegador** (`localStorage`), no aparelho de quem usa.

- Fechar a aba ou o navegador **não apaga nada**: ao abrir o link de novo, está tudo lá.
- Os dados são **só de quem usa**. Não existe servidor, conta ou login, e ninguém vê os dados de ninguém.
- Os dados **não sincronizam** entre aparelhos. Para levar de um para outro, use o **Backup** na aba Mais.
- Limpar os dados do navegador ou usar aba anônima apaga o que foi salvo.
- No iPhone (Safari), o sistema pode apagar os dados de sites que ficam muitos dias sem uso. Adicionar o app à **Tela de Início** ajuda a evitar isso.
- O app pede ao navegador para proteger os dados contra limpeza automática, mas nada substitui o backup.
- O armazenamento do navegador é pequeno (cerca de 5 MB). Muitas fotos de exercícios podem encher o espaço, e o app avisa quando isso acontece.

## Como as calorias do cardio são estimadas

A estimativa usa a fórmula padrão com MET (equivalente metabólico):

```
calorias = MET × peso (kg) × tempo (horas)
```

| Tipo | MET usado |
| --- | :---: |
| Corrida | 9,8 |
| Bicicleta | 7,5 |
| Esteira | 7 |
| Elíptico | 5 |
| Outro | 5 |
| Caminhada | 3,5 |

O peso vem do último registro em **Peso corporal**. Sem nenhum registro, o app usa 70 kg. É uma **base aproximada**: não considera ritmo, inclinação nem batimentos cardíacos. As calorias de cada cardio ficam salvas na hora do registro, então mudar o peso depois não altera o histórico.

## Como publicar no GitHub Pages

1. Crie um repositório no GitHub.
2. Envie o arquivo `index.html` (e, se quiser, as imagens e este `README.md`).
3. Vá em **Settings → Pages**.
4. Em **Branch**, escolha `main` e a pasta `/ (root)`, e salve.
5. Em alguns minutos o link fica disponível em `https://cauas410.github.io/InevitavelmenteLow/`.

> **Atenção:** no GitHub Pages, todos os projetos do mesmo usuário (`cauas410.github.io`) compartilham o mesmo armazenamento do navegador. Este app usa as chaves `gym1` e `gym1theme`. Se outro projeto seu usar esses mesmos nomes, os dados podem se misturar.

## Como usar no celular como se fosse um app

- **iPhone (Safari):** abra o link, toque em Compartilhar e depois em **Adicionar à Tela de Início**.
- **Android (Chrome):** abra o link, toque nos três pontinhos e depois em **Adicionar à tela inicial**.

## Como rodar localmente

Não precisa instalar nada. Baixe o `index.html` e abra no navegador.

## Estrutura

```
.
├── index.html              # o app inteiro (HTML, CSS e JavaScript)
├── manifest.webmanifest    # faz o app ser instalável
├── sw.js                   # faz o app funcionar offline
├── icon-192.png, icon-512.png, apple-touch-icon.png
├── *.png                   # imagens usadas neste README
└── README.md
```

## Tecnologias

HTML, CSS e JavaScript puros, em um único arquivo. Mais um manifesto e um service worker para instalar e funcionar offline. Sem frameworks, sem bibliotecas externas e sem etapa de build. Os ícones e gráficos são SVG desenhados no próprio código.
