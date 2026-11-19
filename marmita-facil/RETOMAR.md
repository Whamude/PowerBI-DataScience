# Retomar o Marmita Fácil

Guia de continuidade atualizado em 19/11/2026.

## Ponto de partida

- Repositório público `Whamude/PowerBI-DataScience`, branch `master`, pasta `marmita-facil/`.
- A versão 1.1 e a versão anterior 1.0 estão no [commit de referência `db57856`](https://github.com/Whamude/PowerBI-DataScience/commit/db57856133d0f281ce1d4307b65adaeb18215bab). Consulte o [README do projeto](README.md), o [histórico das decisões](docs/PROCESSO.md) e as [pendências](docs/STATUS.md).
- A 1.1 gerencia clientes, cardápio, pedidos e backup local. A integração opcional usa um serviço e um número de WhatsApp próprios por negócio. O app funciona manualmente offline.
- [APK Android 1.1 assinado](releases/MarmitaFacil-1.1.apk) e [SHA-256 dos arquivos da entrega](SHA256SUMS.txt). O código atual está em `android/` e `whatsapp-service/`. O código da 1.0 está em `historico/v1.0/android/`.

## Abrir e testar

Em uma pasta de trabalho nova:

```sh
git clone --branch master https://github.com/Whamude/PowerBI-DataScience.git
cd PowerBI-DataScience/marmita-facil
```

- **Android:** abra `android/` no Android Studio com JDK 17, SDK Platform 35 e Build Tools 35.0.0. O [guia Android](android/LEIA-ME.txt) cobre a compilação com Gradle, o procedimento direto de `build.py` e os testes de `test.py`, `test-sync.py` e `tests/sql-schema-check.py`.
- **Serviço:** use Python 3.11 ou superior e um ambiente virtual. Entre em `whatsapp-service/`, instale as dependências com `python -m pip install -r requirements.txt` e execute `python -m unittest -v test_service.py`. A suíte usa SQLite temporário e transporte Meta simulado. Consulte o [guia do serviço](whatsapp-service/README.txt).

## Próxima verificação

Faça um backup pelo app antes de atualizar uma instalação existente. Instale a 1.1 por cima da 1.0 em um Android 6.0 ou superior e confira a migração de clientes e pedidos, o uso offline e a restauração do backup. A entrega registra testes automatizados e verificação da assinatura dos APKs. Instalação, interface, Keystore e agendamento em aparelho ainda precisam ser validados.

Para ativar o WhatsApp, siga o [roteiro de ativação](docs/ativacao-whatsapp.txt). São necessários um número de vendas, acesso à Meta, hospedagem HTTPS com disco persistente e credenciais no servidor. Valide um pedido real completo, da saudação até a importação única no APK, antes de usar com clientes.

## Acessos do proprietário

Guarde a chave de assinatura Android original e sua senha em backup privado. Ela é necessária para assinar atualizações de instalações existentes. Use o [exemplo de configuração](whatsapp-service/.env.example) como referência e mantenha credenciais Meta, chaves de conexão e backups de clientes fora do Git e do chat.

> Para outro agente: abra `Whamude/PowerBI-DataScience` na `master`, leia `marmita-facil/RETOMAR.md` e `marmita-facil/docs/STATUS.md` e continue a tarefa na pasta `marmita-facil/`.
