### Salva no log de erros mas não mostra o erro pro usuário
```
ErrorStore.LogExceptionWithoutContext(new Exception("Erro monstruoso que assusta usuários", ex.InnerException));
```