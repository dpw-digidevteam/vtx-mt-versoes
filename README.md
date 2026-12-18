# VTX-MT: versões

Instaladores do **VTX-MT (Vortex MT · Management Tool)**, ferramenta interna de engenharia da Digipower para o
módulo Vortex1. Este repositório guarda só o que o app precisa para se atualizar sozinho:

- `VTX-MT_<versão>_x64-setup.exe`: instalador para Windows.
- `VTX-MT_<versão>_x64-setup.exe.sig`: assinatura do instalador. O app só instala se a assinatura bater com a chave
  pública embutida nele.
- `latest.json`: número da última versão, notas e link do instalador. O app consulta este arquivo ao abrir.

O código-fonte e o firmware ficam em repositórios privados. As releases daqui são publicadas automaticamente pelo
GitHub Actions do repositório do app, a cada tag de versão. Não publique nada à mão aqui.

Uso restrito à engenharia da Digipower.
