# Técnicas de Levantamento de Requisitos

> Página de wiki baseada na documentação do TCC (Capítulo 2, seção 2.2)

## Visão Geral

A técnica de levantamento de requisitos consiste no processo de identificar, analisar e definir as necessidades e funcionalidades que o sistema deverá atender. Essa etapa é essencial para orientar o desenvolvimento do projeto, garantindo que a solução proposta esteja alinhada aos seus objetivos.

Para este projeto, foram utilizadas as técnicas de **questionários** e **entrevistas**, permitindo a coleta de informações relevantes sobre as necessidades dos usuários e as principais demandas relacionadas à segurança e à análise de vulnerabilidades em aplicações *web*.

---

## Entrevistas

As entrevistas foram realizadas com estudantes concluintes do curso de Desenvolvimento de Sistemas e desenvolvedores em início de carreira, com o objetivo de analisar o nível de preparo técnico em segurança *web* e identificar possíveis lacunas entre a formação acadêmica e as exigências do mercado de trabalho.

A pesquisa foi dividida em três eixos principais:

1. Formação acadêmica
2. Conhecimento técnico
3. Percepção sobre o mercado de cibersegurança

### Formação Acadêmica e Foco em Funcionalidade

Teve como objetivo identificar a relação entre a formação acadêmica e as exigências práticas do mercado de trabalho, verificando se a segurança da informação é abordada adequadamente durante o processo de aprendizagem.

Durante as entrevistas, observou-se uma priorização da funcionalidade dos sistemas em detrimento da segurança da informação. Muitos entrevistados relataram que a cibersegurança é abordada de forma superficial ao longo da formação acadêmica, o que gera insegurança para lidar com ameaças reais no ambiente profissional.

> *"A parte do curso não abrange a segurança prática, e acredito que no momento atual eu não estaria preparado para lidar com futuros ataques reais no mercado de trabalho. Com base na vivência na escola, acredito que focamos mais na parte de funcionalidade. Um professor ou outro chegou a citar a segurança, mas foi apenas uma citação superficial; ninguém se aprofundou nesse tema."*
> — **Entrevistado 1**, Desenvolvedor Júnior, 2026

### Conhecimento Técnico sobre SQL Injection e OWASP

Buscou avaliar o conhecimento dos participantes sobre conceitos relacionados à segurança *web*, principalmente a aplicação prática de mecanismos de defesa contra vulnerabilidades.

Ao aprofundar as questões relacionadas à segurança *web*, verificou-se que a maioria dos entrevistados apresentou dificuldades em aplicar técnicas de proteção contra vulnerabilidades, principalmente em relação ao **SQL Injection** e às diretrizes da **OWASP**. Os relatos evidenciaram uma carência na formação prática voltada à prevenção de falhas de segurança.

### Percepção do Mercado e Validação da Proposta

Teve como finalidade compreender a percepção dos entrevistados sobre a vulnerabilidade das pequenas e médias empresas e validar a necessidade de soluções especializadas em cibersegurança.

Os entrevistados demonstraram uma percepção positiva sobre a proposta do projeto, reconhecendo a importância de soluções acessíveis voltadas às pequenas e médias empresas, especialmente devido à dificuldade de manter equipes internas especializadas em segurança da informação.

> *"Creio eu que a maioria das empresas pequenas e médias podem até ter alguma segurança básica, mas não teria verba o suficiente para manter um serviço ou departamento forte de segurança interna. Acredito que a contratação de uma agência externa seria uma boa ideia, porque eles não teriam que se preocupar em contratar especialistas fixos para realizar esse trabalho, reduzindo os custos."*
> — **Entrevistado 4**, Desenvolvedor Júnior, 2026

### Resultados das Entrevistas

Com base nas entrevistas realizadas, foi possível identificar uma lacuna entre a formação acadêmica e as exigências práticas do mercado de trabalho no que se refere à segurança *web*. Os resultados demonstraram que, embora os entrevistados possuam conhecimentos básicos sobre desenvolvimento de sistemas, muitos apresentam dificuldades na aplicação prática de conceitos relacionados à cibersegurança, como SQL Injection e as diretrizes da OWASP.

Além disso, observou-se uma percepção positiva em relação à necessidade de soluções acessíveis voltadas às pequenas e médias empresas, reforçando a relevância e a viabilidade da proposta desenvolvida neste Trabalho de Conclusão de Curso.

---

## Análise do Formulário (Questionário)

O questionário foi elaborado com o objetivo de coletar dados estatísticos sobre o perfil dos participantes e avaliar a percepção do público em relação à segurança da informação, às vulnerabilidades *web* e à necessidade de soluções especializadas em cibersegurança.

As perguntas abordaram temas como:

- Conhecimento sobre SQL *Injection*
- Familiaridade com as diretrizes OWASP
- Frequência da realização de testes de segurança
- Interesse na contratação de serviços voltados à proteção de dados

### Figura 1 — Nível de Experiência no Desenvolvimento de Aplicações Web

![Nível de Experiência no Desenvolvimento de Aplicações Web](https://github.com/marcospaulofernandes690-droid/Teste-de-Vulnerabilidade-de-Softwares/blob/main/image4.png)

**Fonte:** Autoria própria, 2026

**Análise dos resultados:** O gráfico demonstra que a maioria dos participantes da pesquisa possui pouca experiência com o desenvolvimento de aplicações *web*, sendo que 61,1% se classificam como iniciantes, incluindo estudantes e hobistas. Além disso, 27,8% dos respondentes possuem nível júnior, com até três anos de experiência profissional. Observa-se também uma pequena participação de usuários comuns da *internet* e líderes técnicos, evidenciando a diversidade do público pesquisado.

### Figura 2 — Preocupação das Empresas com Vazamentos de Dados

![Preocupação das Empresas com Vazamentos de Dados](https://github.com/marcospaulofernandes690-droid/Teste-de-Vulnerabilidade-de-Softwares/blob/main/image5.jpeg)

**Fonte:** Autoria própria, 2026

**Análise dos resultados:** Os dados evidenciam que a maioria dos participantes atribui um alto grau de preocupação aos riscos relacionados ao vazamento de dados, demonstrando a relevância da adoção de práticas preventivas e de ferramentas voltadas à segurança digital.

### Figura 3 — Familiaridade com as Diretrizes da OWASP

![Familiaridade com as Diretrizes da OWASP](https://github.com/marcospaulofernandes690-droid/Teste-de-Vulnerabilidade-de-Softwares/blob/main/image6.png)

**Fonte:** Autoria própria, 2026

**Análise dos resultados:** O gráfico demonstra que o conhecimento sobre a fundação OWASP e o seu Top 10 de vulnerabilidades ainda é limitado entre os participantes da pesquisa. Esses resultados evidenciam a necessidade de ampliar a disseminação de conhecimentos relacionados à segurança de aplicações *web*, reforçando a importância de soluções que auxiliem desenvolvedores e estudantes na identificação e prevenção de vulnerabilidades.

### Figura 4 — Conhecimento sobre SQL Injection

![Conhecimento sobre SQL Injection](https://github.com/marcospaulofernandes690-droid/Teste-de-Vulnerabilidade-de-Softwares/blob/main/image7.jpeg)

**Fonte:** Autoria própria, 2026

**Análise dos resultados:** O gráfico evidencia que parte dos participantes ainda possui pouco conhecimento sobre uma das vulnerabilidades mais comuns em aplicações *web*, justificando a necessidade de ferramentas que auxiliem na identificação e correção dessas falhas.

### Figura 5 — Ocorrência de Ataques e Invasões na Empresa Onde Trabalha

![Ocorrência de Ataques e Invasões na Empresa Onde Trabalha](https://github.com/marcospaulofernandes690-droid/Teste-de-Vulnerabilidade-de-Softwares/blob/main/image8.png)

**Fonte:** Autoria própria, 2026

**Análise dos resultados:** O gráfico demonstra que a maioria dos participantes (61,1%) afirmou que a empresa ou o sistema em que atuam nunca sofreu ataques cibernéticos, invasões ou vazamento de dados. Os resultados evidenciam que os ataques cibernéticos são uma realidade presente em parte das organizações. Além disso, a quantidade de participantes que não soube responder reforça a importância de ampliar a conscientização sobre segurança da informação e a adoção de medidas preventivas para a proteção dos sistemas e dos dados.

### Figura 6 — Com que Frequência a Empresa Realiza Testes de Segurança

![Com que Frequência a Empresa Realiza Testes de Segurança](https://github.com/marcospaulofernandes690-droid/Teste-de-Vulnerabilidade-de-Softwares/blob/main/image9.png)

**Fonte:** Autoria própria, 2026

**Análise dos resultados:** O gráfico demonstra que a realização de testes de segurança ainda não é uma prática frequente entre os participantes da pesquisa. A maior parte dos respondentes (44,4%) afirmou que esses testes são realizados apenas quando algum problema é identificado. Além disso, 16,7% informaram que nunca realizam testes de segurança e 11,1% responderam que essa prática nunca ocorre em seus projetos ou empresas. Esses resultados evidenciam a necessidade de incentivar a adoção de medidas preventivas e contínuas, reforçando a importância de ferramentas que auxiliem no monitoramento e na identificação antecipada de vulnerabilidades.

---

## Resumo

| Técnica | Público-alvo | Objetivo principal |
|---|---|---|
| Entrevistas | Estudantes concluintes e desenvolvedores em início de carreira | Avaliar preparo técnico em segurança *web* e lacunas entre formação e mercado |
| Questionário | Público geral da pesquisa | Coletar dados estatísticos sobre percepção de segurança, SQL Injection, OWASP e testes de segurança |

*Fonte: Documentação do TCC — Capítulo 2, Seção 2.2 (Autoria própria, 2026)*
