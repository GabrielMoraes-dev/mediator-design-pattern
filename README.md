# Mediator — O caos do restaurante

## Identificação

- **Aluno:** Gabriel Corvello Moraes
- **Curso:** Análise e Desenvolvimento de Sistemas
- **Instituição:** UniSenac
- **Disciplina:** Engenharia de Software II
- **Padrão de projeto:** Mediator
- **Categoria:** Comportamental

## Sobre o padrão

O Mediator é um padrão de projeto comportamental que tem como objetivo reduzir a dependência direta entre os componentes de um sistema, utilizando um intermediário responsável por coordenar suas interações.

Dessa forma, os componentes podem se concentrar em suas próprias responsabilidades, sem precisar conhecer diretamente o funcionamento dos demais.

## A história do restaurante do João

### 1. Personagem e cenário

João é um homem de aproximadamente 50 anos que trabalhou durante toda a sua vida no comércio. Com o sonho de empreender, decidiu abrir um pequeno restaurante.

Inicialmente, sua equipe era composta por um garçom, uma cozinheira, um bartender e um caixa. Como o estabelecimento recebia poucos clientes, a comunicação direta entre os funcionários funcionava bem.

### 2. O problema

Com a qualidade da comida, o restaurante começou a ganhar reconhecimento no bairro e atrair cada vez mais clientes.

O aumento do movimento trouxe problemas de comunicação. Todos os setores precisavam conversar diretamente entre si, fazendo com que os funcionários interrompessem suas atividades constantemente.

Como consequência, começaram a surgir pedidos atrasados, duplicados, cobranças incorretas e clientes insatisfeitos.

### 3. A tentativa ingênua

João acreditava que o problema estava na quantidade de funcionários e decidiu contratar mais pessoas.

Porém, essa decisão aumentou a quantidade de interações necessárias entre os funcionários, tornando a comunicação ainda mais complicada.

O problema não estava apenas na quantidade de funcionários, mas na maneira como eles se comunicavam.

### 4. A virada

Em um dia de folga, João saiu para jantar com sua esposa em um restaurante mais sofisticado.

Enquanto aguardava seu pedido, começou a observar o funcionamento do estabelecimento. Percebeu que existia um profissional responsável por organizar os pedidos e coordenar a comunicação entre os setores.

Após pesquisar sobre essa função, João decidiu contratar um coordenador para seu restaurante.

A partir desse momento, os funcionários passaram a comunicar os acontecimentos ao coordenador, que ficou responsável por encaminhar as informações aos setores adequados.

Quando um garçom recebia um pedido, informava o coordenador, que encaminhava os pratos para a cozinha e as bebidas para o bar. Quando o pedido estava pronto, o coordenador avisava o garçom responsável.

Com isso, os erros diminuíram, o atendimento ficou mais organizado e os funcionários conseguiram se concentrar em suas próprias funções.

### 5. A revelação

O coordenador representa o padrão de projeto Mediator.

Antes, todos os setores dependiam diretamente uns dos outros. Após a contratação do coordenador, as interações passaram a ser organizadas por um intermediário.

Na programação, esse padrão utiliza a mesma ideia para reduzir o acoplamento entre os componentes de um sistema.

### 6. A moral

Nem sempre adicionar mais recursos ou componentes é a melhor maneira de resolver um problema. Em alguns casos, é necessário reorganizar a forma como eles interagem.

Entretanto, o coordenador também pode ficar sobrecarregado caso acumule responsabilidades demais. O mesmo pode acontecer com o Mediator em um software.

## Relação entre a história e o padrão

| Elemento da história | Elemento do padrão |
| --- | --- |
| Garçom, cozinheira, bartender e caixa | Componentes |
| Coordenador de pedidos | Mediador concreto |
| Protocolo utilizado para comunicar os acontecimentos | Interface do Mediator |
| Avisos de novos pedidos e pratos prontos | Notificações |
| Organização e distribuição das informações | Lógica de interação |
| Comunicação direta entre os funcionários | Alto acoplamento |
| Comunicação através do coordenador | Redução do acoplamento |

## Sem e com o Mediator

### Sem o Mediator

- Comunicação direta entre os componentes.
- Maior dependência entre os componentes.
- Dificuldade de manutenção conforme o sistema cresce.
- Regras de interação distribuídas entre diferentes componentes.

### Com o Mediator

- Comunicação coordenada por um intermediário.
- Menor dependência direta entre os componentes.
- Responsabilidades mais bem definidas.
- Regras de interação centralizadas.

## Aplicação em software

Um exemplo de aplicação seria um sistema de gerenciamento de restaurantes, composto por componentes responsáveis pelos pedidos, cozinha, bebidas e pagamentos.

Ao registrar um pedido, o componente de pedidos notifica o Mediator, que encaminha as informações necessárias aos componentes responsáveis.

Assim, os componentes não precisam conhecer diretamente uns aos outros, facilitando a manutenção e a organização do sistema.

## Pontos fortes

- Redução do acoplamento entre componentes.
- Centralização das regras de comunicação.
- Facilidade de manutenção.
- Maior possibilidade de reutilização dos componentes.
- Melhor separação de responsabilidades.

## Pontos fracos

- O mediador pode acumular responsabilidades demais.
- Pode se tornar excessivamente complexo.
- Pode evoluir para um Objeto Deus (God Object).
- Pode adicionar complexidade desnecessária em sistemas pequenos.

## Quando utilizar

O Mediator é indicado quando existem vários componentes com interações complexas e forte dependência entre si.

Em sistemas maiores, é possível utilizar diferentes mediadores, desde que cada um possua responsabilidades bem definidas.

## Quando não utilizar

Não é recomendado quando existem poucos componentes e a comunicação direta entre eles já é simples. Nesses casos, adicionar um intermediário pode gerar complexidade sem benefícios suficientes.

## Conclusão

A história do restaurante demonstra como a centralização das interações pode reduzir dependências e melhorar a organização.

O Mediator aplica esse mesmo conceito no desenvolvimento de software, permitindo que os componentes colaborem sem depender diretamente uns dos outros.

## Referências

- [Refactoring Guru — Mediator](https://refactoring.guru/pt-br/design-patterns/mediator)
- GAMMA, Erich; HELM, Richard; JOHNSON, Ralph; VLISSIDES, John. Design Patterns: Elements of Reusable Object-Oriented Software. Addison-Wesley, 1994.

## Fontes das imagens

- [Imagem 01 — Supabase](https://cujvhhvxkqguxwkrqkal.supabase.co/storage/v1/object/public/article-images/ai-auto-1785411167005-yxyeuh7vyhs.png)
- [Imagem 02 — Abrahão](https://cdn.abrahao.com.br/base/e4d/2b6/e6f/como-agilizar-atendimento-restaurantes.jpg)
- [Imagem 03 — Google Imagens](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQaMZefBgUaESFW26Fh2AyOrKuyyHzEcQoRcSsu66FIPcBu0WCHBdhxDRFU&s=10)
- [Imagem 04 — Restaurante Industrial](https://restauranteindustrial.com.br/wp-content/uploads/2023/02/equipe-trabalhando-em-restaurante-industrial.jpg)
- [Imagem 05 — KCMS](https://www.kcms.com.br/blog/wp-content/uploads/2018/12/262546-reclamacoes-de-clientes-saiba-como-lidar-e-agir-em-favor-do-seu-negocio.jpg)
- [Imagem 06 — Insight Gastro](https://insightgastro.com.br/wp-content/uploads/2026/10/006-brigada-pre-servico-prancheta.png)
- [Imagem 07 — AMESP](https://amesp-sp.org.br/wp-content/uploads/2025/11/2-Ambiente-3.jpg)
- [Imagem 08 — Franco Bachot](https://servircomrequinte.francobachot.com.br/wp-content/uploads/2023/07/cooking-class-chef-kitchen-with-meat-preparation-teaching-gourmet-meal-recipe-learning-culinary-course-people-mentor-with-lesson-food-education-cuisine-knowledge-hospitality-1024x540.jpg)
- [Imagem 09 — Tripadvisor](https://dynamic-media-cdn.tripadvisor.com/media/photo-o/26/6e/a5/34/somos-um-restaurante.jpg?w=1200&h=1200&s=1)
- [Imagem 10 — Simpliza](https://blog.simpliza.com.br/wp-content/uploads/2023/06/sistema-de-caixa-para-restaurante-gratis-simpliza-2.jpg)
- [Imagem 11 — TheFork Manager](https://www.theforkmanager.com/hubfs/Imported_Blog_Media/3-el-tenedor-atraer-clientes-bartender-restaurante-May-12-2025-04-54-09-6756-PM.jpg)
- [Imagem 12 — Magnific](https://img.magnific.com/fotos-gratis/equipe-de-cozinha-feliz-vestindo-um-uniforme-ao-lado-de-uma-mesa-com-legumes-picados-posando-para-uma-camera-na-cozinha-de-um-restaurante_613910-18631.jpg?semt=ais_hybrid&w=740&q=80)
- [Imagem 13 — Magnific](https://img.magnific.com/fotos-gratis/jovem-casal-bebendo-vinho-e-se-divertindo-durante-o-almoco-em-um-bar-o-foco-esta-no-homem_637285-2049.jpg?semt=ais_hybrid&w=740&q=80)
- [Imagem 14 — Dreamstime](https://thumbs.dreamstime.com/b/gar%C3%A7ons-preparando-mesas-no-restaurante-foto-vertical-de-uma-equipe-espera-etnicicamente-diversa-trabalhando-em-restaurantes-311365418.jpg)

Os diagramas de comunicação e as montagens da apresentação foram elaborados no Canva.

---

Trabalho acadêmico desenvolvido para a disciplina de Engenharia de Software II — 2026.
