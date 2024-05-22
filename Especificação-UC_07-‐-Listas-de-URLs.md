|  | UC_07 - Listas de URLs |
| --- | --- |
| Atores | URL|
| Prioridade | Essencial |
| Função | Resolvedor de DNS associa um nome de host ao seu endereço IP. |
| Pré-Condições | Possui uma URL válida para analisar |
| Pós-Condições | Retorna o endereço IP e o nome do host de uma URL  |
***
## <strong>Fluxo Principal</strong>
* Recebe a lista filtrada
* Processa cada link na lista e salva no banco de dados cada página que foi aberta.
* Se uma página for aberta mais de uma vez, indicando uma duplicata, essa instância é descartada.
* Após concluir a análise da lista e eliminar todas as duplicatas, a nova lista é enviada para a fronteira de URLs.





