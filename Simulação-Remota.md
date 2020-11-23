1. Criar uma seção usando o [screen](https://github.com/VRavaglia/Documentacao-Cadence/wiki/screen):
    ```
    $ screen -S simulacao
    ```
2. Configurar o ambiente do Cadence:
    ```
    $ source custom-env.default  IC61X
    ```
3. Entrar na pasta de simulações:
    ```
    $ cd pastaCadence/Sim/pastaProjeto/spectre/schematic/netlist
    ```
4. Executar a simulação:
    Isso é feito com o comando usado pelo ADE em uma simulação usando a interface gráfica. Para obter o comando exato para a sua simulação, primeiro faça uma simulação pelo ADE e procure no Log pelo comando chamado por ele para a execução do Spectre ([spectre](https://github.com/VRavaglia/Documentacao-Cadence/wiki/spectre)).
    ```
    $ ~/cadence/Sim/pastaProjeto/spectre/schematic/netlist: spectre -64 input.scs +escchars +log ../psf/spectre.out +inter=mpsc +mpssession=spectre0_32109_1 -format psfbin +rtsf -raw ../psf +lqtimeout 900 -maxw 5 -maxn 5 +param /usr/local/Opus/user/AMS410/spectre/ams_range.lmts -env ade
    ```
    Alternativamente (não tenho informações o suficiente para dizer quando esse método funciona ou não), executar o script "runSimulation", presente na pasta de netlist do projeto:
    ```
    $ ~/cadence/Sim/pastaProjeto/spectre/schematic/netlist: ./runSimulation
    ```
5. Para sair do terminal sem interromper a simulação: "Ctrl-A" depois "D".

6. Para observar o progresso da simulação: screen -r simulacao