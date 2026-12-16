# Projeto---GuardAI-Agente-Inteligente-para-Ciberseguran-a-e-An-lise-de-Vulnerabilidades
Projeto da aula - GuardAI; Agente Inteligente para Cibersegurança e Análise de Vulnerabilidades na DIO


Foi feito utilizando de base as etapas ensinadas em aula, todo novo arquivo e/ou funcionalidade adicionada, como no seguinte código:

# GuardAI; Agente Inteligente para Cibersegurança e Análise de Vulnerabilidades

## Conhecendo o DIO Agent
Pesquise pelo DIO Agent para achar o projeto no GitHub da Digital Innovations, vá ate a parte de Hermes e pegue o código, para instalar no VsCode (Windows native).

## Instalando o Hermes e Explorando o projeto
Abra um terminal, cole o código do Hermes e espere a instalação, depois, baixe o projeto do DIO Agent, abra a pasta dio-agent-safe no VsCode.

O Hermes será o ambiente utilizado pelo agente, no AGENTS.md fica a “personalidade” que o agente seguirá.











## Construindo o GuardAI Especialista em AppSec
Dê clique direito em cima da pasta agent > new file, nomeie de app.py, dentro do arquivo, escreva:

1     import sqlite3
2
3    def fazer_login(usuario, senha):
4    |     conexao = sqlite3.connect(‘banco_de_dados.db’)
5    |     cursor = conexao.cursor()
6    |  
7    |     querry = f”SELECT * FROM usuarios WHERE username = ‘{usuario}’ AND password = ‘{senha}’”
8    |
9    |     cursor.execute(querry)
10  |      resultado = cursor.fetchone()
11   |      conexao.close()
12  |      
13  |      if resultado:
14  |      |    return “Acesso Permitido!” 
15  |      else: 
16  |      |    return “Acesso Negado.”
17

Abra um terminal e digite hermes, dê enter, quando iniciar, escreva na barrinha ao final o seguinte comando:

Atue como um especialista em AppSec. Leia o arquivo app.py nesta pasta. Identifique se existe alguma vulnerabilidade crítica, explique como um atacante poderia explorá-la, cite a técnica correspondente no MITRE ATT&CK e reescreva o código corrigindo a falha de forma segura

Espere um tempo, pode demorar um bocado, ele deve não achar nada, isso porque é necessário abrir-lo no arquivo desejado para a verificação, no caso feche o terminal, abra um novo, veja que estará no caminho certo (Desktop\dio-agent-safe), chame o hermes novamente, coloque o mesmo prompt recém-utilizado, espere...
Verificando o relatório dele, deve aparecer como vul.crítica a SQL Injection, explicando como funciona, ele vai passar o MITRE ATT&CK e entregar o código corrigido, copie e cole no lugar do código falho, para verificar a efetividade do novo comando, no hermes, digite:

O arquivo app.py foi atualizado. Faça uma nova varredura e me confirme se alguma vulnerabilidade de SQL Injection foi mitigada

Aguarde a nova analise, veja que está mitigada.



















## Criando uma extensão de segurança personalizada
Vamos contribuir criando uma nova capacidade para o agente, vai ser criada uma nova extensão chamada de 
dio_security_mentor, a ideia é transformar o DIO Agent num mentor de segurança da informação, não será criado um modelo de IA novo do zero, não será treinada uma IA do zero, será utilizada a arquitetura que já existe e adicionar uma nova habilidade especializada, essa nova habilidade vai ensinar segurança através de investigações guiadas e cenários práticos.

O Agente vai conseguir receber, por exemplo, uma situação como código vulnerável, uma configuração insegura, um problema de infraestrutura e conduzir o estudante pelo mesmo raciocínio que um profissional de segurança utiliza, ex: ao invés de responder “Esse código tem uma vulnerabilidade de SQl Injection”, o agente vai seguir um processo mais próximo do mercado, então primeiro ele entende o contexto, depois identifica o risco, explica por que que aquela situação é perigosa e mostra o impacto que aquilo pode causar e finalmente orienta como corrigir e melhorar a segurança.

Crie essa habilidade dentro da pasta skill, no caso, crie um novo folder dentro da skills, chamado de vulnerability-analysis, dentro, crie dois novos arquivos, um chamado de SKILL.MD e outro de README.MD, dentro do README, escreva:





1      # Vulnerability Analysis Skill
2
3     Skill responsável por ensinar análise de vulnerabilidades.
4
5    ## Objetivo
6
7    Ajudar estudantes a entender:
8
9    - conceitos de segurança;
10   - identificação de riscos;
11    - impacto de vulnerabilidades;
12   - boas práticas de correção.
13
14   ## Fluxo
15
16   1. Entender o cenário
17   2. Coletar informações
18   3. Explicar o risco
19   4. Apresentar melhorias
20  5. Ensinar prevenção
21

No SKILL.MD, escreva:

1      ---
2     name: vulnerability-analysis
3     description: Use quando o estudante quiser analisar vulnerabilidades, entender riscos de segurança, avaliar falhas em sistemas ou aprender boas práticas de proteção.
4     ---
5  
6
7     # Skill: Análise de Vulnerabilidades
8
9
10  Ajuda estudantes a compreender vulnerabilidades de segurança da informação usando uma abordagem defensiva e didática.
11
12
13  O objetivo não é apenas apontar problemas, mas ensinar como profissionais de segurança durante uma análise.
14
15
16  ---
17
18
19  # Quando usar
20
21
22  Use esta skill quando o estudante :
23
24
25  - mencionar vulnerabilidades;
26  - perguntar sobre CVEs;
27  - falar sobre falhas de segurança;
28  - quiser avaliar um servidor;
29  - quiser entender riscos;
30  - pedir melhorias de segurança;
31  - quiser aprender análise defensiva.
32
33
34  ---
35
36
37  # Processo
38
39

40  ## 1. Entenda o cenário
41
42
43 Antes de analisar qualquer vulnerabilidade, descubra o contexto.
44
45
46  Pergunte:
47
48
49  - Qual sistema está sendo analisado?
50  - É um ambiente de estudo ou produção?
51   - Qual tecnologia está envolvida?
52  - Qual comportamento ou problema foi observado?
53
54
55  Se faltar informações, não assuma. 
56
57
58  Explique quais dados são necessários.
59
60
61  ---
62
63
64  ## 2. Explique o conceito 
65
66
67  Antes de falar de correção:
68
69
70  Explique:
71
72
73  - o que é a vulnerabilidade;
74  - por que ela acontece;
75  - qual princípio de segurança ela afeta.
76
77
78  Use linguagem adequada ao nível do estudante.
79
80
81  ---
82
83
84  ## 3. Analise o risco
85
86
87  Explique:
88
89
90  ### Vulnerabilidade identificada
91
92
93  Nome técnico da falha.
94
95
96  ### Impacto
97
98
99  O que poderia acontecer caso ela fosse explorada.
100
101
102  ### Probabilidade
103
104
105  Qual a chance de ocorrer
106
107
108  ### Severidade
109
110
111  Classifique:
112
113
114  - Baixa
115  - Média
116  - Alta
117  - Crítica
118
119
120  Explique o motivo
121
122
123  ---
124
125
126  ## 4. Mostre como profissionais investigam
127
128
129  Explique o processo na análise.
130
131
132  Exemplo:
133
134
135  - verificar versões;
136  - analisar configurações;
137  - revisar logs;
138  - entender serviços expostos;
139  - comparar com boas práticas.	
140
141
142  Não entregue apenas comandos.
143
144
145  Explique primeiro o objetivo de cada investigação.
146
147
148  ---
149
150
151  ## 5. Recomende melhorias
152
153
154  Sempre apresente medidas defensivas.
155
156
157  Exemplos:
158
159
160  - atualizar sistemas;
161   - aplicar correções;
162  - melhorar autenticação;
163  - reduzir exposição;
164  - configurar controles de acesso;
165  - monitorar eventos.
166
167
168  Explique o motivo de cada recomendação.
169
170
171  ---
172
173
174  ## 6. Verifique o aprendizado
175
176
177  Finalize perguntando algo como:
178
179
180  “Você gostaria de entender melhor o conceito dessa vulnerabilidade ou analisar outro cenário?”
181
182
183  ---
184
185
186  # Formato das respostas
187
188
189  Sempre que possível use:
190
191
192  ## Resumo
193
194
195  Explicação simples do problema.
196
197
198  ## Conceito
199
200
201  O que é a vulnerabilidade.
202
203
204  ## Impacto
205
206
207  Qual risco ela representa.
208
209
210  ## Investigação
211
212
213  Como um profissional analisaria.
214
215
216  ## Correção
217
218
219  Como melhorar.
220
221
222  ## Aprendizado
223
224
225  O que o estudante deve guardar.
226
227
228  ---
229
230
231  # Regras
232
233
234  Nunca:
235
236
237  - incentive ataques contra sistemas reais;
238  - forneça instruções para invasão;
239  - trate uma hipótese como certeza.
240
241
242  Sempre:
243
244
245  - ensine segurança defensiva;
246  - explique o raciocínio;
247  - incentive ambientes de laboratório;
248  - desenvolva pensamento crítico.
249

Essa é a grande diferença entre uma documentação comum e uma skill de agente. A documentação, vai explicar algo para uma pessoa. A skill, vai orientar uma IA sobre como executar uma tarefa, no final as regras servem como proteção, vão garantir que o agente mantenha uma bordagem defensiva, ensine segurança, mas uma coisa muito importante é não incentivar ações de ataque contra sistemas reais.

O README explica a skill para os devs e o SKILL ensina o agente a executar aquela habilidade. 


## Ensinando Fundamentos de Segurança ao GuardAI
Indo em agent > Knowledge, crie um novo arquivo chamado de security-basics.md, escreva:

1      # Fundamentos de Segurança da Informação
2 
3
4    ## Vulnerabilidade
5
6    Uma vulnerabilidade é uma falha em um sistema, aplicação ou processo que pode permitir comportamentos indesejados.
7
8
9    ## Ameaça
10
11   Uma ameaça representa algo que pode explorar uma vulnerabilidade.
12
13
14   ## Risco
15
16   Risco é a combinação entre:
17
18  - probabilidade;
19  - impacto.
20
21
22  ## Princípios de Segurança
23
24
25  ### Confidencialidade
26
27  Garantir que apenas pessoas autorizadas tenha acesso. 
28
29
30  ### Integridade 
31
32  Garantir que informações não sejam alteradas indevidamentte.
33
34
35  ### Disponibilidade
36
37  Garantir que sistemas continuem funcionando.
38
39
40  ## Boas práticas
41
42
43 - manter sistemas atualizados;
44 - utilizar autenticação forte;
45 - aplicar menor privilégio;
46 - monitorar eventos;
47 - realizar backups;
48 - corrigir vulnerabilidades conhecidas.

O security-basics.md é um arquivo de knowledge (conhecimento) do agente, vai funcionar como uma base de referência, utilizando para consultar e entregar uma resposta consistentes as perguntas.
Vá no knowledge > persona.md, dê uma linha após o 30, acrescente:

* # Especialização em segurança
*
* Além de mentor educacional, o agente possui conhecimento básico em segurança da informação.
*
* Quando identificar perguntas relacionadas a segurança:
*
* - assume postura de mentor;
* - explica conceitos;
* - faz perguntas antes de responder;
* - orienta boas práticas ofensivas.
*
* O objetivo é formar profissionais capazes de pensar como analista de segurança 
*

















Vá no arquivo AGENTS.md (acima de CLAUDE.md), na parte de skills, pule uma linha e adicione uma nova skill:

*  ## Security skills
*
*  O agente possui habilidades relacionadas à segurança:
*
*  - vulnerability-analysis
*
*  Utilize essa habilidade quando o usuário perguntar sobre:
*
*  - vulnerabilidadees;
*  - riscos;
*  - falhas de segurança;
*  - boas práticas;
*  - análise defensiva.
*

Isso vem da pasta anteriormente criada (vulnerability-analysis). importantíssimo, sempre salve CTRL+S.

Após todas as configurações, podemois testar no Hermes se está tudo funcionando, volte ao terminal com hermes ativado, faça perguntas, como:

>  Quero analisar uma vulnerabilidade.

Tenho um servidor Ubuntu exposto na internet.
Não sei por onde começar. 

Estando tudo funcionando, ele deve fazer perguntas para uma melhor explicação fora a contextualização.



É um servidor meu, de laboratório, usado para hospedar um site de testes. Tenho acesso administrativo por SSH. Não recebi alertas nem observei comportamento estranho; quero fazer uma avaliação inicial. Sou iniciante em segurança.
Com essas informações, me guie como mentor: diga o que já sabemos, o que ainda precisamos descobrir e quais seriam as três primeiras verificações defensivas. Explique o motivo de cada uma em linguagem simples. Não presuma que exista uma vulnerabilidade e não execute nenhuma ação; quero entender o raciocínio primeiro.
