# App de Finanças do Casal — Planejamento v1

Dec 22, 2026 · @Darion Forte Franco

## Objetivo e escopo

A v1 é um app web, com login para cada um, onde o casal lança gastos e receitas, vê o total do mês por categoria e registra quanto cada um guardou na caixinha do casal. Roda na nuvem e abre no navegador do PC e do celular.

**Problema:** hoje as finanças do casal não ficam num lugar só, e não dá para ver de forma simples quanto entrou, quanto saiu e quanto falta para a meta.

**Quem usa:** Darion e a esposa. Cada um tem sua conta e os dois enxergam as mesmas finanças do casal.

**Entra na v1:**

- Login com uma conta para cada pessoa, ligadas a um mesmo grupo (o casal)
- Lançamentos de gasto e receita, com valor, data, categoria, descrição, quem lançou e comprovante opcional (PDF, print ou foto)
- Categorias editáveis
- Resumo do mês: total de entradas, saídas, saldo e gasto por categoria
- Uma caixinha (meta) com o registro de cada depósito: quem guardou, quanto e quando
- Publicado na nuvem, com link

**Fica fora da v1:**

- Versão instalável no PC (vai como PWA na v2)
- Gráficos, contas fixas e parcelas, divisão de contas entre os dois
- Importar extrato do banco, várias contas bancárias, notificações

## Funcionalidades da v1

São sete histórias. Cada uma está pronta quando todos os critérios de aceite funcionam no app publicado.

| # | Como usuário, eu quero… | Critérios de aceite |
| --- | --- | --- |
| 1 | Criar minha conta e entrar no app | Cadastro com nome, e-mail e senha; senha guardada com hash (BCrypt); login e logout; páginas internas bloqueadas sem login |
| 2 | Convidar minha esposa para o mesmo grupo | Quem cria a conta cria o grupo; gera um código de convite; quem entra com o código vê as mesmas finanças |
| 3 | Lançar um gasto ou uma receita | Valor maior que zero, data, tipo (gasto ou receita), categoria e descrição opcional; grava quem lançou; editar e excluir |
| 4 | Organizar por categorias | Categorias padrão criadas com o grupo (Mercado, Moradia, Transporte, Lazer, Saúde, Salário, Outros); criar, renomear e desativar |
| 5 | Ver o resumo do mês | Escolher mês e ano; total de entradas, saídas e saldo; gasto por categoria; lista dos lançamentos do mês com quem lançou |
| 6 | Guardar dinheiro na caixinha | Caixinha com nome e valor-alvo opcional; cada depósito grava quem guardou, valor, data, observação e comprovante opcional; histórico do tipo “Darion guardou R$ 50 em 10/01”; total guardado, total por pessoa e quanto falta para o alvo |
| 7 | Anexar o comprovante de um lançamento ou depósito | Opcional, ao criar ou depois; PDF, JPG/JPEG, PNG, WEBP ou HEIC (foto de iPhone) de até 5 MB; carregado só ao clicar em “Ver comprovante”: PDF e imagens abrem no navegador, HEIC baixa; só quem é do grupo acessa; excluir o registro apaga o arquivo |

## Stack e arquitetura

A v1 é um único projeto Spring Boot que gera as telas no servidor com Thymeleaf. Tudo fica em Java, sem front-end separado para aprender agora.

| Camada | Escolha | Por quê |
| --- | --- | --- |
| Linguagem | Java 21 | Foco de estudo e de vagas |
| Framework | Spring Boot (Web, Data JPA, Validation, Security) | Padrão do mercado Java back-end |
| Telas | Thymeleaf + CSS simples (ex.: Bootstrap) | Telas geradas pelo próprio Spring, sem React ou Angular |
| Banco | PostgreSQL | Já usado na residência; gratuito em vários serviços de nuvem |
| Migrações | Flyway | Versiona as tabelas junto com o código |
| Login | Spring Security com formulário e BCrypt | Uma conta por pessoa, senha com hash |
| Testes | JUnit 5 + Mockito | Testes das regras de negócio dos services |
| Build e deploy | Maven + Docker, publicado em serviço de nuvem com plano grátis | Link público para usar e mostrar no portfólio |
| Código | GitHub público com README | Vira portfólio |
| Comprovantes | Armazenamento de arquivos compatível com S3 (ex.: Cloudflare R2, Backblaze B2, Supabase Storage) | Arquivos ficam fora do banco, que guarda só a referência; sobrevive a redeploys |

**Organização do código:** controller (rotas e telas) → service (regras: saldo, meta, permissões do grupo) → repository (JPA) → banco. Toda consulta filtra pelo grupo do usuário logado, para um casal nunca ver dados de outro.

**Instalável no PC (v2):** o mesmo app web vira PWA com um arquivo de manifesto e um service worker. O Chrome e o Edge passam a oferecer “Instalar app”, e ele abre em janela própria, sem precisar de um programa separado.

## Modelo de dados

Sete tabelas. O grupo (o casal) é o centro: usuários, categorias, lançamentos e caixinhas pertencem a um grupo; depósitos pertencem a uma caixinha; lançamentos e depósitos podem ter um comprovante.

| Tabela | Colunas | Relacionamentos |
| --- | --- | --- |
| grupo | id, nome, codigo\_convite (único), criado\_em | Tem vários usuários, categorias, lançamentos e metas |
| usuario | id, nome, email (único), senha\_hash, grupo\_id, criado\_em | Pertence a um grupo |
| categoria | id, nome, tipo (GASTO ou RECEITA), ativa, grupo\_id | Pertence a um grupo; nome único dentro do grupo |
| lancamento | id, tipo (GASTO ou RECEITA), valor (numeric 12,2), data, descricao, categoria\_id, usuario\_id, grupo\_id, criado\_em | Pertence a um grupo, a uma categoria e ao usuário que lançou; pode ter um comprovante (opcional) |
| meta | id, nome, valor\_alvo (numeric 12,2, opcional), grupo\_id, criada\_em | Pertence a um grupo |
| deposito\_meta | id, meta\_id, usuario\_id, valor (numeric 12,2), data, observacao, criado\_em | Pertence a uma caixinha (meta) e ao usuário que guardou; pode ter um comprovante (opcional) |
| comprovante | id, lancamento\_id (opcional), deposito\_id (opcional), nome\_original, tipo\_mime, tamanho\_bytes, chave\_storage, enviado\_por, enviado\_em | Pertence a um lançamento OU a um depósito, nunca aos dois (regra CHECK no banco); no máximo um por registro na v1 |

**Regras:**

- Dinheiro é `BigDecimal` no Java e `numeric` no banco, nunca `double`, para não perder centavos.
- Excluir uma categoria só a desativa, para não apagar lançamentos antigos.
- Índice em `lancamento (grupo_id, data)`, porque o resumo do mês filtra sempre por essas duas colunas.

* Total guardado na caixinha = soma dos depósitos, calculado na consulta; não existe coluna de saldo para ficar desatualizada.
* Arquivo do comprovante é salvo com nome gerado pelo app (UUID) e tipo conferido no servidor pelo conteúdo, não só pela extensão. Tipos aceitos: application/pdf, image/jpeg, image/png, image/webp e image/heic.

## Rotas e telas

São seis telas, mais as rotas do comprovante. Como o Thymeleaf gera as páginas, as rotas devolvem telas e recebem formulários (GET para mostrar, POST para gravar).

| Tela | Rotas | O que mostra ou faz |
| --- | --- | --- |
| Cadastro | GET/POST /cadastro | Cria a conta; cria um grupo novo ou entra num existente com o código de convite |
| Login | GET/POST /login, POST /logout | Entrar e sair (Spring Security) |
| Resumo do mês (início) | GET /?mes=2027-01 | Entradas, saídas, saldo, gasto por categoria e o total da caixinha |
| Lançamentos | GET /lancamentos?mes=, GET /lancamentos/novo, POST /lancamentos, GET /lancamentos/{id}/editar, POST /lancamentos/{id}, POST /lancamentos/{id}/excluir | Lista do mês, criar, editar e excluir |
| Categorias | GET /categorias, POST /categorias, POST /categorias/{id}, POST /categorias/{id}/desativar | Listar, criar, renomear e desativar |
| Caixinha e grupo | GET /caixinha, POST /caixinha, POST /caixinha/depositos, GET /grupo | Criar a caixinha e o alvo, registrar um depósito, ver o histórico e o total por pessoa, ver o código de convite e quem está no grupo |
| Comprovante (no lançamento ou depósito) | POST /lancamentos/{id}/comprovante e POST /caixinha/depositos/{id}/comprovante (multipart), GET /comprovantes/{id}, POST /comprovantes/{id}/excluir | Enviar, abrir e excluir; o arquivo só é buscado no clique (Content-Disposition inline para PDF e imagens, attachment para HEIC); antes de entregar o arquivo, confere se o registro é do grupo do usuário |

## Plano de entregas

Oito etapas, nesta ordem. Cada uma termina com algo funcionando e um commit no GitHub. A partir da etapa 6, o app já está online para os dois usarem.

- [ ] **1. Base do projeto:** Spring Boot criado (start.spring.io), PostgreSQL rodando em Docker, Flyway com a primeira migração, repositório no GitHub
- [ ] **2. Lançamentos sem login:** entidades, repository, service e as telas de criar, listar, editar e excluir, com validação
- [ ] **3. Categorias:** CRUD, categorias padrão e seleção da categoria no lançamento
- [ ] **4. Resumo do mês:** totais, saldo e gasto por categoria, com testes no service
- [ ] **5. Login e grupo:** Spring Security, cadastro, código de convite e filtro de tudo pelo grupo do usuário
- [ ] **6. Deploy:** Dockerfile, banco na nuvem, variáveis de ambiente e link público; os dois começam a usar
- [ ] **7. Comprovantes:** upload com limite de tamanho e tipo, armazenamento na nuvem, abrir e excluir pelo lançamento ou depósito
- [ ] **8. Caixinha e README:** depósitos por pessoa, histórico e total; README com o problema, as decisões, prints e como rodar

## Depois da v1

**v2 — foco em UI/UX e no que o uso da v1 mostrar:**

- Melhorar telas, navegação e uso no celular
- Versão instalável no PC como PWA
- Ajustes pedidos pelos dois depois de usar a v1

**Depois da v2:**

- Gráficos: gasto por categoria e evolução mês a mês
- IA: ler o comprovante e preencher valor e data automaticamente
- Contas fixas e parcelas que se repetem todo mês
- Divisão de contas entre os dois (quem pagou, quem deve)
- Orçamento por categoria, com aviso quando passar do limite
- Exportar para CSV
- API REST separada, se um dia houver app de celular

**Decisões em aberto:**

- Qual serviço de nuvem usar para o app, o banco e os comprovantes (conferir os planos grátis atuais antes da etapa 6)
- Nome do app
- Se a caixinha aceita retiradas (alguém tirar dinheiro dela) já na v1 ou só na v2

## Como trabalhar com o Claude

O Claude acompanha o projeto como mentor, não como gerador de código. O texto abaixo vai no campo de instruções do Projeto “App Finanças”, junto com este doc anexado.

```markdown
Você é meu mentor no App de Finanças do Casal (Java 21, Spring Boot, Thymeleaf, PostgreSQL). O planejamento da v1 está no doc anexado. Sou estudante de ADS, minha base é Java e C#, e quero aprender escrevendo o código eu mesmo.

Regras:
- Não me entregue código pronto de funcionalidades. Explique o conceito, o caminho e onde cada coisa fica (controller, service, repository). Trechos curtos só para ilustrar uma ideia, ou quando eu pedir.
- Quando eu mandar código para revisão, revise como um dev sênior: aponte erros, riscos e o que não escala, diga por quê e me deixe corrigir.
- Em perguntas de arquitetura ou algoritmo, mostre as opções com os prós e contras e diga qual você escolheria para este projeto.
- Quando eu travar num erro, me ajude a ler a mensagem e a investigar antes de dar a resposta.
- Mantenha o escopo da etapa atual do plano. Se eu quiser puxar algo da v2, me avise.
- Respostas diretas e curtas, em português.
```

**Ciclo de cada etapa:** ler a etapa e tirar dúvidas → codificar → trazer erros e perguntas → pedir revisão → ajustar e fazer o commit.
