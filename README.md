# PKMN — Gestor de Pokédex para TTRPG

Herramienta de línea de comandos para gestionar fichas de Pokémon en Google Sheets, orientada a campañas de TTRPG.
Esta app hace un scrapping de Wikidex para crear pokémon.

## Requisitos

```bash
pip install -r requirements.txt
```

## Configurar credenciales de Google

`credentials.json` contiene una plantilla vacía. Para conectarte a Google Sheets:

1. En [Google Cloud Console](https://console.cloud.google.com/), selecciona o crea un proyecto.
2. En **APIs y servicios → Biblioteca**, habilita **Google Sheets API** para ese proyecto.
3. En **IAM y administración → Cuentas de servicio**, crea una cuenta de servicio.
4. Abre esa cuenta, ve a **Claves → Añadir clave → Crear clave nueva**, elige **JSON** y descarga el archivo.
5. En la carpeta del proyecto, reemplaza el contenido de `credentials.json` por el contenido del JSON descargado. No cambies los nombres de las propiedades ni dejes el archivo descargado en otra ruta: el programa busca `credentials.json` junto a `pkmn.py`.
6. Comparte la hoja de cálculo con el valor de `client_email` del JSON y dale permiso de **Editor**.

El proyecto debe ser el mismo donde habilitaste Google Sheets API. Trata el JSON descargado como una contraseña: contiene una clave privada. El repositorio incluye `credentials.json` vacío como plantilla; **no hagas commit ni subas ese archivo después de rellenarlo con credenciales reales**. Si Git muestra que `credentials.json` tiene cambios tras rellenarlo, no los incluyas en el commit.

## Uso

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
| `credentials.json` | Plantilla vacía para las credenciales locales de Google |
