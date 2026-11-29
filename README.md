# Organizador de documentos do Imposto de Renda

Projeto de Excel baseado no desafio da DIO. Reúne informações sobre documentos em três áreas e mostra o que já foi recebido e o que ainda está em aberto. Os exemplos usam dados fictícios.

## Como usar

1. Abra [organizador_ir.xlsx](./organizador_ir.xlsx) no Excel. Na aba **Início**, clique no atalho da área desejada.
2. Na aba **Rendimentos**, **Despesas** ou **Bens e direitos**, preencha um documento por linha entre as linhas 6 e 205. Registre a origem, a descrição e o valor quando aplicável.
3. Na coluna **Status**, selecione **Pendente**, **Recebido** ou **Em revisão**.
4. Clique em **Voltar ao início** e confira o resumo atualizado.

## Recursos do Excel

- **HIPERLINK** leva à aba escolhida e permite voltar ao resumo.
- **Validação de Dados** oferece a lista de status e usa um alerta do tipo **Parar** para valores inválidos digitados.
- **CONT.SE** conta status em cada aba. Exemplo em Excel em português: `=CONT.SE(Rendimentos!D6:D205;"Recebido")`.
- **Em aberto** soma os registros com status **Pendente** e **Em revisão**.

## Testes no Excel

| Teste | Resultado |
| --- | --- |
| Alterar `Rendimentos!D7` de **Pendente** para **Recebido** | O resumo de Rendimentos passou de 1 recebido e 1 em aberto para **2 recebidos e 0 em aberto**. |
| Digitar `Entregue` em `Rendimentos!D7` | O Excel sinalizou o valor como **inválido**. |
| Usar os atalhos das três áreas e voltar ao início | Conferência de todos os atalhos pendente. |

## Aprendizado

A lista suspensa padroniza os status usados pelo `CONT.SE`. Ao mudar um status na aba de registro, o resumo reflete a alteração. Os atalhos conectam as abas de registro ao painel.
