# Registro de triage de hallazgos · CenfoPay

> Una fila por hallazgo revisado. La **huella** es la columna `huella` de
> `reportes/hallazgos-normalizados.csv` (la genera `tools/security_gate.py`).
> Decisión: **VP** verdadero positivo · **FP** falso positivo · **RA** riesgo aceptado (con excepción y vencimiento).

| # | Huella | Herramienta | Regla / CVE | Ubicación | Severidad | Decisión | Justificación (contexto, explotabilidad, evidencia) | Acción | Responsable | Fecha |
|---|--------|-------------|-------------|-----------|-----------|----------|------------------------------------------------------|--------|-------------|-------|
| 1 | Pendiente | Semgrep personalizado | security.semgrep.cenfopay-sql-injection | app/cenfopay/__init__.py:60 y 74 | ERROR | VP | Las consultas SQL reciben datos del usuario sin parametrizar, lo que puede permitir modificar las consultas. Las reglas generales no detectaron esta falla. | Utilizar consultas parametrizadas con ? y pasar los valores por separado. | Equipo CenfoPay | 2026-11-30 |
| 2 | Pendiente | Semgrep personalizado | security.semgrep.cenfopay-secreto-en-logs | app/cenfopay/__init__.py:52 | ERROR | VP | La aplicación registra la contraseña del usuario durante el inicio de sesión. Esto puede exponer información sensible a quienes tengan acceso a los registros. | Eliminar la contraseña de los mensajes de registro. | Equipo CenfoPay | 2026-11-30 |
| 3 | Pendiente | Semgrep general | python.lang.security.audit.md5-used-as-password.md5-used-as-password | app/cenfopay/__init__.py:54 | ERROR | VP | La aplicación utiliza MD5 para procesar contraseñas. Es un algoritmo demasiado rápido y no es adecuado para protegerlas frente a ataques de fuerza bruta. Las reglas personalizadas no reportaron esta falla. | Sustituir MD5 por un algoritmo adecuado para contraseñas, como scrypt o Argon2id. | Equipo CenfoPay | 2026-11-30 |
| 4 | Pendiente | Semgrep | useless-inner-function | app/cenfopay/__init__.py | Por verificar | FP | Las funciones internas de create_app() están registradas como rutas de Flask mediante decoradores. Aunque Semgrep las considera funciones sin uso, Flask sí las utiliza para atender solicitudes. | Registrar la falsa alarma como excepción en security/politica-umbrales.yml, con justificación y vencimiento. | Equipo CenfoPay | 2026-11-30 |
| 5 | Pendiente | Bandit | B108 | app/cenfopay/config.py | MEDIUM (por verificar) | FP | La ruta /tmp/cenfopay.db corresponde al entorno de laboratorio y no contiene información real. La alerta se considera contextual, siempre que se confirme que esa ruta no se utiliza de forma insegura en producción. | Documentar la justificación del # nosec B108 y limitar su uso al laboratorio. | Equipo CenfoPay | 2026-11-30 |
| 6 | Pendiente | Bandit | B324 | app/cenfopay/auth.py | HIGH (por verificar) | RA | Se mantiene temporalmente la lectura de hashes MD5 antiguos únicamente para permitir su migración al algoritmo scrypt. Aunque MD5 es inseguro, su uso está limitado a compatibilidad con contraseñas heredadas. | Documentar # nosec B324, verificar que no se generen nuevos hashes MD5 y establecer una fecha de eliminación. | Equipo CenfoPay | 2026-11-30 |
| 7 | Pendiente | Bandit | B105:hardcoded_password_string | app/cenfopay/config.py:10 | LOW | VP | La aplicación contiene una SECRET_KEY incrustada en el código fuente, exponiendo información sensible. Bandit confirmó el hallazgo. | Eliminar la clave del código e inyectarla mediante un mecanismo seguro durante la semana 4. | Equipo CenfoPay | 2026-11-30 |
| 8 | Pendiente | Bandit | B105:hardcoded_password_string | app/cenfopay/config.py:13 | LOW | VP | El token de integración está escrito directamente en el código, por lo que podría quedar expuesto a personas con acceso al repositorio. | Sustituir el token embebido por un secreto inyectado y rotarlo durante la semana 4. | Equipo CenfoPay | 2026-11-30 |

## Criterios de decisión usados
- **FP**: la regla dispara pero el flujo de datos no es explotable en este contexto (explica por qué).
- **RA**: es real, pero se acepta temporalmente: existe un control compensatorio y una fecha de vencimiento.
- Todo FP o RA se refleja en el código (`# nosemgrep: <regla>` / `# nosec <id>`) **o** en
  `security/politica-umbrales.yml > excepciones`, nunca solo en este documento.
