# Manual de practica MySQL: archivos, copias y restauracion (BD instituto)

## Objetivo
Recoger los pasos realizados y las cuestiones del ejercicio, explicando opciones
disponibles y justificando cada decision. El manual incluye puntos donde insertar
capturas/imagenes del proceso.

> Nota: las rutas y nombres de servicio pueden variar segun la instalacion. En
> cada paso se indica como verificar el valor real en tu servidor.

## Entorno de trabajo (rellenar)
- SO: Windows 10/11 (o Linux si aplica)
- MySQL Server: 8.x
- Usuario: root u otro con privilegios
- Servicio MySQL: `MySQL80` (comprobar con `services.msc`)
- Base de datos: `instituto`

## Convenciones usadas
- Terminal Windows (CMD) para comandos del sistema.
- Cliente MySQL para sentencias SQL.
- Carpeta de imagenes sugerida: `imagenes/` (incluir capturas).

---

## 1) Ubicar los archivos fisicos de las tablas (InnoDB)

### Pasos
1. Consultar la ruta real del directorio de datos:
   ```sql
   SHOW VARIABLES LIKE 'datadir';
   ```
   Alternativa equivalente:
   ```sql
   SELECT @@datadir;
   ```
2. Abrir el explorador de archivos y navegar a `datadir`.
3. Entrar en la carpeta de la base `instituto`.  
   Se observan archivos como: `alumnos.frm`, `alumnos.ibd`, `cursos.ibd`, etc.

### Justificacion y opciones
- **Opcion A (recomendada):** `SHOW VARIABLES LIKE 'datadir'` porque devuelve
  el valor efectivo en tiempo de ejecucion. Es la forma mas fiable.
- **Opcion B:** revisar el fichero de configuracion (`my.ini`/`my.cnf`).  
  Justificacion: util para auditar configuracion, pero puede no reflejar cambios
  en caliente o valores sobrescritos por el servicio.
- **Nota InnoDB:** los archivos `.ibd` aparecen cuando
  `innodb_file_per_table=ON` (default en MySQL 8). Se puede comprobar con:
  ```sql
  SHOW VARIABLES LIKE 'innodb_file_per_table';
  ```

### Capturas sugeridas
- Captura 1: salida de `SHOW VARIABLES LIKE 'datadir';`
- Captura 2: carpeta `instituto` con `alumnos.frm`, `alumnos.ibd`, `cursos.ibd`

---

## 2) Crear tabla MyISAM y localizar sus archivos

### Sentencia SQL
```sql
USE instituto;

CREATE TABLE registro_accesos (
  id_registro INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  usuario VARCHAR(50) NOT NULL,
  tipo_usuario ENUM('alumno', 'profesor', 'administrativo') NOT NULL,
  fecha_hora DATETIME DEFAULT CURRENT_TIMESTAMP
) ENGINE=MyISAM;
```

### Verificar motor de la tabla
```sql
SHOW TABLE STATUS WHERE Name = 'registro_accesos';
```
o
```sql
SHOW CREATE TABLE registro_accesos;
```

### Localizar archivos fisicos
1. Confirmar `datadir` con `SHOW VARIABLES LIKE 'datadir';`
2. Ir a `datadir\instituto\` y verificar:
   - `registro_accesos.frm` (definicion)
   - `registro_accesos.MYD` (datos)
   - `registro_accesos.MYI` (indices)

### Justificacion y opciones
- **MyISAM** se usa aqui por requerimiento. A diferencia de **InnoDB**, guarda
  datos e indices en archivos separados `.MYD` y `.MYI`.
- Verificar con `SHOW TABLE STATUS` permite comprobar el motor usado.

### Capturas sugeridas
- Captura 3: `SHOW CREATE TABLE registro_accesos;`
- Captura 4: carpeta con `.MYD` y `.MYI`

---

## 3) Copia de seguridad fisica en frio (BD instituto)

> Copia en frio = detener MySQL para garantizar consistencia de archivos.

### Pasos
**a) Detener MySQL**
```cmd
net stop MySQL80
```
> Si el servicio tiene otro nombre, comprobarlo en `services.msc`.

**b) Localizar `datadir`**
```sql
SHOW VARIABLES LIKE 'datadir';
```

**c) Copiar la base de datos `instituto`**
Ejemplo de copia fisica:
```cmd
mkdir C:\backups\instituto_fisica
```
```cmd
xcopy "C:\ProgramData\MySQL\MySQL Server 8.0\Data\instituto" "C:\backups\instituto_fisica\instituto" /E /I /H
```
> **Nota:** `copy` no copia directorios. Se usa `xcopy` (o `robocopy`) para
> incluir subcarpetas y archivos ocultos. Se justifica por integridad.

**d) Restaurar la base**
1. Detener MySQL (si no lo esta):
   ```cmd
   net stop MySQL80
   ```
2. Renombrar o eliminar la carpeta original:
   ```cmd
   rmdir /S /Q "C:\ProgramData\MySQL\MySQL Server 8.0\Data\instituto"
   ```
3. Copiar desde el backup:
   ```cmd
   xcopy "C:\backups\instituto_fisica\instituto" "C:\ProgramData\MySQL\MySQL Server 8.0\Data\instituto" /E /I /H
   ```
4. Iniciar MySQL:
   ```cmd
   net start MySQL80
   ```

**e) Comprobacion**
```sql
USE instituto;
SHOW TABLES;
SELECT * FROM alumnos LIMIT 5;
SELECT COUNT(*) FROM matricula;
```

### Justificacion y opciones
- **Opcion A (requerida):** copia fisica en frio garantiza coherencia al copiar
  archivos `.ibd/.frm/.MYD/.MYI` sin transacciones en curso.
- **Opcion B (alternativa):** copia en caliente usando herramientas como
  `mysqlbackup` o `xtrabackup`. No aplica aqui por requerimiento del ejercicio.

### Capturas sugeridas
- Captura 5: `net stop MySQL80`
- Captura 6: carpeta de backup creada
- Captura 7: comprobaciones SQL tras restaurar

---

## 4) Exportar datos de `alumnos` con SELECT ... INTO OUTFILE

### Pasos
1. Consultar el directorio permitido por `secure_file_priv`:
   ```sql
   SHOW VARIABLES LIKE 'secure_file_priv';
   ```
2. Exportar a CSV dentro de esa ruta:
   ```sql
   SELECT *
   INTO OUTFILE 'C:/ProgramData/MySQL/MySQL Server 8.0/Uploads/alumnos.csv'
   FIELDS TERMINATED BY ','
   ENCLOSED BY '"'
   LINES TERMINATED BY '\r\n'
   FROM alumnos;
   ```
3. Abrir el archivo con Excel o LibreOffice Calc:
   - Seleccionar **CSV**.
   - Separador: **coma**.
   - Texto entrecomillado: **"**.
   - Codificacion: **UTF-8** (si aplica).

### Justificacion y opciones
- `secure_file_priv` limita la carpeta de escritura por seguridad. Se debe usar
  esa ruta para evitar error `The MySQL server is running with the --secure-file-priv option`.
- Se especifica `ENCLOSED BY` para preservar comas dentro de campos de texto.
- **Alternativa:** `mysqldump --tab` o export desde Workbench, pero aqui se pide
  `SELECT ... INTO OUTFILE`.

### Capturas sugeridas
- Captura 8: `SHOW VARIABLES LIKE 'secure_file_priv';`
- Captura 9: archivo `alumnos.csv` generado
- Captura 10: asistente de importacion CSV en Excel/Calc

---

## 5) Copias con mysqldump (tabla alumnos y BD instituto)

> Formato general:
> ```cmd
> mysqldump -u root -p [opciones] instituto [tabla] > ruta\archivo.sql
> ```

### a) Tabla alumnos con estructura y datos
```cmd
mysqldump -u root -p instituto alumnos > C:\backups\alumnos_full.sql
```

### b) Tabla alumnos sin comentarios (--compact)
```cmd
mysqldump -u root -p --compact instituto alumnos > C:\backups\alumnos_compact.sql
```

### c) Tabla alumnos solo estructura (--no-data)
```cmd
mysqldump -u root -p --no-data instituto alumnos > C:\backups\alumnos_schema.sql
```

### d) Tabla alumnos en formato XML (--xml)
```cmd
mysqldump -u root -p --xml instituto alumnos > C:\backups\alumnos.xml
```

### e) Exportar base completa instituto
```cmd
mysqldump -u root -p --databases instituto > C:\backups\instituto.sql
```

### f) Exportar todas las bases del servidor
```cmd
mysqldump -u root -p --all-databases > C:\backups\all_databases.sql
```

### Justificacion y opciones
- `--compact` elimina comentarios y metadatos para reducir tamano.
- `--no-data` sirve para migrar solo esquema (ideal para entornos vacios).
- `--xml` facilita integracion con otras herramientas.
- `--databases` incluye `CREATE DATABASE` y `USE`, util para restauracion directa.
- `--all-databases` es copia completa del servidor.
- **Opciones extra (segun necesidad):** `--single-transaction` (InnoDB),
  `--routines`, `--triggers`, `--events`.

### Capturas sugeridas
- Captura 11: comandos mysqldump ejecutados
- Captura 12: archivos generados en carpeta de backups

---

## 6) Copias con MySQL Workbench (Data Export)

### Pasos
1. Abrir MySQL Workbench e iniciar sesion en el servidor.
2. Menu **Server → Data Export**.
3. Seleccionar la base `instituto`.
4. Marcar **Dump Structure and Data** para todas las tablas.
5. Elegir **Export to Self-Contained File**.
6. Guardar como: `C:\backups\instituto_workbench.sql`.
7. Ejecutar **Start Export**.

### Justificacion y opciones
- **Self-Contained File** genera un unico `.sql` facil de transportar.
- Alternativa: **Dump Project Folder** (varios archivos), util si se desea versionar
  por tabla, pero menos simple para un backup rapido.

### Capturas sugeridas
- Captura 13: pantalla Data Export con `instituto` seleccionada
- Captura 14: confirmacion de export completado

---

## 7) Restaurar copias con MySQL Workbench (Data Import)

### Pasos
1. Menu **Server → Data Import**.
2. Seleccionar **Import from Self-Contained File**.
3. Elegir el archivo `instituto_workbench.sql`.
4. Seleccionar la base destino (o dejar crearla).
5. Ejecutar **Start Import**.

### Comprobaciones tras restaurar
```sql
SHOW DATABASES;

USE instituto;
SHOW TABLES;

SELECT COUNT(*) FROM alumnos;
SELECT COUNT(*) FROM matricula;

SHOW FULL TABLES WHERE Table_Type='VIEW';
```

### Justificacion y opciones
- Verificar bases, tablas y conteos confirma que el proceso fue correcto.
- Comprobar vistas asegura que la estructura logica se restauro completa.

### Capturas sugeridas
- Captura 15: pantalla Data Import con el archivo seleccionado
- Captura 16: resultado de `SHOW TABLES` y conteos

---

## Resumen final
- Se localizaron los archivos fisicos con `datadir` y se valido el motor de tablas.
- Se creo una tabla MyISAM y se verificaron sus archivos `.MYD/.MYI`.
- Se realizo copia fisica en frio y restauracion validada con consultas.
- Se exporto `alumnos` a CSV con `SELECT ... INTO OUTFILE`.
- Se generaron copias con `mysqldump` en distintos formatos.
- Se exporto e importo con MySQL Workbench y se verifico la restauracion.

## Checklist de evidencias (marcar con capturas reales)
- [ ] Salida de `SHOW VARIABLES LIKE 'datadir'`
- [ ] Archivos `alumnos.frm`/`alumnos.ibd` en `datadir\instituto`
- [ ] Tabla MyISAM creada y archivos `.MYD/.MYI`
- [ ] Detencion/arranque del servicio MySQL
- [ ] Copia fisica y restauracion completada
- [ ] CSV generado y abierto en Excel/Calc
- [ ] Archivos `mysqldump` generados
- [ ] Export/Import Workbench completado
