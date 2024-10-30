
RI-01 | Información sobre votantes
-- | --
Objetivos asociados | OBJ–01: Gestión de usuarios
Requisitos asociados | RF–01: Alta de votante  RF–02: Modificación de datos del votante  RF–03: Baja de votante  RF–04: Consulta de votante  RF–05: Verificación de identidad
Descripción | El sistema deberá almacenar toda la información correspondiente a los votantes registrados en la plataforma descentralizada. En concreto:
Datos específicos | - Nombre completo del votante  - Identificación única del votante (ID)  - Dirección de correo electrónico  - Llave criptográfica pública del votante  - Fecha de registro en el sistema  - Estado del votante (activo, inactivo)  - Votaciones en las que ha participado  - Verificación de identidad (si se ha realizado)  - Historial de acciones relacionadas con el votante
Intervalo temporal | Desde el momento de la creación del votante hasta que se da de baja.
Estabilidad | Alta
Comentarios | Ninguno


RI-02 | Información sobre elecciones
-- | --
Objetivos asociados | OBJ–02: Gestión de elecciones
Requisitos asociados | RF–06: Creación de elecciones  RF–07: Modificación de elecciones  RF–08: Cancelación de elecciones  RF–09: Consulta de elecciones
Descripción | El sistema deberá almacenar toda la información relacionada con los procesos electorales, en particular:
Datos específicos | - Nombre de la elección  - Fecha de inicio y cierre de la votación  - Cargos a elegir o temas de votación  - Reglas de la votación (votación pública o privada, requisitos de participación)  - Candidatos o propuestas disponibles en la elección  - Estado actual de la elección (activa, cerrada, cancelada)  - Historial de cambios y actualizaciones en las reglas de la elección
Intervalo temporal | Toda la duración de la elección, desde su creación hasta su finalización o cancelación.
Estabilidad | Alta
Comentarios | Ninguno


RI-03 | Información sobre votos
-- | --
Objetivos asociados | OBJ–03: Gestión de votos
Requisitos asociados | RF–10: Registro de votos  RF–11: Consulta de votos  RF–12: Cifrado y anonimización de votos
Descripción | El sistema deberá almacenar la información relativa a los votos emitidos por los votantes, asegurando su anonimato y seguridad. En concreto:
Datos específicos | - Identificador único del voto (anónimo)  - Fecha y hora en que se emitió el voto  - Candidato o propuesta votada (cifrada)  - Verificación de que el voto fue contabilizado  - Confirmación de que el votante solo votó una vez
Intervalo temporal | Desde el momento en que el voto es emitido hasta que se haga un recuento final y los resultados sean oficiales.
Estabilidad | Alta
Comentarios | Ninguno

RI-04 | Información sobre resultados
-- | --
Objetivos asociados | OBJ–04: Gestión de resultados
Requisitos asociados | RF–13: Generación de resultados  RF–14: Consulta de resultados  RF–15: Auditoría de resultados
Descripción | El sistema deberá almacenar los resultados de cada elección y permitir su consulta de manera transparente y auditada. En concreto:
Datos específicos | - Resultados por candidato o propuesta  - Total de votos emitidos  - Votos válidos y votos nulos  - Fecha y hora de la publicación de resultados  - Historial de auditorías y revisiones
Intervalo temporal | Desde la finalización de la votación hasta la publicación y auditoría de los resultados.
Estabilidad | Alta
Comentarios | Ninguno
