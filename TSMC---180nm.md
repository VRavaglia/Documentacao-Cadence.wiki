1. Baixar os arquivos necessários: [exec_tsmc](https://github.com/VRavaglia/Documentacao-Cadence/blob/master/exec_tsmc "exec_tsmc") e [tsmc_installer](https://github.com/VRavaglia/Documentacao-Cadence/blob/master/tsmc_installer "tsmc_installer").

2. Crie uma pasta para servir de raiz para o Cadence e coloque os arquivos baixados no item 1.

3. Na pasta criada no item 2, execute apenas da primeira vez, para que a tecnologia seja instalada localmente:

  ```
  $source tsmc_installer
  ```
4. Toda vez que for abrir o programa execute (ainda dentro da pasta criada):

  ```
  $source exec_tsmc
  ```

5. Na janela com log que abrir, vá em Tools->Library Manager, para abrir o "Library Manager" se ele não abrir automaticamente.

* Testado na Helena por Raposo e Fabián em 01/2020.

Possíveis problemas:

![Erro ao iniciar LibManager](https://i.imgur.com/pxywlmE.png)

* Ao logar na máquina usando o SSH, tente usar opções diferentes de compressão (no meu caso (Raposo) a que funcionou foi a -YC):

  ```
  $ssh -X raposo@helena.pads.ufrj.br
  ```
  ```
  $ssh -YC raposo@helena.pads.ufrj.br
  ```
  ```
  $ssh -XC raposo@helena.pads.ufrj.br
  ```


