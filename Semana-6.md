## Avance en el ambiente de trabajo DevOps
- Commits / pull request
  - Web [Link](https://github.com/oasanchez2/SportApp_Web/pulls?q=is%3Apr+is%3Aclosed)
![image](https://github.com/oasanchez2/SportApp_Web/assets/111309600/0b878461-fbea-4629-9dc7-17f870f52d7b)
![image](https://github.com/oasanchez2/SportApp_Web/assets/111309600/4188caf2-7f30-457d-8e2d-c3941e2d1bab)

  - Movil [Link](https://github.com/slozano95/sportapp_movil/pulls?q=is%3Apr+is%3Aclosed)
![image](https://github.com/oasanchez2/SportApp_Web/assets/111309600/5eab46d7-f11a-4a0a-9263-e133c5073846)
![image](https://github.com/oasanchez2/SportApp_Web/assets/111309600/05ae8805-50d2-424c-9f38-63f7590cf90c)

- Flujo de trabajo y estrategia de versionamiento
  - Web [Link](https://github.com/slozano95/sportapp_movil/actions) 
![image](https://github.com/oasanchez2/SportApp_Web/assets/111309600/02f1a2e8-41ab-43d6-9867-864967848d41)
![WhatsApp Image 2024-05-12 at 19 48 19_1375a146](https://github.com/oasanchez2/SportApp_Web/assets/111309600/b2e1990b-3be7-4d69-b542-2d573fab920d)

  - Movil [Link](https://github.com/oasanchez2/SportApp_Web/actions) 
![image](https://github.com/oasanchez2/SportApp_Web/assets/111309600/89b8a92c-9aa2-4c5d-88e9-41eaebaf98ab)
![WhatsApp Image 2024-05-12 at 19 50 08_91de90d8](https://github.com/oasanchez2/SportApp_Web/assets/111309600/166cad36-9c0d-422e-8512-c25b0101d777)


- Sprint Backlog y asignación por integrante [Link](https://uniandes-ltbeltranr1.atlassian.net/jira/software/c/projects/GRAD/boards/2)
![image](https://github.com/oasanchez2/SportApp_Web/assets/111309600/7230e6b4-4d88-46f0-a01a-a97aa5c85e7a)

- Ejecución de pruebas
# PRUEBAS DE REGRESIÓN VISUAL
	
|**Aplicación bajo pruebas (APB)**| _SportApp web_                                              |
|---------------------------------|-------------------------------------------------------------|
|**Versión/Hash commit**          | commit 4f18d90f87757b5240072a438c5f5bb0111a2252 (14/04/2024)|
|                                 | Sprint 1 vs Sprint 2                                        |
|                                 | commit 25f929ca7b00c01725d056948e0a0c299e4b6446 (28/04/2024)|
|**Ambiente de pruebas**	  | App Version: 1.0.0                                          |
|				  | OS Edition: Windows 11 Home                                 |
|				  | OS Version: 23H2                                            |
|				  | Browser: Google Chrome 123.0.6312.124                       |

# Resemble.js

Las pruebas de regresión visual consisten en pruebas que se realizan sobre la interfaz gráfica de una aplicación y se fundamentan en la comparación de elementos gráficos representados como imágenes. Es decir, estas pruebas permiten ver diferencias entre varias imágenes al realizar una comparación de todos los píxeles de cada una de ellas.
https://github.com/rsmbl/Resemble.js/blob/master/README.md.

Tecnología
* HTML
* CSS
* JavaScript
```
📦resemble
 ┣---📂 node_modules
 ┣---📂 results
 ┃   ┗---📂 2024-05-10T17.43.01.992Z
 ┃         ┗---📜 report.html
 ┃         ┗---📜 sprint1-chromium.png
 ┃         ┗---📜 sprint1-firefox.png
 ┃         ┗---📜 sprint1-webkit.png
 ┃         ┗---📜 sprint2-chromium.png
 ┃         ┗---📜 sprint2-firefox.png
 ┃         ┗---📜 sprint2-webkit.png
 ┃         ┗---📜 compare-chromium.png
 ┃         ┗---📜 compare-firefox.png
 ┃         ┗---📜 compare-webkit.png
 ┃         ┗---📜 index.css
 ┗
```

## Instalación y Configuraciones

Para esto, abra una terminal en su máquina y ubíquese en un directorio donde vaya a ubicar el proyecto con el comando _**cd <ruta>**_
Cree un subdirectorio vacío con el comando _**mkdir <nombre>**_ y ubíquese en él.

 cree un proyecto con el comando _**npm init**_

En este directorio del proyecto debe crear un archivo llamado _**index.js**_ que contendrá el código fuente para realizar la prueba de regresión visual y un archivo _**config.json**_ que le permitirá establecer los parámetros requeridos para la prueba.

### Instalar las dependencias

Para instalar Playwright, ejecute el siguiente comando:

_**npm install playwright**_

Para instalar Resemble.js ejecute el siguiente comando:

_**npm install resemblejs**_

### Manejar los archivos de prueba

En la terminal ejercutar:
**node index.js**

Ubicación del código de las pruebas:
[Proyecto_VTR_web](https://uniandes-my.sharepoint.com/:u:/r/personal/oa_sanchez2_uniandes_edu_co/Documents/Proyecto%20Final%202/Semana%206/Pruebas_VTR_web/resemble.rar?csf=1&web=1&e=ArWZL2)

Resultados VTR, Funcionalidad Entrenamiento:

![image](https://github.com/oasanchez2/SportApp_Web/assets/98714523/8412ed75-ceb5-44e2-b1b6-2f8ce1bb7359)

Comparación:

![image](https://github.com/oasanchez2/SportApp_Web/assets/98714523/eb96e75e-b211-499b-b0c1-d6770bea9775)

[Informe resultados](https://uniandes-my.sharepoint.com/:u:/r/personal/oa_sanchez2_uniandes_edu_co/Documents/Proyecto%20Final%202/Semana%206/Pruebas_VTR_web/report.html?csf=1&web=1&e=ft7Y56)

## Evidencias de avance semanal

- Burndown chart

![image](https://github.com/oasanchez2/SportApp_Web/assets/98714523/f6719455-9ae5-4d13-9c01-293c5c26ffae)


- Velocity chart

![image](https://github.com/oasanchez2/SportApp_Web/assets/98714523/5d2e8c00-6138-4e05-aa08-4f22421eb8ee)


- Value chart

![image](https://github.com/oasanchez2/SportApp_Web/assets/98714523/a254b029-5f9c-432a-9c26-5564c01a77fc)


- Tablero del Proyecto [Link](https://github.com/users/slozano95/projects/1/views/1)

- Video con evidencias
[Video](https://uniandes.voicethread.com/myvoice/thread/28230814)