## Descrição:

Ao tentar fazer uma simulação com o [spectre](https://github.com/VRavaglia/Documentacao-Cadence/wiki/Spectre) através do [ADE](https://github.com/VRavaglia/Documentacao-Cadence/wiki/ADE) ocorre um erro relatando uma possível falha no comando utilizado para simulação.

## Exemplo de erro:

```
ERROR (ADE-3036): Errors encountered during simulation. The simulator run log has not been generated.
        Possible cause could be an invalid command line option for the version of the simulator
        you are running. Choose Setup->Environment and verify that the command line options
        specified in the userCmdLineOption field are supported for the simulator.
        Alternatively, run the simulator standalone using the runSimulation file in the netlist
        directory to know the exact cause of the error.
        specify the path to the file and rerun the simulation.
```

## Possíveis Soluções:


* Solução local: 
	- No arquivo custom-env.defaultxxx([custom-env](https://github.com/VRavaglia/Documentacao-Cadence/wiki/custom-env))
	- Alterar o simulador [spectre](https://github.com/VRavaglia/Documentacao-Cadence/wiki/Spectre) :
	Antes:
        ```
        MMSIM_version = XXX
        SPECTRE_VERSION = no
        ```
        Depois:
        ```
        MMSIM_version = no
        SPECTRE_VERSION = YYY
        ```
	- Ou, caso o o arquivo já esteja com o SPECTRE como simulador, fazer a alteração contrária:
        Antes:
        ```
        MMSIM_version = no
        SPECTRE_VERSION = YYY
        ```
        Depois:
        ```
        MMSIM_version = XXX
        SPECTRE_VERSION = no
        ```
	Onde XXX e YYY são as respectivas versões do SPECTRE e do MMSIM.
	
