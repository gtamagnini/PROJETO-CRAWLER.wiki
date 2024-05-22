|  | UC_01 - Salvar URL |
| --- | --- |
| Atores | Usuário |
| Função | Permite salvar um "URL inicial", possibilitando que o Crawler salve outros URLs de forma recursiva na lista de URLs. |
| Prioridade | Essencial |
| Pré-Condições  | Uma página WEB válida deve ser selecionada |
| Pós-Condições  | O link para o URL inicial é salvo, e o crawler busca e salva URLs relacionados |
***
## <strong>Fluxo Principal</strong>

* O usuário armazena o URL inicial.
* O crawler procura novos URLs dentro do URL inicial.
* O crawler armazena os URLs válidos encontrados.
* O crawler continua a busca dentro dos URLs indexados no site para encontrar URLs válidos.
***
## <strong>Fluxo Alternativo</strong>
Não há fluxo alternativo

FS001 - O URL inicial não contém URLs indexados.
FS001 - O crawler interrompe a busca.

FS003 - O crawler não encontra URLs válidos.
FS003 - O crawler interrompe a busca.

FS004 - O crawler chega a uma página sem mais URLs indexados.
FS004 - O crawler salva o URL da página atual e interrompe a busca.
***
## <strong>Fluxo de Exceção </strong>
Não há fluxo de exceção 









