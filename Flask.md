# Explicación del funcionamiento de `app.py` con Flask

Este es un ejemplo básico de una aplicación Flask que muestra un saludo personalizado basado en un parámetro enviado por el usuario a través de un formulario HTML.

```python
from flask import Flask, request, render_template

app = Flask(__name__)

@app.route('/hello', methods=['GET'])
def hello():
    name = request.args.get('name', 'Invitado')
    return render_template('hello.html', name=name)

if __name__ == '__main__':
    app.run(debug=True)


Funcionamiento:
app = Flask(__name__) crea la aplicación Flask.

@app.route('/hello', methods=['GET']) define la ruta /hello que acepta solicitudes GET.

Dentro de la función hello(), se obtiene el valor del parámetro name de la URL con request.args.get(). Si no se recibe, usa 'Invitado' como valor predeterminado.

Luego, se llama a render_template('hello.html', name=name) para cargar la plantilla HTML y pasarle la variable name.

Finalmente, se ejecuta el servidor Flask con app.run(debug=True)

#Creamos Template
Plantilla HTML (ubicada en la carpeta templates/hello.html)

<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Ejemplo Flask</title>
</head>
<body>
    <h1>¡Hola, {{ name }}!</h1>
    <form method="GET" action="/hello">
        <label for="name">Escribe tu nombre: </label>
        <input type="text" id="name" name="name">
        <input type="submit" value="Enviar">
    </form>
</body>
</html>


# Evidencia:

![evidencia](https://github.com/PlataformasWeb-P-AA2025/actividad-10-junio-c2-b2-team7/blob/main/evidencia.png)


