# Marmita Fácil

Aplicativo Android para controlar marmitas, clientes e pedidos localmente. A versão atual é **1.2.0**, funciona offline e não se conecta ao WhatsApp.

- [Baixar APK Marmita Fácil 1.2.0](releases/MarmitaFacil-1.2.0-local.apk)
- [Verificação e SHA-256 do APK](docs/verificacao-v1.2.0.txt)
- [Pendências e estado atual](docs/STATUS.md)
- [Guia Android](android/LEIA-ME.txt)

## Recursos locais

- Cadastro de clientes, telefones e endereços.
- Cadastro de marmitas, descrições e preços.
- Pedidos com vários itens, quantidades, total, entrega e status.
- Busca, filtros por data e status, e indicação de pedidos atrasados.
- Backup e restauração JSON pelo seletor de arquivos do Android.
- Uso sem internet, login, conta externa ou serviço online.

Os dados ficam no espaço privado do aplicativo, neste aparelho. Faça backups regulares; o backup não é automático.

## Atualizar da versão 1.1

Faça um backup pelo app e instale a versão 1.2.0 por cima, sem desinstalar. O aplicativo mantém o mesmo identificador e a mesma assinatura Android da versão 1.1, e a atualização preserva os cadastros e pedidos locais. Ao abrir a 1.2.0, as credenciais antigas de conexão são removidas e a tarefa agendada é cancelada. A instalação/atualização ainda precisa ser conferida em aparelho físico.

## Estado do WhatsApp

A conexão ao WhatsApp foi abandonada em 30/11/2026. A versão atual não tem a aba ou fluxo de conexão, serviço de sincronização, serviço em segundo plano nem permissão de internet. A pasta `whatsapp-service/` e o roteiro `docs/ativacao-whatsapp.txt` foram mantidos como material histórico; não fazem parte do produto atual e não devem ser ativados.

## Código e compilação

O código Android atual está em `android/`; a versão original offline 1.0 permanece em `historico/v1.0/android/`. Use JDK 17, SDK Platform 35 e Build Tools 35.0.0. O guia Android descreve a compilação pelo Android Studio e o procedimento direto usado para gerar o APK.

A entrega pública não inclui a chave privada nem as credenciais de assinatura. Para criar atualizações compatíveis, use o cofre privado do proprietário.