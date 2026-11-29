# Teste de performance - API de Pets

Projeto sob teste: [api-de-pets](https://github.com/tiagotaq/api-de-pets)

## Pré-requisitos
- Java e Apache JMeter 5.6.3
- Plugins (Plugins Manager): **Custom Thread Groups** e **Throughput Shaping Timer**
- API rodando em `http://localhost:3000` (`npm install` e `npm start`)

## Como executar (CLI no Windows)
No PowerShell, **dentro da pasta deste arquivo**. Primeiro limpe o resultado anterior:

```powershell
Remove-Item report\logs\*.jtl, report\dashboards -Recurse -Force -ErrorAction SilentlyContinue
```

Depois execute:

```powershell
jmeter -n -t exercicio-pets.jmx -l "$PWD\report\logs\logs.jtl" -e -o "$PWD\report\dashboards"
```

Se `jmeter` não estiver no PATH, troque `jmeter` por `& "C:\caminho\do\jmeter\bin\jmeter.bat"`.

O dashboard fica em `report\dashboards\index.html`.

Teste rápido: acrescente `-Jvus=1 -Jrampup=1 -Jduracao=10` (reduz só o modelo fechado).

## Cenários (executados em sequência)
| Grupo | Usuário da API | Carga |
|---|---|---|
| Modelo fechado | 1º usuário padrão | 100 VUs, ramp-up 30 s, duração 120 s, Constant Timer 3 s |
| Modelo aberto | 2º usuário padrão | 1→20 req/s (20 s), 20 req/s (40 s), 20→1 req/s (10 s) |

Cada grupo executa `POST /pets` (dados de `csv/pets.csv`) e `GET /pets`, após o login.
