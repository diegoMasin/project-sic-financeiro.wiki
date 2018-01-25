# Problemas de Deploy no Servidor
1 - Deploy automático está com problema(investigar melhor depois; averiguar console log)

2 - Deploy manual está novamente quebrando depois de resolvido, no log de deploy aparece a indicação de usar:
"heroku config:set DISABLE_COLLECTSTATIC=1"
Tal problema uma vez foi resolvido possivelmente com uma configuração de variável de ambiente e algo no settings. Averiguar.

SOLUÇÃO: NÃO RESOLVIDO, voltar a usar duas variáveis de ambiente. DISABLE_COLLECTSTATIC=1 para poder ocorrer com sucesso o deploy e DEBUG=True para que depois do deploy a aplicação não dê erro 500 na tela, ou não carregue sem js e css.



# Problemas Gerais no projeto localmente