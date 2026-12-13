---
title: "Lição 8 - Crie e faça merge da PR da funcionalidade"
description: "Revise em conjunto a filtragem, as instruções, a atualização da skill, o perfil de QA e os testes; depois, use o Agent Merge na segunda pull request."
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

A implementação da filtragem, as atualizações de instruções, a atualização da skill, o perfil de garantia de qualidade (QA) e os testes estão salvos em uma única branch. Agora é hora de revisar tudo em conjunto e abrir uma pull request. Você fez o merge da pull request (PR) de avaliações por estrelas manualmente; desta vez, permitirá que o **Agent Merge** gerencie o processo.

> [!NOTE]
> Normalmente, dividiríamos a funcionalidade, as atualizações de instruções, a atualização da skill e o agente de QA em algumas PRs separadas. Para simplificar o workshop, mantivemos todo o fluxo de filtragem e qualidade em uma única sessão e branch, e incluiremos todo esse trabalho nesta PR.

Nesta lição, você vai:

- aprender o que é o Agent Merge e como ele automatiza o ciclo de vida do merge.
- inspecionar toda a PR da funcionalidade e as evidências de verificação.
- autorizar o Agent Merge somente depois da revisão e confirmar que a PR foi integrada.

## Cenário

Ao longo do fluxo de filtragem, você usou o Copilot para planejar, implementar e verificar uma funcionalidade. Agora a Tailspin Toys quer automatizar o trabalho restante da PR, mantendo a autorização do merge sob o controle do desenvolvedor.

## Apresentação do Agent Merge

O **Agent Merge** automatiza o trabalho restante necessário para integrar uma pull request no aplicativo GitHub Copilot. Quando você o habilita, a sessão do aplicativo lê a PR e resolve os impedimentos — corrige verificações de integração contínua (CI) com falha, responde aos comentários de revisão e faz rebase quando necessário — e faz o merge assim que o GitHub permite. Ele trabalha em segundo plano, continua funcionando após reinicializações do aplicativo e se desativa quando a pull request é integrada.

Até agora, você selecionou **Merge pull request** manualmente. O Agent Merge pode assumir essa responsabilidade, mas sua capacidade de editar código e fazer merge ainda depende de autorização explícita. Revise as ações permitidas e o trabalho antes de conceder permissão para fazer merge.

## Use o Agent Merge para gerenciar a PR

Com todo o código criado e revisado, vamos permitir que o Agent Merge gerencie o processo da PR.

1. Use o seletor de agentes para selecionar **Default agent**.
2. Selecione o menu suspenso ao lado de **Create PR**.
3. Selecione **Agent Merge**. O botão mudará para **Agent Merge**.
4. Selecione o botão **Agent Merge** para iniciar o processo. Selecionar a opção no menu suspenso não inicia o processo por si só.

O processo do Agent Merge começará. Ele vai:

- Criar a pull request com título e descrição.
- Se você iniciou a sessão por uma issue, incluir uma referência à issue relacionada no corpo da descrição.
- Fazer rebase ou lidar com possíveis conflitos de merge com a branch de destino.
- Acompanhar o processo de CI para garantir que todas as verificações sejam aprovadas.
- Monitorar a PR para identificar comentários de outras pessoas desenvolvedoras ou da revisão de código do Copilot e fazer atualizações para resolvê-los.
- Opcionalmente, fazer merge automático da PR quando tudo for concluído com êxito.

Vamos permitir que o Agent Merge também faça merge da PR quando todas as verificações forem aprovadas.

5. Revise o diff da PR e as evidências de verificação antes de conceder permissão de merge.
6. Selecione o menu suspenso ao lado de **Agent Merge**.
7. Confirme que há uma marca ao lado de **Merge pull request**.
8. Peça explicitamente ao agente que faça o merge:

   ```plaintext
   Merge the PR once all required checks and approvals pass. Do not bypass repository protections.
   ```

9. Acompanhe o progresso e resolva qualquer impedimento relatado. Confirme que o status da PR é **Merged** antes de continuar; habilitar a permissão de merge ou ver o agente em execução não confirma que o merge foi concluído.

> [!IMPORTANT]
> O Agent Merge não ignora as proteções do repositório nem permissões ausentes. Resolva esses impedimentos antes de continuar.

## Resumo e próximos passos

Você automatizou várias etapas do processo de desenvolvimento, incluindo a geração de código, os testes, a validação e agora o processo da pull request. Você:

- aprendeu o que é o Agent Merge e como ele automatiza o ciclo de vida do merge.
- inspecionou toda a PR da funcionalidade e as evidências de verificação.
- autorizou o Agent Merge somente depois da revisão e confirmou que a PR foi integrada.

Em seguida, você [usará um canvas existente e criará um canvas de triagem][next-lesson] para explorar uma forma mais completa de inspecionar, planejar e visualizar o trabalho com o agente.

## Recursos

- [Gerenciar issues e pull requests com o aplicativo GitHub Copilot][managing-issues-prs]
- [Sobre o aplicativo GitHub Copilot][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
