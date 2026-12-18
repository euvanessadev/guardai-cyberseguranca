# Exemplo — Login Vulnerável a SQL Injection

> Código usado apenas para fins didáticos no laboratório local do projeto GuardAI.

## Código original (vulnerável)

```python
def login(usuario, senha):
    query = f"SELECT * FROM users WHERE username = '{usuario}' AND password = '{senha}'"
    resultado = db.execute(query)
    return resultado.fetchone() is not None
```

## Por que é vulnerável

A entrada do usuário (`usuario` e `senha`) é inserida diretamente na string da query, sem nenhum tratamento. Isso permite que caracteres especiais de SQL (como aspas simples e `--`) alterem a lógica da consulta.

## Payload de teste (ambiente local controlado)

```
usuario: admin' --
senha: (qualquer valor)
```

Resultado: a query gerada fica:

```sql
SELECT * FROM users WHERE username = 'admin' --' AND password = ''
```

O `--` comenta o restante da query, ignorando a verificação de senha e permitindo login como `admin` sem a senha correta.

## Análise feita pelo GuardAI

Ao receber este código, o GuardAI identificou:
1. A ausência de parametrização na consulta
2. O vetor de ataque exato (campo `usuario`)
3. O payload mínimo necessário para explorar a falha
4. A correção recomendada (ver `login-fixed.md`)
