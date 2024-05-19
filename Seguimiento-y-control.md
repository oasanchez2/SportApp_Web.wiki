## GitFlow base
  
### Ramas
---
  
|Nombre rama   |Propósito   |
|---|---|
| Main   | Esta rama contiene el paquete de funcionalidades entregadas al cliente.   |
|develop| En esta rama se integran los cambios desarrollados en cada feature. |
|Features   | Cada rama feature contiene la implementación de una funcionalidad o historia de usuario. |

### Flujo
---

<img width="765" alt="Dibujo2" src="https://github.com/oasanchez2/SportApp_Web/assets/98714523/c51e2d90-d538-480e-bb29-ca5ef0a62547">

  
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