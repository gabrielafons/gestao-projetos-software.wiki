# Definition of Done — Sprint 1

Uma história só é considerada **Finalizada** quando, para cada camada decomposta nas tarefas dela:

## 1. Dados
- Atributos da entidade implementados exatamente como definidos no refinamento (ex: Organizador, Evento, Convidado, etc.)
- Relacionamentos entre entidades implementados quando aplicável (ex: Convite vinculado a Evento e a Convidado, Convidado vinculado ao Convite recebido)

## 2. Back-end
- Endpoint implementado e respondendo conforme o contrato definido no refinamento (rota, payload, status codes)
- Validações de dados obrigatórios implementadas no servidor (nunca só no front)
- Regras de negócio específicas da história implementadas (ex: verificação de convite expirado no UH02/UH05, controle de acesso por perfil no UH04)

## 3. Front-end
- Tela/formulário implementado conforme o fluxo esperado
- Validação client-side implementada quando prevista na história
- Feedback visual de erro e sucesso para o usuário

## 4. Integração
- Front-end consumindo o endpoint real (não mock) e tratando os retornos de sucesso e erro

## 5. Teste
- Cenário de fluxo válido testado e passando (o "caminho feliz")
- Cenário de fluxo inválido/alternativo testado e passando (dados ausentes, convite expirado, credenciais inválidas, etc. — conforme a história)

## 6. Critérios de aceite
- Os 2 critérios de aceite definidos no refinamento (fluxo esperado + alternativo) foram verificados e confirmados por alguém além de quem desenvolveu

## 7. Geral / Sprint
- Sem bugs conhecidos de severidade alta em aberto
- Merge feito na branch principal de integração sem quebrar o que já estava funcionando
- Card movido e documentado no Trello com evidência (print, link do PR, etc.)
- Itens validados devidamente pelo PO, seguindo a disponibilidade das funcionalidades propostas