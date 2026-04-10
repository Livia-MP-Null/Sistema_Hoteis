
## 1. Introdução @

Este documento detalha a evolução do requisito de reservas do sistema hoteleirde hoteis, garantindo a rastreabilidade das decisões de negócio e o impacto técnico das alterações de política comercial.

### 1.1 Propósito @

Padronizar o registro de alterações do requisito RF-010 (Gestão de Reservas) para assegurar que as equipes de desenvolvimento, QA e stakeholders estejam alinhados com as regras vigentes.

### 3.1 Requisto Funcional 1 @
RF-010: Gestão de Prazos de Reserva

Descrição: O sistema deve permitir que usuários realizem reservas de quartos com antecedência mínima de 24 horas e máxima de 6 meses.
Prioridade: Alta
Versão: 1.0 (Base)
Data: 2026-01-01
Autor: Analista de Requisitos Sênior
Rastreabilidade: Derivado da necessidade de planejamento operacional do hotel (NS-001).

Critérios de Aceitação:

[ ] O sistema deve validar se a data de check-in é no mínimo 24 horas após o momento da reserva.

[ ] O sistema deve bloquear seleções de datas superiores a 6 meses (180 dias) a partir da data atual.

[ ] Caso o prazo seja inválido, uma mensagem de erro explicativa deve ser exibida ao usuário.

Dependências: RF-001 (Organização por projetos/hotéis)


### 4.1 Histórico de Alterações @

 Versão | Data | Autor | Modificador |
|--------|------|-------|-------------|
| 1.0    | 2026-01-01 | Equipe de análise | Versão inicial do documento |

    

## 5. Aprovação @
| Alteração | Data | Autor | Aprovador |
| 1.0 | 2026-01-01 | Equipe de análise | Stakeholder |