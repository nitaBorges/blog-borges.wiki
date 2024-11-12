# Fundamentos de Next.js

# O que é Next.js? 
O Next.js, criado pela Vercel, é um framework para desenvolvimento de aplicações web que utiliza a biblioteca React. Ou seja, se você sabe React, poderá começar a criar suas aplicações com Next.js imediatamente usando o conhecimento que já possui! 

O Next.js traz várias funcionalidades muito úteis para o desenvolvimento web que melhoram consideravelmente a qualidade das nossas aplicações sem precisarmos realizar nenhuma configuração ou instalação de outras bibliotecas. Porém, caso você queira customizar algo, é totalmente possível. 

### Quem usa o Next.js? 

Várias empresas estão usando o Next.js, como: 

GitHub, Nubank, Ferrari, Nike, Sony, Marvel, Starbucks, Twitch, TikTok, Lego, Hulu, AT&T, IGN, HostGator, Docker, Material-UI, Expo, Vercel, etc. 

Vamos entender melhor as diferenças entre React puro e Next.js. Mas, antes, vamos recapitular a diferença entre bibliotecas e frameworks. Para isso, realize a leitura deste artigo: https://www.treinaweb.com.br/blog/qual-a-diferenca-entre-framework-e-biblioteca. 

# Quais as diferenças entre React e Next.js? 
Agora que já vimos a diferença entre bibliotecas e frameworks, vamos entender a diferença entre React e Next.js. 

### React 

O React é uma biblioteca que nós usamos para criar componentes. Apenas isso. Caso a gente queira fazer coisas como roteamento, teremos que criar essa funcionalidade ou utilizar uma biblioteca externa, como o React Router. 

Em 100% do tempo estamos no comando, podendo determinar a estrutura da nossa aplicação e o fluxo que vamos utilizar. 

### Next.js 
O Next.js é um framework. Ou seja, ele já possui um fluxo determinado que precisamos seguir. 

Ele possui várias funcionalidades prontas que são voltadas para melhorar a qualidade e performance de aplicações web. Se quiséssemos essas funcionalidades em aplicações com React puro, teríamos que programar ou ir em busca de bibliotecas com essas funcionalidades e integrá-las em nosso código. 

# Quais as funcionalidades do Next.js? 
O Next.js já vem com várias funcionalidades que focam em melhorar a qualidade e performance das aplicações. E tudo isso sem precisar de configurações ou instalação de outras bibliotecas, facilitando o trabalho dos desenvolvedores. 

Vamos conhecer algumas dessas funcionalidades. 

### Páginas e roteamento 

Uma funcionalidade básica em aplicações web é ter várias telas. No React, precisamos criar essa funcionalidade ou usar uma biblioteca como o React Router. 

O Next.js já vem com uma solução pronta e bem simples: crie um arquivo chamado “contato.js” dentro da pasta “pages” e automaticamente você terá uma página “/contato”. 

Além disso, também há como criar páginas de erro facilmente, como 404 e 500. Basta criar os arquivos “404.js” e “500.js” dentro da pasta “pages”. O Next.js vai exibi-las automaticamente quando for necessário. 

Também é possível criar outras páginas de erro customizadas. 

Caso você precise enviar o usuário para outra página quando ele acessar um determinado endereço, também há uma funcionalidade de redirecionamento. 

### Pré-carregamento de páginas 

Quando é exibido um link para outra página da nossa aplicação, o Next.js já carrega as informações dessa página. 

Consequentemente, caso o usuário clique nesse link, a página irá carregar mais rapidamente, pois suas informações já estavam prontas. 

Essa velocidade irá melhorar a experiência do usuário. Este é um simples exemplo das melhorias que o Next.js faz sem necessidade de configurar nada, pois já é automático. 

 

### Criação de APIs 

Assim como a criação de páginas, também podemos criar APIs de forma bem simples. 

Se criarmos um arquivo “produtos.js” na pasta “api”, poderemos fazer requisições GET, POST, PUT, DELETE para “/api/produtos”, por exemplo. 

 

### Criação de sites estáticos 

O problema de usar React puro em um site é que teremos apenas uma página HTML vazia. Ao carregar, ela irá começar a fazer download dos arquivos JavaScript, para então o React entrar em ação e começar a inserir as informações na tela. 

Em aplicações, isso não é um problema, mas em sites isso pode ser muito ruim. 

Caso você precise que seu site apareça em buscadores, ou passar um link para uma rede social, tudo o que os usuários vão enxergar é uma página em branco. 

Com o Next.js, nós podemos, sem configuração nenhuma, gerar sites com todo o código HTML pronto. Ele vai gerar cada arquivo HTML de cada página. 

E qual a vantagem em relação a um site criado com HTML puro? Bom, na hora que ele carregar tudo, ainda teremos todo o poder do React em nossas mãos! 

 

### Criação de aplicações SSR 

Aplicações SSR (server side rendering) são aquelas que são primeiro renderizadas no servidor. 

Quando criamos uma aplicação com React, recebemos um HTML vazio. Só depois de carregar todo o JavaScript é que ele irá buscar as informações e gerar o HTML. 

Com aplicações SSR, ao fazermos o primeiro acesso, o servidor já vai preparar todo o conteúdo HTML, executando o React no servidor mesmo, e retornar ao usuário todo o HTML da página pronto. 

Isso pode ser útil para quando precisamos que buscadores e redes sociais identifiquem o conteúdo de nosso site. Mas outra vantagem bem importante é que, por receber todo o conteúdo já pronto, o usuário vai ter a impressão de que a página carregou mais rapidamente. 

Assim que a página terminar de carregar, o React entra em ação, e continuaremos com todo o poder do React em nossa página. 

 

### Criação dinâmica de páginas 

Imagine que você tem um site com milhares de produtos. Claro, não vamos criar manualmente milhares de páginas. Basta criar uma página e fazer com que os dados vindos do banco de dados a preencham. O produto vai depender do link que o usuário acessar. 

Uma solução seria ter uma aplicação SSR com Next.js. Dependendo do link selecionado, acessamos os dados do produto, geramos a página e devolvemos ao usuário. Algo bem parecido com o que faríamos com PHP, por exemplo. 

Porém, imagine que temos um produto “Sorvete de Morango”. Cada vez que um usuário acessar essa página, ela será gerada. Parece desnecessário ficar criando sempre a mesma coisa, não é mesmo? E seria um grande desperdício de processamento do servidor caso a gente tenha vários usuários acessando essa página diariamente. 

A outra solução seria gerar o site estático. Teríamos um arquivo HTML pronto para “Sorvete de Morango”. Sempre que alguém acessar essa página, retornamos esse HTML pronto. 

Porém, levaria muito tempo para gerar todas as páginas, já que temos milhares de produtos. Uma pequena alteração no seu código, e você teria que gerar todas as milhares de páginas novamente. 

Mas o Next.js tem a solução para isso! Podemos ter algo que mistura SSR e páginas estáticas. 

Se o usuário acessar “Sorvete de Morango”, podemos indicar ao Next.js que gere essa página e salve o HTML dela. Se outras pessoas acessarem essa mesma página, iremos retornar o HTML pronto que já está salvo. 

Se um produto nunca for acessado, nunca iremos gerar uma página para ele. 

Assim, um site com milhares de páginas e milhares de acessos pode ter uma ótima performance com um baixo custo de processamento. 

 

### Otimização de recursos 

O Next.js já vem com funcionalidades para otimizar o carregamento de imagens, fontes e scripts. 

 

### Suporte a ferramentas de melhoria de qualidade de código 

O Next.js já vem preparado para lidar com ferramentas como ESLint e TypeScript. 

 

### Importação dinâmica 

O Next.js também suporta importações dinâmicas, ou seja, importações que só vão carregar um determinado código quando ele realmente for necessário. Isso diminui a quantidade e tamanho de arquivos que os usuários precisam carregar, tornando a aplicação mais rápida. 

Se há algum componente na sua tela que só é exibido se o usuário clicar em um botão, você pode mandar carregá-lo dinamicamente, pois pode ser que o usuário não clique. Enquanto carrega, é possível determinar um componente para ser exibido no lugar, como uma mensagem de “Carregando…”. 

***

# Fundamentos de Next.js

# O que é React? 
O React é uma biblioteca desenvolvida pelo time do Facebook com o intuito de se aplicar o conceito de componentização durante o desenvolvimento de uma aplicação web. Isso quer dizer que, com o auxílio do React e do JavaScript, você poderá desenvolver componentes reutilizáveis na interface de sua aplicação web. Isso certamente acelera e facilita o trabalho que o desenvolvedor normalmente teria ao desenvolver a interface da aplicação web. 

Essa ideia de componentização na verdade não é nova. Ela já era usada há muitos anos no desenvolvimento de aplicações Desktop. Porém, no começo da Internet, o desenvolvimento web era totalmente voltado a sites simples, criados para exibir informações estáticas. 

O próprio Facebook define o React como sendo "uma biblioteca declarativa, eficiente e flexível baseada em JavaScript para construção de interfaces". 

O React se baseia na ideia de criarmos componentes que podem ser reutilizados em toda a aplicação e até em outras aplicações. 

Veja a imagem acima. Ela apresenta vários elementos que representam nossos cursos. Imagine criar um componente que contenha todo o código necessário para exibir esse elemento e, quando quisermos utilizá-lo, bastaria chamá-lo por uma tag criada por nós mesmos como "<Curso />". Assim, fica fácil reutilizá-lo onde quisermos, além da nossa View ficar mais limpa, ao invés de termos várias <div> para todos os lados. 

O React tem boa performance, pois evita acessar diretamente o DOM (já vamos entender isso). 

Como o objetivo do React é focar na criação de componentes, muitas funcionalidades ficam por conta dos desenvolvedores, como requisições, roteamento, internacionalização, etc. 

 Isso pode até parecer ruim, mas na verdade nos dá flexibilidade para integrar com qualquer biblioteca que quisermos. 
