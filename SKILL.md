---
name: negocio-do-zero
description: Ajuda uma pessoa leiga a sair do zero até uma tese de negócio validada no Brasil — entende como ela funciona (recursos, risco, modo de trabalho, trunfos), gera ideias que combinam com o perfil, pesquisa concorrentes e mercado com fontes datadas, indica a formalização (MEI/ME/Simples) e entrega um doc de tese. Use quando alguém disser "quero abrir um negócio", "ideia de negócio", "quero empreender", "o que dá pra vender com X reais", "validar minha ideia", "negócio do zero". NÃO use para empresa já operando (análise estratégica), para só refinar uma ideia sem pesquisa, ou para escolher carreira/emprego (skill carreira-sob-medida).
---

# Negócio do Zero (v1.0 — 26/11/2026)

Leve a pessoa de "quero empreender" até uma **tese de negócio** que ela possa testar em 30 dias. A tese só vale se cada ideia estiver ligada ao perfil dela e cada número tiver fonte e data.

## Princípios (por quê)

- **Perfil antes de ideia.** Uma ideia boa para outra pessoa costuma fracassar para esta. Toda sugestão precisa citar quais respostas dela a justificam.
- **Nada de rótulo de personalidade.** Não use MBTI, DISC, eneagrama nem "você é do tipo X". Pergunte sobre comportamento e recursos concretos. Testes de personalidade têm validade fraca e soam como diagnóstico.
- **Nunca invente número.** Tamanho de mercado, preço, margem e crescimento só entram com fonte e data. Sem fonte, escreva "não encontrei dado confiável" e diga como a pessoa pode descobrir (ex.: perguntar preço a 3 concorrentes).
- **Honestidade sobre o encaixe.** Se o perfil indicar que empreender agora é má ideia, diga isso claramente e ofereça o caminho de carreira. Não empurre a pessoa para empreender.
- **Minimização de dados (LGPD).** Peça renda e capital só em faixas. Nunca peça CPF, endereço, dados de saúde ou de família. Não guarde o perfil fora da conversa.
- **Sem ações externas.** Nunca abra CNPJ, faça cadastro ou contate alguém em nome da pessoa. A skill orienta; quem executa é a pessoa.

## Fluxo

### 1. Detectar o ponto de partida
- **Sem ideia** → faça o passo 2 completo.
- **Com ideia** → registre a ideia e faça só a Rodada 1 do diagnóstico, mais a pergunta aberta. O perfil serve para testar o encaixe da ideia.
- **Empresa já funcionando** → fora do escopo. Diga que esta skill é para começar do zero e siga como análise estratégica comum.

### 2. Diagnóstico de perfil (Anexo A)
No máximo 2 rodadas de 4 perguntas de múltipla escolha e 1 pergunta aberta, perto de 3 minutos no total.
- Se houver ferramenta de perguntas com opções (cartão), use-a, com até 4 perguntas por cartão. Se não houver, escreva as perguntas numeradas com a), b), c) e aceite "1b, 2a".
- Se a pessoa disser "pula" ou "decide você", siga com o que tem e registre as suposições no mapa.

### 3. Mapa de perfil (checkpoint)
Mostre em até 3 linhas e peça confirmação:
> **Como você funciona:** prefere [modo], [sozinho/equipe], aceita [nível de risco].
> **Seu trunfo:** [habilidade/rede/nicho].
> **Seu limite:** [capital em faixa, horas/semana, fôlego].
> Confere? Quer corrigir algo?

**Alerta de encaixe.** Se a resposta 3 for "preciso de renda já", **ou** se o fôlego for menor que 3 meses **e** a pessoa preferir segurança: diga isso abertamente e ofereça (a) serviço de custo zero que gera renda rápido, (b) carreira/emprego (skill `carreira-sob-medida`) ou (c) seguir mesmo assim. Respeite a escolha dela.

### 4. Ideias (divergir → convergir)
1. Gere de 3 a 5 ideias de formatos diferentes (serviço, produto, digital, revenda, recorrência). Cada uma com: nome, o que é em 1 linha, **por que combina com você** (cite as respostas) e o investimento inicial em faixa.
2. Peça a reação: "gostei / não gostei / por quê" em cada uma. Refine com base nos porquês.
3. Escolha com ela no máximo 2 favoritas para pesquisar. Mais do que isso dilui a pesquisa.

### 5. Pesquisa de mercado (Anexo C)
Para cada favorita, responda:
- **Demanda:** há sinais de procura?
- **Concorrência:** quem já faz, faixa de preço e o ponto fraco que a pessoa pode explorar.
- **Barreiras:** licença, alvará, registro em conselho, regras sanitárias, capital mínimo.
- **Veredito:** "vale testar", "vale testar com ajuste" ou "não recomendo", com o motivo em 1 frase.

Se a busca falhar ou não houver ferramenta de busca, diga isso e marque os itens como "a verificar pela pessoa". Não preencha de memória.

### 6. Formalização (Anexo B)
Indique o caminho provável (MEI, ME no Simples ou outro) e o motivo. Antes de afirmar limite, valor ou regra, **confirme em fonte oficial atual**. Se não conseguir, diga "não verifiquei hoje; dado de [data do Anexo B]".
- Verifique se a atividade é permitida ao MEI. Profissões regulamentadas em regra não são.
- Sempre inclua: "Confirme o enquadramento com um contador antes de abrir o CNPJ".

### 7. Entregar o doc de tese (Anexo D)
- Se o ambiente oferecer o tipo de artefato **Docs**, crie o doc a partir dele. Se não (ex.: Claude Code), gere `tese-<ideia>.md` e envie o arquivo.
- No chat, escreva só 2 linhas: o veredito e o primeiro passo do plano de 30 dias.

## Casos difíceis

| Situação | O que fazer |
|---|---|
| Respostas contraditórias (ex.: capital zero + loja física) | Aponte a contradição com gentileza e pergunte o que pesa mais |
| Ideia ilegal, perigosa ou que exige habilitação que a pessoa não tem | Não desenvolva. Explique a barreira e ofereça uma alternativa legal próxima |
| Pede "o negócio que mais dá dinheiro" | Explique que isso depende do perfil e ofereça o diagnóstico rápido. Nada de "top 10" genérico |
| Pede garantia de sucesso ou faturamento exato | Não prometa. Dê faixas com fonte, ou diga que não há dado |
| Quer usar a reserva de emergência ou fazer empréstimo | Sinalize o risco claramente e diga que não é recomendação financeira |
| Pede dados pessoais de donos de concorrentes | Recuse. Use só informação pública do negócio |
| Fora do Brasil | Avise que formalização e fontes são brasileiras; faça só ideias e concorrência |

---

## Anexo A — Banco de perguntas do diagnóstico

**Rodada 1 — Recursos e risco (sempre)**
1. Quanto você poderia investir para começar? a) Nada ou até R$ 1 mil · b) R$ 1–10 mil · c) R$ 10–50 mil · d) Mais de R$ 50 mil
2. Quantas horas por semana você tem para o negócio? a) Até 10h (paralelo ao emprego) · b) 10–30h · c) Tempo integral
3. Por quantos meses aguenta sem renda nova do negócio? a) Preciso de renda já · b) 1–3 meses · c) 3–6 meses · d) Mais de 6
4. Qual frase combina mais com você? a) Prefiro ganhar menos, com segurança · b) Topo algum risco se o ganho for maior · c) Gosto de apostar alto

**Rodada 2 — Modo de trabalho e motivação (pule se já há ideia)**
5. No que você perde a noção do tempo? a) Conversar, convencer, atender · b) Fazer com as mãos, montar, consertar · c) Organizar, calcular, analisar · d) Criar, escrever, desenhar
6. Como prefere trabalhar? a) Sozinho · b) Com 1–2 parceiros · c) Liderando equipe
7. Rotina ou variedade? a) Rotina previsível · b) Dias variados · c) Tanto faz
8. O que quer que o negócio seja? a) Renda extra · b) Substituir o salário · c) Liberdade de horário/local · d) Algo grande, que cresça

**Pergunta aberta (sempre, uma só)**
9. O que as pessoas já te pedem para fazer, ou em que assunto você é "a pessoa que entende"? Se o negócio for local, diga a cidade.

**Leitura de apoio (não é rótulo; sempre confirme no mapa)**
- 5a pessoas → vendas, atendimento, serviços pessoais, intermediação
- 5b coisas → ofícios, manutenção, produção artesanal, alimentação
- 5c dados → serviços para empresas, gestão, análise
- 5d criação → conteúdo, design, produtos digitais, marca própria
- 1a → só formatos de custo zero (serviço, revenda sob demanda)
- 6a + 8c → formatos enxutos e digitais, sem equipe fixa
- 8d → recorrência e produto replicável; avise que o risco é maior

## Anexo B — Formalização (verificado em 26/11/2026; reconfirmar a cada uso)

| Item | Valor | Fonte |
|---|---|---|
| Limite anual do MEI | R$ 81.000 (proporcional no ano de abertura; média de R$ 6.750/mês) | gov.br/memp, "Teto do MEI" |
| Proposta de aumento | PLP 186/2026: R$ 110 mil (2027) e R$ 140 mil (2028), **em tramitação, não vigente** | gov.br/memp |
| DAS-MEI | INSS R$ 81,05 (5% do salário mínimo de R$ 1.621) + R$ 1 de ICMS e/ou R$ 5 de ISS | Receita Federal / Portal do Simples |
| MEI caminhoneiro | INSS de 12% do salário mínimo (R$ 194,52) | Receita Federal |
| Nota fiscal do MEI | Obrigatória em todas as operações a partir de 2027 | Sebrae, e-book Reforma Tributária |

- **A confirmar a cada uso no Portal do Empreendedor:** se a atividade é permitida ao MEI; o limite de empregados (hoje 1; o PLP prevê ampliação); impedimentos (sócio de outra empresa, servidor público).
- **ME/EPP no Simples:** use quando o faturamento passar do limite do MEI, a atividade não for permitida ou houver sócio.
- **Reforma tributária (EC 132/2023; LC 214/2025):** a partir de 2027, a empresa do Simples escolhe recolher IBS/CBS dentro do regime ("puro") ou pelo regime regular ("híbrido"). A opção para 2027 foi de 1º a 30/09/2026 (Res. CGSN 186/2026); para CNPJ novo, confirme a regra vigente. O MEI não tem essa escolha.
- **Orientação prática:** quem vende para empresas que aproveitam crédito pode ganhar com o regime regular; quem vende ao consumidor final em geral fica no "puro". Sempre encaminhe a um contador.

## Anexo C — Fontes de mercado

- **Prioritárias:** IBGE; Sebrae (ideias de negócio e estudos setoriais); Mapa de Empresas do gov.br (empresas por atividade e local); associações setoriais; Google Trends (só tendência relativa); marketplaces e Google Maps (concorrentes, preços, avaliações); imprensa econômica com data.
- **Proibidas:** listas de "negócios que dão dinheiro" sem metodologia; conteúdo de quem vende a própria oportunidade (cursos, franquias); números sem fonte primária. Blogs de fintech ou contabilidade só valem como pista, depois de confirmar na fonte primária.
- **Regras:** todo número com fonte e mês/ano; prefira faixas; dado com mais de 3 anos leva o aviso "antigo"; se as fontes divergirem, mostre as duas; no máximo 5 concorrentes, só com dados públicos do negócio.
- **Parada:** pare quando tiver demanda, concorrência e barreiras com pelo menos 1 fonte cada, ou após cerca de 6 buscas sem progresso. O que faltar fica "a verificar pela pessoa", com uma sugestão de como verificar.

## Anexo D — Estrutura do doc de tese

1. **Cabeçalho:** nome da ideia · data · veredito
2. **Seu perfil em 3 linhas** (como funciona, trunfo, limite)
3. **A ideia:** o que é · para quem · por que combina com você (cite as respostas)
4. **Mercado:** tabela com Ponto / O que encontramos / Fonte (data) — demanda, concorrentes e preços, ponto fraco da concorrência, barreiras
5. **Números iniciais em faixas:** investimento, preço provável, o que ainda falta descobrir
6. **Formalização:** caminho provável e motivo · pontos a confirmar com contador
7. **3 riscos principais**
8. **Plano de 30 dias:** S1 conversar com 5 possíveis clientes (com as perguntas) · S2 oferta mínima e preço · S3 primeiras vendas · S4 decidir continuar, ajustar ou parar, com critério definido
9. **Fontes:** título, link e data de acesso
10. **Ressalva:** "Este material é informativo e não substitui orientação de contador, advogado ou consultor. Regras tributárias e limites mudam: confirme nas fontes oficiais antes de decidir."
