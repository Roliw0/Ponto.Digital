# Ponto Digital – VELMAX

Requisitos: .NET SDK 10 e SQL Server 2019 ou superior. Execute na pasta do projeto (PowerShell).

1. `sqlcmd -S localhost -E -C -f 65001 -i database/01_schema.sql` (uma única vez)
2. `$env:Admin__Senha="escolha-uma-senha-forte"`
3. `dotnet dev-certs https --trust`
4. `dotnet run --project src/PontoDigital.Web --urls https://localhost:5001`
5. Abra https://localhost:5001, entre como `admin`, cadastre os funcionários.

Para usar no celular, publique em um servidor com HTTPS válido. Na entrada da empresa, entre como admin pelo celular e salve a posição.

## Ainda não incluído
Recuperação de senha, edição/inativação, jornadas, cálculos, relatórios, AFD/AEJ, comprovante em PDF assinado e hash no leiaute oficial.
Não usar como registro oficial antes da validação técnica e jurídica.
