<div align="center">

# low

**O low é inevitável.**

Diário de treino para o celular: musculação, cardio, água, dieta e peso em um só lugar.<br>
Sem cadastro e sem servidor. É só abrir o link.

### [Abrir o app](https://cauas410.github.io/InevitavelmenteLow/)

<br>

<img src="treino.png" width="200" alt="Aba Treino">
<img src="evolucao.png" width="200" alt="Evolução de um exercício">
<img src="cardio.png" width="200" alt="Cardio">

</div>

---

[Treino](#treino) · [Evolução](#evolução) · [Água](#água) · [Aba Mais](#aba-mais) · [Instalar](#instalar-no-celular) · [Seus dados](#seus-dados) · [Para quem programa](#para-quem-programa)

## Treino

Push, Pull, Legs, Upper e Lower já vêm montados. Você pode editar, apagar e criar outros, do zero ou a partir de um modelo.

### Tipos de série

Cada tipo tem a sua cor, para bater o olho e saber o que está anotando.

| Cor | Tipo |
| :---: | --- |
| 🟡 | Aquecimento |
| 🔵 | Preparatória |
| 🟢 | Trabalho |
| 🔴 | Drop set |
| 🟣 | Back-off |

<div align="center">
<img src="series.png" width="240" alt="Séries com uma cor para cada tipo">
</div>

### Durante o treino

- Carga e repetições por série, com sugestão de carga quando houver histórico.
- **Superset** entre dois exercícios.
- Cronômetro do treino e do descanso (60, 90, 120 ou 180 s), com som no fim.
- Nota fixa por exercício (ajuste do banco, pegada) e percepção do dia, de 1 a 5.
- Aviso de **recorde** e 1RM estimado.
- Duplicar o último treino e ajustar só o que mudou.

### Organização

- Meta de treinos por semana, planejamento dos dias e sequência de semanas cumpridas.
- Sugestão de semana de descarga.
- Biblioteca por grupo muscular, com exercícios próprios e foto. Sem foto, um bonequinho destaca o músculo.
- Envio de treino para um amigo por link, e importação do que ele mandar.

## Evolução

- Gráfico de carga por exercício.
- Histórico treino a treino, comparando com o anterior.
- Resumo por semana: melhor série, volume e percepção.

## Água

- Garrafa que enche conforme você bebe, com botões rápidos e valor livre.
- Meta diária, histórico e médias.
- Lembretes opcionais, com intervalo e horário escolhidos por você.

## Aba Mais

| Área | O que tem |
| --- | --- |
| **Resumo da semana** | Metas, cargas e recordes, com texto pronto para o WhatsApp |
| **Resumo do mês** | Treinos, tempo, volume, recordes e peso em um cartão para compartilhar |
| **Cardio** | Cronômetro ou registro manual, distância, ritmo e metas de minutos e calorias |
| **Dieta** | Cinco refeições, alimentos próprios, favoritos, refeições salvas e metas de macros |
| **Calendário** | Dias de musculação e de cardio |
| **Recordes e volume** | Melhores cargas, séries por músculo e mapa muscular dos últimos 7 dias |
| **Peso corporal** | Registro, gráfico e tendência |
| **Medidas e fotos** | Medidas em cm e até 24 fotos de progresso |
| **Backup** | Salvar e restaurar tudo em arquivo `.json` ou texto |
| **Tema** | Automático, Escuro, Claro, Rosa, Grafite, Ácido, Violeta e Beast |

<div align="center">
<br>
<img src="agua.png" width="200" alt="Aba Água">
<img src="dieta.png" width="200" alt="Dieta">
<img src="calendario.png" width="200" alt="Calendário">
</div>

## Instalar no celular

| Aparelho | Como fazer |
| --- | --- |
| **iPhone** (Safari) | Compartilhar, depois **Adicionar à Tela de Início** |
| **Android** (Chrome) | Menu de três pontos, depois **Adicionar à tela inicial** |

## Seus dados

Tudo fica no navegador do seu aparelho (`localStorage`). Não há conta nem sincronização.

> **Faça backup de vez em quando.** Limpar os dados do navegador ou usar aba anônima apaga o que foi salvo, e o iPhone pode apagar dados de sites parados há muito tempo.

- Para trocar de aparelho, gere um backup e restaure no outro.
- O espaço é pequeno (cerca de 5 MB), e as fotos são o que mais ocupa.

<details>
<summary><b>Como as calorias do cardio são estimadas</b></summary>

<br>

`calorias = MET × peso (kg) × tempo (horas)`

| Corrida | Bicicleta | Esteira | Elíptico | Outro | Caminhada |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 9,8 | 7,5 | 7 | 5 | 5 | 3,5 |

Usa o último peso registrado, ou 70 kg se não houver. É uma aproximação.

</details>

## Para quem programa

HTML, CSS e JavaScript puros, sem bibliotecas externas e sem etapa de build. Para rodar, abra o `index.html` no navegador.

```
index.html              o app inteiro
manifest.webmanifest    permite instalar
sw.js                   funcionamento offline
*.png                   ícones e imagens deste README
```

**Publicar no GitHub Pages:** envie os arquivos ao repositório, vá em **Settings → Pages**, escolha a branch `main` e a pasta `/ (root)`.

Projetos do mesmo usuário no GitHub Pages compartilham o armazenamento. Este app usa as chaves `gym1`, `gym1theme`, `gym1inst` e `gym1welcome`.
