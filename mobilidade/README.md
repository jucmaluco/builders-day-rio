# Mobilidade no Rio

**Trilha Prefeitura do Rio · Builders Day**

## O desafio

Criem um produto com um agente de IA que ajude a resolver um problema de mobilidade no Rio. Vocês escolhem o problema, para quem vão construir e o formato da solução. Usem os dados disponibilizados pela Prefeitura nesta trilha e, se fizer sentido, combinem esses dados com outras fontes públicas.

Que decisão alguém conseguiria tomar melhor com o que vocês vão construir? Um passageiro pode precisar decidir onde fazer uma baldeação. Uma equipe de planejamento pode querer descobrir em quais linhas os intervalos entre ônibus são mais irregulares. Vocês também podem trazer outra questão que conheçam de perto.

## Por onde começar

- Para entender o serviço planejado, consultem o [GTFS da Prefeitura](referencias/gtfs_schedule.zip), com linhas, pontos, trajetos e intervalos.
- Para explorar o que aconteceu na rua, comecem pelos [90 minutos de GPS da linha 629](exemplos/linha-629/gps.jsonl.gz). O [guia da linha](exemplos/linha-629/guia.md) ajuda a interpretar os registros. Para comparar linhas ou dias, usem o [histórico da rede em três sábados](historico).
- Consultem o [dicionário de dados](DADOS.md) para entender os campos e as falhas conhecidas do GPS. É possível demonstrar o produto com os arquivos históricos. Se simularem o tempo passando, indiquem na tela o horário simulado.

## O que entregar

Até as 17h30, enviem pelo formulário de entrega os links do repositório público e do produto em funcionamento. No README do projeto, expliquem quem tem o problema, quais dados vocês usaram e que tarefa o agente realiza. Incluam um exemplo que o júri consiga testar sem ajuda, com a entrada e o resultado que deve observar. O formulário e as demais regras estão no [README do evento](../README.md).

## Como o júri avalia

Todos os projetos concorrem pelos mesmos [seis critérios do evento](../README.md#-critérios-de-julgamento). O júri testa o produto no papel do usuário que vocês escolheram. Mostrem em um caso concreto como o resultado ajuda essa pessoa.

## Projeto de referência da Prefeitura

O [Monitor Inteligente da Mobilidade](MONITOR.md) é um caminho possível para quem se interessa por previsão de chegada, detecção de eventos ou triagem de alertas. O guia reúne o contexto do Desafio Rio, as metas da Prefeitura e um teste opcional de precisão. Os CSVs e os modelos desse guia são opcionais. Qualquer projeto da trilha pode alcançar a pontuação máxima pelos seis critérios do evento.
