1. Baixar os arquivos necessários: [exec_tsmc](https://github.com/VRavaglia/Documentacao-Cadence/blob/master/exec_tsmc "exec_tsmc") e [tsmc_installer](https://github.com/VRavaglia/Documentacao-Cadence/blob/master/custom-env.default-IC618 "custom-env").

2. Consiga um zip contendo o PDK. A localização exata vai depender do seu projeto e pode ser individual. Por conta do termo de confidencialidade não posso escrever a localização nesta wiki.

3. Crie uma pasta para servir de raiz para o Cadence e coloque os arquivos baixados no item 1 e 2.

4. Extraia o zip do item 2.

5. Com os arquivos extraídos, execute o instalador em perl:

```
  $perl pdkinstall.pl
  ```

6. Selecione as opções de acordo com o *seu* projeto. 

7. Toda vez que for abrir o programa execute (ainda dentro da pasta criada):

  ```
  $source exec_tsmc
  ```

8. Na janela com log que abrir, vá em Tools->Library Manager, para abrir o "Library Manager" se ele não abrir automaticamente.

* Testado na Helena por Raposo e Fabián em 08/2021.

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


