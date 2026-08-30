# Template obrigatório — `entrega-grupo-aulaXX.md`

Use **exatamente este template** dentro do ZIP de cada entrega (substitua os placeholders entre `<>`).

> Copie o bloco abaixo para um novo arquivo `entrega-grupo-aulaXX.md` no repo privado do seu grupo.

---

```markdown
# Entrega Aula 03 — Grupo 09

**Disciplina:** Cloud & Cognitive Environments — FIAP MBA AI Engineering & Multi-Agents
**Turma:** 1IAE
**Data de entrega:** <DD/MM/AAAA>

## Grupo

| # | Nome completo | GitHub | E-mail FIAP |
|---|---------------|--------|-------------|
| 1 | Alex Herrera Martins|https://github.com/alexherreram |rm373253@fiap.com.br |
| 2 | Renata Brasil Silva               |        | RM373353@fiap.com.br |
| 3 | Rodolfo Avelino da Fonseca Vieira |        | RM373195@fiap.com.br |
| 4 | Rodrigo Paolo Terra de Oliveira   |        | RM313739@fiap.com.br |

## Distribuição do trabalho

| Membro | Nível assumido | Item específico |
|--------|----------------|-----------------|
| Nome 1 | 🟢 N1 | Exercícios 1.1, 1.2, 1.3 |
| Nome 2 | 🟡 N2 | Exercício 2.1 — Arquitetura QC |
| Nome 3 | 🟡 N2 | Exercício 2.2 — Comparativo |
| Nome 4 | 🔴 N3 (bônus) | Exercício 3.1 — IaC avançado |
| Nome 5 | 🟢 N1 (apoio) | Revisão das respostas N1 |

> Regra: cada membro deve ter pelo menos uma contribuição. O **rodízio entre aulas** (quem fez N1 antes faz N2 depois) é incentivado e vale o ponto do Critério 4 (ver [rubrica.md](rubrica.md)).

---

## 🟢 Nível 1 — Respostas

### Exercício 1.1 — Quando usar Serverless?

Para cada cenário da Quantum Commerce, marque **Function**, **ACI**, **Container Apps** ou **AKS** e justifique em uma frase:

| Cenário | Escolha | Justificativa |
|---------|---------|---------------|
| API de busca de produtos (1M chamadas/mês, picos na Black Friday) | Function | Escala automaticamente e paga por chamada, além da volumetria de 1M por mês estar coberta no free tier|
| Worker que processa pedidos da fila (1000 pedidos/dia, picos noturnos) | Function com Queue trigger (preferível) ou Container Apps com KEDA | NAtureza orientada a eventos é o caso de uso ideal para Function|
| API legado em Java Spring Boot (não pode reescrever, time conhece) | Container Apps (auto-scale) ou App Service (PaaS clássico) | É pesado demais para o uso de Lambda, o spring boot e outras dependências demoram a carregar (cold start)|
| Pipeline de processamento de imagens de produtos (chega 1 hora por noite) | ACI | pay-per-second sem manter ligado |
| Microserviço de pagamentos (regulado, precisa logs detalhados, 100 req/s constante) | Container Apps ou AKS | sem cold start, controle de logs e auditoria |
| Plataforma com 25 microserviços + service mesh (Itaú-like) | AKS | único que comporta service mesh |
| Container que extrai dados uma vez por dia e morre | ACI | é o componente ideal para esse caso de uso |

---

### Exercício 1.2 — Managed Identity vs alternativas

Para cada estratégia de credencial, marque **vulnerabilidade alta**, **média** ou **baixa** e justifique:

| Estratégia | Vulnerabilidade | Por quê |
|------------|-----------------|---------|
| Connection string hardcoded no `function_app.py` | ALTA | credencial aberta disponível para quem tem acesso ao repositório. Risco de vazamento + causar danos reais ao sistema |
| Connection string em variável de ambiente do Function App | MÉDIA | Vaza o nome da variável, mas não vaza o valor |
| Connection string em Key Vault, lida via API key do Vault | MÉDIA | Ainda tem a chave. Essa chave não pode estar no código (por isso não é MINIMA) |
| Connection string em Key Vault, lida via Managed Identity | MÍNIMA | Não existe valor para vazar, pois só a Function associada acessa |
| Sem connection string — Managed Identity diretamente no recurso (Storage) | MÍNIMA | Não existe valor para vazar, pois só a Function associada acessa  |

Pergunta adicional: Em uma das estratégias acima, um vazamento do código no GitHub continua sendo problema? Em quais não é? Por quê?

O vazamento no código no Github seria problema na abordagem: Connection string hardcoded no `function_app.py`
Nas demais não é porque:
- Connection string em variável de ambiente do Function App: não vaza o valor
- Connection string em Key Vault, lida via API key do Vault: só teria algum problema se vazasse a chave.
-  Connection string em Key Vault, lida via Managed Identity e  Sem connection string — Managed Identity diretamente no recurso: o segredo não é armazenado em nenhum lugar. Ele é associado ou autorizado pelo recurso que vai usar.

---

### Exercício 1.3 — Cold start na prática

Faça **3 chamadas** à sua Function (do lab L₂), com intervalo de:

- Chamada 1: **agora** (Function provavelmente fria)
- Chamada 2: **5 segundos depois**
- Chamada 3: **30 minutos depois** (Function provavelmente fria de novo)

Use `time curl ...` para medir.

Preencha:


| Chamada | Tempo decorrido | Observação |
|---------|-----------------|------------|
| 1 (fria) | 2.278s | |
| 2 (quente) | 0.245s | Sensação de carregamento quase instantaneo |
| 3 (fria de novo) | 2.904s | |

**Pergunta:** Se o agente da QC chamar essa Function 1 vez a cada hora durante o dia (24 chamadas), quantas serão "frias"? Como você mitigaria isso se a UX dos usuários exige resposta em < 500ms?

Não dá para determinar quantas chamadas cairiam em cold start, mas muitas cairiam nesse cenário. Poderíamos considerar inclusive que as 24 provavelmente cairiam em cold start.

Para essa restrição de 500ms de latencia, poderíamos usar o **Azure Functions Premium com Always Ready instances**. Na AWS, tem um serviço parecido que é Provisioned Concurrency. Que deixa uma ou N capacidades reservadas para ser usada quando quisermos. Pagamos a mais por essa capacidade.

---

### Exercício 1.4 — Dockerfile review

Considere este `Dockerfile` para a API da QC:

```dockerfile
FROM python:3.11
WORKDIR /app
COPY . .
RUN pip install -r requirements.txt
CMD ["python", "app.py"]
```

Liste **5 problemas** com este Dockerfile (segurança, tamanho, eficiência, boas práticas) e proponha melhorias.

---

## 🟡 Nível 2 — Intermediário: Decisões de Design + IaC

### Exercício 2.1 — Adicionar segunda tool no agente: cálculo de frete

A QC tem outro caso de uso para Function: **calcular frete**. Specs:

- Input: CEP origem, CEP destino, peso (kg)
- Output: valor em R$ + tempo estimado de entrega
- Lógica: cálculo simples (R$ por km + R$ por kg). Pode ser determinístico.
- 50.000 chamadas/mês esperadas

**Sua tarefa:**

a) Decida: nova Function no mesmo Function App, ou novo Function App separado?
b) Implemente a Function HTTP `calcular_frete` no mesmo `function_app.py` da Aula 3 (continue a aplicação).
c) Atualize o Terraform se necessário (provavelmente não — mesma Function App).
d) Documente como "tool" no formato JSON Schema (parecido com o catálogo no wrap-up da aula).
e) Reflexão: quando você criaria **um Function App diferente** vs **adicionar funções no mesmo App**?

---

### Exercício 2.2 — Application Insights e observabilidade

A Function da Aula 3 não tinha Application Insights habilitado (foi desativado para custo). Em produção, você quer observabilidade.

**Sua tarefa:**

a) Estenda o Terraform da Aula 3 para criar `azurerm_application_insights` e conectar à Function via `application_insights_connection_string`.
b) Após aplicar, faça 20 chamadas variadas à Function e abra o portal → Application Insights → Live Metrics. Tire **um print** da tela mostrando as métricas.
c) Use o **Failures blade** do AI para responder:
   - Quanto % das suas chamadas falhou (se houver)?
     - 42 chamadas e 0 falhas. Portanto 0%
   - Qual o p95 de latência da Function?
   - Onde está o "gargalo" (tempo gasto em I/O, computação, etc.)?
d) Pergunta de arquitetura: para um sistema multi-agente em produção, qual a estratégia ideal de logs/métricas/traces? Pesquise sobre **OpenTelemetry**.


## Reflexão coletiva

3-5 parágrafos respondendo:

1. O que o grupo aprendeu de mais importante nesta aula?
2. Como isso se conecta com a arquitetura cloud de uma plataforma agentic?
3. Que decisão arquitetural vocês fariam diferente se começassem o projeto QC hoje?

---

## Artefatos do ZIP

- Diagrama: `diagramas/arquitetura-qc-aulaXX.png`
- Código IaC: `terraform/`
- Scripts: `scripts/`
- Endpoint ativo (se houver): URL pública sem credenciais — apenas para demonstração durante a janela de correção
```

---

## Lembretes ao gerar o ZIP

- Nome do ZIP: `entrega-grupo-NN-aulaXX.zip` (substitua NN e XX)
- Estrutura interna: pasta única `qc-grupo-NN-aulaXX/` no topo
- Tamanho ideal: < 5 MB
- **NÃO incluir:** `terraform.tfstate*`, `.env`, `*.pem`, `__pycache__/`, `.venv/`

Comando recomendado no Cloud Shell:

```bash
cd ~/qc-grupo-NN
git pull origin main
git archive --format=zip --prefix=qc-grupo-NN-aulaXX/ -o ~/entrega-grupo-NN-aulaXX.zip HEAD:aulaXX
unzip -l ~/entrega-grupo-NN-aulaXX.zip   # conferir o que entrou
```

Upload do ZIP no Portal FIAP (apenas 1 membro do grupo faz).
