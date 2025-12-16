A sprint 3 tem como objetivo a melhoria do código do projeto. Foi implementado testes para melhoria de cobertura, Metodos foram refatorados para redução da complexidade cognitiva do projeto e foi adicionado comentarios para servirem de documentação. Além disso, Parte do débito técnico da sprint passada foi implementado.

## Papéis do Scrum

**Scrum Master:** Gabriela de Oliveira Henriques; **Product Owner:** Lucas Rocha dos Santos
Papéis do Scrum foram mantidos nessa sprint menor para manter melhor consistencia em padrao de aceite.

## Scores Iniciais

Inicialmente haviam vários metodos com score alto como pode ser visto no [arquivo com score abc inicial](https://github.com/Kitsai/CAMAAR/wiki/Score-ABC-inicial).

Os scores atuais de complexidade ainda apresentam apenas 5 com complexidade acima de 20:
```
6591.0: flog total
     8.2: flog/method average

   688.9: main#none
    39.7: describe(validations)::it#is valid with factory spec/models/user_spec.rb:5-7
    29.8: let#admin                        spec/services/question_set_update_service_spec.rb:4-4
    21.3: let#form                         spec/services/csv_exporter_service_spec.rb:8-8
    20.7: create_table#solid_queue_jobs    db/queue_schema.rb:29-44
    19.9: describe(#call)::context(with orphaned courses)::it#creates courses with no enrollments when no matching members spec/services/json_import_service_spec.rb:283-288
    19.9: describe(#call)::context#with valid data spec/services/csv_exporter_service_spec.rb:11-34
    19.5: Then#I should be able to edit the Templates features/step_definitions/edit_delete_templates_steps.rb:22-41
    19.5: describe(POST /templates)::context(with valid parameters)::it#shows success message spec/requests/templates_spec.rb:68-71
    19.4: describe(#call)::context(with answers containing special characters)::it#properly escapes special characters spec/services/csv_exporter_service_spec.rb:61-65
    19.2: describe(#log_in)::it#sets the user_id in session spec/helpers/sessions_helper_spec.rb:71-73
...
```

desses 5 parte deles sao códigos gerados pelo rails e a outra parte não é representativa da real complexidade com um score alto provavelmente por causa de dependencias. 

Além disso o repositório apresentava uma cobertura de código de "Line Coverage: 85.0% (238 / 280)". 
Atualmente a cobertura do código está em "Line Coverage: 96.35% (501 / 520)"

Além disso foi adicionado comentários em grande parte dos métodos e classes para melhor documentar o código utilizando o RDoc.

A respeito dos bdds. Existem bdds não imlementados principalmente sobre features não implementadas. Além disso foram feitas atualizações pequenas em alguns para eliminar ambiguidade de Steps com descrição muito similar mas não deve ser algo que muda a ideia da funcionalidade. 

