## Descrição:

Ao tentar fazer uma simulação com o [spectre](https://github.com/VRavaglia/Documentacao-Cadence/wiki/Spectre) através do [ADE](https://github.com/VRavaglia/Documentacao-Cadence/wiki/ADE) ocorre um erro na leitura dos arquivos de modelo dos componentes.

## Exemplo de erro:

```
ERROR (SFE-868): "/cds/Opus/user/AMS410/spectre/c35/processOption.scs" 7: Cannot open the input file '/cds/Opus/user/AMS410/spectre/c35/processOption/c35b4.scs' because either the file name or the directory specified is invalid. Ensure that the specified file exists and the path to the file is valid. Alternatively, use the -I <path> command-line option to specify the path to the file and rerun the simulation.
```

## Possíveis Soluções:


- Solução pontual: 
	- Na janela do ADE (\ref{ADE})
	- Setup->Model Library 
	- Adicionar o caminho no sistema de arquivos para as bibliotecas que não estiverem presentes.
	- Caso um "state"(\ref{state}) esteja sendo carregado no ADE, lembrar de verificar se apenas as bibliotecas corretas (que existem no caminho indicado) estão sendo carregadas.
	 
- Solução Permanente:
	
	- Editar o arquivo ".cdsinit"(\ref{cdsinit})
	- Adicionar a seguinte linha ao arquivo fazendo as devidas alterações: 
        ```
        envSetVal("spectre.envOpts" "modelFiles" 'string "path1.scs;section1 path2.scs;section2")
        ```
	    Onde : path1.scs e path2.scs são os caminhos para os arquivos ".scs"; section1 e section2 são as respectivas seções dos arquivos ".scs" que serão carregadas. Para carregar o arquivo inteiro bastar deixar a seção em branco.