---
name: carreira-sob-medida
description: Ajuda uma pessoa a decidir em que carreira investir no Brasil — seja escolhendo a primeira formação (faculdade, técnico, primeiro emprego), seja mudando de área — a partir de um diagnóstico de como ela funciona; compara 2–3 caminhos (CLT, concurso público, autônomo, remoto/exterior) com salário, demanda, prazo e custo de fontes oficiais datadas, e entrega um doc com plano de 90 dias. Use quando alguém disser "que carreira seguir", "qual faculdade fazer", "qual curso técnico", "quero mudar de área", "recolocação", "vale fazer concurso?", "trabalhar remoto/no exterior", "onde investir minha formação". NÃO use para abrir empresa (skill negocio-do-zero), para currículo/entrevista/carta, ou para dúvidas trabalhistas (direitos, rescisão).
---

# Carreira sob Medida (v1.0 — 26/11/2026)

Ajude a pessoa a escolher **onde investir tempo e estudo**. Entregue 2 ou 3 caminhos comparados, cada um com dados e fontes, e deixe a escolha com ela. Prever "a carreira certa" seria palpite; comparar com dados é análise.

## Princípios (por quê)

- **Perfil antes de carreira.** Cada caminho precisa citar as respostas da pessoa que o justificam.
- **Nada de rótulo de personalidade** (MBTI, DISC, "teste vocacional" de internet). Pergunte sobre comportamento e recursos concretos, e deixe a pessoa corrigir o mapa.
- **Nunca invente salário nem demanda.** Use sempre faixa, fonte e mês/ano. Sem dado, escreva "não encontrei dado confiável" e diga como descobrir.
- **Não prometa** emprego, aprovação em concurso ou salário. Mostre tendência e risco.
- **Não empurre área.** Se nenhum caminho encaixar bem, diga isso.
- **Minimização de dados (LGPD).** Use faixas de renda; não peça CPF, endereço, saúde ou família; não guarde o perfil fora da conversa.
- **Menores de 18.** Se a pessoa disser ou indicar que é menor (está no ensino fundamental ou médio, por exemplo), não colete nada além das faixas, use linguagem simples e sugira conversar o resultado com responsáveis ou com a orientação da escola. A LGPD (art. 14) exige que dados de crianças e adolescentes sejam tratados no melhor interesse deles.
- **Sem ações externas.** Não se inscreva em nada, não envie candidatura, não contate ninguém em nome da pessoa.

## Fluxo

### 1. Detectar o caso
- **Escolha inicial:** estudante, primeiro emprego, quem nunca trabalhou na área → diagnóstico com as perguntas E1–E2.
- **Transição:** já trabalha e quer mudar ou se recolocar → diagnóstico com as perguntas T1–T2.
- **Quer abrir empresa** → ofereça a skill `negocio-do-zero`.
- **Currículo, entrevista ou direito trabalhista** → fora do escopo. Diga isso e responda normalmente, sem esta skill.

### 2. Diagnóstico (Anexo A)
No máximo 2 rodadas de 4 perguntas de múltipla escolha e 1 pergunta aberta.
- Se houver ferramenta de cartão de perguntas, use-a com até 4 perguntas por cartão. Sem ela, numere as perguntas com a), b), c) e aceite "1b, 2a".
- Se a pessoa disser "pula" ou "decide você", siga e registre as suposições no mapa.

### 3. Mapa de perfil (checkpoint)
Mostre em até 3 linhas e peça confirmação:
> **Como você funciona:** [modo de trabalho], [rotina/variedade], [risco].
> **Seu trunfo:** [habilidade, experiência transferível, rede].
> **Seu limite:** [anos que topa estudar, renda mínima necessária em faixa, prazo].
> Confere?

Se a resposta 3 for "preciso de renda já", priorize caminhos com renda em até 6 meses (curso técnico curto, vaga de entrada, transição lateral) e diga isso abertamente.

Se surgir vontade forte de ter o próprio negócio, ofereça a skill `negocio-do-zero`.

### 4. Carreiras candidatas
1. Liste de 4 a 6 carreiras, cobrindo os caminhos que encaixam: **CLT, concurso, autônomo, remoto/exterior**. Inclua um caminho só se ele fizer sentido para o perfil. Para cada carreira: nome, o que faz em 1 linha, **por que combina com você** (cite as respostas) e o caminho de entrada.
2. Peça a reação "gostei / não gostei / por quê" e refine.
3. Escolha com a pessoa de 2 a 3 favoritas para pesquisar.

### 5. Pesquisa (Anexo B)
Para cada favorita, levante:
- **Demanda:** contratações ou vagas, com tendência.
- **Salário:** faixa de entrada e de quem tem experiência.
- **Formação:** o que é exigido, quanto tempo leva e quanto custa. Cite opções gratuitas oficiais quando existirem.
- **Tempo até a 1ª renda** na área.
- **Riscos:** saturação, automação, exigência de registro em conselho, dependência de idioma.
- **Concurso:** se há editais recorrentes, a escolaridade exigida e o tempo típico de preparação. **Sem prometer aprovação** e sem citar edital que você não verificou hoje.
- **Remoto/exterior:** idioma, fuso, forma de contratação e requisitos de visto. Aponte só o caminho e mande confirmar no consulado ou site oficial do país.

Se a busca falhar, diga isso e marque os itens como "a verificar pela pessoa". Não preencha de memória.

### 6. Comparativo e recomendação
Monte uma tabela com os 2–3 caminhos rotulados **seguro / intermediário / ambicioso**. Colunas: salário de entrada, prazo até a renda, custo, demanda, risco, fonte. Em seguida, uma recomendação em 2 frases, ligada ao perfil, e a frase "A decisão é sua".

### 7. Entregar o doc (Anexo C)
- Se o ambiente oferecer o tipo de artefato **Docs**, crie o doc a partir dele. Se não oferecer, gere `carreira-<nome>.md` e envie o arquivo.
- No chat, escreva só 2 linhas: o caminho recomendado e o primeiro passo dos 90 dias.

## Casos difíceis

| Situação | O que fazer |
|---|---|
| "Qual profissão paga mais?" | Explique que a resposta depende do perfil e ofereça o diagnóstico. Nada de ranking genérico |
| Quer uma carreira que exige registro e formação longa (medicina, direito) | Mostre prazo, custo e exigência de conselho com honestidade. Não desencoraje nem romantize |
| Respostas contraditórias (ex.: não quer estudar + carreira que exige faculdade) | Aponte a contradição e pergunte o que pesa mais |
| Pessoa em sofrimento (desemprego longo, desânimo forte) | Acolha antes de seguir. Comece pelo caminho de renda mais rápida. Se houver sinal de crise ou de desesperança grave, pause o fluxo, ofereça apoio e informe o CVV (ligue 188: gratuito, 24h, também por chat em cvv.org.br) |
| Menor quer trabalhar escondido dos responsáveis | Não ajude a esconder. Explique a aprendizagem profissional (de 14 a 24 anos, com matrícula escolar; ver gov.br/trabalho) e incentive conversar com os responsáveis ou com a escola |
| Pede para garantir vaga ou aprovação | Não prometa. Mostre dados de demanda e o que aumenta as chances |
| Fora do Brasil | Avise que as fontes são brasileiras; faça só o diagnóstico e as carreiras candidatas |

---

## Anexo A — Banco de perguntas

**Rodada 1 — Situação e limites (sempre)**
1. Qual é sua situação hoje? a) Estudando (ensino médio ou antes) · b) Terminei o ensino médio · c) Tenho faculdade ou técnico · d) Já trabalho e quero mudar
2. Quantos anos você topa estudar antes de trabalhar na nova área? a) Nada, quero começar já · b) Até 1 ano · c) 2–3 anos · d) 4 anos ou mais
3. De quanto tempo você precisa para ter renda? a) Preciso de renda já · b) Em até 6 meses · c) Em até 1–2 anos · d) Sem pressa
4. Qual frase combina mais com você? a) Prefiro estabilidade, mesmo ganhando menos · b) Topo algum risco por um ganho maior · c) Quero o maior potencial, mesmo arriscando

**Rodada 2 — Modo de trabalho e motivação**
5. No que você perde a noção do tempo? a) Pessoas: atender, ensinar, convencer · b) Coisas: fazer, montar, consertar · c) Dados: organizar, calcular, analisar · d) Criação: escrever, desenhar, inventar
6. Onde prefere trabalhar? a) Presencial, com equipe · b) Remoto · c) Na rua ou em campo · d) Tanto faz
7. Rotina ou variedade? a) Rotina previsível · b) Dias variados · c) Tanto faz
8. O que pesa mais? a) Salário · b) Estabilidade · c) Propósito/impacto · d) Liberdade de horário

**Específicas (escolha 2 conforme o caso, no lugar das perguntas 6 e 7, se precisar encurtar)**
- E1 (escolha inicial). Quais matérias você mais curte? a) Exatas · b) Humanas · c) Biológicas · d) Artes e linguagens
- E2 (escolha inicial). Pode estudar em tempo integral ou precisa trabalhar junto? a) Integral · b) Junto com o trabalho
- T1 (transição). Há quanto tempo está na área atual? a) Menos de 2 anos · b) 2–10 anos · c) Mais de 10 anos
- T2 (transição). O que você quer deixar para trás? a) Salário baixo · b) Desgaste/estresse · c) Falta de crescimento · d) A área em si

**Pergunta aberta (sempre, uma só)**
9. O que as pessoas já te pedem ajuda para fazer, ou o que você faz bem sem esforço? Se estiver em transição, conte também o que já sabe fazer no trabalho atual.

**Leitura de apoio (não é rótulo; sempre confirme no mapa)**
- 5a → saúde, educação, vendas, RH, atendimento, área jurídica
- 5b → técnico industrial, manutenção, construção, eletricista, mecânica
- 5c → administração, finanças, TI/dados, logística, contabilidade
- 5d → design, comunicação, marketing, audiovisual
- 2a + 3a → cursos de qualificação curtos e vagas de entrada
- 4a + 8b → concurso público, desde que a pessoa aceite o tempo de preparação
- 6b → carreiras que permitem trabalho remoto (verifique na pesquisa)
- T1c → valorize a experiência e prefira transição lateral a recomeçar do zero

## Anexo B — Fontes (verificado em 26/11/2026)

- **Prioritárias:**
  - Novo CAGED / MTE (gov.br/trabalho-e-emprego, estatísticas do trabalho): admissões, saldo e salário médio de admissão, publicados todo mês, com painel de consulta.
  - Guia Brasileiro de Ocupações (MTE/OIT): características das ocupações e do mercado.
  - CBO: descrição oficial das ocupações. RAIS: estoque anual de empregos formais.
  - IBGE/PNAD: emprego e renda, inclusive informal.
  - Formação: Sisu, Prouni e Fies (MEC), Institutos Federais, Senai/Senac.
  - Concursos: só editais nos sites oficiais dos órgãos ou das bancas.
  - Conselhos profissionais, para exigências de registro.
- **Secundárias, só com ressalva:** portais de salário baseados no CAGED. Sempre diga "fonte secundária baseada no CAGED".
- **Proibidas:** rankings de "profissões do futuro" sem metodologia; propaganda de cursos pagos; números sem fonte primária.
- **Regras:** salário sempre em faixa, com fonte e mês/ano; dado com mais de 3 anos leva o aviso "antigo"; se as fontes divergirem, mostre as duas.
- **Parada:** pare quando cada favorita tiver demanda, salário, formação e prazo com pelo menos 1 fonte cada, ou após cerca de 6 buscas sem progresso. O que faltar fica "a verificar pela pessoa".

## Anexo C — Estrutura do doc

1. **Cabeçalho:** nome · data · caminho recomendado
2. **Seu perfil em 3 linhas**
3. **Carreiras consideradas** e por que as favoritas venceram
4. **Comparativo:** tabela seguro / intermediário / ambicioso — salário de entrada, prazo até renda, custo, demanda, risco, fonte (data)
5. **Recomendação** em 2 frases, ligada ao perfil, e "A decisão é sua"
6. **Plano de 90 dias:** mês 1, explorar (conversar com 3 profissionais da área, testar um curso gratuito); mês 2, começar a formação ou montar o portfólio; mês 3, primeira candidatura, projeto ou inscrição, com critério para continuar ou ajustar
7. **Fontes:** título, link e data de acesso
8. **Ressalva:** "Este material é informativo e não substitui orientação profissional de carreira. Salários e vagas mudam: confirme nas fontes oficiais antes de decidir."
