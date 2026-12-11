# Clase 1: Tu laboratorio

## Preguntas de control

### 1. ¿Por qué el laboratorio va en una cuenta AWS separada y no en la cuenta de dev de la empresa? Nombrá dos riesgos concretos.

para evitar vulnerar cuentas de trabajo y no exponer datos


### 2. Aparece una access key tuya en un repo público. ¿Qué hacés en los primeros 10 minutos, y en qué orden?

la deshabilito y creo otra

### 3. ¿Qué protege el MFA del root, y por qué no se usa el root en el día a día?

que puedan acceder a la cuenta root sin un doble factor, por una cuestion de seguridad no se usa la cuenta root


### 4. ¿Para qué sirve la imagen limpia (AMI) de tu Kali?

para recuperar la instancia y no perder la informacion que tenemos

### 5. ¿Qué datos salen de tu máquina cuando usás Ollama, y cuáles cuando usás un modelo por API? ¿Por qué eso importa en seguridad?

cualquier dato que este en la computadora tanto por la maquina como por api y hay que proteger los datos    

### 6. ¿Por qué no se corren cargas en la management account de AWS Organizations?

solo se usa para crear cuentas y administrar scp 


## Lo que aprendí armando el laboratorio
ésta bueno tener todas las herramientas instaladas y  ver como empiezan a funcionar y a tomar sentido las herramientas que usaron


