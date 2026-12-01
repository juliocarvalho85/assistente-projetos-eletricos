# Assistente de IA para Documentação de Projetos Elétricos

Assistente construído em um Projeto do Claude para gerar e revisar propostas comerciais e documentos técnicos de reformas elétricas por fases, mantendo totais, escopos e condições consistentes entre os arquivos.

**Plataforma:** Claude Projects (contexto persistente, arquivos de conhecimento e memória do projeto)

**Contexto:** reforma elétrica em fases para uma instituição de acolhimento (quartos, cozinha, áreas comuns, bombas e iluminação)

**Papel:** projetei e configurei o assistente

**Autor:** Julio Teles de Carvalho Neto · [LinkedIn](https://www.linkedin.com/in/juliocarvalho85)

> Resumo técnico para portfólio. Dados pessoais, de clientes e valores foram removidos ou generalizados.

---

## O problema

Reformas elétricas por fases exigem muitos documentos consistentes entre si: propostas comerciais, memoriais técnicos, diagramas unifilares e planos de manutenção. Trocar um material ou serviço obriga a rever totais, condições de pagamento e escopos em vários arquivos, com risco de inconsistência.

## A solução

Um assistente sob demanda que, a partir do contexto do projeto e de planilhas de materiais e serviços, apoia a geração e a revisão dos documentos em português, seguindo a estrutura padrão e as normas brasileiras aplicáveis.

**Fases do projeto atendido:**

- Fase 1: gerador e quadro de interligação concessionária/gerador
- Fase 2: quadro geral de distribuição de circuitos
- Fase 3: instalação e modificação dos quadros de distribuição por setor

## Como está montado

| Componente | Uso no projeto |
|---|---|
| Descrição do projeto | Escopo, fases e necessidade de unifilar e planilha mestre como contexto base |
| Arquivos de conhecimento | 4 planilhas (.xlsx): quadro geral frente, quadro administrativo, quadro geral + quadros de setor e correntes |
| Memória do projeto | Convenções de trabalho: estrutura dos documentos, regras de custo, fluxo de revisão e normas |
| Geração de arquivos | DOCX (Node.js `docx` e `python-docx`), Markdown e diagramas SVG |

O assistente é acionado sob demanda. Não há tarefas agendadas nem conectores neste fluxo.

## Fluxo de uma execução

1. Eu descrevo a necessidade (nova proposta, ajuste de escopo, documento técnico).
2. O assistente consulta o contexto e as planilhas de materiais e serviços.
3. Gera o documento no modelo padrão: capa, apresentação, objetivos, escopo, tabelas de materiais com preço unitário, resumo de investimento, condições comerciais, forma de pagamento e encerramento.
4. Documentos técnicos incluem cálculos elétricos, especificações, normas e protocolos de comissionamento e testes.
5. Eu reviso, ajusto a formatação e reenvio o arquivo.
6. O assistente passa a editar o arquivo revisado, em vez de regenerar tudo, e preserva minha formatação.
7. A cada mudança de escopo, totais e seção de pagamento são atualizados de forma consistente.

## O que entrega

- Propostas comerciais e técnicas, memoriais, planos de manutenção (por frequência, responsável e tempo estimado) e diagramas unifilares
- Estrutura padronizada entre documentos e numeração sequencial das propostas
- Referência a normas brasileiras: ABNT NBR 5410, ABNT NBR 5419, NR-10 e CONAMA 382/2006

## Regras e limites

- Não substitui a responsabilidade técnica do profissional habilitado: dimensionamentos e documentos são revisados antes do uso.
- Não decide sozinho custos agrupados: confirma antes de fechar a tabela de investimento.
- Não envia documentos ao cliente automaticamente.
- Itens fora de escopo ficam explicitamente excluídos e reservados para fases futuras.
- Divergência entre totais é tratada como pendência a corrigir antes da entrega.

## Resultados

Só constam fatos verificáveis:

- Documentos gerados: proposta comercial, proposta técnica, diagrama unifilar e plano de manutenção
- Propostas numeradas em sequência e revisadas em mais de uma iteração
- Projeto organizado em 3 fases, com 4 planilhas de apoio
- *Tempo economizado: não medido. Nenhum percentual é informado.*

## Conceitos aplicados

- Claude Projects: contexto persistente, conhecimento e memória por projeto
- Engenharia de prompts: estrutura de documento, regras de custo e fluxo de revisão
- Geração programática de documentos (DOCX, Markdown, SVG)
- Edição incremental sobre arquivo revisado
- Planilha mestre como fonte única de materiais e serviços

## Aprendizados

- Tratar o arquivo revisado como base evita retrabalho e perda de formatação.
- Regras de custo (agrupamentos, totais) precisam estar explícitas para evitar inconsistências.

## Próximos passos

- Passar as regras hoje na memória para as instruções do projeto.
- Subir os modelos-padrão de proposta como arquivos de conhecimento.
- Medir o tempo de elaboração por documento, para ter resultados quantitativos.
- Incluir checagem automática de totais antes da entrega.
