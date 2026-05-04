# Guía de Instalación y Despliegue del MVP de Cumplimiento Normativo

## Prerrequisitos
- Docker y Docker Compose instalados
- API Key de DeepSeek (obténla en https://platform.deepseek.com/)
- Al menos 10GB de espacio libre en disco
- 8GB RAM recomendados

## Paso 1: Configurar la API Key de DeepSeek

Edita el archivo `.env` creado en `/workspace/autogpt_platform/backend/.env`:

```bash
nano /workspace/autogpt_platform/backend/.env
```

Reemplaza `tu-api-key-de-deepseek-aqui` con tu clave real de DeepSeek.

**Importante:** DeepSeek usa un endpoint compatible con la API de OpenAI, por eso configuramos:
- `LLM_PROVIDER=openai`
- `OPENAI_API_BASE_URL=https://api.deepseek.com/v1`
- `MODEL_NAME=deepseek-chat`

## Paso 2: Verificar prerrequisitos

```bash
# Verificar Docker
docker --version
docker-compose --version

# Verificar espacio en disco
df -h

# Verificar memoria disponible
free -h
```

## Paso 3: Construir e iniciar los contenedores

```bash
cd /workspace/autogpt_platform

# Construir las imágenes (primera vez puede tardar 5-10 minutos)
docker-compose up -d --build

# Verificar que todos los servicios estén corriendo
docker-compose ps

# Ver logs en tiempo real (opcional, presiona Ctrl+C para salir)
docker-compose logs -f
```

**Servicios que deberían estar activos:**
- `frontend` (puerto 3000)
- `backend` (puerto 8000)
- `db` (PostgreSQL, puerto 5432)
- `redis` (puerto 6379)

## Paso 4: Acceder a la interfaz web

Abre tu navegador y ve a:
```
http://localhost:3000
```

**Primer acceso:**
1. Crea una cuenta de administrador
2. Confirma tu email (si está habilitado) o usa el modo development
3. Explora el dashboard principal

## Paso 5: Verificar la conexión con DeepSeek

Desde la interfaz web:
1. Ve a **Settings** → **LLM Configuration**
2. Verifica que el modelo `deepseek-chat` esté seleccionado
3. Haz una prueba con un prompt simple: "¿Qué es cumplimiento normativo?"

O desde la terminal:
```bash
curl -X POST http://localhost:8000/api/llm/test \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer TU_TOKEN_DE_USUARIO" \
  -d '{"prompt": "Hola, ¿funciona DeepSeek?"}'
```

## Paso 6: Crear los agentes del MVP

### Agente 1: RegulatoryScanner
1. Ve a **Agents** → **Create New Agent**
2. Nombre: `RegulatoryScanner`
3. Descripción: "Escanea fuentes regulatorias diarias"
4. Prompt del sistema (copia desde `/workspace/mvp_compliance_research/agents/regulatory_scanner.md`)
5. Herramientas necesarias:
   - Web Search
   - RSS Reader
   - Data Classifier
6. Schedule: Daily at 6:00 AM
7. Guardar

### Agente 2: MarketAnalyst
1. Repite el proceso anterior
2. Nombre: `MarketAnalyst`
3. Prompt desde `/workspace/mvp_compliance_research/agents/market_analyst.md`
4. Herramientas: Data Analyzer, Trend Detector, Competitor Tracker
5. Schedule: Weekly on Monday at 8:00 AM

### Agente 3: ReportGenerator
1. Nombre: `ReportGenerator`
2. Prompt desde `/workspace/mvp_compliance_research/agents/report_generator.md`
3. Herramientas: Report Builder, Template Engine, PDF Generator
4. Trigger: On-demand o semanal

## Paso 7: Configurar fuentes de datos

Crea el archivo de configuración de fuentes:

```bash
mkdir -p /workspace/mvp_compliance_research/data
cp /workspace/mvp_compliance_research/config/sources_config.yaml.example /workspace/mvp_compliance_research/data/sources_config.yaml
```

Edita `/workspace/mvp_compliance_research/data/sources_config.yaml` para añadir las fuentes específicas de tu región.

## Paso 8: Probar el flujo completo

### Ejecutar escaneo manual:
```bash
curl -X POST http://localhost:8000/api/agents/RegulatoryScanner/scan \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer TU_TOKEN" \
  -d '{"scope": "regulaciones_bancarias_2024", "region": "España"}'
```

### Ver hallazgos:
```bash
curl http://localhost:8000/api/findings?limit=10 \
  -H "Authorization: Bearer TU_TOKEN"
```

### Generar informe:
```bash
curl -X POST http://localhost:8000/api/reports/generate \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer TU_TOKEN" \
  -d '{
    "type": "weekly_summary",
    "period": "2024-01-01_to_2024-01-07",
    "format": "pdf"
  }'
```

## Paso 9: Monitoreo y mantenimiento

### Ver logs específicos:
```bash
# Logs del backend
docker-compose logs backend

# Logs del frontend
docker-compose logs frontend

# Logs de la base de datos
docker-compose logs db
```

### Reiniciar servicios:
```bash
docker-compose restart

# O un servicio específico
docker-compose restart backend
```

### Detener todo:
```bash
docker-compose down

# Con eliminación de volúmenes (¡cuidado! borra datos)
docker-compose down -v
```

## Solución de problemas comunes

### Error: "Cannot connect to DeepSeek API"
- Verifica que tu API key sea correcta en `.env`
- Comprueba tu conexión a internet
- Verifica que no haya firewall bloqueando `api.deepseek.com`

### Error: "Port already in use"
```bash
# Ver qué usa el puerto 3000 o 8000
lsof -i :3000
lsof -i :8000

# Matar el proceso o cambiar puertos en .env
```

### Error: "Out of memory"
- Aumenta la memoria asignada a Docker Desktop (si usas Mac/Windows)
- Reduce el número de agentes concurrentes
- Cierra otras aplicaciones

### Los agentes no se ejecutan
1. Verifica que el LLM esté configurado correctamente
2. Revisa los logs: `docker-compose logs backend | grep -i error`
3. Asegúrate de que las herramientas estén habilitadas

## Siguientes pasos después del despliegue

1. **Personalizar fuentes**: Añade fuentes regulatorias específicas de tu región
2. **Configurar alertas**: Setea notificaciones email/Slack para hallazgos críticos
3. **Entrenar modelos**: Ajusta los prompts según feedback de usuarios
4. **Integrar con CRM**: Conecta con Salesforce, HubSpot, etc.
5. **Programar informes**: Configura envíos automáticos semanales/mensuales

## Soporte y documentación adicional

- Documentación de AutoGPT: `/workspace/docs/`
- Ejemplos de agentes: `/workspace/mvp_compliance_research/examples/`
- Plantillas de informes: `/workspace/mvp_compliance_research/templates/`

---

**Nota importante:** Esta configuración usa DeepSeek en lugar de OpenAI. Todos los agentes están optimizados para funcionar con el modelo `deepseek-chat`, que ofrece excelente relación calidad-precio para tareas de análisis de texto y generación de informes.
