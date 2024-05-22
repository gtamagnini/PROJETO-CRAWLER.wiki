|  | UC_02 - Resolução de DNS |
| --- | --- |
| Atores | Administrador |
| Prioridade | Essencial |
| Função | Resolvedor de DNS associa um nome de host ao seu endereço IP. |
| Pré-Condições | Possui uma URL válida para analisar |
| Pós-Condições | Retorna o endereço IP e o nome do host de uma URL  |
***
## <strong>Fluxo Principal</strong>

* O resolvedor de DNS recebe uma URL.
* O resolvedor identifica e associa o nome do domínio ao seu endereço IP.

## <strong>Fluxo Alternativo</strong>
#### FS001
* Sistema de DNS não resolve um URL, o crawler marca o URL como "não resolvido" e procede com o próximo URL da lista

## <strong>Fluxo de Exceção </strong>
#### FS002
* Não há domínio no endereço de IP 

***





