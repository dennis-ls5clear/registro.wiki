<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Formulario de Registro</title>
    <style>
        .error {
            color: red;
        }
    </style>
</head>
<body>
    <h1>Registro</h1>
    <form id="registroForm" onsubmit="return false;">
        <label for="nombre">Nombre:</label>
        <input type="text" id="nombre" name="nombre" required><br>

        <label for="apellido">Apellido:</label>
        <input type="text" id="apellido" name="apellido" required><br>

        <label for="fechaNacimiento">Fecha de Nacimiento:</label>
        <input type="date" id="fechaNacimiento" name="fechaNacimiento" required><br>

        <label for="genero">Género:</label>
        <select id="genero" name="genero" required>
            <option value="">Seleccione</option>
            <option value="masculino">Masculino</option>
            <option value="femenino">Femenino</option>
            <option value="otro">Otro</option>
        </select><br>

        <button type="button" onclick="generarCorreo()">Siguiente</button>
    </form>

    <div id="correoDiv" style="display:none;">
        <h2>Correo Generado</h2>
        <p id="correoGenerado"></p>

        <h2>Crear Contraseña</h2>
        <input type="password" id="contraseña" placeholder="Crear Contraseña" required><br>
        <span class="error" id="errorContraseña"></span><br>

        <button type="button" onclick="validarContraseña()">Registrar</button>
    </div>

    <script>
        function obtenerParLetrasAleatorias(texto) {
            const pares = [];
            for (let i = 0; i < texto.length - 1; i++) {
                pares.push(texto.slice(i, i + 2).toLowerCase());
            }
            
            return pares[Math.floor(Math.random() * pares.length)];
        }

        function obtenerNumeros(fecha) {
            const [anio, mes, dia] = fecha.split('-');
            return `${dia.slice(-1)}${mes.slice(-1)}`; // Tomar el último dígito del día y del mes
        }

        function generarCorreo() {
            const nombre = document.getElementById('nombre').value.trim();
            const apellido = document.getElementById('apellido').value.trim();
            const fechaNacimiento = document.getElementById('fechaNacimiento').value;

            if (nombre === '' || apellido === '' || fechaNacimiento === '') {
                alert('Por favor, completa todos los campos.');
                return;
            }

            const parteNombre = obtenerParLetrasAleatorias(nombre);
            const parteApellido = obtenerParLetrasAleatorias(apellido);

            const numerosFecha = obtenerNumeros(fechaNacimiento);

            const correoGenerado = `${parteNombre}${parteApellido}${numerosFecha}@gmail.com`
            document.getElementById('correoGenerado').innerText = `Correo Generado: ${correoGenerado}`;
            
            document.getElementById('correoDiv').style.display = 'block'; // Mostrar el div con el correo
        }

        function validarContraseña() {
            const contraseña = document.getElementById('contraseña').value;
            const errorElemento = document.getElementById('errorContraseña');
            errorElemento.innerText = ''; 

            const requisitos = /^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*?&])[A-Za-z\d@$!%*?&]{8,}$/;

            if (!requisitos.test(contraseña)) {
                errorElemento.innerText = 'La contraseña debe tener al menos 8 caracteres, incluir una mayúscula, una minúscula, un número y un carácter especial.';
                return false;
            }

            alert('Registro completado con éxito!');
        }
    </script>
</body>
</html>