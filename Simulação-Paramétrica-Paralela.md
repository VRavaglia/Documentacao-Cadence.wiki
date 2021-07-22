1. Abra o esquemático desejado no "Schematic"

2. Abra o "ADE L" e defina as opções desejadas para a simulação, como variáveis, pontos que deverão ser plotados e tempo de simulação.

3. Salve o estado criado no passo 2. indo em Session->Save state

4. No "Schematic", abra o "ADE XL" indo em Launch->ADE XL e selcionando que deseja criar uma nova vista.

5. Na "ADE XL", na aba à esquerda "Data View", vá em "Tests->Click to add test" isso irá abrir uma janela similar ao "ADE L"

6. De volta ao "ADE XL", vá em "Global Variables" e clique com o botão direito nas variáveis que pretende parametrizar e em  Ëdit variable" para definir o tipo de parametrização.

7. Na aba "Run Summary", logo abaixo da aba "Data View" deve informar a quantidade de pontos que serão parametrizados.

8. Vá em Options->Job Setup defina o método de distribuição como local e o número de "Jobs" como o número de núcleos que deverão ser utilizados.

9. Finalmente, vá em Run->Single Run para iniciar a simulação.