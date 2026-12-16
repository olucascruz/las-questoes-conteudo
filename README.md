# Las Questões — conteúdo

Arquivos de questões para o app **Las Questões**. Para usar um deles, abra o arquivo aqui no GitHub, copie o link do navegador e cole-o na aba **Conteúdo** do app.

| Arquivo | Questões |
|---|---|
| [`kotlin-basico.json`](kotlin-basico.json) | Null safety, coleções, classes |
| [`sql-basico.json`](sql-basico.json) | Consultas, filtros, junções, chaves |
| [`android-basico.json`](android-basico.json) | Ciclo de vida, Compose, arquitetura |

## Formato

Cada arquivo tem um `titulo` opcional e uma lista de `questoes`:

```json
{
  "titulo": "SQL básico",
  "questoes": [
    {
      "enunciado": "Qual comando SQL é utilizado para consultar dados?",
      "alternativas": ["INSERT", "SELECT", "UPDATE", "DELETE"],
      "correta": "SELECT",
      "descricao": "Explicação opcional, mostrada depois de responder.",
      "assunto": "Consultas",
      "tags": ["DML"],
      "origem": "Autoral"
    },
    { "enunciado": "Uma chave primária pode conter valores nulos.", "correta": false }
  ]
}
```

- **Múltipla escolha:** use `alternativas` e coloque em `correta` o texto da alternativa certa.
- **Certo ou errado:** não use `alternativas`; `correta` é `true` ou `false`.
- Só `enunciado` e `correta` são obrigatórios. Questões com problema são puladas e o app mostra o motivo.
- O [`questoes.v1.schema.json`](questoes.v1.schema.json) valida o arquivo no editor (VS Code, Android Studio) enquanto você escreve.

Depois de um commit, o GitHub pode levar alguns minutos para entregar a versão nova. Use **Atualizar** no app para baixar de novo.

## Licença

Conteúdo sob [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/deed.pt-br).
