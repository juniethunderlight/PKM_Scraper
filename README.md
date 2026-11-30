# PKMN — Gestor de Pokédex para TTRP

Este proyecto recopila datos de Pokémon en Wikidex y los adapta a un sistema de rol de mesa propio para crear fichas jugables. ¡Y a lanzar dados!

Las fichas se generan en una plantilla de Google Sheets e incluyen información como las características del pokémon y cuatro ataques aleatorios.

## Requisitos

- Python 3 instalado y el comando `python` disponible en la terminal.
- Conexión a Internet para instalar dependencias automáticamente cuando sea necesario, consultar Wikidex y conectar con Google Sheets.
- Una hoja de cálculo de Google Sheets y un proyecto de Google Cloud. Los pasos de configuración están a continuación.

## Configuración

### Credenciales de Google

En la carpeta del proyecto, junto a `pkmn.py`, crea `credentials.json` con esta estructura. El archivo está ignorado por Git:

```json
{
  "type": "service_account",
  "project_id": "",
  "private_key_id": "",
  "private_key": "",
  "client_email": "",
  "client_id": "",
  "auth_uri": "",
  "token_uri": "",
  "auth_provider_x509_cert_url": "",
  "client_x509_cert_url": "",
  "universe_domain": ""
}
```

Para conectarte a Google Sheets:

1. En [Google Cloud Console](https://console.cloud.google.com/), selecciona o crea un proyecto.
2. En **APIs y servicios → Biblioteca**, habilita **Google Sheets API** para ese proyecto.
3. En **IAM y administración → Cuentas de servicio**, crea una cuenta de servicio.
4. Abre esa cuenta, ve a **Claves → Añadir clave → Crear clave nueva**, elige **JSON** y descarga el archivo.
5. Guarda el JSON descargado como `credentials.json` en la carpeta del proyecto, reemplazando la plantilla. No cambies los nombres de las propiedades.
6. Comparte la hoja de cálculo con el valor de `client_email` del JSON y dale permiso de **Editor**.

El proyecto de Google Cloud debe ser el mismo donde habilitaste Google Sheets API. Trata el JSON descargado como una contraseña: contiene una clave privada. No añadas `credentials.json` al repositorio ni lo subas con credenciales reales.

## Ejecución

### Interfaz con un clic

En Windows, haz doble clic en `PKMN.bat`. El lanzador crea `.venv` si hace falta y comprueba e instala automáticamente las dependencias de `requirements.txt`; después abre la interfaz en el navegador. Deja abierta la ventana de consola mientras uses la aplicación. Para cerrarla, pulsa `Ctrl+C` en esa ventana.

En macOS, ejecuta `bash PKMN.command` desde Terminal.

### Línea de comandos

Primero inicia la interfaz una vez para que prepare `.venv`. Después, activa ese entorno antes de ejecutar los comandos siguientes: en PowerShell usa `.\.venv\Scripts\Activate.ps1`, en CMD usa `.venv\Scripts\activate.bat` y en macOS/Linux usa `source .venv/bin/activate`.

```bash
python pkmn.py addmove   <nombre_movimiento>      # Agrega un movimiento a la hoja
python pkmn.py addpkm    <nombre_pokemon> [nivel] # Agrega un Pokémon nuevo
python pkmn.py updatepkm <nombre_pokemon> [nivel] # Actualiza la ficha de un Pokémon
python pkmn.py hidepkm   <nombre_pokemon>         # Oculta la pestaña del Pokémon
python pkmn.py showpkm   <nombre_pokemon>         # Muestra la pestaña del Pokémon
python pkmn.py orderby                            # Ordena la hoja por criterio
```

## Archivos

| Archivo | Descripción |
| --- | --- |
| `pkmn.py` | Script principal (CLI) |
| `scraper.py` | Obtiene datos de Pokémon desde la web |
| `gui.py` | Interfaz gráfica (alternativa al CLI) |
| `credentials.json` | Archivo local de credenciales de Google; ignorado por Git |
