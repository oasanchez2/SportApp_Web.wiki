## GitFlow base


### Repositorios
---

|Nombre Repositorio backend   |Ubicación (url/directorio)   |
|---|---|
|Eventos | | 
|Repositorio backend  | |

  
### Ramas
---
  
|Nombre rama   |Propósito   |
|---|---|
|Master / Main   | Esta rama contiene el paquete de funcionalidades entregadas al cliente.   |
|Release   | Esta rama contiene el paquete de funcionalidades listas para ser entregadas al cliente, aquí­ se pueden realizar ajustes menores a la funcionalidad, pruebas o documentaciÃ³n de cÃ³digo.   |
|Desarrollo   | En esta rama se integran los cambios desarrollados en cada feature. |
|Features   | Cada rama feature contiene la implementación de una funcionalidad o historia de usuario. |

### Flujo
---
![flow](https://user-images.githubusercontent.com/111300300/218368705-8aacd85f-147f-40d6-a145-6bf056dfcb1b.jpg)

  
### Acuerdos
---
  
Indicar los acuerdos del equipo para uso de los repositorios y ramas. Incluir acciones como creación y clonación de repositorios, actualizaciones e integraciones (mezclas).

|Acción   |Quién   |Cuándo   |Dónde   |
|---|---|---|---|
|Clonar repositorios |desarrolladores | Al iniciar a trabajar como nuevo desarrollador en el proyecto  |maquina local|
|Crear rama feature |desarrolladores | Al iniciar a trabajar en una nueva funcionalidad se debe hacer pull y crear la nueva rama en base a los ultimos cambio  |repositorio local|
|Crear pull request |desarrolladores | Al terminar de trabajar en una nueva funcionalidad se debe crear el Pull Request para que al menos 1 compañero apruebe que los cambios sean mezclados a la rama develop |repositorio remoto|
|Crear pull request |desarrolladores | Al terminar de trabajar en una nueva funcionalidad se debe crear el Pull Request para que al menos 1 compañero apruebe que los cambios sean mezclados a la rama release |repositorio remoto|
|Crear pull request |desarrolladores | Al terminar de trabajar en una nueva funcionalidad se debe crear el Pull Request para que al menos 1 compañero apruebe que los cambios sean mezclados a la rama master|repositorio remoto|