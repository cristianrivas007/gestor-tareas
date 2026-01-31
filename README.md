# 📝 Gestor de Tareas - Aplicación Demo

Una aplicación moderna de gestión de tareas construida con React, Vite y Tailwind CSS.

## 🚀 Características

✅ Agregar, completar y eliminar tareas  
✅ Filtrar por estado (todas, activas, completadas)  
✅ Categorías y prioridades personalizables  
✅ Estadísticas en tiempo real  
✅ Diseño responsive y moderno  
✅ Interfaz intuitiva y fácil de usar  

## 📋 Requisitos Previos

Antes de comenzar, asegúrate de tener instalado:

- [Node.js](https://nodejs.org/) (versión 16 o superior)
- npm (viene incluido con Node.js)

Para verificar si tienes Node.js instalado, abre tu terminal y ejecuta:

```bash
node --version
npm --version
```

## 🔧 Instalación

Sigue estos pasos para ejecutar el proyecto en tu computadora:

### 1. Descarga el proyecto
Descarga todos los archivos y guárdalos en una carpeta llamada `proyecto-task-app`

### 2. Abre la terminal en Visual Studio Code
- Abre la carpeta del proyecto en Visual Studio Code
- Ve a **Terminal** → **Nueva Terminal** (o presiona `Ctrl + Ñ`)

### 3. Instala las dependencias
En la terminal, ejecuta:

```bash
npm install
```

Este comando descargará todas las bibliotecas necesarias (puede tardar unos minutos).

### 4. Inicia el servidor de desarrollo
Una vez que termine la instalación, ejecuta:

```bash
npm run dev
```

### 5. ¡Listo! 🎉
La aplicación se abrirá automáticamente en tu navegador en:
```
http://localhost:3000
```

Si no se abre automáticamente, copia esa URL y pégala en tu navegador.

## 📁 Estructura del Proyecto

```
proyecto-task-app/
├── node_modules/          # Dependencias (se crea al hacer npm install)
├── public/                # Archivos públicos
├── src/                   # Código fuente
│   ├── App.jsx           # Componente principal
│   ├── main.jsx          # Punto de entrada
│   └── index.css         # Estilos globales
├── index.html            # HTML principal
├── package.json          # Configuración del proyecto
├── vite.config.js        # Configuración de Vite
├── tailwind.config.js    # Configuración de Tailwind
└── README.md             # Este archivo
```

## 🎨 Tecnologías Utilizadas

- **React** - Biblioteca de JavaScript para construir interfaces
- **Vite** - Herramienta de compilación rápida
- **Tailwind CSS** - Framework de CSS para diseño
- **Lucide React** - Iconos modernos

## 💡 Comandos Útiles

```bash
# Instalar dependencias
npm install

# Iniciar servidor de desarrollo
npm run dev

# Compilar para producción
npm run build

# Vista previa de la compilación
npm run preview
```

## 🐛 Solución de Problemas

### El comando `npm` no se reconoce
- Instala [Node.js](https://nodejs.org/) desde su sitio web oficial

### Error al instalar dependencias
- Elimina la carpeta `node_modules` y el archivo `package-lock.json`
- Ejecuta `npm install` nuevamente

### El puerto 3000 ya está en uso
- El servidor usará automáticamente otro puerto disponible
- O puedes cerrar la aplicación que esté usando el puerto 3000

## 📝 Cómo Usar la Aplicación

1. **Agregar tarea**: Escribe en el campo de texto y presiona "Agregar Tarea" o Enter
2. **Completar tarea**: Haz clic en el círculo junto a la tarea
3. **Eliminar tarea**: Haz clic en el icono de basura 🗑️
4. **Filtrar**: Usa los botones "Todas", "Activas", "Completadas"
5. **Categorías y Prioridades**: Selecciónalas antes de agregar una tarea

## 🤝 Créditos

Aplicación creada como demostración de capacidades de diseño con React.

## 📄 Licencia

Este proyecto es de código abierto y está disponible bajo la licencia MIT.

---

¿Tienes preguntas o problemas? ¡No dudes en contactarme! 😊
