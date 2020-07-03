## Descrição

Na configuração do ambiente do cadence ([custom-env](https://github.com/VRavaglia/Documentacao-Cadence/wiki/custom-env)) o seguinte erro é reportado:
```
    ASSURAXX is not OK
```

Onde XX é uma das versões do ASSURA. Além desse erro, outros problemas no teste de layout podem acontecer como a ausência do botão do assura na barra de ferramentas do Layout-XL.

## Exemplo de erro

```
helena:raposo:~/cadence:[500]> source custom-env.default-IC618
Configuring Cadence enviroment...
-bash: [: IC617: integer expression expected
Cadence EXT191 is OK
Cadence ASSURA41 is not OK
Cadence SPECTRE191 is OK
Cadence INCISIV152-IUS152 is OK
Cadence INCISIV152-EMGR152 is OK
Cadence INCISIV152-IFV152 is OK
Cadence INCISIV152-KITSOCV152 is OK
Cadence INCISIV152-SPMN152 is OK
Cadence INCISIV152 is OK
```

## Possíveis Soluções

* Solução local: 
    - No arquivo custom-env.defaultxxx ([custom-env](https://github.com/VRavaglia/Documentacao-Cadence/wiki/custom-env))
	- Na linha: "export ASSURA\_VERSION=XX"
	- Alterar para: "export ASSURA\_VERSION=XX-YYY"
	- Onde XX é a versão do ASSURA (como 41 por exemplo) e YYY é a versão do cadence (como 617 por exemplo).
	 