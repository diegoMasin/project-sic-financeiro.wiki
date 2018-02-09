# Problemas de Deploy no Servidor
1 - Deploy automático está com problema(investigar melhor depois; averiguar console log)

2 - Deploy manual está novamente quebrando depois de resolvido, no log de deploy aparece a indicação de usar:
"heroku config:set DISABLE_COLLECTSTATIC=1"
Tal problema uma vez foi resolvido possivelmente com uma configuração de variável de ambiente e algo no settings. Averiguar.

SOLUÇÃO: NÃO RESOLVIDO, voltar a usar duas variáveis de ambiente. DISABLE_COLLECTSTATIC=1 para poder ocorrer com sucesso o deploy e DEBUG=True para que depois do deploy a aplicação não dê erro 500 na tela, ou não carregue sem js e css.

SOLUÇÃO ENCONTRADA DIAS DEPOIS: no arquivo de settings, a variável STATICFILES_STORAGE,tinha uma compressão e foi alterada para 'whitenoise.storage.CompressedManifestStaticFilesStorage'.
Com isso, a variável de ambiente no heroku, DISABLE_COLLECTSTATIC pode ser alterada para o valor 0.
DEBUG=True continua. Se alterar para False, dá erro 500 ou erro interno da aplicação.


# Problemas Gerais no projeto localmente