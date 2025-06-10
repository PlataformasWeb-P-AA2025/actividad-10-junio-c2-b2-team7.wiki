# Explicación de hello.py

Este código trata de establecer un saludo personalizado mediante la librería `cgi`.

Para ello, se debe indicar al navegador que la respuesta va a ser un HTML con este fragmento de código:

`print("Content-Type: text/html; charset=UTF-8")`
`print()`

En esta parte vamos a intentar obtener los datos del formulario que envía el usuario:

`form = cgi.FieldStorage()`

En la siguiente línea obtendremos el nombre que envió el usuario al formulario; en caso contrario, tomará el valor `"Invitado"`:

`name = form.getvalue('name', 'Invitado')`

Después, presentamos el contenido interpolando el nombre del usuario:

`<h1>¡Hola, {name}!</h1>`

Esta parte es la más importante, ya que se indica qué método se va a utilizar—en este caso, `GET` para enviar los datos del usuario—y se llama a sí mismo para actualizarse con la nueva información:

`<form method="GET" action="hello.py">
        <label for="name">Escribe tu nombre: </label>
        <input type="text" id="name" name="name">
        <input type="submit" value="Enviar">
    </form>`

#Evidencia:
![image](https://github.com/user-attachments/assets/2c25efe2-0507-4f6b-bfd4-e9ab95f73bda)
