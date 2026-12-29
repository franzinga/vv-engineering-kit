# Guía de Contribución (`vv-engineering-kit`)

¡Las contribuciones para mejorar playbooks, plantillas QA, ejemplos de JMeter o pipelines de Quality Gates son bienvenidas!

## Flujo de trabajo

1. **Abre un Issue** describiendo la mejora, plantilla nueva o corrección propuesta.
2. **Crea una rama semántica** desde `main`:
   - `feat/<tema>` para nuevas plantillas, ejemplos o guías.
   - `docs/<tema>` para mejoras de documentación.
   - `fix/<tema>` para enlaces rotos o correcciones técnicas.
3. **Aplica los principios del kit:**
   - Sin enlaces locales (`file:///`), sin secretos y sin métricas inventadas.
   - Todo plan `.jmx` debe ser ejecutable en modo CLI (Non-GUI), parametrizado con `${__P(...)}` y con aserciones explícitas.
4. **Abre un Pull Request** usando la plantilla del repositorio y verifica que el workflow `CI Quality Gate` termine en verde.
