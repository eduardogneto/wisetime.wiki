# Diagramas C4

## Visão Geral

![C4 drawio](https://github.com/user-attachments/assets/ea09e450-24c8-407d-aabf-56091cf37a73)

Este diagrama ilustra a interação entre os principais componentes do sistema Wisetime.

### Administrador:

Representa o usuário gerencial que utiliza o Wisetime para gerenciar a empresa, criando usuários, verificar períodos, gerando relatórios, criando times e verificando a auditoria de toda a empresa.

### Coordenador:

Representa o usuário gestor que utiliza o Wisetime para gerenciar os seus funcionários, aqueles que fazem parte do seu mesmo time, verificar períodos, gerando relatórios, aprovando solicitações dos usuários do seu time. Podendo fazer as mesmas ações que um usuário funcionário

### Funcionário:

Representa o usuário funcionário que utiliza o Wisetime para bater ponto, acessar o histórico de pontos dentro do período atual, podendo enviar solicitações de adição de ponto manual ou adição de atestado.

### Wisetime:

Sistema de controle de tempo que automatiza processos, permite aprovações ágeis, auditoria detalhada e relatórios eficientes, adaptando-se ao trabalho remoto.

# Visão de Contêineres

![C42 drawio](https://github.com/user-attachments/assets/0f92d45f-d5c5-4678-8635-6fec8c1d2324)

### 1. Usuário:

O usuário interage com o sistema WiseTime por meio de uma interface gráfica intuitiva.

### 2. Container:

Representado pelo Container React, este componente fornece a interface gráfica (frontend) utilizada pelo usuário para acessar o sistema. Ele captura as ações do usuário, como registros de ponto ou envio de solicitações, e realiza requisições para o back-end via HTTP/JSON, garantindo uma experiência fluida e responsiva.

### 3. API (Back-end):

O back-end, hospedado em um servidor Tomcat, é responsável por processar as requisições recebidas do frontend, executar a lógica de negócios e gerenciar os dados do sistema. Ele se comunica com o banco de dados para registrar batidas de ponto, armazenar solicitações e calcular saldos de horas. Todas as comunicações entre a API, o banco de dados e quaisquer serviços externos utilizam o formato JSON/HTTP, garantindo segurança e eficiência.

### 4. Banco de Dados (PostgreSQL):

O sistema utiliza o banco de dados PostgreSQL para gerenciar e armazenar dados persistentes, como batidas de ponto, solicitações de ajustes e informações de usuários. O back-end consulta e atualiza o banco de dados conforme necessário, garantindo que o sistema esteja sempre sincronizado e que os dados estejam disponíveis para o frontend.

# Diagrama de Casos de Uso

## Administrador

![caso de uso administrador drawio (1)](https://github.com/user-attachments/assets/695d2bf0-6cd1-46e5-b3cb-436ce5eefba1)

## Coordenador

![diagrama_coordenador drawio](https://github.com/user-attachments/assets/767ada3b-6f0f-4c0a-af12-d976a100e556)

## Funcionário

![caso de uso funcionario drawio](https://github.com/user-attachments/assets/ce06254f-375d-4e08-ae10-ed7504ec2612)

# Próximos passos

### Mais autonomia para o coordenador​

### Adição de níveis de gestor, variando quantas organizações e times um administrador pode adicionar, o quanto de autonomia ele vai ter.​

### Integração com outras plataformas de gestão de horas.​

### Exportação e Importação de dados via Excel ou CSV​

### Repensar o cálculo de horas dos usuários ser diário.​

### Cerca digital para perímetro.

### Salvar log em API (AWS CloudWatch) ou Prometheus.


# Diagrama de Modelo de Persistência (utilizado DER)

![ER](https://github.com/user-attachments/assets/df962d95-625c-45ed-b219-89033755eda6)

# Requisitos do sistema

## Requisitos funcionais (RF)

[RF01] Registro de Ponto:

Os funcionários devem poder registrar as batidas de forma intuitiva e simplificada através da interface do WiseTime.
Prioridade: Alta.

[RF02] Mostrar Saldo de Horas:

O sistema mostra o saldo de horas total, do ultimo período e do período atual do usuário.
Prioridade: Alta.

[RF03] Validar Usuário Admin e Comum:

O sistema valida o login de usuário administrador, coordenador, ou usuário convencional.
Prioridade: Alta.

[RF04] Processamento de Solicitações de Atestados:

O WiseTime deve possibilitar o processamento de solicitações de atestados pelos funcionários de forma transparente, registrando adequadamente as horas relacionadas.
Prioridade: Baixa.

[RF05] Adição Manual de Pontos:

Os coordenadores devem ter a capacidade de aprovar pontos de entrada e saída dos funcionários quando necessário, garantindo transparência e rastreabilidade.
Prioridade: Baixa.

[RF06] Cadastrar Novo Funcionário:

Possibilidade do usuário administrador cadastrar um usuário.
Prioridade: Alta.

[RF07] Mostrar Relatório de Saldo de Horas:

O sistema mostra todo o relatório de horas dos funcionários.
Prioridade: Média.

[RF08] Mostrar Solicitações de Atestado:

O sistema mostra todas as solicitações em aberto de atestado, dando possibilidade de aprovar ou reprovar.
Prioridade: Baixa.

[RF09] Mostrar Solicitações de Alteração de Ponto:

O sistema mostra todas as solicitações de adição de ponto, podendo aprovar, ou reprovar.
Prioridade: Baixa.

## Requisitos não funcionais (RNF)

[RNF01] Interface Intuitiva e Simplificada:

A interface do WiseTime deve ser intuitiva e simplificada, garantindo que os funcionários possam registrar seu ponto facilmente, sem a necessidade de treinamento extensivo.

[RNF02] Segurança:

O sistema deve garantir a segurança dos dados dos funcionários, implementando medidas robustas de proteção e criptografia.

[RNF03] Desempenho e Escalabilidade:

O sistema deve ser capaz de lidar com um grande volume de registros de ponto e usuários simultâneos, mantendo um desempenho rápido e eficiente.

[RNF04] Disponibilidade:

O WiseTime deve estar disponível de forma confiável, com um tempo de inatividade mínimo para garantir que os funcionários possam registrar seus pontos a qualquer momento necessário.


