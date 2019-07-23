[[Página anterior|https://github.com/bireme/fi-admin/wiki/tesauro]]

**Modelagem de Dados**

<pre>
-- Tabela de cadastramento do Tesauro
    thesaurus_thesaurus

-- Tabelas descriptor
    thesaurus_identifierdesc
      thesaurus_descriptiondesc
      thesaurus_treenumberslistdesc
      thesaurus_pharmacologicalactionlist
      thesaurus_seerelatedlistdesc
      thesaurus_previousindexinglistdesc
      thesaurus_legacyinformationdesc
      thesaurus_entrycombinationlistdesc
      thesaurus_identifierconceptlistdesc
        thesaurus_conceptlistdesc
        thesaurus_termlistdesc
          thesaurus_theraurusoccurrencelistdesc

-- Tabelas qualifier
    thesaurus_identifierqualif
      thesaurus_descriptionqualif
      thesaurus_treenumberslistqualif
      thesaurus_legacyinformationqualif
      thesaurus_identifierconceptlistqualif
        thesaurus_conceptlistqualif
        thesaurus_termlistqualif

-- Tabelas auxiliares de controle sequencial
    thesaurus_code_controller
    thesaurus_code_controller_term
</pre>

[[https://github.com/falbrito/fi-admin/blob/master/docs/thesaurus/EER_diagrama_Tesauro_20190723.png]]




