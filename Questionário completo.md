# Questionário de Definição do Sistema

> Versão reformulada do questionário, com aprofundamento das questões e remoção dos itens que ficaram sem sentido.
> **Total: 93 perguntas.**

---

## PARTE 1 — Núcleo de Inteligência

### Itens 12, 13, 14, 15, 16 e 17

### 12. Perfis / Áreas Profissionais

1. Já existe lista definida de áreas profissionais, ou proponho uma inicial?
2. Se já existe, qual? Se não, quantas áreas no MVP (8, 15, 20+)?
3. Subcategorias dentro de cada área, ou um nível só?
4. Cada área tem ficha com descrição/competências/formações relacionadas? Crio um JSON inicial pra popular o banco?
5. As áreas devem ter algum ícone/imagem representativa, ou só texto?

### 13. Metodologia de Análise de Perfil

6. Confirma: o fluxo `pergunta → característica → pontuação → área → resultado` eu crio do zero, seguindo a lógica conceitual já documentada no escopo (interesse × habilidade)?
7. Cada pergunta pode influenciar mais de uma área ao mesmo tempo, com pesos diferentes?
8. Competências (3º pilar) são avaliadas no mesmo questionário do quiz vocacional, ou em tela/mecanismo separado?
9. Preferências de ambiente (4º pilar): mesmo questionário ou separado?
10. Interesses, habilidades, competências e preferências têm o mesmo peso final na fórmula, ou algum pilar deve pesar mais?

### 14/15. Construção do Quiz do Zero

11. Quantas perguntas você imagina no total (20, 30, 40+)?
12. Formato: múltipla escolha, escala 1–5, sim/não, ou misto?
13. Distribuição igual entre os 4 pilares, ou algum pilar merece mais perguntas?
14. Cada pergunta avalia uma área por vez, ou pode contribuir pra várias simultaneamente?
15. O que caracteriza "resposta neutra" — uma alternativa central tipo "mais ou menos", ou ausência de resposta?
16. Se pular uma pergunta, o sistema bloqueia o avanço (obrigatório) ou permite pular e conta como neutro?
17. O estudante pode voltar e alterar respostas antes de enviar o questionário completo?
18. Responde tudo de uma vez, ou pode salvar parcialmente e retomar depois?
19. Tem barra de progresso visível durante o preenchimento?

### 16. Cálculo dos Resultados

20. Defino os pesos/thresholds exatos (ex: "acima de 70% = alto"), ou você já tem valores em mente?
21. Competências e preferências entram na fórmula final, ou funcionam como filtro/desempate?
22. Mostra todas as áreas ranqueadas, ou só um top 3?
23. Existe compatibilidade mínima abaixo da qual a área nem aparece?
24. Se duas áreas empatarem, como decide a ordem de exibição?

### 17. Recomendações e Feedbacks

25. Trilhas são textos-padrão fixos por situação (4 casos), ou algo mais granular por área específica?
26. Trilhas linkam conteúdo externo, ou ficam só como texto dentro da plataforma?
27. O estudante pode marcar itens da trilha como "concluído", ou a trilha é só informativa?

---
### Itens 18, 19, 20 e 21

28. Implemento todos os tipos de simulado, ou só 1–2 como prova de conceito?
29. Banco próprio por tipo, ou banco único marcado por tipo/competência?
30. Questões: múltipla escolha, texto livre, ou os dois?
31. Gero um conjunto real de questões (5–10 por simulado), ou só a estrutura vazia?
32. Correção objetiva é certo/errado simples? Existe pontuação parcial em algum caso?
33. Pra texto livre, correção automática entra no protótipo, ou fica "não avaliado automaticamente"?
34. Cada simulado tem cronômetro, ou é livre?
35. O estudante pode refazer o mesmo simulado quantas vezes quiser, ou tem limite/histórico?
36. Depois de enviar, mostra o gabarito junto com o feedback, ou só nota e recomendação?
37. Os simulados são desbloqueados progressivamente, ou todos disponíveis desde o início?
38. Feedback com nota + pontos fortes + pontos fracos + recomendação — suficiente, ou mais algum campo?
39. O feedback compara com tentativas anteriores?
40. Existe ligação entre o resultado do simulado e a trilha de desenvolvimento?
41. Currículo/redação: conteúdo estático, ou algo interativo (ex: formulário que monta um currículo simples)?
42. Você tem exemplos prontos de currículo/redação, ou crio conteúdo de exemplo genérico?
43. Se for um gerador simples de currículo, o resultado pode ser baixado (ex: PDF), ou só visualizado na tela?
44. Pra redação, tem tema/prompt específico, ou uso temas genéricos de vestibular/ENEM como exemplo?
---

### Itens 8, 9, 10, 11 e 3

45. Fora o que já está nos objetivos funcionais, falta alguma funcionalidade que você quer garantir?
46. Tem requisito não funcional inegociável (tempo de carregamento, navegador específico, funcionar offline)?
47. "Sem exceção" vale igual pro chatbot de IA e simulados extras, ou dá pra tratar cadastro + quiz + resultado + 1 simulado como núcleo e o resto como complementar (mesmo assim 100% funcional)?
48. Nos módulos (autenticação, análise de perfil, resultados, trilhas, simulados, desempenho/feedback) — falta algum essencial?
49. Vai ter painel para professores/orientadores no protótipo, ou só a visão do estudante?
50. Confirma autenticação: usuário + senha, hash bcrypt, sessão via JWT?
51. Existe "esqueci minha senha" mesmo sem e-mail obrigatório (ex: pergunta de segurança), ou fica fora do protótipo?
52. Depois do login, cai direto no dashboard, ou tem onboarding antes do primeiro questionário?
53. O estudante pode refazer o questionário vocacional mais de uma vez, ou o resultado fica fixo?
54. Existe plano de contingência que você já quer implementado (ex: tela se o chatbot de IA falhar)?
55. Tentativas de login incorretas repetidas: bloqueio temporário, captcha, ou sem limite no protótipo?
56. O estudante pode excluir a própria conta e dados no protótipo?
57. Quer algum texto de "termos de uso"/consentimento no cadastro, mesmo simples, ou fica fora (por ser TCC/teste)?
58. A sessão expira por inatividade, ou fica logado até sair manualmente?

---

### Itens 22, 23, 24, 25 e 26

59. A jornada começa numa landing page pública antes do login, ou o primeiro contato já é cadastro/login?
60. Ordem obrigatória (onboarding → questionário → resultado), ou navegação livre?
61. Abas principais no menu (Dashboard, Questionário, Resultados, Trilhas, Simulados, Currículo/Redação, Perfil)? Lista como já pensou, ou eu proponho?
62. "Todas as abas funcionando" inclui configurações de conta (trocar senha, editar dados)?
63. Confirmando: única referência visual é o LinkedIn (estética, não funcionalidade) — quer que eu me aproxime da paleta dele (azul/branco/cinza), ou só do "espírito" profissional/limpo, com paleta própria?
64. Tom da linguagem: mais formal ("Prezado estudante") ou mais próximo ("Ei, bora começar?")?
65. Responsivo (celular) desde já, ou foco inicial é desktop?
66. Quer modo escuro como opção, ou só um tema no protótipo?
67. Algum elemento de gamificação (barra de progresso geral, badges, streak), ou foge do escopo?
68. Erro de formulário: mensagem inline no campo, toast, ou modal?
69. Loading state visual quando o sistema calcula o resultado do questionário?
70. Quer transições/animações entre telas, ou interface mais direta?
71. Dashboard principal com resumo (cards tipo "seu resultado", "próximo simulado", "progresso da trilha"), ou algo mais simples, só com links?
72. Acessibilidade: seguir algum padrão técnico (WCAG AA), ou diretriz geral de bom senso?
73. Posso usar uma biblioteca de ícones pronta (ex: lucide-react), ou prefere que eu evite dependências visuais externas?

---

### Itens 27–34, 36, 37, 49 e 50

74. Confirma Express como framework Node, ou fico livre pra escolher (já que 14/15 e o backend inteiro serão do zero)?

75. Vite ou Create React App pro setup do React?

76. React Router pro roteamento?

77. Context API/useState é suficiente, ou prefere Redux/Zustand desde já?

78. Estilização: CSS puro, CSS Modules, styled-components, ou Tailwind?

79. ORM pro PostgreSQL (Prisma, Sequelize, Knex), ou queries SQL puras com `pg`?

80. Modelo o banco todo já na primeira leva, ou começo só com o essencial e vou expandindo?

81. Postgres local (instalado ou Docker), ou já pensa em nuvem (Supabase, Neon, Railway) mesmo em teste?

82. Vercel não hospeda servidor Node/Express tradicional nem Postgres nativamente — prefere eu converter o backend em serverless functions, ou hospedar a API separada (Render/Railway) e só o frontend na Vercel?

83. O protótipo entra como pasta/branch no mesmo repositório TCC-CEDUP-2026, ou você quer um repositório novo e separado?

84. Como quer receber o código a cada atualização — zip pra baixar (igual ao GPT), ou subo os arquivos direto no GitHub a cada rodada?

85. Quer script de "seed" pra popular o banco com dados de teste?

86. Concorda com essa ordem de implementação:
	1. Estrutura/ambiente
	2. Banco e models
	3. Autenticação
	4. Questionário/quiz
	5. Cálculo de resultados e recomendações
	6. Simulados
	7. Demais telas e navegação
	8. Refinamento visual
	Ou prefere outra ordem?

87. Testes automatizados (Jest etc.), ou só teste manual seu a cada entrega?
88. Validação de formulário: só frontend, só backend, ou nos dois?
89. Precisa de tratamento de erro genérico visível (página 404 customizada, mensagem "algo deu errado")?
90. Versão do Node que você usa localmente (18, 20, 22)?
91. Chatbot de IA: integração real com API (sua chave, custo real), ou interface pronta com resposta mockada por enquanto?
92. Se for real, tem preferência de provedor, ou fico livre pra escolher o mais simples de integrar?
93. Quer um README simples (só instruções de "como rodar localmente", não documentação do TCC) junto com o código?
