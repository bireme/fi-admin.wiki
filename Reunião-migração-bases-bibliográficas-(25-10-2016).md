# Migração de LILACS e bases bibliográficas

Questões pendentes para a migração:
## Duplicação de IDs

Decisão:
* Criação de uma tabela ou base em separado de FI-Admin para guardar todos os IDs das bases de origem do registro.

### Período de migração e atualizações posteriores
Para operacionalizar a migração sistema será paralisado por um período (definir duração) e acesso ao sistema será bloqueado para usuários.

Para a atualizações, sistema será paralisado fora do horário comercial com bloqueio do sistema e conferência de processamento será realizada no início do dia seguinte à atualização.

Periodicidade não estabelecida, porém estuda-se diária.

## Campos que necessitam de revisão para migração:
* 18 - Fonte
* 83 - Resumo
* 76 - Precodificados
* 87 - Descritores primários
* 88 - Descritores secundários

FIR realizando revisão

## Outras pendências identificadas:
* Acrônimo/prefixo quando o registro existe em mais de uma base
* ** Todos os IDs serão guardados em base/tabela em separado do FI-Admin
** Acrónimo a definir

* Medição de indicadores de acesso no Google Analytics uma vez atualmente é realizada com base no acrônimo/prefixo
**Em estudo para próximas reuniões

* Migração de diferentes bases com IDs iguais sendo registros diferentes
** Renumerar base unificada
*** Caso Psicologia Argentina
*** Atualmente registros com IDs duplicados são perdidos

* Definição de quais registros serão migrados para FI-Admin
** Criar matriz conforme os casos existentes
** Exemplos: SES, Butantã, etc
** Criar base para MEDLINE?
*** Cópia de indexação de revistas LILACS/MEDLINE
*** Cópia de registros de revistas LILACS/MEDLINE
*** Há demanda da rede para reuso de dados de revistas MEDLINE que não estão na BVS local (Hanseníase)

* Verificar Disclaimer
** Verificar do DSpace e PubMed Central
** Após, enviar para LEG/OPS
**Rede será informada após finalização do processo

* Links de texto completo carregados em LILDBI locais
** Verificar como será realizado o processo de migração de textos completos publicados nos LILDBI locais 
*** Carregar em files.bvs, junto com arquivos LILACS-Express Editor?

