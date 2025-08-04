Zonas de Disponibilidade (AZs)

Uma Zona de Disponibilidade (AZ) é um ou mais data centers distintos e isolados de falhas, localizados dentro de uma Região AWS. Cada Região tem no mínimo duas AZs para garantir a alta disponibilidade e a resiliência dos aplicativos.

Principais Características:

Isolamento de Falhas: Cada AZ é projetada para ser isolada de falhas em outras AZs. Isso significa que problemas como falta de energia, incêndios ou desastres naturais em uma AZ não afetam as outras.

Conexão de Baixa Latência: As AZs dentro de uma mesma Região são conectadas por meio de links de rede privados e de alta velocidade. Essa conexão de baixa latência permite que as aplicações sejam replicadas entre as AZs para failover automático.

Recursos Dinâmicos: A AWS recomenda o provisionamento de recursos de computação em múltiplas AZs para aumentar a disponibilidade de um conjunto de servidores. Se uma AZ falhar, os recursos em outras AZs podem assumir o tráfego, garantindo que o aplicativo permaneça operacional.

Exemplo de Uso:

Um banco de dados Multi-AZ do Amazon RDS é um exemplo perfeito. Ele cria uma réplica síncrona do seu banco de dados em uma segunda Zona de Disponibilidade. Se a AZ primária falhar, o Amazon RDS automaticamente faz o failover para a réplica na outra AZ, minimizando o tempo de inatividade.

As AZs são um componente fundamental da infraestrutura global da AWS, permitindo que os clientes criem arquiteturas resilientes e tolerantes a falhas.
