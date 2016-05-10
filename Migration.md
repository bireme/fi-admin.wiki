# Eventos

 No diretório /bases/fiadmin
                            /migration
                                      /<base a ser migrada>
- No copy_data.sh 
  Copiar a base do diretório de origem para área de trabalho 

  exemplo: scp transfer@hm01dx:/home/aplicacoes-bvs/enfermagem/bases/direve/online.* .

- No arquivo gera_fixtures.sh configurar as variáveis e gerar os jason para migração:
 
    set environment variables
    **export PK_INCREASE_NUMBER**='16700'          ==>> Informação extraída do FI-ADMIN.

    Link do serviço que informa o ultimo número somar 100 para utilizar na migração:

    - http://fi-admin.bvsalud.org/api/event/get_last_id/?format=json

    **export FI_USER_ID**='84'    # jordana.rabelo ==>> Informação do chamado, mas precisa pegar o número do usuário no FI-ADMIN; 

    Link do serviço que fornece o número do usuário se retornar NOT FOUND pedir para criarem o usuário:

    - http://fi-admin.bvsalud.org/api/users/get_user_id/jordana.rabelo/

  **export CC_CODE**='BR21.1'                   ==>> Informação do chamado - verificar no FI-ADMIN
  **export FI_CONTENT_TYPE_ID**='19'   # Event  ==>> Fixo o código do DirEve
  **export FI_THEMATIC_AREA_ID**='20'  # Enfermagem (BR) LISBR26 ==>> Informação do chamado, mas precisa pegar o número do usuário no FI-ADMIN

  No servidor silex02
  No diretório /home/apps/bvsalud-org/fi-admin-curso
  Executar o comando:
    source env/bin/activate
      (env)katia.camilo@silex02:/home/apps/bvsalud-org/fi-admin-curso
  no diretório bireme/fixtures criar a pasta da instância que será migrada e copiar os json. 