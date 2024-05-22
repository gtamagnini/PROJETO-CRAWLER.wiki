|  | UC_04 - Armazena URLs |
| --- | --- |
| Atores | Internet |
| Prioridade | Essencial |
| Função | Verifica se o  conteúdo já foi baixado |
| Pré-Condições | Possui dados da URL |
| Pós-Condições | Dados serão armazenados |
***
## <strong>Fluxo Principal</strong>
* O módulo de deduplicação verifica se o conteúdo já foi processado.
* Se o conteúdo for único, é armazenado no banco de dados.

## <strong>Fluxo Alternativo</strong>
#### FS001
* Identificado dados duplicados
* Dados eliminados

## <strong>Fluxo de Exceção </strong>
#### FS002
* Armazenamento cheio, necessário expandir a capacidade de armazenamento 








