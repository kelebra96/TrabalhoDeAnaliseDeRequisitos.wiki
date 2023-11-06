## **Prefácio:**
Este documento de análise de requisitos foi elaborado para os stakeholders envolvidos no desenvolvimento do aplicativo TechRenova. A versão atual do documento é [Inserir Número da Versão], datada de [Inserir Data]. As revisões feitas nesta versão estão detalhadas na seção de histórico de versões. Quaisquer comentários ou sugestões para melhorias são bem-vindos para futuras atualizações do documento.

## **Histórico de Versões:**
- **Versão 1.0 (Data):** Primeira versão do documento, descrevendo requisitos funcionais e não funcionais.
    ### **Requisitos Funcionais:**
RF01. **Cadastro de Usuários:**
   - O sistema deve permitir que cidadãos, catadores e empresas de reciclagem se cadastrem no aplicativo, fornecendo informações básicas e detalhes de contato.

RF02. **Localização de EcoPoints:**
   - Os cidadãos devem poder visualizar os EcoPoints próximos em um mapa, indicando os pontos de coleta de reciclagem sólida na cidade.

RF03. **Agendamento de Coletas:**
   - Cidadãos devem poder agendar coletas de resíduos sólidos através do aplicativo, especificando o tipo e quantidade de resíduos a serem coletados.

RF04. **Registro de Transações:**
   - Catadores devem poder registrar as transações, indicando a quantidade e tipos de resíduos coletados e entregues às empresas de reciclagem.

RF05. **Cálculo de Recompensas:**
   - O sistema deve calcular as recompensas em dinheiro (cashback) com base na quantidade de resíduos coletados e reciclados pelos usuários.

RF06. **Dashboard para a Prefeitura:**
   - A plataforma deve fornecer um dashboard em tempo real para a prefeitura, exibindo métricas sobre o volume de resíduos sólidos coletados, valor de CO2 reduzido e outras estatísticas relevantes.

### **Requisitos Não Funcionais:**
RFN01. **Desempenho:**
   - O sistema deve ser capaz de suportar até 10.000 usuários simultâneos, garantindo resposta rápida e eficiente às solicitações dos usuários.
  
RFN02. **Segurança: **
   - Todas as transações e dados pessoais dos usuários devem ser criptografados para garantir a segurança das informações.

RFN03. **Disponibilidade:**
   - O sistema deve estar disponível 24/7, com tempo de inatividade planejado limitado para manutenção, não excedendo 2 horas por mês.

RFN04. **Usabilidade:**
   - A interface do usuário deve ser intuitiva e fácil de usar, garantindo uma experiência amigável para usuários de todas as idades e níveis de habilidade tecnológica.

RF05. **Compatibilidade:**
   - O aplicativo deve ser compatível com dispositivos Android (versão 6.0 e superior) e iOS (versão 12 e superior), bem como navegadores web modernos, como Chrome, Firefox e Safari.

RF06. **Localização:**
   - A funcionalidade de geolocalização deve ser precisa, garantindo que os usuários possam encontrar EcoPoints próximos com precisão de até 10 metros.

- **Versão 1.1 (Data):** Inclusão de requisitos adicionais com base no feedback dos stakeholders.

## **Introdução:**
O aplicativo TechRenova é uma solução inovadora que visa facilitar a gestão eficiente dos resíduos sólidos, promovendo a reciclagem e contribuindo para cidades mais limpas. Este documento delineia os requisitos detalhados do sistema, garantindo que todas as necessidades dos stakeholders sejam compreendidas e atendidas de forma profissional e eficaz.

## **Glossário:**
- **TechRenova:** O aplicativo desenvolvido para facilitar a coleta e reciclagem de resíduos sólidos.
- **EcoPoints:** Pontos estratégicos de coleta de reciclagem sólida localizados na cidade.
- **Dashboard:** Interface gráfica que fornece métricas em tempo real e análises detalhadas sobre a quantidade de resíduos coletados e reciclados.

## **Definições de Requisitos de Usuário:**

### **Requisitos Funcionais:**
- O sistema deve permitir o cadastro de cidadãos, catadores e empresas de reciclagem.
- Os cidadãos devem poder localizar EcoPoints próximos e agendar a coleta de resíduos sólidos.
- Catadores devem poder registrar a quantidade de resíduos coletada e entregue às empresas de reciclagem.
- Empresas de reciclagem devem poder visualizar as transações com catadores e calcular os pagamentos devidos.
- O sistema deve calcular o valor de CO2 reduzido com base nos resíduos reciclados.
- A plataforma deve fornecer um dashboard para a prefeitura com métricas em tempo real e análises históricas.
- O sistema deve gerar uma carteira de cashback para cidadãos e catadores com base na quantidade de resíduos coletados.
- O aplicativo deve fornecer informações sobre o preço de cada tipo de resíduo sólido de reciclagem.

### **Requisitos Não Funcionais:**
- **Desempenho:** O sistema deve ser responsivo e capaz de lidar com grandes volumes de dados em tempo real.
- **Segurança:** Todas as transações e dados dos usuários devem ser criptografados e protegidos.
- **Disponibilidade:** O sistema deve estar disponível 24/7, com tempo de inatividade mínimo para manutenção.
- **Usabilidade:** A interface do usuário deve ser intuitiva e fácil de usar para todos os tipos de usuários.
- **Compatibilidade:** O aplicativo deve ser compatível com Android, iOS e plataformas desktop.
- **Localização:** O sistema deve utilizar geolocalização para fornecer informações precisas sobre EcoPoints e empresas de reciclagem.
- **Integração:** O sistema deve ser integrado ao Power BI para fornecer relatórios detalhados e análises avançadas.

## **Arquitetura do Sistema:**
O TechRenova é uma aplicação baseada em nuvem, composta por módulos para gerenciamento de usuários, localização de pontos de coleta, transações financeiras e geração de relatórios. Os dados são armazenados em um banco de dados seguro e acessados por meio de APIs para garantir a integração eficiente entre os componentes do sistema.

## **Modelos do Sistema:**
O sistema TechRenova utiliza modelos de objetos para representar usuários, transações e pontos de coleta. Além disso, ele incorpora modelos de fluxo de dados para visualizar o movimento dos resíduos sólidos desde a coleta até a reciclagem. Esses modelos ajudam a entender as interações entre os diferentes componentes do sistema.

## **Evolução do Sistema:**
O sistema foi projetado com flexibilidade para acomodar mudanças futuras nas necessidades dos usuários e avanços tecnológicos. Ele pode ser facilmente atualizado para incluir novos recursos, como métodos de pagamento adicionais e funcionalidades de gamificação para incentivar a reciclagem.

## **Apêndices:**
- Descrição detalhada dos endpoints da API utilizada pelo aplicativo: FrontEnd (React com vite e StylesComponets), BackEnd (NodeJs, Express, MongoDB Atlas, Bcrypt, JsonWebtoken, mongoose, Swagger-ui- express
- Especificações técnicas do hardware recomendado para o servidor de aplicativos.
- Estrutura do banco de dados, incluindo tabelas, relacionamentos e tipos de dados utilizados.

## **Índice: **
- Índice Alfabético
- Índice de Diagramas
- Índice de Funções

Este documento serve como referência fundamental para o desenvolvimento do aplicativo TechRenova, assegurando que todos os requisitos sejam compreendidos e implementados de maneira profissional e eficiente.

