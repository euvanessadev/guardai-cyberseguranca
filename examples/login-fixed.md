# Exemplo — Login Corrigido com Consulta Parametrizada

## Código corrigido

```python
def login(usuario, senha):
    query = "SELECT * FROM users WHERE username = ? AND password = ?"
    resultado = db.execute(query, (usuario, senha_hash(senha)))
    return resultado.fetchone() is not None
```

## O que mudou

1. **Parametrização:** os valores `usuario` e `senha` são passados separadamente da estrutura da query, via placeholders (`?`). O driver do banco trata esses valores sempre como dado, nunca como parte do comando SQL.
2. **Hash de senha:** a senha nunca é comparada em texto plano; é aplicado um hash forte (ex: bcrypt/argon2) antes da verificação.

## Validação da correção

Reaplicando o mesmo payload de teste (`admin' --`):

- A entrada é tratada como uma string literal de busca pelo campo `username`
- Nenhum usuário com esse valor exato existe na base
- A autenticação falha corretamente, como esperado

## Conclusão do GuardAI

> "A vulnerabilidade de SQL Injection foi eliminada porque a camada de dados agora separa comando de conteúdo. Mesmo que o atacante envie caracteres especiais de SQL, eles são tratados apenas como texto, não como instrução. Recomendo manter esse padrão (prepared statements) em toda a aplicação, e revisar outros pontos de entrada que ainda usem concatenação direta de strings em queries."
