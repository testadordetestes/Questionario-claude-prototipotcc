''45- muito provavelmente que sim, e iremos discutir isso e os requisitos não funcionais antes de você começar  realmente a produzir''
''46- a principio o único que tenho em mente seria um tempo de carregamento entre 3 e 5 segundos (um pouco mais para tarefas mais pesadas)''
47- Todas as funcionalidades definidas para o protótipo deverão ser implementadas e funcionais. Caso alguma implementação exija um serviço pago, seu custo deverá ser analisado previamente e, quando possível, será utilizada uma alternativa gratuita.
''48- A definição dos módulos essenciais será revisada junto aos requisitos funcionais e não funcionais. A princípio, os módulos de autenticação, análise de perfil, resultados, trilhas, simulados e desempenho/feedback atendem ao núcleo do sistema, ficando o gerenciamento de conta/perfil para avaliação posterior.
49- a principio eu dividi a ideia toda de todo o projeto em 2: sonho e realidade, o sonho seria uma interação total professor aluno e o professor poder auxiliar, o currículo e a redação serem gerados e corrigidos por uma ia assim como a trilha e o questionário serem procedurais, dentre diversas outras coisas que na teoria são fantásticas, mas estou trabalhando mais na realidade, então vai ser só visão do estudante mesmo
50- também não manjo muito disso, pelo que lembro seria apenas usar um sistema de hash e não comentou muito mais sobre, entretanto se puder me explicar melhor agradeço 
51- por enquanto fica fora do projeto
52-  a principio seria direto no dashboard mas pode criar um onboard, não tinha pensado nessa ideia ainda
53- pode sim, e como já citei em outros itens o banco guarda até 5 sessões de simulado, na sexta vez antes de iniciar, exibe-se um aviso de que o primeiro feito será apagado do histórico, o usuário pode apagar o questionário 2 ou 3 se assim preferir manter o primeiro de qualquer jeito
54- Em caso de falha de serviços externos ou funções críticas, o sistema deverá apresentar mensagens de erro amigáveis e manter as demais funcionalidades disponíveis. Para recursos dependentes de IA, poderá existir um modo demonstrativo com conteúdo previamente preparado, identificado claramente como demonstração.
55- se não precisar pagar, pode ser captcha, com erro fixo de 5 vezes para podermos apresentar no TCC com mais confiança, tiver que pagar pode ser um aviso do tipo, tente novamente mais tarde
56- sim, poderá
57- não teria certeza, mas podemos implementar depois
58-  A sessão expirará após um período configurável de inatividade. O tempo poderá ser alterado diretamente pela plataforma, através de uma área de **Administração Técnica**, acessível apenas a administradores.
Isso permitirá definir, por exemplo, **30 minutos** para o uso normal ou reduzir temporariamente para **10 segundos** durante a apresentação do TCC, facilitando a demonstração da funcionalidade.
Quando o tempo de inatividade for atingido, o usuário será desconectado e deverá realizar o login novamente.