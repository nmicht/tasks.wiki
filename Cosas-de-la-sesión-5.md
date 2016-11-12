1. Crear el o los campos para que un todo tenga un proyecto y un proyecto tenga muchos todos
HICIMOS UN MIGRATE CON EL CAMPO Y LA LLAVE FORANEA

2. Crear la relación para poder obtener el proyecto de un todo
EN EL MODELO DE TASK AGREGANDO EL METODO PROJECT QUE REGRESA UN BELONGSTO

3. Modificar la vista de creación de todo para que muestre la lista de proyectos (TODOS)
AGREGAMOS UN FOREACH DE PROYECTOS CON UN INPUT RADIO PARA CADA PROYECTO
MODIFICAMOS EL TASKCONTROLLER PARA QUE JALE LOS PROYECTOS
A LA VISTA LE MANDAMOS EL ARREGLO DE PROYECTOS

4. Modificar la creación de un todo para que se asigne al usuario 1, y al proyecto que se haya seleccionado en el formulario
AGREGAMOS EN LOS FILLABLE DE TASK EL PROJECT_ID Y EL USER_ID
EL REQUEST LO METEMOS EN UN ARREGLO
A ESE ARREGLO LE AGREGAMOS HARCODEADO BIEN PUERCAMENTE EL ID DEL USUARIO FAKE
LE MANDAMOS EL ARREGLO NUEVO AL CREATE DEL MODELO
