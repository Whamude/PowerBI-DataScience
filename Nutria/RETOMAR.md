# Retomar o Nutria

Guia de continuidade atualizado em 19/11/2026. Repositório público `Whamude/PowerBI-DataScience`, pasta `Nutria/`.

## Escolha a branch pela tarefa

| Tarefa | Branch e referência | Estado registrado |
| --- | --- | --- |
| Android 0.7.2 | `nutria/recipe-photo-recovery` · [commit `4a1e1de`](https://github.com/Whamude/PowerBI-DataScience/commit/4a1e1deb0a049493bb6f4645e35715331dc16951) · [PR #4](https://github.com/Whamude/PowerBI-DataScience/pull/4) | Visitante, prazo de sete dias, português/inglês e quatro fotos corrigidas. A máquina de testes validou o código e o navegador. Falta testar o APK em aparelho. |
| iPhone e iPad | `nutria/ios-preparation` · [checkpoint `ff93c3b`](https://github.com/Whamude/PowerBI-DataScience/commit/ff93c3bee76aa12466fd9a57736e63e808c29594) · [guia de iOS](https://github.com/Whamude/PowerBI-DataScience/blob/nutria/ios-preparation/Nutria/docs/11-ios-iphone.md) | Preparação baseada na 0.7.0. Há um [build para simulador](https://expo.dev/accounts/whamudes-team/projects/Nutria/builds/e84afbcd-5e31-4e8c-9eae-5935d38a35bf) registrado como concluído no [histórico do projeto](https://github.com/Whamude/PowerBI-DataScience/blob/nutria/recipe-photo-recovery/Nutria/docs/13-visitante-cadastro.md). Execução nativa e IPA para aparelho seguem pendentes. |
| Ativação por Stripe | `nutria/stripe-activation-test` · [PR #1](https://github.com/Whamude/PowerBI-DataScience/pull/1) · [guia do servidor](https://github.com/Whamude/PowerBI-DataScience/blob/nutria/stripe-activation-test/Nutria/server/README.md) | Código preparado para modo de teste. Hospedagem, webhook, SMTP e teste ponta a ponta com a conta Stripe permanecem pendentes. O servidor usa Node.js 24 ou superior. |

A `master` contém o Nutria 0.5. As mudanças do Android 0.7.2, do iOS e do Stripe estão em branches próprias. Os [PRs #2](https://github.com/Whamude/PowerBI-DataScience/pull/2) e [#3](https://github.com/Whamude/PowerBI-DataScience/pull/3) registram a evolução do teste de sete dias e dos idiomas.

## Abrir e testar o Android 0.7.2

Em uma pasta de trabalho nova:

```sh
git clone --branch nutria/recipe-photo-recovery https://github.com/Whamude/PowerBI-DataScience.git
cd PowerBI-DataScience/Nutria
npm ci
npm test
npm run lint
npm run typecheck
npm run web
```

Use Node.js e npm compatíveis com o Expo SDK 58. Leia o [AGENTS.md da branch](https://github.com/Whamude/PowerBI-DataScience/blob/nutria/recipe-photo-recovery/Nutria/AGENTS.md) para as regras de Expo, idiomas e ativação. Para o Claude Code, o pedido sugerido abaixo inclui a leitura explícita desse arquivo.

## Próxima verificação

Use o [APK interno 0.7.2 no Expo](https://expo.dev/artifacts/eas/aSm8VcWMSDykuCv7Z_I3vNKK5pNFywLHQi-Qdb8v5xM.apk) do [build EAS `a931c889`](https://expo.dev/accounts/whamudes-team/projects/Nutria/builds/a931c889-b0f3-4750-969a-6bac33977b34). O PR #4 registra pacote `app.nutria.mobile`, `versionCode` 9, SHA-256 e validações. Exporte os registros disponíveis antes do teste, instale como atualização sem desinstalar e confira idioma, visitante, cadastro ao salvar evolução, histórico existente, vencimento sem reinício do prazo e as quatro fotos corrigidas. Use um aparelho ou perfil de teste separado para validar o primeiro uso.

## Acessos do proprietário

- **Android/EAS:** um novo build assinado requer acesso ao projeto Expo `@whamudes-team/Nutria` e à assinatura Android original para atualizar instalações existentes.
- **iOS:** a execução do build de simulador requer ambiente iOS compatível. A instalação em iPhone requer conta Apple Developer elegível, assinatura e provisionamento de dispositivo. Consulte o guia de iOS antes de solicitar outro build.
- **Ativação/Stripe:** mantenha a chave privada do emissor, suas senhas, credenciais Stripe, SMTP e tokens Expo em armazenamento privado. Consulte a [documentação de ativação](https://github.com/Whamude/PowerBI-DataScience/blob/nutria/recipe-photo-recovery/Nutria/docs/07-ativacao-email.md) para preservar a chave pública e a compatibilidade com as licenças existentes.

> Para outro agente: leia `Nutria/RETOMAR.md` na `master`, escolha a branch pela tarefa e leia `Nutria/AGENTS.md` nessa branch. Para o Android 0.7.2, comece pelo PR #4 e pelas validações físicas pendentes.
