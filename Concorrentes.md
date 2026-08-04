# Análise de Concorrentes — SecPHP

## 1. Visão geral

A análise de concorrentes permite compreender como a **SecPHP** se posiciona no mercado de desenvolvimento e segurança de aplicações web.

A plataforma tem como proposta analisar códigos desenvolvidos principalmente em **PHP e MySQL**, identificar vulnerabilidades e apresentar recomendações de correção. Entre os recursos previstos estão análise automatizada, apoio de inteligência artificial, triagem humana, relatórios, histórico de análises, painel baseado no OWASP Top 10 e um ambiente de testes rápidos.

Os concorrentes foram separados em dois grupos:

- **Concorrentes diretos:** empresas da região que desenvolvem sistemas, sites e soluções digitais para clientes semelhantes aos da SecPHP.
- **Concorrentes indiretos:** plataformas de segurança que solucionam parte do mesmo problema, mas possuem atuação nacional ou internacional e modelos diferentes.

---

## 2. Concorrentes diretos

Os concorrentes diretos atuam principalmente na microrregião de Mogi Guaçu. Apesar de trabalharem com tecnologia e desenvolvimento de software, apresentam uma atuação mais generalista. A SecPHP busca se diferenciar pela especialização em segurança de aplicações web.

### 2.1 JVG Desenvolvimento de Software

**Atuação principal:** desenvolvimento de sistemas personalizados, e-commerces e programas corporativos sob demanda.

**Pontos fortes:**

- Experiência no desenvolvimento de soluções personalizadas;
- Capacidade de atender diferentes necessidades empresariais;
- Proximidade com empresas da região.

**Pontos fracos em comparação com a SecPHP:**

- Atuação mais generalista;
- Segurança de código não aparece como serviço principal;
- Não possui, conforme a documentação analisada, o mesmo foco em auditoria automatizada de PHP.

**Diferencial da SecPHP:** plataforma especializada na análise automatizada de vulnerabilidades, podendo complementar os sistemas desenvolvidos pela JVG.

**Possível estratégia:** estabelecer uma parceria para que a JVG utilize a SecPHP na validação de segurança de seus projetos.

---

### 2.2 Robótics Softwares

**Atuação principal:** desenvolvimento de sistemas on-line personalizados, automações comerciais e interfaces responsivas.

**Pontos fortes:**

- Desenvolvimento voltado às necessidades operacionais das empresas;
- Experiência com sistemas personalizados;
- Atuação em automação e eficiência empresarial.

**Pontos fracos em comparação com a SecPHP:**

- Portfólio amplo, porém menos especializado em cibersegurança;
- Não apresenta como foco principal a análise contínua de vulnerabilidades;
- Pode depender de ferramentas externas para auditorias especializadas.

**Diferencial da SecPHP:** combinação entre análise automatizada e triagem humana, formando uma esteira de segurança mais especializada.

**Possível estratégia:** posicionar a SecPHP como autoridade técnica em segurança de aplicações e como serviço complementar aos sistemas da empresa.

---

### 2.3 9CODE.WORK

**Atuação principal:** infraestrutura, integração e monitoramento de sistemas corporativos.

**Pontos fortes:**

- Conhecimento de infraestrutura tecnológica;
- Experiência com integração de sistemas;
- Monitoramento do funcionamento de ambientes corporativos.

**Pontos fracos em comparação com a SecPHP:**

- Maior concentração na infraestrutura e na disponibilidade dos sistemas;
- Menor foco na lógica interna do código-fonte;
- A análise de vulnerabilidades específicas de PHP não é apresentada como atividade central.

**Diferencial da SecPHP:** análise da camada lógica da aplicação, procurando vulnerabilidades diretamente no código-fonte PHP.

**Possível estratégia:** atuar de forma complementar: a 9CODE.WORK protege e monitora a infraestrutura, enquanto a SecPHP analisa a segurança do código.

---

### 2.4 MW7 Design

**Atuação principal:** criação de interfaces, lojas virtuais e páginas institucionais.

**Pontos fortes:**

- Experiência em design e desenvolvimento de interfaces;
- Criação de lojas virtuais e sites institucionais;
- Foco na apresentação visual e na experiência do usuário.

**Pontos fracos em comparação com a SecPHP:**

- A segurança pode não ser o foco principal do processo de criação;
- Maior concentração em interface, identidade visual e presença digital;
- Não apresenta especialização equivalente em auditoria de código PHP.

**Diferencial da SecPHP:** acompanhamento da segurança após o desenvolvimento e identificação de falhas que não são visíveis apenas pela interface.

**Possível estratégia:** oferecer validações e relatórios de segurança para os sites e lojas virtuais desenvolvidos pela agência.

---

## 3. Comparação dos concorrentes diretos

| Empresa | Atuação principal | Principal ponto forte | Limitação em relação à SecPHP | Relação possível |
|---|---|---|---|---|
| **JVG** | Sistemas personalizados e e-commerces | Desenvolvimento sob demanda | Menor especialização em auditoria automatizada | Parceria para validar sistemas |
| **Robótics Softwares** | Sistemas on-line e automação comercial | Soluções operacionais personalizadas | Segurança não é o serviço central | Integração com a esteira de segurança |
| **9CODE.WORK** | Infraestrutura e monitoramento | Conhecimento de ambientes corporativos | Menor foco na lógica do código-fonte | Infraestrutura + segurança de código |
| **MW7 Design** | Sites, interfaces e lojas virtuais | Design e experiência do usuário | Menor foco em vulnerabilidades de backend | Certificação dos projetos desenvolvidos |

### Conclusão sobre os concorrentes diretos

Essas empresas disputam parte do mesmo público, mas não necessariamente oferecem o mesmo produto. Por isso, podem ser consideradas **concorrentes comerciais** e, ao mesmo tempo, **parceiras em potencial**. A SecPHP pode ser integrada aos serviços dessas empresas para analisar os sistemas que elas desenvolvem.

---

## 4. Concorrentes indiretos

Os concorrentes indiretos são ferramentas de segurança consolidadas que resolvem problemas semelhantes aos enfrentados pela SecPHP. Entretanto, possuem escopo, público e funcionamento diferentes.

### 4.1 SonarQube

**Função principal:** análise estática de código para identificar problemas de qualidade e segurança durante o desenvolvimento.

**Pontos fortes:**

- Plataforma reconhecida no mercado;
- Utilização por equipes profissionais de desenvolvimento;
- Capacidade de analisar código de diferentes tecnologias;
- Integração com processos de desenvolvimento.

**Pontos fracos em comparação com a proposta da SecPHP:**

- Pode exigir maior conhecimento técnico para configuração e interpretação;
- Possui abordagem mais ampla e menos direcionada ao pequeno desenvolvedor PHP;
- Não destaca atendimento próximo e triagem humana como parte central do serviço.

**Diferencial da SecPHP:** interface simplificada, suporte em português, custo mais acessível e triagem humana para reduzir falsos positivos.

---

### 4.2 Snyk

**Função principal:** segurança de repositórios, bibliotecas, pacotes e dependências de projetos de software.

**Pontos fortes:**

- Forte atuação em dependências e componentes de terceiros;
- Integração com repositórios e fluxos de desenvolvimento;
- Plataforma SaaS conhecida internacionalmente;
- Aplicável a diferentes linguagens e ambientes.

**Pontos fracos em comparação com a proposta da SecPHP:**

- Pode ser mais complexo para pequenos projetos e usuários iniciantes;
- Escopo amplo, não concentrado exclusivamente em PHP e MySQL;
- Atendimento menos próximo do contexto regional brasileiro.

**Diferencial da SecPHP:** especialização em PHP, suporte em português e atendimento direcionado a pequenas empresas e fábricas de software.

---

### 4.3 Acunetix

**Função principal:** testes dinâmicos de segurança em aplicações web já publicadas e acessíveis para varredura.

**Pontos fortes:**

- Especialização em testes dinâmicos de aplicações web;
- Identificação de vulnerabilidades em sistemas em execução;
- Solução consolidada para auditorias de aplicações publicadas.

**Pontos fracos em comparação com a proposta da SecPHP:**

- Atua principalmente quando a aplicação já está disponível para execução;
- Pode representar uma solução mais complexa e de maior custo para pequenas empresas;
- Possui menor foco na orientação didática e no atendimento regional.

**Diferencial da SecPHP:** atuação preventiva durante o desenvolvimento, analisando o código antes da publicação e reduzindo o custo de correções futuras.

---

## 5. Comparação de funcionalidades

A tabela abaixo compara as funcionalidades destacadas na documentação do projeto. Quando uma função não está descrita nas informações analisadas sobre um concorrente, ela é indicada como **“não destacado”**, evitando afirmar que o recurso não existe.

| Funcionalidade | SecPHP | SonarQube | Snyk | Acunetix |
|---|:---:|:---:|:---:|:---:|
| Análise de código-fonte | **Sim** | Sim | Parcial | Não é o foco principal |
| Foco específico em PHP/MySQL | **Sim** | Não específico | Não específico | Não específico |
| Identificação de vulnerabilidades em dependências | Não destacado | Não é o foco principal | **Sim** | Não é o foco principal |
| Teste de aplicação web em execução | Previsto no escopo geral | Não é o foco principal | Parcial | **Sim** |
| Varredura de diretórios PHP | **Sim, no Plano Pro** | Possível em projetos | Possível por integração | Não é o foco principal |
| Sugestões de correção com IA | **Sim, no Plano Pro** | Não destacado | Possui automações próprias | Não destacado |
| Triagem humana especializada | **Sim** | Não destacado | Não destacado | Não destacado |
| Painel educativo baseado no OWASP Top 10 | **Sim** | Não destacado | Não destacado | Não destacado |
| Playground para testar pequenos trechos | **Sim** | Não destacado | Não destacado | Não destacado |
| Histórico de relatórios | **Sim** | Sim | Sim | Sim |
| Exportação de relatório em PDF | **Sim, no Plano Pro** | Depende da edição/configuração | Depende do plano | Depende do plano |
| Suporte em português e atendimento próximo | **Sim, proposta do projeto** | Não é o diferencial principal | Não é o diferencial principal | Não é o diferencial principal |
| Público principal | Pequenas e médias empresas, estudantes e desenvolvedores PHP | Equipes de desenvolvimento | Equipes DevSecOps e empresas | Empresas que testam aplicações publicadas |

---

## 6. Pontos fortes e fracos da SecPHP

### Pontos fortes

- Especialização em aplicações desenvolvidas em **PHP e MySQL**;
- Interface planejada para ser simples e acessível;
- Combinação de análise automatizada, inteligência artificial e validação humana;
- Identificação da localização da vulnerabilidade no código;
- Recomendações para correção de falhas;
- Painel educativo baseado no **OWASP Top 10**;
- Ambiente Playground para testes rápidos;
- Histórico de análises e geração de relatórios;
- Plano gratuito para experimentação;
- Suporte em português e maior proximidade com o público regional;
- Possibilidade de parceria com empresas de desenvolvimento da região.

### Pontos fracos e desafios

- Plataforma ainda em desenvolvimento e sem o mesmo tempo de mercado dos concorrentes internacionais;
- Escopo inicialmente concentrado em PHP e MySQL;
- Necessidade de validar a precisão do motor e reduzir falsos positivos;
- Dependência de atualizações constantes para acompanhar novas vulnerabilidades;
- Recursos avançados ficam limitados ao Plano Pro;
- Necessidade de demonstrar confiança, estabilidade e proteção do código enviado pelos clientes;
- Menor capacidade inicial de integração com grandes ambientes corporativos.

---

## 7. Principais diferenciais da SecPHP

### 7.1 Especialização em PHP e MySQL

Enquanto ferramentas internacionais atendem várias linguagens e tecnologias, a SecPHP busca aprofundar a análise no ecossistema PHP e MySQL.

### 7.2 Análise automatizada com validação humana

A plataforma combina velocidade de automação com triagem humana, buscando reduzir falsos positivos e tornar os resultados mais compreensíveis.

### 7.3 Orientação para correção

Além de apontar a vulnerabilidade, a SecPHP pretende indicar sua localização e apresentar recomendações de correção baseadas em práticas seguras.

### 7.4 Facilidade de uso

O sistema é planejado para atender usuários que não possuem conhecimento avançado em cibersegurança, com dashboard, indicadores, explicações e painel OWASP.

### 7.5 Atendimento em português

O suporte em português e o contato mais próximo facilitam a utilização por desenvolvedores, estudantes e pequenas empresas brasileiras.

### 7.6 Modelo acessível

O Plano Gratuito permite testes individuais e acesso ao Playground. O Plano Pro libera análises ilimitadas, diretórios completos, IA, relatórios em PDF e suporte prioritário.

### 7.7 Possibilidade de parcerias regionais

A SecPHP pode funcionar como uma camada especializada de segurança para empresas que já desenvolvem sites, sistemas, lojas virtuais e infraestrutura.

---

## 8. Posicionamento competitivo

A SecPHP não pretende competir apenas pelo número de funcionalidades. Seu posicionamento está baseado em quatro elementos:

1. **Especialização:** foco em vulnerabilidades de aplicações PHP e MySQL;
2. **Acessibilidade:** interface simplificada e modelo de planos para diferentes usuários;
3. **Confiabilidade:** combinação de automação, IA e triagem humana;
4. **Proximidade:** suporte em português e relacionamento com pequenas e médias empresas.

### Frase para apresentação

> A SecPHP se diferencia por transformar uma análise de segurança complexa em um processo mais simples, especializado e acessível para desenvolvedores e pequenas empresas que utilizam PHP.

---

## 9. Resumo para apresentação oral

- Os **concorrentes diretos** são empresas regionais de desenvolvimento, design, automação e infraestrutura.
- Eles possuem experiência e proximidade com o cliente, mas apresentam atuação mais generalista.
- Os **concorrentes indiretos** são SonarQube, Snyk e Acunetix, ferramentas consolidadas de segurança.
- Essas plataformas são fortes e possuem grande alcance, mas podem ser mais complexas e menos direcionadas ao pequeno desenvolvedor PHP.
- O principal diferencial da SecPHP é unir **foco em PHP**, **facilidade de uso**, **IA**, **triagem humana**, **suporte em português** e **preço acessível**.
- Em vez de tratar todas as empresas regionais apenas como rivais, a SecPHP pode transformá-las em parceiras.

---

## 10. Observação de consistência técnica

A documentação geral do TCC menciona a metodologia **DAST**, enquanto as telas e funcionalidades do protótipo descrevem principalmente um motor **SAST**, baseado na análise do código-fonte. Antes da apresentação final, o grupo deve padronizar essa definição ou explicar que a plataforma pretende combinar as duas abordagens:

- **SAST:** análise do código sem executar a aplicação;
- **DAST:** teste da aplicação em funcionamento.

Essa distinção evita dúvidas durante a apresentação e torna a comparação com ferramentas como SonarQube e Acunetix tecnicamente mais precisa.

---

**Fonte principal:** documentação interna do TCC *Teste de Vulnerabilidade de Software*, especialmente as seções de prototipagem e análise de concorrentes.
