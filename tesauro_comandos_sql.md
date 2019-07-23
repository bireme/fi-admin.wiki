[[Página anterior|https://github.com/bireme/fi-admin/wiki/tesauro]]

* **Pesquisa por termo** - Macaca mulatta no idioma português 
<pre>
select * from thesaurus_termlistdesc 
where 
    term_thesaurus='1' and
    status='1' and
    language_code='pt-br' and
    concept_preferred_term='Y' and
    binary term_string='Macaca mulatta'
</pre>

* Pesquisa por **categoria hierárquica**
<pre>
select * from thesaurus_termlistdesc 
where 
    term_thesaurus='1' and
    status='1' and
    language_code='pt-br' and
    concept_preferred_term='Y' and
    identifier_concept_id=(select id from thesaurus_identifierconceptlistdesc 
                           where identifier_id=(select identifier_id from thesaurus_treenumberslistdesc 
					     where 
                                             tree_number='B01.050.150.900.649.313.988.400.112.199.120.510.550'))
</pre>