# Fangorn ERP: versões

Este repositório contém somente os **instaladores oficiais** do Fangorn ERP, publicados em
[Releases](../../releases). O código-fonte não está aqui.

Cada versão traz:

- `fangorn-erp-<versão>-windows-x64.exe`: Windows 10/11 e Windows Server
- `fangorn-erp-<versão>-linux-x64.run`: Linux x64 com systemd
- `SHA256SUMS.txt`: conferência dos arquivos
- `versao.json` e `versao.json.sig`: descrição da versão, assinada digitalmente

O Fangorn ERP instalado consulta este repositório para avisar o administrador sobre versões novas e só aceita
versões com assinatura válida. O uso do sistema depende de licença.