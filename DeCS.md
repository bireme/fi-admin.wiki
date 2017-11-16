### Reunião - 16/11/2017
Apresentação de mockup de telas e follow-up sobre criação do ambiente de testes

Pontos discutidos

1) Encapsular o tesauro e nele criar acesso a bases de qualificador e descritor

Ao selecionar dar visibilidade a base de qualificador e descritor

Pensar em uma maneira de fazer isso
<pre>
Menu
- bases 1
- bases 2
- tesauro
      - tesauro A
      - tesauro B

	- qualificador
	- descritor
</pre>
2) Campos para Identificação única do registro
Deverão existir 4 campos para armazenamento de ID
* Mesh UI
* DeCS UI
* External UI (quando da importação do DeCS o codigo vira aqui - ficará repetido com o campo DeCS code)
* ID sequencial do MySQL
 
3) Criar data de modificação na Aba 1 (identificação)

4) Pensar em botão (visível ou não dependendo do status do momento - ex.se registro
  já foi criado apareceria um botão diferente de gravar)

5) Permitir apagar (ver casos - verificar direito pois o registro pode estar vinculado a algo público)

6) Deixar explicito a que registro se refere - Ex. ( Diagnóstico )
   Essa informação deverá aparecer em todos os form

7) Duplicados - verificar o que pode ou não existir duplicado

8) Check de categoria hierárquica - verificar duplicidade e ordem

9) Verificar campo "related terms"
   Existe e é repetitivo por idioma - criar models