# Legacy SQL Server Mailing Automation

Registro histórico de uma automação em SQL Server Integration Services utilizada para preparar e classificar uma base de mailing.

## Status

**Projeto desativado.** O servidor SQL e os bancos associados foram encerrados durante uma migração para BigQuery. O arquivo permanece disponível como artefato de estudo e documentação do processo legado.

## Conteúdo

- `automacao_mailing`: pacote SSIS em formato XML contendo a sequência de tarefas SQL do processo.

## Objetivo original

O pacote orquestrava etapas como:

1. criação da base de entrada;
2. criação da base de exportação;
3. tratamento de inadimplência e regras pontuais;
4. execução de stored procedures;
5. classificação dos registros do mailing;
6. preparação da saída para consumo por outros processos.

## Tecnologias demonstradas

- SQL Server Integration Services;
- SQL Server 2008 R2;
- autenticação integrada;
- stored procedures;
- tarefas Execute SQL;
- encadeamento de etapas de ETL;
- manutenção de processo legado.

## Aviso sobre o artefato

O pacote contém metadados do ambiente histórico, incluindo nomes antigos de servidor, máquina, domínio, banco, procedures e connection managers. A infraestrutura não existe mais, mas esses valores não devem ser usados como configuração para novos projetos.

## Reutilização segura

Não execute o pacote diretamente. Para reconstruí-lo em laboratório:

1. importe uma cópia em uma versão compatível do SSDT;
2. recrie todos os connection managers;
3. substitua as procedures por versões simuladas;
4. utilize banco e dados sintéticos;
5. revise a ordem e as condições de precedência;
6. aplique proteção moderna de segredos e identidades;
7. valide cada etapa isoladamente.

## Limitações

- dependência total de um ambiente encerrado;
- ausência do projeto SSDT completo;
- procedures referenciadas não fazem parte do repositório;
- não há testes, dados sintéticos ou documentação do schema;
- o pacote utiliza componentes antigos;
- não é uma solução executável de forma independente.

## Contexto de portfólio

Este repositório demonstra experiência com leitura, manutenção e migração de processos SSIS legados. O resultado mais relevante foi a substituição da infraestrutura anterior por uma arquitetura no BigQuery.