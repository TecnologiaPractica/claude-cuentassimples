# CuentaSSimples para Claude

Plugin de Claude Code para consultar gastos de grupos sincronizados, registrar gastos y organizar pagos pendientes mediante el conector MCP público de CuentaSSimples.

## Probar localmente

Requiere Claude Code. Desde este directorio:

```sh
claude --plugin-dir .
```

Usá `/cuentassimples:cuentassimples` o pedile a Claude que te ayude con tus gastos. Consultá `/mcp` para ver el estado de la conexión y autorizarla.

## Instalar desde el marketplace

Este repositorio también contiene un marketplace. Una vez publicado en un repositorio Git accesible, agregalo con su URL o `OWNER/REPO` y luego instalá el plugin:

```sh
claude plugin marketplace add TecnologiaPractica/claude-cuentassimples
claude plugin install cuentassimples@cuentassimples-plugins
```

Para probarlo desde una copia local, reemplazá `TecnologiaPractica/claude-cuentassimples` por la ruta a este directorio. Reiniciá Claude Code después de instalarlo.

## Autorización y compatibilidad

El servidor solicita autorización mediante OAuth. Completá el inicio de sesión y el código temporal únicamente en la página de autorización; no compartas el código en el chat. La configuración no incluye credenciales.

**Claude Code:** la conexión todavía requiere verificar la compatibilidad de OAuth. Claude Code utiliza un callback local y el servidor acepta únicamente las URL de redirección registradas. Hasta que se habilite una redirección compatible y se pruebe el flujo completo, la instalación del plugin no garantiza que se pueda iniciar sesión. No es necesario modificar archivos del plugin con tokens o claves.

Los gastos existentes del grupo privado `Personal` y los ahorros permanecen locales y no se pueden consultar mediante MCP. Los gastos nuevos registrados en `Personal` quedan en cola para importarse cuando se sincronice una versión compatible de la app.

## Desarrollo

La estructura sigue la [documentación de plugins de Claude Code](https://code.claude.com/docs/en/plugins/manifest-reference). Para validar el manifiesto y el marketplace con una versión reciente de Claude Code:

```sh
claude plugin validate .
```

No agregues cuentas de prueba, tokens, claves, archivos de entorno ni detalles internos al repositorio.

## Licencia

Este plugin se distribuye bajo [GNU GPL 3.0](LICENSE), únicamente la versión 3.
