# HSEQ - Folleto Interactivo ISO

Este proyecto contiene un folleto interactivo sobre las normas ISO 45001 e ISO 14001 para sistemas de gestión HSEQ (Health, Safety, Environment and Quality).

## 🎯 Contenido

El folleto incluye información detallada sobre:

- **ISO 45001:2018** - Sistema de Gestión de la Seguridad y Salud en el Trabajo
- **ISO 14001:2015** - Sistema de Gestión Ambiental
- **Comparación y Sinergia** - Integración de ambas normas

## 🚀 Cómo Usar

### Visualización Local

1. Clona este repositorio:
```bash
git clone https://github.com/sacapacho-cpu/HSEQ.git
cd HSEQ
```

2. Abre el archivo `index.html` en tu navegador web favorito:
   - **Método 1**: Doble clic en el archivo `index.html`
   - **Método 2**: Desde la terminal:
     ```bash
     # En Linux/Mac
     open index.html
     
     # En Windows
     start index.html
     ```
   - **Método 3**: Usa un servidor local:
     ```bash
     # Con Python 3
     python -m http.server 8000
     
     # Con Python 2
     python -m SimpleHTTPServer 8000
     
     # Con Node.js (si tienes http-server instalado)
     npx http-server
     ```
     Luego abre tu navegador en `http://localhost:8000`

### 📱 Características

- ✅ **Diseño Responsivo**: Se adapta a móviles, tablets y ordenadores
- ✅ **Interactivo**: Pestañas navegables y acordeones expandibles
- ✅ **Animaciones**: Transiciones suaves y efectos visuales
- ✅ **Autónomo**: No requiere conexión a internet ni dependencias externas
- ✅ **Accesible**: Interfaz intuitiva y fácil de navegar

## 🌐 Publicación en GitHub Pages

Para publicar el folleto y hacerlo accesible públicamente:

### Opción 1: Desde la Interfaz de GitHub

1. Ve a tu repositorio en GitHub
2. Haz clic en **Settings** (Configuración)
3. En el menú lateral, busca **Pages**
4. En **Source**, selecciona la rama `main` (o la rama donde esté tu código)
5. Selecciona la carpeta `/ (root)`
6. Haz clic en **Save**
7. GitHub generará una URL como: `https://sacapacho-cpu.github.io/HSEQ/`

### Opción 2: Desde la Terminal

```bash
# Asegúrate de que los cambios estén en la rama principal
git checkout main
git add .
git commit -m "Agregar folleto interactivo ISO"
git push origin main

# Luego configura GitHub Pages desde la interfaz web
```

### Acceso Público

Una vez configurado GitHub Pages, tu folleto estará disponible en:
```
https://sacapacho-cpu.github.io/HSEQ/
```

## 📋 Estructura del Proyecto

```
HSEQ/
├── index.html          # Folleto interactivo principal
└── README.md           # Este archivo
```

## 🔧 Personalización

Para personalizar el folleto:

1. Abre `index.html` en un editor de texto
2. Modifica el contenido HTML según tus necesidades
3. Ajusta los estilos CSS en la sección `<style>`
4. Personaliza las funciones JavaScript en la sección `<script>`

### Secciones Personalizables

- **Colores**: Busca los gradientes y códigos de color en el CSS
- **Contenido**: Edita el texto dentro de cada sección
- **Imágenes**: Agrega iconos emoji o reemplázalos con imágenes
- **Secciones**: Añade más pestañas duplicando la estructura de tabs

## 📄 Licencia

Este proyecto está disponible para uso libre. Puedes modificarlo y distribuirlo según tus necesidades.

## 🤝 Contribuciones

Si deseas mejorar el folleto:

1. Haz un fork del repositorio
2. Crea una rama para tu funcionalidad (`git checkout -b feature/nueva-funcionalidad`)
3. Realiza tus cambios y haz commit (`git commit -am 'Agregar nueva funcionalidad'`)
4. Sube los cambios (`git push origin feature/nueva-funcionalidad`)
5. Abre un Pull Request

## 📞 Soporte

Para preguntas o sugerencias, abre un issue en el repositorio.

---

**Versión**: 1.0.0  
**Última actualización**: Octubre 2025