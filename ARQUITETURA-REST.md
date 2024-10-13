1 INTRODUÇÃO

REST (Representative State Change) tornou-se uma alternativa ao desenvolvimento web nos últimos anos. Introduzido por Roy Fielding em 2000, REST descreve uma arquitetura que utiliza conceitos básicos da web, como o protocolo HTTP e o uso de capital proxy. Ao fornecer uma forma simples e eficiente de comunicação entre clientes e servidores, REST facilita a integração da entrega de serviços, tornando-a simples e gerenciável. Este artigo, forma de avaliação da disciplina de Arquitetura de Software da 4º Fase da Eng. de Software da UniSATC, visa explorar os conceitos fundamentais da arquitetura REST, suas vantagens e seu impacto no desenvolvimento de sistemas modernos.

2 FUNDAMENTAÇÃO TEÓRICA

2.1 Conceito de REST

A arquitetura REST, como definida por Roy Fielding, é baseada nos princípios que regem a interação entre sistemas distribuídos. O foco central do REST é a manipulação de "recursos", que são representações de qualquer dado manipulável pelo sistema, como usuários, produtos ou pedidos. Cada recurso é identificado por um URI (Uniform Resource Identifier) único, e as operações sobre esses recursos são realizadas utilizando verbos do protocolo HTTP: GET, POST, PUT, DELETE, entre outros (FIELDING, 2000). Essa abordagem orientada a recursos proporciona uma maneira uniforme de acessar e modificar informações dentro de um sistema.

2.2 Componentes de uma Requisição RESTful

Uma requisição RESTful é composta por quatro elementos principais: o Verbo HTTP, o Header, o Path (URI) e o Corpo (Body) da requisição. O Verbo HTTP especifica a operação desejada sobre o recurso, como buscar informações (GET), criar novos recursos (POST), atualizar dados existentes (PUT) ou removê-los (DELETE). O Header contém metadados sobre a requisição, incluindo informações de autenticação, tipo de dados e permissões. O Path é o endereço do recurso, enquanto o Corpo é utilizado para enviar os dados na criação ou atualização de recursos (LIMA, 2020).

2.3 Vantagens da Arquitetura REST

REST oferece diversas vantagens em comparação a outras arquiteturas de integração de sistemas. Uma das principais características do REST é sua simplicidade: ele utiliza a infraestrutura existente da web, como o protocolo HTTP, sem a necessidade de camadas adicionais de abstração ou protocolos complexos, como o SOAP (Simple Object Access Protocol). A independência entre cliente e servidor é outra vantagem significativa, permitindo que ambos evoluam de forma independente, desde que a interface (API) permaneça consistente (DIAS, 2022). Além disso, REST facilita a escalabilidade de sistemas, permitindo que os servidores tratem múltiplas requisições simultâneas e distribuam as operações em diferentes nós da rede. Como REST é orientado a recursos, ele favorece a modularidade do sistema, permitindo o desenvolvimento de partes independentes da aplicação, o que facilita a manutenção e a evolução da solução ao longo do tempo.

2.4 REST x SOAP

Enquanto REST foca na simplicidade e leveza das requisições, SOAP é uma alternativa que oferece mais robustez, porém com maior complexidade. SOAP é um protocolo de comunicação que utiliza XML para descrever mensagens e operações. Embora o SOAP seja mais completo em termos de segurança e transações distribuídas, ele pode ser excessivo para aplicações que exigem apenas uma comunicação simples e eficiente entre cliente e servidor. REST, por sua vez, é mais utilizado em sistemas que priorizam a agilidade, flexibilidade e escalabilidade. Por exemplo, enquanto uma chamada REST pode ser feita com um simples verbo HTTP, como "GET /usuarios", uma chamada SOAP exigiria uma mensagem XML complexa com cabeçalhos adicionais para autenticação e estruturação dos dados, tornando-o mais pesado para aplicações que requerem um alto volume de tráfego (LIMA, 2020).

3 CONCLUSÃO

A arquitetura REST se consolidou como uma solução prática e eficiente para o desenvolvimento de sistemas distribuídos, sendo amplamente utilizada na construção de APIs. Sua simplicidade e independência entre cliente e servidor oferecem flexibilidade para a criação de sistemas escaláveis e modulares. Ao adotar os princípios do REST, desenvolvedores conseguem criar interfaces claras, robustas e que se integram facilmente com uma vasta gama de tecnologias, desde dispositivos móveis até aplicações em nuvem. Com o avanço contínuo da tecnologia e a necessidade crescente de sistemas distribuídos e altamente conectados, o REST continua a ser uma escolha relevante para o desenvolvimento de sistemas modernos.

4 REFERÊNCIAS BIBLIOGRÁFICAS

DIAS, Vinícius. Microsserviços: padrões de projeto. 2022. Disponível em: https://www.alura.com.br/conteudo/microsservicos-padroes-projeto--amp?gclid=Cj0KCQiA-JacBhC0ARIsAIxybyMWnxYKjw-89Hu83cWtsd1IYwKkKw-Kz4MHEuJ7X2x0oEWKM6ufaYMaAhdXEALw_wcB. Acesso em: 29 nov. 2022.

FIELDING, Roy. Architectural Styles and the Design of Network-based Software Architectures. University of California, Irvine, 2000.
LIMA, Guilherme. REST: Conceito e fundamentos. 2020. Disponível em: https://www.alura.com.br/artigos/rest-conceito-e-fundamentos. Acesso em: 28 nov. 2022.

MARQUES, Jorge Umberto Scatolin. Arquitetura orientada a serviços e microsserviços, computação em nuvem e mobile. Disponível em: https://portalaluno.unyleya.edu.br/1097847/curso/165206/modulo/2816230/sala/216490. Acesso em: 27 nov. 2022.

