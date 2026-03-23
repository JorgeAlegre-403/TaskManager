# 📋 TaskManager

Una aplicación moderna de **gestión de proyectos y tareas**, similar a Trello o Jira. Diseñada para simplificar el seguimiento de proyectos, permitiendo a los usuarios organizar y administrar tareas de manera intuitiva y eficiente.

## ✨ Características

- **Gestión de Proyectos**: Crea y organiza múltiples proyectos
- **Gestión de Tareas**: Añade, edita y elimina tareas dentro de proyectos
- **Sistema de Prioridades**: Asigna niveles de prioridad a tus tareas
- **Estados de Tareas**: Controla el flujo de trabajo con estados (Pendiente, En Progreso, Completada)
- **Seguimiento**: Visualiza el progreso de tus proyectos en tiempo real
- **Autenticación**: Sistema seguro de usuarios y autenticación

## 🚀 Tecnologías

- **Backend**: FastAPI (Python)
- **Frontend**: Flask con Jinja2
- **Base de Datos**: SQLite/SQLAlchemy
- **Autenticación**: JWT
- **Estilos**: CSS personalizado

## 📁 Estructura del Proyecto

```
taskmanager/
├── api/                    # Backend FastAPI
│   ├── main.py            # Punto de entrada de la API
│   ├── app/
│   │   ├── models.py      # Modelos de base de datos
│   │   ├── schemas.py     # Esquemas de validación
│   │   ├── database.py    # Configuración de BD
│   │   ├── security.py    # Lógica de autenticación
│   │   └── routers/       # Endpoints de la API
│   └── requirements.txt
│
└── web/                    # Frontend Flask
    ├── run.py             # Servidor de desarrollo
    ├── config.py          # Configuración
    ├── app/
    │   ├── routes/        # Rutas de la aplicación
    │   ├── templates/     # Plantillas HTML
    │   ├── static/        # Archivos CSS y JS
    │   ├── forms.py       # Formularios
    │   └── models.py      # Modelos locales
    └── requirements.txt
```

## 🔧 Instalación

1. Clona el repositorio
2. Instala las dependencias del backend y frontend:
   ```bash
   pip install -r requirements.txt
   ```
3. Configura la base de datos
4. Ejecuta la aplicación

## 📝 Notas

Proyecto desarrollado como parte del programa de formación dual.

