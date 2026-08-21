74- Será utilizado Express como framework do Node.js para o desenvolvimento do backend e da API a principio, mas quero que me explique melhor antes
75-Será utilizado Vite para a configuração e desenvolvimento do projeto React, novamente a principio  mas quero que me explique melhor antes
76-Será utilizado React Router para gerenciar o roteamento da aplicação, mas novamente quero que me explique melhor antes
77- Não manjo, me explique melhor
78- pode ser CSS puro
79- Será utilizado Prisma como ORM para o PostgreSQL, mas quero explicação também
80- começa com o essencial e vai expandindo
81- Durante o desenvolvimento, será utilizado PostgreSQL local, preferencialmente através do Docker. Posteriormente, para testes finais, hospedagem e apresentação, o banco poderá ser migrado para uma solução em nuvem, como Supabase, Neon ou Railway, conforme a necessidade do projeto.
82-O frontend React será hospedado na Vercel, enquanto a API Node/Express será hospedada separadamente em um serviço como Render ou Railway. O PostgreSQL também poderá ser hospedado em uma solução de nuvem independente. Essa abordagem mantém a arquitetura tradicional do Express sem a necessidade de convertê-lo para serverless functions.
83- quero um novo separado
84- O projeto será atualizado de forma incremental, alterando apenas os arquivos necessários em cada etapa, em vez de substituir o projeto completo por novos ZIPs. O Git/GitHub será utilizado para versionar as alterações, permitindo acompanhar e recuperar versões anteriores quando necessário.
85- sim
86- prefiro algo como:
- **Estrutura do projeto e ambiente**
- **Banco de dados e models**
- **Autenticação e controle de acesso**
- **Estrutura base do frontend e navegação**
- **Onboarding e jornada dos 3 questionários**
- **Cálculo dos resultados e geração das trilhas**
- **Simulados e histórico**
- **Currículo, redação e demais módulos**
- **Administração técnica e configurações**
- **Refinamento visual, animações e responsividade**
- **Testes, correções e preparação para apresentação**

87- Será utilizado principalmente teste manual a cada entrega, verificando as novas funcionalidades e evitando regressões. Testes automatizados poderão ser aplicados nas partes mais críticas do sistema, como autenticação, cálculo dos resultados e principais regras de negócio, sem exigir cobertura automatizada completa do protótipo.
88-A validação dos formulários será realizada tanto no frontend quanto no backend. O frontend fornecerá feedback imediato ao usuário, enquanto o backend fará uma nova validação para garantir a segurança e a integridade dos dados recebidos.
89- Sim. O sistema terá tratamento de erros visível e amigável, incluindo página 404 personalizada, mensagens para falhas inesperadas e opção de tentar novamente quando aplicável. Detalhes técnicos dos erros serão tratados no backend sem serem expostos ao usuário.
90- 20.20
91- O chatbot será integrado a uma API de IA real, com escopo limitado a auxiliar o estudante. O uso da API será controlado para evitar custos desnecessários e a chave ficará protegida no backend. Caso a integração fique indisponível, será utilizado o plano de contingência com modo demonstrativo. preciso de ajuda forte para a implementação da API posteriormente
92- livre para pegar o mais barato e simples
93- Serão produzidas três versões de documentação: a v0.1 conterá o guia completo de instalação e configuração, detalhado para usuários leigos; a partir da v0.1.1, as atualizações apresentarão apenas as alterações realizadas e eventuais mudanças nos passos anteriores; e haverá uma versão separada contendo somente os passos necessários para inicializar o projeto após toda a configuração inicial estar concluída.