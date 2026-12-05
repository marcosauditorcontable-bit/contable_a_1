# Micro app — Guía del Cliente

Las micro apps (o mini aplicaciones) son programas de software pequeños, ligeros y altamente especializados que se diseñan para cumplir una función específica y concreta, en lugar de intentar abarcar todo un ecosistema complejo como los ERPs tradicionales o los programas pesados.


Instructivo de instalación, activación y uso del programa.

---

## 1. Instalación

1. Recibirá el archivo **`contable_a_1.exe`**. Guárdelo en una carpeta de su equipo (por ejemplo `C:\SistemaContable` o el Escritorio).
2. **No requiere instalación**: es un ejecutable único. Puede crear un acceso directo en el Escritorio haciendo clic derecho sobre el archivo → **Enviar a → Escritorio (crear acceso directo)**.
3. Haga doble clic en `contable_a_1.exe` para iniciar el programa.

> **Nota**: El programa no necesita conexión a internet para funcionar. Solo la necesita si su licencia es por tiempo y debe renovarse.

---

## 2. Activación (solo la primera vez)

Al abrir el programa por primera vez aparecerá la **ventana de activación**:

 

1. El programa muestra un código llamado **HWID** (identificador de su equipo, 64 caracteres).
2. Haga clic en el botón **Copiar** para copiarlo al portapapeles.
3. **Envíe ese código** al proveedor del software (por WhatsApp, correo o el medio acordado).
4. El proveedor le devolverá una **clave de licencia** (un código largo que empieza con `gAAAAA...`).
5. Pegue esa clave en el campo de texto de la ventana de activación y presione **Activar**.
6. Si la clave es correcta, el programa se abrirá normalmente. **La activación se guarda en su equipo**: no tendrá que repetirla salvo que cambie de computadora.

> **Importante**: La licencia está ligada a ese equipo específico. Si cambia de computadora, el HWID será distinto y necesitará una licencia nueva.

---

## 3. Uso del programa

La pantalla principal tiene una barra superior y varias pestañas:

### Barra superior

 

- **Empresa**: muestra la empresa activa (nombre, RIF, moneda).
- **Cambiar empresa**: permite trabajar con varias empresas en el mismo programa.
- **Datos empresa**: edita la información fiscal de la empresa (RIF, dirección, teléfono, moneda).
- **Guardar**: guarda los cambios pendientes.

### Pestañas

 

- **Plan de Cuentas**: catálogo de cuentas contables. Puede importar cuentas desde un archivo `.txt` (el formato se explica en la nota al pie de la pestaña) o agregarlas manualmente.
- **Asientos Diarios**: registro de los asientos contables. Seleccione la fecha en el calendario, escriba la descripción, agregue las líneas (cuenta, debe, haber) y presione **Registrar asiento**. Los totales Debe y Haber deben coincidir. Puede usar **plantillas** para asientos frecuentes y **editar** asientos ya registrados.
- **Libro Mayor**: consulta el movimiento de cada cuenta con filtros por cuenta y rango de fechas (calendario).
- **Balance de Comprobación**: muestra los saldos de todas las cuentas a una fecha de corte, con totales Debe/Haber.

### Exportar reportes
En las secciones de asientos, mayor y balance hay botones **Exportar PDF** y **Exportar Excel**. Al exportar el Libro Diario, el programa le preguntará qué meses desea incluir (un mes, un rango de meses o todos).

---

## 4. Dónde se guardan los datos

Los datos de sus empresas (bases de datos y licencia) se guardan automáticamente en:

```
C:\Users\<su-usuario>\AppData\Roaming\SistemaContable\
```

> **Recomendación**: haga copias de seguridad periódicas de esa carpeta para no perder su información contable.

---

## 5. Solución de problemas

| Problema | Solución |
|---|---|
| "Licencia inválida" | Verifique que copió la clave completa sin espacios. Si persiste, contacte al proveedor. |
| "Esta licencia no corresponde a este equipo" | La licencia es para otro HWID. Solicite una nueva para este equipo. |
| "La licencia ha vencido" | Contacte al proveedor para renovarla. |
| El programa no abre | Verifique que el archivo `contable_a_1.exe` no esté dañado; vuelva a copiarlo. |
| Perdí mis datos | Restaure la carpeta `SistemaContable` desde su copia de seguridad. |

---

## 6. Soporte

Para activación, renovación de licencia o soporte técnico, contacte al proveedor del software.

