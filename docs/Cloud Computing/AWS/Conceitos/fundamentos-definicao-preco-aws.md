Fundamentos da Definição de Preço da AWS

O modelo de precificação da AWS é baseado em flexibilidade e otimização de custos, permitindo que os clientes paguem apenas pelo que usam.

Princípios de Preço Fundamentais:

Pague Conforme o Uso: Paga-se apenas pelos recursos de computação, armazenamento e outros serviços consumidos. Isso elimina a necessidade de grandes despesas de capital e converte custos fixos em variáveis.

Economia de Escala: A AWS repassa as economias de escala para os clientes na forma de preços mais baixos à medida que sua base de clientes e infraestrutura crescem.

Tipos de Pagamento e Modelos de Preço:

Instâncias Sob Demanda (On-Demand): Paga-se por capacidade computacional por segundo ou por hora, sem a necessidade de compromissos de longo prazo. Ideal para cargas de trabalho imprevisíveis.

Instâncias Reservadas (Reserved Instances - RIs): É possível investir em capacidade reservada para serviços como o Amazon EC2 e o Amazon RDS. As RIs oferecem taxas com desconto em comparação com as instâncias sob demanda e estão disponíveis em três opções de pagamento:

Adiantamento total (AURI)

Adiantamento parcial (PURI)

Sem adiantamento (NURI)

Instâncias Spot: Permitem que os usuários "deem lances" por capacidade de computação não utilizada da AWS. É o modelo mais econômico, mas as instâncias podem ser encerradas com um aviso de dois minutos se a capacidade for necessária pela AWS. Ideal para cargas de trabalho tolerantes a falhas.

Custos de Transferência de Dados:

Transferências Gratuitas:

Transferência de dados de entrada da internet para a maioria dos serviços AWS.

Transferência de dados entre serviços AWS na mesma Região, usando um endereço IP privado.

Transferência de dados de saída para o Amazon CloudFront.

O primeiro GB de transferência de dados de saída para a internet por mês.

Transferências Pagas: A transferência de dados de saída da AWS para a internet geralmente tem um custo.

Ferramentas de Gerenciamento de Custos:


[Calculadora de Preço da AWS](fundamentos-definicao-preco-aws.md): Permite criar estimativas dos custos mensais dos serviços.

AWS Cost Explorer: Oferece a capacidade de visualizar e analisar o uso e os custos ao longo do tempo.

Calculadora do Custo Total de Propriedade (TCO): Compara o custo da execução de um aplicativo em um data center local com a execução na nuvem AWS.

AWS Budgets: Permite definir orçamentos personalizados e receber notificações quando o uso ou os custos excederem os limites definidos.
