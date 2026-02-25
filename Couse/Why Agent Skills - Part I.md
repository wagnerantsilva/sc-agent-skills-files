# Por que Habilidades de Agente? - Parte I

## Arquivos da Lição
**Conversação Inicial:** Aqui estão os prompts e arquivos usados na conversa inicial:

- **prompts**
- **Arquivo CSV**
- **Regras de realocação de orçamento**

**Arquivos de Habilidade:** Você pode encontrar os arquivos da habilidade analyzing-marketing-campaign aqui.

**Conversação após a habilidade ser carregada:**

- **prompts**
- **Arquivo CSV**
- **Relatório Excel obtido durante a filmagem**

## Como Experimentar Habilidades?
Se você não tem uma assinatura do Claude, ainda pode experimentar a habilidade no Claude.ai usando o Plano Gratuito (com Sonnet 4.5 ou Haiku 4.5). A partir de 26 de janeiro, as Habilidades estão disponíveis no Claude.ai para usuários gratuitos.

Como as habilidades são um padrão aberto, você também pode experimentá-las com qualquer outra aplicação de IA compatível com habilidades. Você pode encontrar uma lista de plataformas suportadas aqui.

## Como Expandir a Habilidade analyzing-marketing-campaign?
Você pode adicionar:

- Um arquivo de referência sobre como analisar e corrigir problemas de qualidade de dados
- Um arquivo de referência para todas as métricas de marketing que você pode estar interessado em calcular
- Análises adicionais que podem ser feitas com os dados
- Instruções para consultar dados de um banco de dados quando um CSV não for fornecido

Convidamos você também a pensar sobre seu próprio fluxo de trabalho:

- Existem instruções que você pede repetidamente a um agente para seguir?
- Você consegue pensar em agrupá-las em uma habilidade?
- Existem diretrizes específicas que você deseja que seu agente sempre siga para uma tarefa específica?

**Nota:** Todas as habilidades mostradas neste curso são para fins educacionais. Há espaço para aprimorar e iterar em cada habilidade mostrada.

## Referências
- Habilidades de Agente
- Documentação de Habilidades de Agente da Anthropic
- Blog: Introduzindo Habilidades de Agente
- Curso da Anthropic
- Introdução às Habilidades de Agente (com Código Claude)

## Transcrição

# Habilidades são pastas de instruções

As habilidades são pastas de instruções que empacotam fluxos de trabalho repetidos, conhecimento especializado ou novas capacidades para o seu agente. Se você se pegar digitando o mesmo prompt em várias conversas, deve considerar transformar isso em uma habilidade.

Vamos explorar como fazer isso usando o Claude AI. Antes de falarmos um pouco mais sobre habilidades e mergulharmos no que é uma habilidade e como ela funciona, vamos passar por um cenário para mostrar por que as habilidades são tão úteis.

Aqui, eu tenho alguns dados de campanha em um CSV que gostaria de analisar o desempenho. Para mostrar como isso é, eu tenho uma data, um nome de campanha, impressões, cliques e conversões. Você pode imaginar que vamos pegar alguns dados de marketing e usar o Claude para analisar essas informações.

No meu primeiro prompt, estou anexando esses dados, explicando como é a entrada de dados, pedindo para verificar a qualidade, análise de funil e algumas métricas úteis em torno do que espero para taxas de cliques e taxas de conversão. No final, tenho um formato de saída que estou solicitando para essa peça de dados específica.

Agora, você pode imaginar que seria valioso não ter que incluir esse prompt toda vez e ter isso empacotado. Ao olharmos para os dados da nossa campanha, Claude vai ler esse CSV. Em seguida, ele vai realizar a Verificação de Qualidade de Dados e a Análise de Funil e nos devolverá nossa análise de desempenho da campanha.

Aqui, ele mostrará os Registros Totais, quaisquer Dados Faltantes e quaisquer Anomalias nos dados que existam. Se olharmos um pouco mais, veremos nossa Análise de Funil em comparação com os dados de referência que estávamos procurando antes. Podemos ver aqui algumas coisas que estão funcionando melhor, algumas que não estão funcionando tão bem. Estamos recebendo muitos dados úteis que podemos agir, mudar nossas campanhas de marketing e seguir em frente.

Temos uma boa interpretação do que Claude está nos dizendo, o que está funcionando, o que não está funcionando. E agora vamos pedir cálculos adicionais de certas métricas de eficiência para marketing. Esses incluem retorno sobre nossos gastos com anúncios, custo por aquisição e lucro líquido, e assim por diante. Também vamos pedir um formato de saída de uma certa maneira.

Veremos os resultados dessa análise de eficiência, veremos o que está funcionando, novamente, o que não está funcionando e algumas interpretações. Veremos nosso desempenho do portfólio e nosso lucro líquido total. Parece que estamos ganhando dinheiro aqui, mas ainda há muito mais que tenho certeza que podemos fazer.

O próximo passo que vamos dar aqui é incluir um pedaço adicional de dados, nossas regras de realocação de orçamento. A ideia aqui é que temos dinheiro extra para brincar e pensar em alocar em outros canais de marketing. Você pode imaginar que este arquivo tem muitos dados sobre as regras de alocação, o que estamos tentando descobrir e como decidir melhor onde aumentar nosso orçamento. Isso também pode levar a manter um orçamento ou diminuir um orçamento com base nessa estrutura que temos aqui.

Novamente, são muitos dados que são específicos para nosso caso de uso. Claude sabe como lidar com decisões específicas e analisar métricas de marketing, mas aqui estamos especificando exatamente como queremos fazer as coisas. Isso requer que eu traga documentação externa, encontre as pessoas certas e, mesmo que eu não seja o mais conhecedor sobre isso, espero que eu faça isso corretamente.

Vamos em frente e ver essas regras de alocação, nossas recomendações. Podemos ver o que está passando, o que não está passando e uma proposta de realocação aqui. Liberando um pouco de orçamento, analisando o que está funcionando e onde alocar orçamento adicional.

O que vimos aqui é um processo passo a passo que exige que nós, como usuários, coloquemos a documentação necessária e tenhamos o conhecimento pré-existente necessário. Não só isso, mas tudo que estou colocando aqui está sendo imediatamente adicionado à janela de contexto. O que acontece se eu quiser perguntar algo diferente? O que acontece se eu quiser ter um tipo diferente de conversa? Essas informações aqui nem sempre são necessárias para tudo que vou fazer.

O que vamos olhar aqui é como podemos pegar essas informações e empacotá-las em uma habilidade. Um ativo autônomo, uma pasta, na verdade, que contém instruções sobre como realizar a análise da campanha, enquanto também é intencional sobre quais informações vão para a janela de contexto e quais informações não vão.

Como vimos, esta é uma análise de desempenho de campanha semanal. Então, isso não é algo que eu quero ter que repetir toda semana com este prompt específico, copiando e colando. Isso será muito mais agradável ter pré-embalado que posso usar, compartilhar com membros da equipe e editar conforme necessário.

Então, com isso, vamos dar uma olhada no que é um arquivo SKILL.md. Este arquivo precisa ser nomeado SKILL.md em formato markdown. E este será o conjunto subjacente de instruções para realizar a tarefa que vimos.

Neste arquivo Markdown, eu tenho informações muito semelhantes às que incluí no prompt anterior. Tenho meus requisitos de entrada, uma verificação de qualidade de dados, análise de funil com as métricas que estávamos trabalhando antes e benchmarks históricos. Tenho a mesma Análise de Eficiência, bem como o Formato de Saída que espero.

Finalmente, tenho uma nota aqui sobre Realocação de Orçamento que faz referência a um arquivo diferente apenas quando o usuário pergunta sobre Realocação de Orçamento. Então, falamos um pouco sobre como isso pode ser muito mais eficiente com o contexto. Este é um exemplo onde eu só vou ler e usar este arquivo se um usuário perguntar sobre aquele pedaço particular de informação.

Para que essa habilidade funcione como esperado, há mais uma peça de dado que preciso adicionar aqui no início. Esses dados estão em um formato de dados chamado YAML, e aqui está como ele se parece. Toda habilidade que você cria em todo o padrão requer um nome, bem como uma descrição. O nome da habilidade será importante para referência quando usá-la e na interface do usuário com a qual estamos trabalhando, se está sendo usada. E a descrição é importante para que o modelo com o qual estamos trabalhando possa entender quando usar essa habilidade específica.

Quando você cria uma habilidade, o nome e a descrição são obrigatórios. Então, temos nosso arquivo SKILL.md e o segundo arquivo que quero mostrar a você é apenas este arquivo budget_reallocation_rules.md, que é muito semelhante ao outro prompt que vimos. Quando você cria uma habilidade, sua habilidade pode fazer referência a outros arquivos, desde que todos estejam na mesma pasta pai.

Essas regras de realocação de orçamento são exatamente o que coloquei naquela conversa anterior com Claude AI. Então, o que estamos fazendo aqui é nos afastar de colocar instruções diretamente em nossa conversa e, em vez disso, colocando em uma pasta. Agora que tenho este arquivo SKILL, bem como quaisquer arquivos externos, o que vou fazer aqui é criar uma nova pasta.

E vou nomear essa pasta com o nome da habilidade, analyzing-marketing-campaign. Existem algumas regras de alto nível em torno da nomeação de habilidades. Fique com letras minúsculas, use hífens entre as palavras e não use palavras reservadas como Claude ou Anthropic.

Agora que criei esta pasta para a habilidade que estou criando, vou em frente e criar outra pasta chamada references. Quando olhamos para o padrão aberto para habilidades, veremos que este é na verdade um nome específico que usamos quando há referências externas que a habilidade usa. E dentro do nosso SKILL.md, vinculamos a references/budget_reallocation_rules.

Então, vou colocar esse arquivo nesta pasta. Vou colocar a pasta dentro da nossa campanha de marketing. E então vou colocar o SKILL.md no nível superior dessa pasta. Se dermos uma olhada rápida no que há dentro, devemos ver nosso SKILL.md, assim como nossa pasta de referências que contém aquele arquivo adicional de alocação de orçamento.

Agora vou em frente e criar um arquivo zip a partir desta pasta e vou em frente e carregar isso para o Claude AI. Assim que eu carregar essa habilidade, poderei começar a usá-la em futuras conversas. Vou me dirigir para as minhas Configurações bem aqui. E vou para Capacidades. À medida que navego até o final de Capacidades, veremos esta seção sobre Habilidades.

Existem alguns exemplos que falaremos um pouco mais tarde. Mas agora, quero adicionar a minha própria. Então, vou em frente e adicionar e vou carregar a habilidade em um arquivo zip que criei. Vou arrastar e soltar esse arquivo zip e dar um segundo para carregar. Uma vez que isso esteja feito, podemos ver o nome da nossa habilidade, assim como essa descrição.

Agora que carregamos nossa habilidade, vamos ver isso em ação. Vou começar com um novo chat. Vou em frente e pedir ao Claude um prompt semelhante ao que eu tinha antes. E vou em frente e anexar o mesmo CSV que estava trabalhando antes. Se isso funcionar como esperado, devemos começar a ver Claude pegar a habilidade para nossa campanha de marketing semanal.

Claude deve então realizar as tarefas necessárias nessa habilidade e a necessidade de termos todo aquele prompt de ida e volta não está mais lá. Então, vamos em frente e ver o que Claude pode fazer aqui. Vamos ver que ele vai ler este arquivo de habilidade para garantir que está seguindo as instruções corretas. O nome da nossa habilidade, assim como a descrição, é o que permite que Claude pegue isso.

Como estamos perguntando sobre a realocação do orçamento, ele vai em frente e ler aquele arquivo adicional que carregamos para nossa habilidade. Em seguida, vamos analisar os dados. Se você quiser ver o código que Claude está executando e executando aqui, podemos sempre abrir isso e dar uma olhada no que está acontecendo nos bastidores.

O que veremos aqui é algo muito semelhante ao que vimos antes. Vamos analisar canais que podem ter desafios adicionais, neste caso, o TikTok. Podemos ver coisas que estão funcionando, bem como realocações recomendadas. Mas neste caso, não tivemos que adicionar todo o prompting nós mesmos. Esta habilidade pode ser compartilhada em muitas plataformas diferentes. E, uma vez que as habilidades são um padrão aberto, isso é suportado em outros ambientes de codificação como Codex, Gemini CLI e muito mais.

Portanto, não apenas criamos uma maneira de pegar esses dados e empacotá-los em um lugar centralizado, estamos sendo mais eficientes com a janela de contexto e a portabilidade aqui é extremamente valiosa. Agora, vamos em frente e criar um relatório com os dados que encontramos. Vamos em frente e criar um relatório em Excel com as seguintes peças de informação, bem como uma codificação de cores que estamos recomendando.

Por trás dos panos, a capacidade de criar planilhas e executar o código necessário para isso, na verdade, vive em uma habilidade que vem embutida no Claude. Então, na verdade, veremos a habilidade subjacente sendo usada, código sendo executado para criar este arquivo Excel e, finalmente, a saída com base nos requisitos que especificamos.

Temos nossa planilha agora. Aqui podemos ver, temos um Resumo Executivo, Análise de Funil, Análise de Eficiência. E podemos abrir isso no Google Drive ou baixar esta planilha. Através do uso da nossa habilidade para analisar dados e nos dar o que precisamos, assim como habilidades embutidas para criar planilhas, podemos transformar dados de CSVs em insights significativos e acionáveis em muitos tipos diferentes de formatos de arquivo.

A seguir, vamos explorar com um pouco mais de profundidade como é uma habilidade, como funciona e onde se encaixa em todo o ecossistema de IA.