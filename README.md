# [Desenvolvimento de uma aplicação web de três camadas com ASP.NET 2.0, C#, Spring.Net e NHibernate (2010)](https://stahe.github.io/br-pam-aspnet-juin-2010/)

Este documento descreve o desenvolvimento passo a passo do **SimuPaie**, uma aplicação .NET destinada a simular o cálculo da remuneração de profissionais de creches. O foco principal é duplo: **a criação de uma arquitetura de software clara** e **a implementação da solução com as tecnologias .NET da época**. O documento descreve, em particular, uma **arquitetura de três camadas**, composta por uma camada de dados (DAO), uma camada de negócios e uma camada de apresentação, todas integradas por meio do **Spring IoC**.

## Objetivos do curso

O estudo de caso tem como objetivo mostrar como uma aplicação web sustentável pode ser projetada por meio da separação clara das responsabilidades:

- **Camada 1 - DAO**: acesso aos dados armazenados no banco de dados.
- **Camada 2 - Lógica de Negócios**: cálculos salariais e regras funcionais.
- **Camada 3 - IU**: interação com o usuário e exibição dos resultados.
- **Integração** das camadas por meio de **interfaces .NET** e **injeção de dependências com o Spring IoC**.

O documento também descreve o ciclo de processamento de uma solicitação do usuário: a solicitação é recebida pela aplicação, encaminhada, se necessário, para a camada de lógica de negócios e, em seguida, para a camada de dados, após o que uma resposta adequada é enviada de volta ao cliente.

## Versões sucessivas da aplicação

O suporte não se limita a uma única implementação. São oferecidas diversas variantes do SimuPaie para ilustrar várias abordagens arquitetônicas e de interface:

1. uma **versão ASP.NET com um único formulário** em uma arquitetura de camada única;
2. uma versão equivalente, ampliada com **Ajax**;
3. uma **versão ASP.NET de três camadas** com **NHibernate** para acesso aos dados;
4. uma **versão com múltiplas visualizações e uma única página**;
5. uma versão do lado do servidor voltada para **serviços web**;
6. uma versão cliente ASP.NET que utiliza esse serviço;
7. uma **versão com múltiplas visualizações e múltiplas páginas**;
8. uma versão cliente do serviço web;
9. uma variante de três camadas que utiliza mais as classes do Spring, facilitando o uso do NHibernate;
10. uma versão cliente em **FLEX**.

## Requisitos

Este documento destina-se principalmente a um nível **médio**. Pressupõe conhecimentos básicos de:

- **ASP.NET**
- **C# 2008**: classes, interfaces, herança, polimorfismo
- **Spring IoC / injeção de dependências**
- **arquitetura web de três camadas** e o modelo **MVC**.

## Ferramentas e tecnologias abordadas

O estudo de caso baseia-se em um conjunto integrado de ferramentas e frameworks:

- **Visual C# 2008**
- **Visual Web Developer Express 2008**
- **SQL Server Express 2005**
- **Spring.Net / Spring IoC**
- **NHibernate**
- **NUnit** para testes unitários.

## O que este repositório tem a oferecer

Este material é particularmente interessante para leitores que:

- desejam compreender a implementação de uma **arquitetura em n camadas** em um ambiente .NET;
- desejam ver como a apresentação, a lógica de negócios e o acesso aos dados podem ser **separados**;
- desejam explorar o uso do **Spring.Net** para a composição de componentes;
- desejam estudar a integração do **NHibernate** em uma aplicação web ASP.NET;
- desejam seguir um percurso de aprendizagem que vai de uma versão simples a versões mais sofisticadas.

## Conteúdo do material didático

O documento descreve a arquitetura geral da aplicação e ilustra, desde a primeira página, por meio de um esquema, o papel do usuário, da aplicação, das três camadas e do Spring IoC na coordenação do conjunto. Assim, ele serve tanto como **curso de arquitetura**, **guia de projeto** quanto **base de trabalho para uma implementação prática**.

