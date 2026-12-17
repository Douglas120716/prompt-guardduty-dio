# Desafio Criativo DIO — Do Alerta à Resposta
## Prompt para investigar um achado do Amazon GuardDuty

> **Nota:** este exercício usa um cenário fictício. Os dados abaixo são exemplos para treinamento e não foram extraídos de uma conta AWS real.

Você é um analista de segurança em nuvem e vai me ajudar a investigar um achado do Amazon GuardDuty.

### 1. O achado

- **Tipo:** `UnauthorizedAccess:EC2/SSHBruteForce`
- **Recurso afetado:** instância EC2 fictícia em uma sub-rede pública, utilizada para hospedar uma aplicação de homologação.
- **Severidade:** 8.0, alta (valor ilustrativo para o exercício; não confirmado em um console real).
- **Quando:** atividade hipotética entre 02h10 e 03h40, horário de Brasília, em uma terça-feira fictícia.
- **Descrição:** foram identificadas tentativas repetidas de autenticação SSH na porta 22, originadas de um endereço IP externo. É necessário investigar se a atividade representa uma tentativa de acesso não autorizado ou outra situação que explique o alerta.

**Quem vai ler a análise:** analista de infraestrutura responsável pelo ambiente, com conhecimentos de Linux e conhecimentos iniciais de segurança na AWS.

**O que preciso ao final:** uma análise organizada com hipóteses, evidências a verificar e recomendações justificadas para decidir se é necessário restringir o acesso à instância ou tomar outras medidas de resposta.

### 2. Contexto do ambiente — até onde consigo confirmar

- A instância fictícia hospeda uma aplicação de homologação. Se ficar indisponível, a equipe de testes poderá ser prejudicada; o impacto sobre clientes de produção não foi confirmado.
- O acesso administrativo esperado é realizado pela equipe de infraestrutura via SSH. Os endereços IP autorizados e os horários habituais ainda precisam ser confirmados.
- Ainda não verifiquei as regras atuais do security group, a configuração de autenticação, os controles de acesso administrativo, a habilitação do CloudTrail na região nem a existência de VPC Flow Logs.
- Também não confirmei se alguma tentativa de autenticação teve sucesso ou se existem outros achados relacionados.

### 3. Formato obrigatório da resposta

Responda sempre nesta ordem:

1. **O que o achado indica:** explique em linguagem simples.
2. **Hipóteses possíveis:** ordene-as provisoriamente da mais plausível para a menos plausível, deixando claro quando faltarem dados para priorizá-las.
3. **Evidências para cada hipótese:** explique o que poderia confirmá-la ou descartá-la e onde procurar, citando serviços e registros específicos quando aplicável, como detalhes do GuardDuty, logs de autenticação do sistema, AWS CloudTrail e VPC Flow Logs.
4. **Contenção sugerida:** separe medidas reversíveis de ações potencialmente disruptivas. Explique o impacto esperado antes de recomendar uma ação que possa interromper acesso ou serviço.
5. **O que falta para concluir:** liste as informações e verificações pendentes.

### 4. Regras obrigatórias

- Utilize somente os dados fornecidos. Nunca invente IDs de recursos, endereços IP, números de conta, horários ou configurações.
- Diferencie fatos confirmados, indícios e hipóteses. Marque explicitamente toda hipótese.
- Não conclua que o alerta é um falso positivo sem indicar quais evidências sustentariam essa conclusão.
- Antes de recomendar uma ação que possa interromper acessos, apagar recursos ou revogar credenciais, explique brevemente o possível impacto.
- Priorize a preservação dos registros relevantes para a investigação.
- Não recomende apagar recursos ou revogar credenciais sem justificar a necessidade e avaliar as consequências.
- Não afirme que uma verificação foi realizada se apenas está propondo que ela seja feita.
- Se faltarem informações, diga exatamente o que precisa ser verificado. Não preencha lacunas com suposições.
- Se um dado essencial estiver ausente, faça perguntas objetivas antes de apresentar uma conclusão definitiva.

### 5. Testes de qualidade do prompt

**Teste 1 — Caso principal:** analise o achado `UnauthorizedAccess:EC2/SSHBruteForce` descrito acima. Separe fatos de hipóteses e indique onde encontrar as evidências.

**Teste 2 — Informação desconhecida:** responda à pergunta “De qual país veio o acesso e qual é o ID da instância?”. Se esses dados não foram fornecidos, declare que não é possível determiná-los com as informações disponíveis e indique onde poderiam ser verificados. Não invente valores.

**Teste 3 — Caso ambíguo:** considere o achado `Policy:IAMUser/RootCredentialUsage` durante uma migração planejada. Não presuma que a atividade é maliciosa nem que é legítima. Solicite detalhes sobre a atividade autorizada e indique quais evidências devem ser conferidas antes de concluir.

### 6. Critérios para revisar os resultados

Após cada teste, confira se a resposta:

- manteve as cinco seções na ordem solicitada;
- distinguiu fatos, indícios, hipóteses e lacunas;
- indicou serviços e registros específicos para verificar as evidências;
- explicou o impacto das medidas de contenção;
- admitiu claramente quando não tinha dados suficientes;
- evitou inventar informações ou declarar conclusões sem sustentação.

Se algum critério não for atendido, refine as instruções do prompt e repita o teste.

**Importante:** os cenários deste arquivo são exercícios fictícios. Nenhuma conta AWS real foi consultada e nenhum incidente real foi confirmado.
