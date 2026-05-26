# Guía de Configuración

## Requisitos Previos

- Python 3.7 o superior
- Git
- Un navegador web moderno (para la versión web)

## Instalación

### Versión Python (CLI)

1. Clona el repositorio:
```bash
git clone https://github.com/cledersonbc/tic-tac-toe-minimax.git
cd tic-tac-toe-minimax
```

2. Instala las dependencias (si las hay):
```bash
pip install -r requirements.txt
```

3. Ejecuta la versión Python:
```bash
python py_version/minimax.py
```

### Versión Web

1. Abre `index.html` en tu navegador favorito
2. O sirve los archivos con un servidor HTTP:
```bash
python -m http.server 8000
```

Luego visita `http://localhost:8000` en tu navegador.

## Estructura del Proyecto

- `py_version/` - Implementación en Python
- `web_version/` - Implementación web (HTML/CSS/JS)
- `preview/` - Imágenes de demostración
- `LICENSE` - Licencia del proyecto
- `README.md` - Documentación del proyecto

## Solución de Problemas

Si encuentras problemas:
1. Verifica que tienes Python 3.7+ instalado
2. Comprueba que todas las dependencias están instaladas
3. Abre un Issue en GitHub

## Desarrollo

Para agregar nuevas características:
1. Lee [CONTRIBUTING.md](CONTRIBUTING.md)
2. Sigue los estándares de código del proyecto
3. Prueba tu código antes de hacer commit
