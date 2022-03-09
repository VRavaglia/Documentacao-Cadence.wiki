1. Obter o script "custom-env.default". Ele é o script chamado toda vez que o Cadence precisa ser inicializado. Caso não consiga encontrá-lo ou não tenha disponível, ele pode ser obtido em "/usr/local/Opus/user/bin/custom-env.default-IC618".

2. Edite o script "custom-env.default" com um editor de texto (vim por exemplo). Dentro dele, altere os comandos que definem as versões dos processos de fabricação. Comente todos as definições de processos que *não forem* os da UMC. Por exemplo:


Antes:

```
export AMS_VERSION=410
```

Depois:


```
#export AMS_VERSION=410
```

Note que nem todas as macros de exportar versão se referem a Design Kits. As macros de programas específicos não devem ser alteradas, por exemplo:

```
export SPB_VERSION=163
#export SPB_VERSION=165
export EXT_VERSION=91
#export EXT_VERSION=101
export ASSURA_VERSION=41
```

devem ser mantidas.

3. Ainda editando o "custom-env.default", caso ainda não exista, inclua uma linha para excluir os Design Kits que não sejam o da UMC:

```
export AMS_VERSION=no
```

4. Ainda editando o "custom-env.default", descomente a linha que define a versão do Design Kit da UMC:

Antes:

```
#export UMC_VERSION=180
```

Depois:


```
export UMC_VERSION=180
```

5. Ainda editando o "custom-env.default", comente todas as linhas que definem "alias" para execução de outros processos:

Deve ficar semelhante a:

```
# Para modificar as chamadas do KIT da AMS, descomente as linhas unalias e alias
# dos respectivos comandos e modifique a linha alias do mesmo!
#
#unalias ams0.8bi
#unalias ams0.35c
#unalias ams0.35s
#unalias ams0.35h
#
#alias ams0.8bi="ams_cds -tech byq -mode fb -quiet -newtech &"
#alias ams0.35c="ams_cds -tech c35b4 -mode fb -quiet -newtech &"
#alias ams0.35s="ams_cds -tech s35d4 -mode fb -quiet -newtech &"
#alias ams0.35h="ams_cds -tech h35b4 -mode fb -quiet -newtech &"
```

6. Execute o comando:

```
source custom-env.default
```

Note que o script "custom-env.default" pode ter um nome ligeiramente diferente dependendo de qual versão você usou como base (e.g. "custom-env.default-IC618"). 

7. Execute o comando:

```
umc180
```

8. Os passos 6 e 7 devem ser repetidos todas vez que uma nova sessão SSH for iniciada e desejar abrir o Cadence novamente.
