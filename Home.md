<b>Important commands </b>

al principio
-Quitar la "s" de https en el archivo Gemfile
-Terminal: bundle install

Cosas a saber:

// Resetear base de datos
rake db:drop db:create db:migrate

//inicializar base de datos
rake db:migrate

// actualizar archivo seed base de datos al principio
rake db:seed 

abrir consola dentro de terminal: rails c
Mirar archivo Model
en la consola
-Llibre.all
-Ressenya.all
-Ressenya.find(1).llibre
HACER MIGRATE
-Crear un model: rails g model -Nom del model-


Incluir imagen desde background image
--------------------------------------
background-image: image-url("");


Incluir imagen desde el html
-----------------------------
<%=image_tag("TemeriaTitle.png", :class => "title")%>