# Visão geral

### Organização Geral

### O aplicativo Recicla Aí é organizado em uma arquitetura modular, dividida em seis subsistemas principais:

- Gerenciamento de Usuários e Perfis

- Mapa e Pontos de Coleta

- Coleta e Entrega

- Gamificação e Recompensas

- Avaliação e Feedback

- Relatórios e Estoque (exclusivo para Receptores)

Essa divisão garante uma organização top-down, permitindo separar responsabilidades, facilitar a manutenção e possibilitar a evolução futura do sistema.

### Regras de Comunicação entre Módulos

- O Módulo de Usuários atua como núcleo de identidade e autenticação, sendo consumido pelos demais para associar dados e permissões a cada ação.

- O Módulo de Mapa se comunica com o Módulo de Coleta e Entrega, permitindo que a seleção de um ponto no mapa inicie uma transação de coleta.

- O Módulo de Coleta e Entrega centraliza as operações transacionais e notifica os demais (ex.: envia eventos para Gamificação, habilita Avaliação, fornece dados para Relatórios).

- O Módulo de Gamificação é reativo, sendo notificado a cada transação finalizada para conceder pontos.

- O Módulo de Avaliação só é habilitado após confirmação de entregas, garantindo confiabilidade no processo.

- O Módulo de Relatórios consome dados consolidados das entregas para gerar dashboards e relatórios.

Essa comunicação é feita majoritariamente por chamadas assíncronas e eventos internos (Observer), evitando acoplamento forte entre módulos.

### Uso de Bibliotecas e Tecnologias de Terceiros

- Supabase (Auth e Banco de Dados): autenticação, persistência e segurança de dados.

- React Native + Expo: base de desenvolvimento mobile multiplataforma.

- React Native Maps (Google Maps ou OpenStreetMap): renderização de mapas interativos e serviços de geolocalização.

- Bibliotecas de gráficos (ex.: Recharts ou Victory Native): geração de dashboards e relatórios visuais.

Essas bibliotecas são integradas aos módulos, mas encapsuladas em camadas de serviço e fachadas (Facade), reduzindo dependência direta.

### Comunicação com Sistemas Externos

- APIs de Mapas (Google/OpenStreetMap): consultas de geolocalização, renderização de mapas e cálculo de rotas.

- Serviços de autenticação social (Google/Facebook login): alternativa de login para usuários.

- Possível integração futura com meios de pagamento externos (ex.: PIX, cartão) via gateways de pagamento.

### Padrão Arquitetural

O sistema adota o padrão Camadas (Layered Architecture), organizado em três principais níveis:

- Apresentação (Frontend/App): telas de interação, formulários, mapas, dashboards.

- Serviços/Negócio: lógica de autenticação, transações de coleta, regras de gamificação, cálculos de relatórios.

- Persistência e Integração: acesso ao banco (Supabase), APIs de mapas e serviços externos.

Adicionalmente, alguns módulos seguem o padrão MVVM (Model-View-ViewModel), separando claramente os dados (Model), a interface (View) e a lógica de apresentação (ViewModel).

# Detalhamento dos módulos

## Módulo de Gerenciamento de Usuários
Este módulo é responsável pelo gerenciamento completo das contas dos três tipos de usuários da plataforma: Geradores, Coletores e Receptores.

### Funcionalidades:
- Cadastro de novos usuários, com distinção entre os perfis: **Gerador**, **Coletor** e **Receptor**.
- Autenticação de usuários via e-mail/senha ou provedores sociais.
- Gerenciamento de perfil (edição de dados pessoais, de contato e, para Coletores/Receptores, informações comerciais).
- Recuperação de senha

### Interfaces:
- Tela de onboarding com seleção do tipo de perfil.
- Formulários de edição de perfil, com campos condicionais baseados no tipo de usuário.
- Tela de perfil com edição de dados.
- Modal de confirmação para ações criticas.

### Integrações:
- Supabase Auth para toda a lógica de autenticação, gerenciamento de sessão e segurança de senhas.
- Módulo de Avaliação e Feedback: Para exibir a nota média do usuário em seu perfil público.

### Padrões de Projeto Utilizados:
**Factory Pattern**: Utilizado para criar instâncias de usuários de acordo com o tipo (Gerador, Coletor, Receptor). A factory centraliza a lógica de criação, aplicando validações específicas para cada tipo de usuário, configurações iniciais de permissões e recursos disponíveis no aplicativo.

**Facade:** Simplifica a interação com o sistema de autenticação e perfis. Uma `UserFacade` expõe métodos simples como `login(email, senha)` ou `updateProfile(dados)`, ocultando a complexidade de interagir com o Supabase Auth para autenticar e com a tabela `profiles` do banco de dados para atualizar os dados.


## Módulo de Gestão de Pontos de Coleta
Gerencia o cadastro, visualização e manutenção dos pontos de coleta no mapa da plataforma.

### Funcionalidades:
- Cadastro de novos pontos de coleta no mapa (disponível para Coletores e Receptores).
- Visualização de pontos de coleta em um mapa interativo.
- Busca e filtragem de pontos por tipo de material aceito, distância ou avaliação.
- Visualização de detalhes de um ponto de coleta (horário de funcionamento, responsável, materiais aceitos).

### Interfaces:
- Tela principal com o mapa interativo
- Formulário de cadastro/edição de ponto de coleta, com seleção de localização no mapa
- Tela de detalhes do ponto com informações completas
- Filtros por tipo de material e distância


### Integrações:
- API de mapas
- Sistema de geolocalização do dispositivo

### Padrões de Projeto Utilizados:
**Observer Pattern**: O mapa atua como um `Observer`. O serviço que gerencia os pontos de coleta atua como o `Subject`. Quando um novo ponto de coleta é cadastrado ou um filtro é aplicado, o `Subject` notifica o mapa para que ele se atualize e renderize os novos marcadores, mantendo a interface sempre sincronizada com os dados.

**Facade Pattern**: Simplifica a interação com as APIs de mapas e geolocalização, fornecendo uma interface única para operações complexas como busca por proximidade, cálculo de rotas e geocodificação reversa.

## Módulo de de Coleta e Entrega
Responsável pelo controle completo do fluxo de entrega de materiais recicláveis.

### Funcionalidades:
- Pré-registro de entrega pelo Gerador
- Confirmação de recebimento (Coletor/Receptor)
- Rastreamento de status da entrega
- Histórico de entregas realizadas
- Geração de comprovantes digitais
- Cancelamento de entregas pré-registradas

### Interfaces:
- Formulário de pré-registro com seleção de materiais
- QR Code para confirmação rápida
- Timeline de status da entrega
- Histórico com filtros por período
- Histórico de todas as coletas e entregas para cada usuário

### Integrações:
- Sistema de geração de QR Code
- Sistema de notificações em tempo real
- Integração com módulo de pagamentos

### Padrões de Projeto Utilizados:
**State Pattern**: Gerencia os diferentes estados de uma entrega (pré-registrada, em trânsito, recebida, confirmada, cancelada), com comportamentos e validações específicas para cada estado

**Facade**: Para simplificar as operações complexas do fluxo de entrega. O controller interage com uma EntregaFacade que possui métodos como iniciarEntregaGerador() ou finalizarEntregaColetor(), que por sua vez orquestram as atualizações no banco de dados, a mudança de estado e a notificação de outros módulos

## Módulo de Avaliações
Gerencia o sistema de avaliações mútuas entre os usuários da plataforma.

### Funcionalidades:
- Avaliação pós-entrega (1-5 estrelas)
- Comentários opcionais nas avaliações
- Cálculo de média de avaliações
- Visualização de histórico de avaliações

### Interfaces:
- Modal de avaliação pós-transação
- Exibição da nota média e comentários no perfil público do usuário

### Integrações:
- Módulo de Coleta e Entrega: Habilita a funcionalidade de avaliação somente após a conclusão de uma entrega entre as partes
- Módulo de Usuários: Fornece os dados de avaliação para serem exibidos nos perfis

### Padrões de Projeto Utilizados:
**Strategy:** Pode ser utilizado para definir diferentes algoritmos de cálculo de reputação. Inicialmente, pode ser uma `EstrategiaMediaSimples`, mas no futuro, poderia ser trocada por uma `EstrategiaMediaPonderada` (que dá mais peso para avaliações mais recentes ou de usuários com maior reputação) sem alterar o restante do código do módulo.

**Proxy:** Um `ProxyDeAvaliacao` pode ser usado para controlar o acesso à funcionalidade de avaliação. Ele pode verificar se uma transação entre os dois usuários realmente foi concluída antes de permitir que a avaliação seja registrada, adicionando uma camada de segurança e validação de regras de negócio.


## Módulo de Gamificação
Responsável pelo sistema de incentivos e recompensas para Geradores e Coletores.

### Funcionalidades:
- Sistema de pontos/moedas 
- Resgate de recompensas


### Interfaces:
- Dashboard de gamificação com progresso
- Catálogo de recompensas

### Integrações:
- Sistema de cálculo de pontos
- Integração com parceiros para recompensas
- Sistema de notificações para conquistas

### Padrões de Projeto Utilizados:
**Strategy Pattern**: Implementa diferentes estratégias de cálculo de pontos baseadas no tipo de material, quantidade, frequência de entregas e participação em desafios especiais.

**Composite Pattern**: Organiza hierarquicamente as conquistas e badges, permitindo conquistas compostas que dependem de múltiplas conquistas menores.

## Módulo de Pagamentos
Gerencia as transações financeiras entre Receptores e Coletores.

### Funcionalidades:
- Registro de valores por tipo de material
- Processamento de pagamentos para Coletores
- Histórico de transações
- Relatórios financeiros
- Sistema de saldo e saques
- Comprovantes de pagamento

### Interfaces:
- Tela de saldo disponível
- Histórico de transações com filtros
- Formulário de solicitação de saque
- Configuração de dados bancários

### Integrações:
- Gateway de pagamento (Stripe/PagSeguro)
- Sistema bancário para transferências
- Geração de relatórios fiscais
- Sistema de notificações de pagamento

### Padrões de Projeto Utilizados:
**Facade Pattern**: Simplifica a integração com múltiplos gateways de pagamento, fornecendo uma interface única para processar transações independente do provedor.

**Observer:** O `ServicoDeGamificacao` se registra como um observador do `ModuloDeColeta`. Quando uma entrega de um Gerador é confirmada com sucesso (um evento), o `ModuloDeColeta` notifica seus observadores. O `ServicoDeGamificacao` então reage a essa notificação, calculando e adicionando as moedas ao perfil do Gerador correspondente.


## Módulo de Relatórios e Analises
Fornece insights e relatórios detalhados para todos usuarios 

### Funcionalidades:
- Geração de relatórios personalizados com filtros (período, tipo de material, etc.), específicos para cada perfil:
    - Para Geradores: Relatórios sobre o total de material reciclado, o impacto ambiental gerado (ex: CO₂ economizado), e o total de moedas ganhas.
    - Para Coletores: Relatórios sobre o volume de material coletado, as entregas realizadas para Receptores e os ganhos financeiros obtidos.
    - Para Receptores: Relatórios sobre o volume de material recebido (por tipo ou por Coletor), pagamentos efetuados e uma funcionalidade exclusiva de controle de estoque.

### Interfaces:
- Tela de Dashboard com gráficos adaptáveis ao perfil do usuário
- Formulário de geração de relatórios com filtros relevantes para cada tipo de conta

### Integrações:
- Módulo de Coleta e Entrega: É a fonte primária de dados para todas as transações de materiais.
- Módulo de Gamificação: Fornece os dados de moedas e recompensas para os relatórios dos Geradores.
- Módulo de Pagamentos: Fornece os dados financeiros para os relatórios de Coletores e Receptores.

### Padrões de Projeto Utilizados:

**Builder**: Essencial para construir os diferentes tipos de relatórios de forma flexível. Em vez de ter uma lógica complexa e cheia de condicionais, o padrão Builder permite a criação de um `Relatorio` passo a passo. Um `Diretor` (Director) analisa o perfil do usuário e utiliza o `Builder` correspondente (`GeradorReportBuilder`, `ColetorReportBuilder`, etc.) para montar um relatório com as seções e dados corretos, garantindo que cada perfil receba apenas as informações que lhe são pertinentes.

**Facade**: Uma `RelatorioFacade` simplifica a interação do frontend com a complexidade da geração de relatórios. O frontend faz uma única chamada, como `gerarRelatorioParaUsuarioAtual(filtros)`, e a fachada se encarrega de identificar o perfil do usuário, invocar o `Diretor` com o `Builder` correto, executar a consulta no Supabase e retornar os dados já formatados. Isso isola a complexidade e mantém o código do controller limpo.


# Diagrama de implantação

![Diagrama de implantacao](https://i.imgur.com/gueVqtD.png)

A aplicação Recicla-aí é um aplicativo mobile planejado para facilitar o processo de captação de entrega de resíduos recicláveis para remetentes que se interessem por estes. Abaixo, será listado os componentes e suas interações: 

## Componentes

- **Frontend Mobile Application** : Uma aplicação mobile feita com React Native + Typescript + Nativewind. Ela será responsável pela camada de apresentação, de modo a oferecer uma experiência interativa ao usuário. Será responsável por fazer as requisições a API do supabase a fim de adquirir e gravar os dados necessários para o fluxo da aplicação funcionar corretamente

- **Supabase API** : O Supabase fornece uma API REST automaticamente gerada baseada no esquema do banco de dados, além de APIs para autenticação, autorização (Row Level Security), storage de arquivos e real-time subscriptions. A plataforma gerencia automaticamente a lógica de acesso aos dados, autenticação de usuários via JWT, e operações CRUD, servindo como backend-as-a-service completo para a aplicação móvel.

- **PostgreSQL Database(Supabase)** :Hospedado na infraestrutura do Supabase, o banco de dados PostgreSQL armazena os dados da aplicação, incluindo informações de usuários, registros e documentos. Ele suporta operações de escrita e leitura realizadas através das APIs do Supabase, com recursos avançados como triggers, functions, Row Level Security (RLS) para controle de acesso granular, e real-time subscriptions para sincronização de dados em tempo real.

- **Supabase Edge Functions** :Executadas na edge da rede Supabase usando Deno, essas funções serverless processam lógicas de negócio complexas, integrações com APIs externas, processamento de webhooks e automações. Elas são acionadas por eventos do banco de dados, chamadas HTTP diretas da aplicação móvel, ou triggers baseados em mudanças de dados, otimizando operações de negócio e mantendo a aplicação móvel leve e responsiva.

## Fluxo de dados

- O usuário interage com a aplicação pelo Frontend Mobile Application

- Através dele, o usuário é capaz de fazer chamadas para a API do Supabase, que processa elas e se comunicará com o banco PostgreSQL que ele também implementa com o intuito de armazenar pontos de coleta, demanda de pedidos, etc.

## Tecnologias 

- **Frontend** : React Native + TypeScript + Nativewind
- **Banco de Dados** : Supabase


# Definição Tecnológica
A escolha das tecnologias e frameworks para o desenvolvimento desta aplicação foi pautada na busca por eficiência, escalabilidade, e uma excelente experiência de desenvolvimento e de usuário. A seguir, detalhamos as ferramentas que compõem nosso stack tecnológico e as razões estratégicas para sua adoção.

Core da Aplicação

- Linguagem: `Typescript`

- Framework Mobile: `React Native`

- Ambiente de Desenvolvimento: `Expo Go`

- Estilização: `Nativewind`

- Backend as a Service (BaaS) / Banco de Dados: `Supabase`

### `Typescript`:

Para garantir um código robusto, de fácil manutenção e menos propenso a erros em tempo de execução, optamos pelo TypeScript. Como um superset do JavaScript, ele nos permite adicionar tipagem estática ao nosso código.

- Vantagens para o projeto:

  - Detecção de Erros: A checagem de tipos em tempo de desenvolvimento nos ajuda a identificar e corrigir bugs antes mesmo de a aplicação ser executada.

### `React Native`:

O React Native foi escolhido como o framework principal para o desenvolvimento do aplicativo mobile. Sua principal vantagem é a capacidade de criar aplicações nativas para Android e iOS a partir de um único código-base.

- Vantagens para o projeto:

  - Economia de Tempo e Recursos: Desenvolvemos para ambas as plataformas simultaneamente, o que acelera o ciclo de desenvolvimento e reduz custos.

  - Performance Nativa: Diferente de outras abordagens híbridas, o React Native compila para componentes de interface de usuário nativos, garantindo uma experiência fluida e responsiva para o usuário final, algo crucial para a funcionalidade do mapa e a interação com os pontos de coleta.

### `Expo Go`:

Para acelerar nosso fluxo de trabalho, utilizamos o Expo Go. Esta ferramenta permite visualizar e testar o aplicativo em dispositivos físicos (Android e iOS) de forma instantânea, sem a necessidade de compilar o código nativo a cada alteração.

- Vantagens para o projeto:

  - Live Reloading: Qualquer alteração no código é refletida em tempo real no aplicativo, tornando o desenvolvimento da interface e a depuração de funcionalidades extremamente rápidos.

  - Facilidade de Compartilhamento: Podemos compartilhar o progresso do desenvolvimento com stakeholders de maneira simples, através de um QR Code, facilitando a coleta de feedbacks.

  - Abstração de Configurações Nativas: O Expo gerencia muitas das complexidades de configuração nativa, permitindo que a equipe foque na lógica de negócio da aplicação.

### `Supabase`:

Como solução de backend, escolhemos o Supabase, uma alternativa open-source ao Firebase que utiliza PostgreSQL. Ele nos fornece um conjunto robusto de ferramentas prontas para uso, o que nos permite focar na experiência do usuário em vez de gerenciar infraestrutura de servidor.

- Vantagens para o projeto:

   - Banco de Dados PostgreSQL: Um banco de dados relacional poderoso e confiável, ideal para estruturar os dados complexos de usuários, pontos de coleta, registros de lixo e relatórios.

  - Autenticação Integrada: Oferece um sistema de gerenciamento de usuários completo e seguro para os três perfis da aplicação (Gerador, Coletor, Receptor).

