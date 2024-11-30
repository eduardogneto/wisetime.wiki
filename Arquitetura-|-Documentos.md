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

O usuário interage com o sistema WiseTime por meio de uma interface gráfica intuitiva. Ele pode registrar batidas de ponto, consultar seu histórico de horas e enviar solicitações relacionadas, como ajustes de ponto ou justificativas.

### 2. Container:

Representado pelo Container React, este componente fornece a interface gráfica (frontend) utilizada pelo usuário para acessar o sistema. Ele captura as ações do usuário, como registros de ponto ou envio de solicitações, e realiza requisições para o back-end via HTTP/JSON, garantindo uma experiência fluida e responsiva.

### 3. API (Back-end):

O back-end, hospedado em um servidor Tomcat, é responsável por processar as requisições recebidas do frontend, executar a lógica de negócios e gerenciar os dados do sistema. Ele se comunica com o banco de dados para registrar batidas de ponto, armazenar solicitações e calcular saldos de horas. Todas as comunicações entre a API, o banco de dados e quaisquer serviços externos utilizam o formato JSON/HTTP, garantindo segurança e eficiência.

### 4. Banco de Dados (PostgreSQL):

O sistema utiliza o banco de dados PostgreSQL para gerenciar e armazenar dados persistentes, como batidas de ponto, solicitações de ajustes e informações de usuários. O back-end consulta e atualiza o banco de dados conforme necessário, garantindo que o sistema esteja sempre sincronizado e que os dados estejam disponíveis para o frontend.

# Diagrama de Casos de Uso

# Diagrama de Modelo de Persistência (utilizado DER)

![ER](https://github.com/user-attachments/assets/df962d95-625c-45ed-b219-89033755eda6)
