### ID HA001

### Descripción
Como deportista no profesional, cuando ocurra un problema de seguridad en el lugar donde estoy realizando la actividad física, dado que el sistema opera normalmente, quiero ser informado sobre el problema de seguridad para poder tomar la decisión de si abandonar la práctica del ejercicio o continuarlo. Se debe informar en menos de 5 segundos.

### Escenario de calidad
|ID: HA001| Atributo de calidad: Latencia| Versión: 1|
|-|-|-|

|Fuente|Estímulo|Artefacto|Ambiente|
|-|-|-|-|
|SportApp|Ocurrencia de un problema de seguridad en el lugar donde se esté realizando la actividad|Sistema|Operando con normalidad|

|Respuesta|Medida de la respuesta|
|-|-|
|La persona que se está ejercitando, recibe una notificación del problema de seguridad| Menor a 5 segundos |

<hr>

### ID HA002

### Descripción
Como deportista no profesional, cuando se detecte un cambio o un comportamiento que indique que estoy terminando antes de tiempo una actividad deportiva, dado que el sistema opera normalmente, quiero recibir un mensaje o notificación que me motive a continuar y finalizar la actividad. Se debe recibir en menos de 2 segundos.

### Escenario de calidad
|ID: HA002| Atributo de calidad: Latencia| Versión: 1|
|-|-|-|

|Fuente|Estímulo|Artefacto|Ambiente|
|-|-|-|-|
|SportApp|Se detecta un cambio o un comportamiento que indique que el usuario esta terminando antes de tiempo una actividad deportiva. |Sistema|Operando con normalidad|

|Respuesta|Medida de la respuesta|
|-|-|
|La persona que se está ejercitando, recibe una notificación o mensaje que lo motive a continuar.| Menor a 2 segundos |

<hr>

### ID HA003

### Descripción
Como deportista no profesional usuario del módulo de registro, cuando ingrese o actualice mis datos, dado que el sistema opera normalmente, quiero que el sistema registre, almacene y recomiende planes de entrenamiento. Se debe recibir los planes recomendados en menos de 3 segundos.

### Escenario de calidad
|ID: HA003| Atributo de calidad: Latencia, Integridad de datos| Versión: 1|
|-|-|-|

|Fuente|Estímulo|Artefacto|Ambiente|
|-|-|-|-|
|Usuario del módulo de registro|Ingreso o actualización de datos básicos. |Sistema|Operando con normalidad|

|Respuesta|Medida de la respuesta|
|-|-|
|El sistema registra, clasifica y recomienda planes.| En menos de 3 segundos. |

<hr>

### ID HA004

### Descripción
Como deportista no profesional usuario del módulo de registro, cuando quiera registrarme o actualizar mis datos, dado que el sistema esté operando en condicion de un evento masivo como una competencia o una salida deportiva, quiero que el sistema registre y almacene mis datos de forma adecuada. El tiempo de respuesta debe ser de menos de 3 segundos.

### Escenario de calidad
|ID: HA004| Atributo de calidad: Disponibilidad| Versión: 1|
|-|-|-|

|Fuente|Estímulo|Artefacto|Ambiente|
|-|-|-|-|
|Usuarios del modulo de registro.|Registro masivo de usuarios durante eventos como competencias o salidas deportivas.|Sistema|Operando durante un evento masivo.|

|Respuesta|Medida de la respuesta|
|-|-|
|El sistema responde eficientemente con hasta 1000 registros simultaneos durante eventos masivos.| Garantizar el tiempo de respuesta de 3 segundos por registro de usuario. |

<hr>

### ID HA005

### Descripción
Como deportista no profesional, cuando desee registrar la información básica desde el portal web, dado que el sistema opera normalmente, quiero que la información se almacene sin contratiempos. El registro de la información debe estar disponible el 99.9% de las veces.

### Escenario de calidad
|ID: | Atributo de calidad: Disponibilidad| Versión: 1|
|-|-|-|

|Fuente|Estímulo|Artefacto|Ambiente|
|-|-|-|-|
|Deportista no profesional|Realizar el registro de la información básica desde el portal web|Sistema|Operando con normalidad|

|Respuesta|Medida de la respuesta|
|-|-|
|La información básica del usuario es almacenada correctamente en el sistema| Registro disponible el 99.9 % durante el año |

<hr>

### ID HA006

### Descripción
Como usuario, cuando desee participar en una competencia deportiva, dado que el sistema opera con un alto flujo de operaciones, quiero utilizar las diferentes funciones de la aplicación en la competencia. Los servicios de la aplicación no poseen tiempos de inactividad.

### Escenario de calidad
|ID: | Atributo de calidad: Disponibilidad| Versión: 1|
|-|-|-|

|Fuente|Estímulo|Artefacto|Ambiente|
|-|-|-|-|
|Competencia masiva de personas|Inicio de una competencia deportiva|Sistema|Alto flujo de operaciones|

|Respuesta|Medida de la respuesta|
|-|-|
|El sistema responde ante las operaciones realizadas por los usuarios registrados en la competencia| Sin tiempo de inactividad durante la competencia |

<hr>

### ID HA007

### Descripción
Como usuario del software de recomendaciones, cuando sugiera eventos fuera de casa, dado que el sistema opera normalmente, quiero que la información de servicios de acompañamiento y alimentación estén disponibles. Las recomendaciones están disponibles durante el 99.999% de las veces que se sugieran eventos fuera de casa.

### Escenario de calidad
|ID: | Atributo de calidad: Disponibilidad| Versión: 1|
|-|-|-|

|Fuente|Estímulo|Artefacto|Ambiente|
|-|-|-|-|
|Software de recomendaciones|Sugerir eventos fuera de casa a los usuarios|Sistema|Operando con normalidad|

|Respuesta|Medida de la respuesta|
|-|-|
|Información disponible para la consulta de servicios de acompañamiento y alimentación| Recomendaciones disponibles el 99.999% durante el año |

<hr>

### ID HA008

### Descripción
Como usuario deportista, cuando de inicio con una práctica deportiva, dado que el sistema opera normalmente, quiero ser monitoreado y recibir una alerta en caso de que se detecte una situación médica de riesgo durante la práctica. El monitoreo durante la práctica deportiva debe estar disponible el 99.999% durante la práctica deportiva.

### Escenario de calidad
|ID: | Atributo de calidad: Disponibilidad| Versión: 1|
|-|-|-|

|Fuente|Estímulo|Artefacto|Ambiente|
|-|-|-|-|
|Usuario deportista|Dar inicio de una práctica deportiva|Sistema|Operando con normalidad|

|Respuesta|Medida de la respuesta|
|-|-|
|El usuario recibe una alerta en caso de que se detecte una situación médica de riesgo| Monitoreo disponible el 99.999% durante la práctica deportiva |

<hr>

### ID HA009

### Descripción
Como usuario, cuando actualice mi información dado que el sistema opera normalmente quiero que esta sea ademas guardada en _strava_ para mantener mi progreso en ambas aplicaciones. La información debe estar completa y se debe garantizar la confidencialidad de esta.

### Escenario de calidad
|ID: | Atributo de calidad: Seguridad| Versión: 1|
|-|-|-|

|Fuente|Estímulo|Artefacto|Ambiente|
|-|-|-|-|
|Usuario deportista|Actualizar información|Sistema|Operando con normalidad|

|Respuesta|Medida de la respuesta|
|-|-|
|Respuesta positiva de _strava_ | Integridad y confidencialidad de los datos |

<hr>

### ID HA010

### Descripción
Como usuario, cuando me registro en sportApp dado que el sistema opera normalmente no quiero que mi identidad NO sea suplantada para evitar robo de información y asuntos legales. La información protegida contra modificaciones no autorizadas (integridad) o consulta de datos personales y médicos (confidencialidad).

### Escenario de calidad
|ID: | Atributo de calidad: Seguridad| Versión: 1|
|-|-|-|

|Fuente|Estímulo|Artefacto|Ambiente|
|-|-|-|-|
|Usuario deportista|Solicitudes a los servicios|Sistema|Operando con normalidad|

|Respuesta|Medida de la respuesta|
|-|-|
|Respuestas positivas a cada consulta después de validar credenciales | Integridad y confidencialidad de los datos |

<hr>

### ID HA011

### Descripción
Como usuario, cuando ingrese a una sesión virtual con un entrenador dado que el sistema opera normalmente quiero tener una estabilidad de conexión para tener mayor detalle sobre mi entrenamiento de parte de mi entrenador. El sistema debe estar disponible el 99.9999.

### Escenario de calidad
|ID: | Atributo de calidad: Disponibilidad| Versión: 1|
|-|-|-|

|Fuente|Estímulo|Artefacto|Ambiente|
|-|-|-|-|
|Usuario deportista|Ingreso a sesión virtual|Sistema|Operando con normalidad|

|Respuesta|Medida de la respuesta|
|-|-|
|conexión estable | La sesión disponible el 99.999% durante la sesión |