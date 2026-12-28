# Arquitetura da aplicação

Este documento reúne o detalhe técnico que ficou fora do artigo: atores, módulos, telas e implantação. Os serviços REST estão em [`api-contract.md`](api-contract.md), e o passo a passo do deploy, em [`infra/README.md`](../infra/README.md).

## Contexto

A entrada é uma planilha `.csv` ou `.xlsx`, sem integração direta com ferramentas de *service desk*.

![Diagrama de contexto do AutoITIL](img/contexto.png)

## Módulos do backend

| Módulo | Código | Responsabilidade |
|---|---|---|
| SemanticMapper | [`ingestion/mapper.py`](../backend/app/ingestion/mapper.py) | Associa as colunas da planilha ao esquema interno, com sinônimos, busca aproximada e pesos |
| TextCleaner | [`preprocessing/cleaner.py`](../backend/app/preprocessing/cleaner.py) | Normaliza o texto usado pelo SVM e preserva os termos de [`protected_terms.txt`](../backend/data/config/protected_terms.txt) |
| CascadeClassifier | [`classification/cascade.py`](../backend/app/classification/cascade.py) | Classifica o tipo (Nível 1) e a área (Nível 2) e devolve a confiança de cada um. Sem o BERTimbau de Nível 1, usa o SVM e não informa a área |
| Geração de tickets | [`tickets/generator.py`](../backend/app/tickets/generator.py) | Monta o ticket e aplica a prioridade definida em [`priority_rules.json`](../backend/data/config/priority_rules.json) |
| Enriquecimento | [`enrichment/enricher.py`](../backend/app/enrichment/enricher.py) | Reescreve a descrição em objetivo, requisições e cargo com o Gemma 3 1B, um ticket por vez e só a pedido do usuário |

## Telas

Todas as telas abaixo exigem autenticação. A de usuários é restrita ao administrador.

| Tela | Rota | O que apresenta |
|---|---|---|
| Ingestão | `/ingestao` | Envio da planilha e confirmação das colunas detectadas |
| Kanban | `/kanban` | Tickets por estágio, com correção de tipo e área |
| Operação | `/operacao` | Funil de ingestão, cruzamento entre tipo e área, tickets por área e prioridade, tempo por coluna e volume no tempo |
| Modelos | `/modelos` | Qualidade (métricas, correções humanas e matriz de confusão) e desempenho (vazão, CPU, memória e duração por chamado) |
| Histórico | `/historico-uploads` | Envios anteriores e situação do processamento |
| Usuários | `/admin/usuarios` | Criação de contas e definição de perfis |

## Implantação na AWS

![Arquitetura de implantação na AWS](img/implantacao-aws.png)

O Terraform de [`infra/`](../infra) cria uma EC2 com Docker e um RDS PostgreSQL. As planilhas enviadas ficam em um bucket S3.

- **Aplicação:** a EC2 publica só a porta 80. O nginx do frontend repassa `/api` ao backend, que não fica exposto.
- **Banco:** a porta 5432 aceita a EC2 e o IP de quem rodou o Terraform.
- **Limites:** o site usa HTTP sem TLS, e a configuração atende à demonstração, não a um ambiente de produção.
