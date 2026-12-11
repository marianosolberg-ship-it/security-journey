# Clase 1: Tu laboratorio

## Preguntas de control

### 1. ¿Por qué el laboratorio va en una cuenta AWS separada y no en la cuenta de dev de la empresa? Nombrá dos riesgos concretos.

para evitar vulnerar cuentas de trabajo y no exponer datos
las politicas de la empresa no permiten exponer sus datos.
y ademas podemos romper algo que esta funcionando

### 2. Aparece una access key tuya en un repo público. ¿Qué hacés en los primeros 10 minutos, y en qué orden?
revisammos que acciones realizo
si creo infra y revisar el billing
la deshabilito y creo otra

### 3. ¿Qué protege el MFA del root, y por qué no se usa el root en el día a día?

que puedan acceder a la cuenta root sin un doble factor, por una cuestion de seguridad no se usa la cuenta root
pueden modificar cualquier dato, eliminar permisos, borrar la cuenta si acceden

### 4. ¿Para qué sirve la imagen limpia (AMI) de tu Kali?
sirve para volver en caso de estar comprometida la imagen original para volver a ese estado

### Ollama contra API

los datos se mueven en servidores y pueden quedar expuestos datos sensibles

### 6. ¿Por qué no se corren cargas en la management account de AWS Organizations?

solo se usa para crear cuentas y administrar scp si queden p


## Lo que aprendí armando el laboratorio
ésta bueno tener todas las herramientas instaladas y  ver como empiezan a funcionar y a tomar sentido las herramientas que usaron   
sobre todo lo de gitleaks que no te deja subir datos expuestos

