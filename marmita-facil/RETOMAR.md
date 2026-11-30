# Retomar o Marmita Fácil

Guia atualizado em 30/11/2026.

## Direção escolhida

O Marmita Fácil fica como aplicativo Android de controle local. Não conectar ao WhatsApp, não ativar servidor ou webhook e não publicar mensagens. A pasta `whatsapp-service/` e os documentos antigos de ativação são histórico, fora do escopo atual.

## Versão atual

- Repositório `Whamude/PowerBI-DataScience`, branch `master`, pasta `marmita-facil/`.
- [APK 1.2.0 local](releases/MarmitaFacil-1.2.0-local.apk); package `br.com.marmitafacil.app`, versionCode 3.
- O app mantém cadastro de clientes, cardápio, pedidos, entregas, status, filtros e backups no próprio aparelho, sem internet.
- A aba e os fluxos WhatsApp foram removidos. O manifesto não concede permissão de internet. As telas antigas salvas no estado da Activity retornam à lista de pedidos; na primeira abertura, configurações antigas de conexão são apagadas e o job agendado é cancelado.
- O banco v2 e o formato de backup antigo são mantidos para preservar registros locais existentes.

## Atualizar e validar

Faça backup pelo app antes de atualizar. Instale o APK 1.2.0 por cima da 1.1, sem desinstalar; a assinatura é a mesma. Ainda falta validar a atualização, interface e restauração de backup em aparelho Android físico.

O código está em `android/`. Guia de compilação: `android/LEIA-ME.txt`. A entrega pública não contém a chave privada nem as credenciais de assinatura; não publique o pacote privado de compilação.

## Materiais de referência

- [Estado e próxima verificação](docs/STATUS.md)
- [Resumo da validação do APK](docs/verificacao-v1.2.0.txt)
- [Histórico de decisões](docs/PROCESSO.md)