# 3.1 Requisitos Funcionais (RF)

Os requisitos funcionais descrevem as ações, comportamentos e recursos que o sistema SecPHP deve executar e disponibilizar aos usuários.

## Gerenciamento de Acesso e Contas (Autenticação)

RF-001 – Cadastro de Usuário por CPF Único

O sistema deve permitir o cadastro de usuários mediante o preenchimento de Nome, E-mail, Senha e CPF. O CPF deverá ser validado e possuir restrição de unicidade no banco de dados, impedindo o cadastro de contas duplicadas no Plano Gratuito.

RF-002 – Registro de Aceite dos Termos (Conformidade)

O sistema deve concluir o cadastro somente após o usuário aceitar os Termos de Uso e a Política de Privacidade, registrando no banco de dados a data, horário e endereço IP do aceite.

RF-003 – Vinculação de Subcontas (Multi-User)

O sistema deve permitir que o administrador do Plano Empresarial convide, vincule e gerencie até 8 (oito) contas de usuários operadores, vinculadas à mesma assinatura corporativa.

RF-004 – Bloqueio Automatizado por Inadimplência

O sistema deverá verificar o status financeiro da assinatura e suspender automaticamente o acesso à API e ao painel administrativo quando o atraso no pagamento ultrapassar 15 (quinze) dias corridos.

## Esteira de Varredura e Análise (Core do Sistema)

RF-005 – Upload e Submissão de Código PHP (SAST)

O sistema deve disponibilizar uma interface para envio do código-fonte, permitindo ao usuário realizar upload de arquivos .php ou colar o código diretamente no Playground para análise.

RF-006 – Controle de Limite de Scans por Plano

O sistema deve contabilizar as análises realizadas durante o ciclo mensal e aplicar limites de acordo com o plano contratado:

Plano Gratuito: até 5 análises por mês;
Plano Profissional: até 15 análises por mês.

RF-007 – Rotina de Exclusão Efêmera de Código

Após a emissão do relatório, o sistema deverá excluir permanentemente os arquivos .php enviados para análise em até 24 horas, utilizando funções de exclusão física, como unlink() no PHP.

RF-008 – Persistência Separada de Metadados Estatísticos

Mesmo após a exclusão do código-fonte, o sistema deverá manter armazenados no banco de dados apenas os metadados estatísticos e o histórico técnico das vulnerabilidades encontradas, como:

data da análise;
quantidade de vulnerabilidades;
linhas onde as falhas foram identificadas.
## Relatórios e Dashboard

RF-009 – Emissão de Relatório Técnico de Vulnerabilidades

O sistema deverá gerar um relatório detalhado contendo as vulnerabilidades de SQL Injection identificadas, indicando a linha do código onde a falha foi encontrada (por exemplo, concatenações diretas de variáveis $_POST e $_GET) e apresentando sugestões de correção.

RF-010 – Triagem Analítica de Falsos Positivos

O sistema deverá disponibilizar uma interface para que usuários dos planos corporativos possam solicitar uma revisão humana das vulnerabilidades apontadas pelo scanner automatizado, reduzindo a ocorrência de falsos positivos.

# 3.2 Requisitos Não Funcionais (RNF)

Os requisitos não funcionais definem as restrições, características de qualidade, segurança e desempenho que o sistema SecPHP deve atender durante seu funcionamento.

## Segurança e Privacidade

RNF-001 – Isolamento de Ambiente (Sandbox)

O processamento da análise estática de código deverá ocorrer em ambientes isolados e temporários (Sandbox), garantindo que os arquivos enviados por um usuário não possam acessar ou interferir nos dados de outros usuários.

RNF-002 – Criptografia de Credenciais e Chaves de API

Todas as senhas, chaves de API e tokens de autenticação deverão ser protegidos antes do armazenamento no banco de dados, utilizando algoritmos seguros, como bcrypt ou AES-256.

RNF-003 – Rastreabilidade e Guarda de Logs (Marco Civil da Internet)

O sistema deverá registrar e armazenar logs de auditoria e de acesso de forma íntegra e segura, mantendo essas informações pelo período mínimo exigido pelo Marco Civil da Internet.

## Desempenho e Tecnologia

RNF-004 – Compatibilidade Tecnológica

O motor de análise deverá ser desenvolvido especificamente para interpretar códigos escritos em PHP e identificar vulnerabilidades relacionadas à utilização do banco de dados MySQL.

RNF-005 – Tempo de Resposta do Scanner

A análise estática de um arquivo individual não deverá ultrapassar o tempo máximo de resposta da aplicação (timeout), apresentando os resultados de forma rápida e otimizada.

RNF-006 – Escalabilidade da Nuvem

A infraestrutura do SecPHP deverá utilizar serviços em nuvem, permitindo o aumento automático de recursos computacionais conforme o crescimento do número de usuários e análises simultâneas, principalmente nos planos corporativos.

# PERSONAS

As personas foram desenvolvidas com o objetivo de representar os principais perfis de usuários do SecPHP. Elas auxiliam na compreensão das necessidades, objetivos e dificuldades do público-alvo, contribuindo para o desenvolvimento de uma interface mais intuitiva e funcionalidades que atendam às expectativas dos usuários.

## Persona 1

Nome: Vitor Silva
Idade: 20 anos
Profissão: Auxiliar de TI

Vitor Silva trabalha como Auxiliar de TI em uma empresa industrial na região de Mogi Guaçu. Possui conhecimentos tecnológicos de nível intermediário, pois utiliza sistemas e presta suporte aos usuários diariamente, além de ter contato com desenvolvimento de software e bancos de dados.

Seu principal objetivo é encontrar vulnerabilidades em aplicações desenvolvidas em PHP antes que elas sejam colocadas em produção, garantindo maior segurança e qualidade nos sistemas.

Ao utilizar o SecPHP, Vitor considerou a plataforma fácil de usar. O Dashboard chamou sua atenção por ser organizado, moderno e minimalista, facilitando a localização das informações e a navegação entre as funcionalidades. Também achou que os textos apresentados na página inicial explicam de forma clara o propósito da ferramenta.

Como dificuldade, observou que alguns termos técnicos utilizados nos relatórios, como patch, podem ser difíceis de entender para usuários com pouca experiência em segurança da informação. Além disso, acredita que a plataforma poderia disponibilizar mais opções de planos, como um plano intermediário voltado para desenvolvedores que utilizam a ferramenta individualmente.

Suas principais necessidades são uma interface intuitiva, relatórios fáceis de interpretar e um processo rápido para identificar e corrigir vulnerabilidades.

## Persona 2

Nome: Carlos Henrique
Idade: 29 anos
Profissão: Analista de Sistemas

Carlos Henrique trabalha como Analista de Sistemas em uma empresa do setor de logística. Entre suas responsabilidades estão a manutenção e o desenvolvimento de sistemas internos utilizados para controlar entregas, estoque e cadastro de clientes. Possui conhecimentos tecnológicos de nível avançado, principalmente em PHP e MySQL.

Seu principal objetivo é garantir que os sistemas utilizados pela empresa sejam seguros, identificando vulnerabilidades antes que sejam colocados em produção e evitando possíveis ataques que possam comprometer os dados da organização.

Ao utilizar o SecPHP pela primeira vez, Carlos considerou a plataforma intuitiva e de fácil utilização. O processo de envio do código foi rápido e o relatório apresentou as vulnerabilidades de forma organizada, indicando os trechos do código que precisavam ser corrigidos.

O recurso que mais chamou sua atenção foi a correção com Inteligência Artificial, que apresenta sugestões para solucionar as vulnerabilidades encontradas, facilitando o trabalho da equipe de desenvolvimento. Também destacou como diferencial o fato de a ferramenta ser especializada em aplicações desenvolvidas em PHP com banco de dados MySQL.

Sua principal dificuldade é analisar manualmente grandes quantidades de código, o que aumenta o tempo de desenvolvimento e dificulta a identificação de vulnerabilidades mais complexas.

Suas principais necessidades são uma ferramenta confiável, rápida e prática, que automatize a análise de segurança e contribua para que a empresa disponibilize sistemas mais seguros e protegidos contra vulnerabilidades como SQL Injection.

## Persona 3

Nome: Fernando Andrade
Idade: 27 anos
Profissão: Desenvolvedor de Software

Fernando Andrade trabalha como Desenvolvedor de Software em uma empresa de tecnologia que desenvolve sistemas web para diversos clientes. Possui conhecimentos tecnológicos de nível avançado, trabalhando diariamente com PHP, MySQL e outras tecnologias voltadas ao desenvolvimento de aplicações.

Seu principal objetivo é identificar vulnerabilidades nos sistemas desenvolvidos pela empresa de forma rápida e eficiente, garantindo maior segurança antes da entrega dos projetos aos clientes.

Ao utilizar o SecPHP, Fernando teve uma experiência bastante positiva. O tema escuro da plataforma chamou sua atenção por ser agradável e confortável durante longos períodos de uso. Além disso, considerou a interface organizada e fácil de navegar.

Entre os recursos que mais gostou está a funcionalidade de Scan, que permite analisar arquivos e corrigir o código, tornando o processo de identificação e correção de vulnerabilidades muito mais rápido. Outro destaque foi o Sandbox, que oferece liberdade para escrever códigos diretamente na plataforma, testar alterações, visualizar erros e realizar correções de forma prática, sendo também uma excelente ferramenta para estudo e aprendizado.

Sua principal dificuldade é realizar análises manuais em projetos grandes, onde localizar vulnerabilidades pode exigir muito tempo e aumentar as chances de alguma falha passar despercebida.

Suas principais necessidades são uma ferramenta completa, com interface agradável, análise rápida, relatórios claros e recursos que facilitem tanto a identificação quanto a correção de vulnerabilidades, aumentando a produtividade da equipe de desenvolvimento.

# Fluxo de Interação de Dados

<img width="594" height="407" alt="image" src="https://github.com/user-attachments/assets/79aafcb3-a8f4-4043-9e02-7440bddb9ccc" />


O fluxo de interação de dados do SecPHP demonstra como as informações percorrem o sistema desde o acesso do usuário até a realização das análises e geração dos relatórios.

1. Tela Inicial

Ao acessar o SecPHP, o usuário visualiza a página inicial, onde conhece as principais funcionalidades da plataforma. Nessa tela, é possível realizar o cadastro de uma nova conta, efetuar o login ou utilizar uma conta de demonstração para conhecer o funcionamento do sistema antes de contratar um dos planos disponíveis.

2. Cadastro

Caso seja um novo usuário, ele deverá preencher seus dados pessoais, como nome, e-mail, CPF e senha, além de aceitar os Termos de Uso e a Política de Privacidade.

Após o envio do formulário, as informações são encaminhadas ao banco de dados, onde o sistema realiza as validações necessárias, verificando, por exemplo, se o CPF já está cadastrado. Estando todas as informações corretas, a conta é criada com sucesso.

3. Login

Para acessar a plataforma, o usuário informa seu e-mail e senha.

O sistema valida essas informações no banco de dados. Caso as credenciais estejam corretas, o acesso é liberado e o usuário é direcionado ao Dashboard. Caso contrário, uma mensagem de erro é exibida informando que os dados inseridos são inválidos.

4. Dashboard

Após o login, o usuário é direcionado ao Dashboard, onde o sistema consulta automaticamente o banco de dados e apresenta um resumo das informações mais importantes da conta.

Entre elas estão:

quantidade de análises realizadas;
ameaças encontradas;
vulnerabilidades corrigidas e falsos positivos;
Security Score;
histórico das últimas análises.

Esses dados são atualizados automaticamente para fornecer uma visão geral da segurança dos projetos analisados.

5. Novo Scan

Na tela Novo Scan, o usuário pode escolher entre duas formas de análise.

Ficheiro Único

O usuário seleciona um arquivo PHP para ser analisado. Após o envio, o sistema verifica se existem vulnerabilidades no código.

Caso sejam encontradas falhas, o sistema apresenta:

as vulnerabilidades identificadas;
a linha em que cada vulnerabilidade foi encontrada;
o nível de criticidade;
uma opção para corrigir automaticamente o código utilizando Inteligência Artificial.

Após a correção, o usuário poderá realizar o download do código corrigido.

Diretório do Projeto

Também é possível selecionar uma pasta inteira contendo vários arquivos PHP.

Ao finalizar a análise, o sistema apresenta:

quantidade total de arquivos analisados;
quantidade de arquivos seguros;
quantidade de arquivos com vulnerabilidades;
quantidade de ameaças críticas.

O usuário pode selecionar cada arquivo individualmente para visualizar suas vulnerabilidades e realizar a correção automática quando desejar.

6. Laboratório (Sandbox)

Na tela Laboratório (Sandbox), o usuário pode escrever ou colar manualmente um trecho de código PHP.

Após clicar em Analisar Código, o sistema realiza a análise e apresenta, no console localizado ao lado do editor, todas as vulnerabilidades encontradas.

Caso existam problemas no código, o usuário poderá utilizar a Inteligência Artificial para gerar uma versão corrigida, que substituirá automaticamente o trecho vulnerável dentro do editor.

7. OWASP Top 10

Nesta tela, o sistema organiza automaticamente todas as vulnerabilidades encontradas conforme a classificação da OWASP Top 10.

Para cada categoria são exibidas informações como:

tipo da vulnerabilidade;
quantidade de vezes que foi encontrada;
linha do código onde ocorreu.

Essa organização facilita a identificação das falhas mais recorrentes durante as análises.

8. Relatórios

Na tela de Relatórios, o usuário pode visualizar o histórico completo das análises realizadas.

Cada relatório apresenta informações como:

data e hora da análise;
nome da pasta ou arquivo analisado;
status da análise.

Além disso, cada registro possui três opções:

visualizar novamente as vulnerabilidades encontradas;
baixar o código original;
baixar o código corrigido.

Também existe um botão que permite limpar todo o histórico de relatórios, caso o usuário deseje.

9. Meu Perfil

Na tela Meu Perfil, o usuário pode visualizar e editar algumas informações da sua conta.

Entre as funcionalidades disponíveis estão:

alterar o nome;
alterar a foto de perfil;
visualizar o endereço de e-mail cadastrado;
verificar o plano contratado.

10. Configurações

Na tela Configurações, o usuário pode personalizar o funcionamento do sistema conforme suas preferências.

Entre as opções disponíveis estão:

alternar entre tema claro e tema escuro;
ativar ou desativar a detecção de SQL Injection;
configurar outras preferências relacionadas ao funcionamento da plataforma.

Todas as alterações realizadas são salvas automaticamente pelo sistema.

11. Gerenciar Operadores

A tela Gerenciar Operadores é destinada aos usuários do Plano Empresarial.

Nela, o administrador pode criar e gerenciar até 8 subcontas, permitindo que outros colaboradores da empresa utilizem o SecPHP com as mesmas funcionalidades do plano contratado.

Além disso, o administrador pode:

visualizar todos os operadores cadastrados;
verificar o status de cada conta (ativa ou inativa);
excluir operadores quando necessário.

Essa funcionalidade facilita o gerenciamento das equipes que utilizam a plataforma dentro da empresa.

# Heurísticas de Nielsen

Durante o desenvolvimento do protótipo do SecPHP, foram consideradas as 10 Heurísticas de Usabilidade de Jakob Nielsen, com o objetivo de criar uma interface intuitiva, organizada e de fácil utilização. Essas heurísticas contribuíram para tornar a navegação mais simples, reduzir erros e melhorar a experiência dos usuários durante a utilização da plataforma.

1. Visibilidade do Status do Sistema

O sistema informa constantemente ao usuário o que está acontecendo durante sua utilização. No Dashboard são exibidos indicadores como a quantidade de ficheiros analisados, número de ameaças críticas, falsos positivos e o Security Score.

Durante a execução de uma análise, o usuário acompanha o andamento do processo e, ao final, recebe um relatório com os resultados encontrados. Além disso, mensagens de sucesso, erro e avisos são exibidas sempre que uma ação é realizada.

2. Correspondência entre o Sistema e o Mundo Real

A interface utiliza uma linguagem simples e próxima da realidade dos usuários da área de tecnologia. Os menus possuem nomes objetivos, como Novo Scan, Relatórios, Configurações e Laboratório, facilitando o entendimento das funcionalidades.

Também são utilizadas cores de fácil interpretação:

Verde: indica segurança e sucesso;
Vermelho: representa vulnerabilidades e erros;
Amarelo: sinaliza alertas e situações que exigem atenção.
3. Controle e Liberdade do Usuário

O SecPHP permite que o usuário tenha controle sobre suas ações durante toda a navegação.

É possível:

cancelar operações;
limpar o código inserido no Sandbox;
alternar entre os temas claro e escuro;
ativar ou desativar funcionalidades nas configurações;
sair da conta a qualquer momento.

Essas opções proporcionam maior liberdade e tornam a utilização mais confortável.

4. Consistência e Padronização

Toda a interface segue um padrão visual consistente. Os menus permanecem na mesma posição em todas as telas, os botões mantêm o mesmo estilo e as cores possuem sempre o mesmo significado.

Essa padronização facilita o aprendizado do sistema, melhora a navegação e evita confusões durante o uso.

5. Prevenção de Erros

O sistema foi desenvolvido para reduzir a ocorrência de erros antes que eles aconteçam.

Entre as medidas adotadas estão:

aceitação apenas de arquivos com extensão .php para análise;
restrição de acesso ao gerenciamento de operadores apenas para administradores;
disponibilização de determinadas funcionalidades somente para usuários com planos específicos.

Essas validações ajudam a evitar operações incorretas e acessos indevidos.

6. Reconhecimento em vez de Memorização

As principais funcionalidades permanecem sempre visíveis por meio do menu lateral, evitando que o usuário precise memorizar onde cada recurso está localizado.

Além disso, os ícones, títulos e botões facilitam a identificação rápida das opções disponíveis, tornando a navegação mais intuitiva.

7. Flexibilidade e Eficiência de Uso

O SecPHP oferece diferentes formas de realizar uma análise de segurança.

O usuário pode:

analisar um único arquivo PHP;
analisar um diretório completo;
utilizar o Laboratório (Sandbox) para escrever ou colar códigos e testá-los diretamente na plataforma.

Dessa forma, tanto usuários iniciantes quanto profissionais mais experientes conseguem utilizar o sistema de maneira prática e eficiente.

8. Estética e Design Minimalista

A interface foi desenvolvida seguindo um estilo minimalista, apresentando apenas as informações realmente importantes em cada tela.

O tema escuro proporciona maior conforto visual durante longos períodos de utilização, enquanto a organização dos cartões, menus e espaços contribui para uma leitura mais clara e uma navegação sem distrações.

9. Ajudar os Usuários a Reconhecer, Diagnosticar e Corrigir Erros

Quando uma vulnerabilidade é encontrada, o sistema apresenta sua classificação, localização no código e nível de criticidade.

Além disso, a Inteligência Artificial fornece sugestões de correção para auxiliar o desenvolvedor na resolução do problema. Os relatórios também organizam as vulnerabilidades de acordo com a classificação da OWASP Top 10, facilitando a compreensão dos resultados e priorizando a correção das falhas mais importantes.

10. Ajuda e Documentação

O SecPHP foi desenvolvido para ser intuitivo, reduzindo a necessidade de suporte durante sua utilização.

Mesmo assim, os textos explicativos presentes nas telas orientam o usuário sobre o funcionamento das funcionalidades. Como melhoria futura, pretende-se implementar uma área de Ajuda e Suporte, contendo perguntas frequentes (FAQ), tutoriais e um canal de atendimento para esclarecer dúvidas e oferecer suporte sempre que necessário.

# PROTÓTIPO

## Tela Inicial
 
<img width="594" height="292" alt="image" src="https://github.com/user-attachments/assets/8f3bd0ac-57cd-4ad5-8182-d26c87500edf" />
<img width="591" height="285" alt="image" src="https://github.com/user-attachments/assets/ed002e1b-64d2-45a1-9baf-e64adb9ef464" />
<img width="591" height="289" alt="image" src="https://github.com/user-attachments/assets/c9b5bc7a-1fab-4703-a99a-f1dd5c4b1a6c" />
<img width="596" height="291" alt="image" src="https://github.com/user-attachments/assets/8a45d84e-f90e-45d0-b8fa-c100ce765105" />

Objetivo

Apresentar o SecPHP, explicar o propósito da ferramenta, demonstrar seus diferenciais, descrever a metodologia de análise e apresentar os planos disponíveis para contratação.

Funcionalidades
Cabeçalho fixo para navegação rápida entre as seções Funcionalidades, Metodologia e Planos;
Exibição dos planos Gratuito e Pro, apresentando benefícios, limitações e botões para contratação ou acesso ao modo de teste;
Alternância entre tema escuro e tema claro;
Botões para acesso direto às telas de Login e Cadastro.
Componentes Utilizados
Barra de navegação superior;
Cards de diferenciais;
Cards da metodologia;
Cards dos planos;
Botões de ação.
Fluxo de Navegação

Acesso ao site → Página Inicial → Navegação pelas seções → Escolha do Plano → Cadastro ou Login

Decisões de Design
Organização das informações seguindo uma sequência lógica: o que é → o que oferece → como funciona → planos;
Utilização de ícones de confirmação e negação para facilitar a comparação entre os planos;
Interface limpa, contendo apenas os elementos essenciais para facilitar a compreensão.

## Tela de Cadastro
<img width="646" height="314" alt="image" src="https://github.com/user-attachments/assets/ff13fc07-bdff-4135-9cef-f960718644de" />

Objetivo

Permitir o cadastro de novos usuários no Plano Gratuito.

Funcionalidades
Preenchimento dos dados pessoais;
Validação do CPF;
Validação da senha (comprimento mínimo);
Aceite dos Termos de Uso e Política de Privacidade;
Criação da conta;
Link para usuários já cadastrados acessarem a tela de Login.
Componentes Utilizados
Cartão de formulário;
Logotipo;
Campos de entrada;
Campo de senha com máscara;
Caixa de seleção;
Botão principal;
Link secundário;
Controle de tema.
Fluxo de Navegação

Página Inicial → Criar Conta → Preenchimento → Validação → Envio

Caso exista algum erro, o sistema exibe uma mensagem.
Caso os dados estejam corretos, o usuário é redirecionado para a tela de Login.

Decisões de Design
Apenas os campos essenciais são apresentados;
Exemplos de preenchimento reduzem erros;
Destaque para o aceite dos Termos de Uso, reforçando a conformidade com a LGPD e o Marco Civil da Internet;
Mensagens de validação orientam o usuário antes do envio do formulário.

## Tela de Login
<img width="633" height="305" alt="image" src="https://github.com/user-attachments/assets/21f946af-11ff-4a2d-98c3-3e76b48ea709" />

Objetivo

Permitir o acesso seguro dos usuários cadastrados ao sistema.

Funcionalidades
Login utilizando e-mail corporativo e senha;
Botão para autenticação;
Link para criação de conta;
Link para retorno à página inicial;
Campo de senha protegido por máscara.
Componentes Utilizados
Cartão centralizado;
Campos de entrada;
Botão principal;
Links secundários;
Controle de tema.
Fluxo de Navegação

Página Inicial → Login → Validação das Credenciais

Se os dados estiverem corretos, o usuário é direcionado ao Dashboard.
Caso contrário, uma mensagem de erro é apresentada.

Decisões de Design
Interface simples e centralizada;
Ênfase na segurança das credenciais;
Alto contraste para facilitar a leitura.

## Dashboard
<img width="676" height="328" alt="image" src="https://github.com/user-attachments/assets/495f24ac-4e1c-4be8-90bd-dd268575708a" />

Objetivo

Apresentar um resumo das análises realizadas, permitindo uma visão geral da segurança dos projetos.

Funcionalidades
Quantidade de ficheiros analisados;
Número de ameaças críticas;
Vulnerabilidades corrigidas e falsos positivos;
Security Score;
Resumo da última auditoria;
Histórico das últimas análises.
Componentes Utilizados
Cards de métricas;
Gráficos;
Indicadores visuais;
Botões de atalho;
Menu lateral;
Área de notificações.

Fluxo de Navegação

Login → Dashboard → Acesso às funcionalidades

Decisões de Design
Destaque para as informações mais importantes;
Redução do número de cliques;
Utilização de cores padronizadas para facilitar a interpretação.

## Novo Scan
<img width="675" height="328" alt="image" src="https://github.com/user-attachments/assets/920875b6-5a66-4e73-bc3b-7206724334dd" />
<img width="685" height="336" alt="image" src="https://github.com/user-attachments/assets/f87a1adb-3d5c-49da-9151-4de14b216932" />

Objetivo

Permitir que o usuário envie arquivos PHP ou projetos completos para análise.

Funcionalidades
Upload de arquivo PHP;
Upload de diretório;
Área Drag and Drop;
Execução da análise;
Correção automática do código.

Componentes Utilizados
Área de upload;
Botões;
Caixa de seleção;
Área Drag and Drop;
Menu lateral.

Fluxo de Navegação

Dashboard → Novo Scan → Upload → Processamento → Relatório → Correção

Decisões de Design
Duas formas de envio para atender diferentes necessidades;
Destaque visual da sintaxe do código;
Identificação clara das vulnerabilidades;
Organização das informações para facilitar a leitura.

## Laboratório (Sandbox)
<img width="709" height="347" alt="image" src="https://github.com/user-attachments/assets/b55833e4-7d44-42bd-b368-f15c5983c52a" />

Objetivo

Permitir que o usuário escreva ou cole códigos PHP para análise.

Funcionalidades
Editor de código;
Inserção manual;
Botão Limpar;
Inserir Exemplo;
Analisar Código;
Console de resultados;
Correção automática com Inteligência Artificial.

Componentes Utilizados
Editor de código;
Botões;
Console;
Menu lateral.

Fluxo de Navegação

Dashboard → Laboratório → Inserção do Código → Análise → Correção

Decisões de Design

O editor ocupa grande parte da tela para oferecer conforto durante a escrita do código, enquanto o console permanece ao lado exibindo os resultados e permitindo acompanhar as correções em tempo real.

## OWASP Top 10
<img width="736" height="363" alt="image" src="https://github.com/user-attachments/assets/c3ef005e-f23c-49aa-9c50-49391046ebca" />

Objetivo

Classificar automaticamente as vulnerabilidades encontradas conforme o padrão OWASP Top 10.

Funcionalidades
Exibição das categorias OWASP;
Quantidade de ameaças;
Lista das vulnerabilidades encontradas.

Componentes Utilizados
Cards;
Indicadores coloridos;
Barra de progresso;
Lista de vulnerabilidades.

Fluxo de Navegação

Dashboard → OWASP Top 10 → Visualização das Vulnerabilidades

Decisões de Design

Cada categoria foi representada por um card independente, facilitando a identificação das vulnerabilidades mais recorrentes.

## Relatórios
<img width="723" height="348" alt="image" src="https://github.com/user-attachments/assets/3eb26831-a8e3-4e7b-bc54-6b53b9637b03" />


Objetivo

Permitir a consulta do histórico completo das análises realizadas.

Funcionalidades
Histórico de análises;
Visualização dos relatórios;
Download do relatório;
Download do código original;
Download do código corrigido;
Limpeza do histórico.

Componentes Utilizados
Tabela;
Botões de ação;
Ícones;
Indicadores de status.
Fluxo de Navegação

Dashboard → Relatórios → Visualizar → Download

Decisões de Design

Foi utilizada uma tabela contendo data, horário e informações da análise, permitindo localizar rapidamente qualquer relatório.

## Meu Perfil
<img width="737" height="355" alt="image" src="https://github.com/user-attachments/assets/4c9a6f70-46a2-4f1a-b22f-f2f6f8b453c9" />

Objetivo

Permitir que o usuário visualize e atualize suas informações pessoais.

Funcionalidades
Visualização do nome;
Visualização do plano contratado;
Alteração do nome;
Alteração da foto de perfil;
Salvamento das alterações.

Componentes Utilizados
Avatar;
Campos de entrada;
Botão principal;
Menu lateral.

Fluxo de Navegação

Dashboard → Meu Perfil → Alteração dos Dados → Salvar

Decisões de Design

As informações editáveis foram concentradas em uma única tela, tornando o processo mais simples e rápido. Apenas o nome e a foto podem ser alterados, preservando a segurança dos demais dados da conta.

## Configurações
<img width="745" height="364" alt="image" src="https://github.com/user-attachments/assets/29718912-3ca2-48a6-9a96-1adb827fe6b8" />

Objetivo

Permitir a personalização das funcionalidades do sistema.

Funcionalidades
Ativar ou desativar a detecção de SQL Injection;
Ativar a detecção de credenciais expostas;
Ativar ou desativar a Inteligência Artificial;
Alterar entre tema claro e escuro.

Componentes Utilizados
Switches;
Painéis;
Menu lateral.

Fluxo de Navegação

Dashboard → Configurações → Alterar Preferências → Salvamento Automático

Decisões de Design

Os controles do tipo Switch foram utilizados para tornar as alterações rápidas e intuitivas, seguindo o padrão adotado por sistemas modernos.

## Gerenciar Operadores
<img width="714" height="347" alt="image" src="https://github.com/user-attachments/assets/d9c3730e-550b-4487-ba72-6b965c2cc6aa" />

Objetivo

Permitir que administradores gerenciem e criem contas para os operadores vinculados à empresa.

Funcionalidades
Criar subcontas;
Listar operadores;
Excluir operadores;
Controlar o limite de usuários.

Componentes Utilizados
Formulários;
Tabela;
Botões;
Campos de texto.

Fluxo de Navegação

Dashboard → Gerenciar Operadores → Cadastro → Banco de Dados → Operador Criado

Decisões de Design

A tela foi dividida em duas áreas: uma destinada ao cadastro de novos operadores e outra para a visualização dos operadores existentes, facilitando o gerenciamento da equipe e tornando as ações mais organizadas.

# UI / UX

Durante o desenvolvimento da interface do SecPHP, buscamos criar um sistema moderno, intuitivo e de fácil utilização para profissionais da área de Tecnologia da Informação. O principal objetivo foi proporcionar uma navegação simples, permitindo que o usuário encontre rapidamente as funcionalidades necessárias para realizar análises e corrigir vulnerabilidades em aplicações desenvolvidas em PHP.

Identidade Visual

A identidade visual do SecPHP foi desenvolvida para transmitir uma imagem de tecnologia, segurança e confiabilidade. O logotipo é composto por um escudo acompanhado do nome SecPHP, reforçando a proposta da plataforma de proteger aplicações desenvolvidas em PHP.

Toda a interface segue um padrão visual consistente, mantendo o mesmo estilo de botões, menus, ícones e componentes em todas as telas do sistema. Essa padronização facilita o reconhecimento das funcionalidades pelo usuário e evita que ele se perca durante a navegação.

Paleta de Cores

O SecPHP utiliza, por padrão, uma interface em tema escuro (Dark Mode), proporcionando maior conforto visual durante longos períodos de utilização. Entretanto, pensando na preferência de cada usuário, o sistema também oferece a opção de alternar para o tema claro.

As principais cores utilizadas são:

Verde: representa segurança, sucesso e proteção. É utilizado em botões principais, indicadores positivos e mensagens que demonstram que o sistema está funcionando corretamente.
Vermelho: representa vulnerabilidades críticas, erros e situações que exigem atenção imediata. Sempre que uma vulnerabilidade é encontrada, tanto as mensagens quanto os relatórios utilizam essa cor para destacar a gravidade da situação.
Amarelo: utilizado para alertas, avisos e indicação de possíveis falsos positivos, chamando a atenção do usuário para situações que necessitam de verificação.
Cinza e Preto: são as cores predominantes da interface, proporcionando um visual moderno, organizado e destacando as informações mais importantes da plataforma.

A combinação dessas cores contribui para uma interface limpa, agradável e de fácil interpretação.

Tipografia

Foi utilizada uma tipografia moderna, de fácil leitura e adequada para ambientes digitais, priorizando a clareza das informações apresentadas.

Os títulos possuem tamanho maior para destacar cada funcionalidade e cada tela do sistema, enquanto os textos explicativos utilizam um tamanho menor, auxiliando o usuário durante a navegação.

Além disso, toda a plataforma utiliza a mesma família tipográfica, garantindo padronização, organização e uma melhor experiência de leitura.

Ícones

Os ícones foram utilizados para facilitar a navegação e tornar a identificação das funcionalidades mais rápida e intuitiva.

Entre os principais ícones utilizados estão:

ícone de alerta amarelo com ponto de exclamação para indicar atenção;
ícone vermelho com exclamação para representar vulnerabilidades críticas;
ícones de pastas para representar os relatórios e os arquivos analisados;
ícone de escudo para simbolizar segurança;
e ícones simples para a identificação do usuário, configurações e notificações para facilitar a navegação entre as telas.

Esses elementos visuais reduzem a necessidade de leitura constante dos menus e tornam a utilização da plataforma mais intuitiva.

Acessibilidade

Durante o desenvolvimento do SecPHP, foram considerados princípios básicos de acessibilidade para tornar a plataforma mais fácil de utilizar.

Entre as principais características implementadas estão:

alto contraste entre texto e fundo;
botões grandes e facilmente identificáveis;
utilização de cores para destacar informações importantes;
organização das informações em blocos bem definidos;
menu lateral de fácil localização e acesso.

Essas decisões contribuem para uma navegação mais simples e confortável para diferentes perfis de usuários.

Responsividade

O foco principal do SecPHP é a utilização em computadores, pois a plataforma foi desenvolvida para atender empresas e profissionais que trabalham com desenvolvimento de software e segurança da informação.

Mesmo assim, a interface poderá ser projetada para apresentar boa adaptação a diferentes tamanhos de tela, mantendo uma estrutura organizada e uma navegação fluida em diferentes resoluções.

Experiência do Usuário (UX)

Toda a experiência de utilização foi planejada para tornar o processo de análise de vulnerabilidades o mais simples possível. Desde o login até a geração dos relatórios, as funcionalidades foram organizadas de forma lógica e intuitiva, reduzindo o número de cliques necessários para realizar as principais tarefas.

Entre as principais decisões adotadas para melhorar a experiência do usuário estão:

menu lateral fixo para acesso rápido às funcionalidades;
indicadores visuais utilizando cores para identificar vulnerabilidades;
área Playground (Sandbox) para testar códigos de forma rápida;
relatórios simples e organizados;
classificação automática das vulnerabilidades conforme a OWASP Top 10;
painel de gerenciamento de operadores para clientes empresariais;
configurações simplificadas por meio de botões do tipo Switch.

Além disso, foram realizadas avaliações com usuários durante o desenvolvimento do protótipo. Os participantes relataram que a interface é intuitiva, organizada e fácil de utilizar, destacando principalmente:

o tema escuro, que proporciona maior conforto visual;
a rapidez na execução das análises;
a organização e clareza dos resultados apresentados;
a praticidade do Laboratório (Sandbox) para testar e corrigir códigos.

Esses feedbacks contribuíram para aperfeiçoar o protótipo e validar as decisões adotadas durante o desenvolvimento da interface.

Justificativa das Escolhas

Todas as decisões relacionadas à interface e à experiência do usuário foram tomadas com o objetivo de desenvolver uma plataforma moderna, organizada e de fácil utilização.

Como o SecPHP é voltado principalmente para empresas e profissionais da área de desenvolvimento de software, optou-se por um design minimalista, reduzindo distrações e destacando apenas as informações essenciais para a análise de segurança.

Essa abordagem facilita a navegação, melhora a produtividade do usuário e torna o processo de identificação e correção de vulnerabilidades mais rápido, eficiente e intuitivo.



