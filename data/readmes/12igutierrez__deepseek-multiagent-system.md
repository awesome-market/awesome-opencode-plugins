# DeepSeek-MultiAgent-System

Sistema multiagente para desarrollo de software e inteligencia artificial, construido sobre [OpenCode](https://opencode.ai/). Incluye seis agentes especializados, cinco Skills y reglas de trabajo y permisos.

## Agentes

| Agente | Función |
|---|---|
| **Project Manager** | Coordina el trabajo y delega tareas. |
| **Researcher** | Investiga tecnologías y documentación. Solo lectura. |
| **Developer** | Implementa funcionalidades y corrige errores. |
| **Tester** | Diseña y ejecuta pruebas. |
| **Code Reviewer** | Revisa calidad, arquitectura y seguridad. Solo lectura. |
| **AI Engineer** | Desarrolla y evalúa soluciones de IA y Machine Learning. |

El Project Manager es el agente principal. Los demás trabajan como subagentes y no delegan entre sí.

## Skills incluidas

- `python-best-practices`: buenas prácticas de Python.
- `git-workflow`: flujo de trabajo con Git y GitHub.
- `testing`: diseño y ejecución de pruebas.
- `machine-learning`: metodología de proyectos de Machine Learning.
- `code-review`: criterios de revisión de código.

Las instrucciones generales para los agentes están en `AGENTS.md`. Las definiciones de agentes y Skills se encuentran en `.opencode/`.

## Requisitos

- [OpenCode](https://opencode.ai/) instalado.
- Git instalado.
- Acceso a un proveedor/modelo compatible configurado en OpenCode. Este proyecto está preparado inicialmente para `opencode/deepseek-v4.1-flash-free`; su disponibilidad y límites dependen del proveedor.

## Instalación y uso

1. Clona el repositorio:

   ```bash
   git clone https://github.com/12igutierrez/DeepSeek-MultiAgent-System.git
   cd DeepSeek-MultiAgent-System
   ```

2. Instala OpenCode siguiendo su [documentación oficial](https://opencode.ai/docs/).

3. Inicia sesión con el proveedor OpenCode si es necesario:

   ```bash
   opencode auth login --provider opencode
   ```

4. Comprueba que el modelo configurado está disponible:

   ```bash
   opencode models opencode
   ```

   Si utilizas otro proveedor o modelo, actualiza el campo `model` en los archivos de `.opencode/agents/`. 
   
5. Comprueba que OpenCode detecta los agentes e inicia el proyecto:

   ```bash
   opencode agent list
   opencode
   ```

6. Selecciona **Project Manager** y escribe tu petición. El coordinador decidirá qué agentes utilizar.

No es necesario instalar manualmente las Skills: OpenCode las detecta desde `.opencode/skills/`. 
Las dependencias locales que OpenCode genere se instalarán o regenerarán según sea necesario.

## Permisos y seguridad

La configuración de cada agente define sus permisos en el encabezado de su archivo `.md`. En esta configuración:

- Researcher y Code Reviewer pueden consultar, pero no editar ni ejecutar comandos de terminal.
- Developer, Tester y AI Engineer pueden editar y ejecutar tareas de desarrollo.
- Project Manager puede delegar tareas.
- Las reglas globales permiten el trabajo habitual y solicitan confirmación para determinadas operaciones sensibles.

Los patrones de permisos son una capa de control, no un aislamiento completo. Revisa las acciones de los agentes, utiliza Git y conserva copias de seguridad. Nunca incluyas API keys, tokens, contraseñas ni archivos `.env` en el repositorio.

## Personalización

- **Agentes:** modifica los archivos `.opencode/agents/*.md`.
- **Skills:** modifica o añade `SKILL.md` dentro de `.opencode/skills/`.
- **Instrucciones comunes:** edita `AGENTS.md`.
- **Modelo y permisos:** ajusta el encabezado de cada agente y la configuración de OpenCode.

Después de realizar cambios, comprueba la detección con `opencode agent list` y prueba el flujo desde Project Manager.

## Nota

El modelo gratuito puede tener límites de uso o dejar de estar disponible. Si no responde, comprueba el proveedor, la autenticación y el catálogo de modelos de OpenCode. Consulta la documentación oficial para conocer los requisitos y opciones actuales.
