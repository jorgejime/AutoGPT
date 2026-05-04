# Guía de Implementación del MVP

## Visión General

Esta guía proporciona instrucciones paso a paso para implementar el MVP del Sistema de Investigación de Mercado de Cumplimiento Normativo utilizando AutoGPT.

---

## Prerrequisitos

### Requisitos Técnicos
- [ ] Docker Desktop instalado (v20.10+)
- [ ] Git instalado
- [ ] Node.js y npm (v16+)
- [ ] Python 3.8+
- [ ] VS Code o editor similar
- [ ] 8GB RAM mínimo recomendado
- [ ] 20GB espacio en disco disponible

### Cuentas y Accesos
- [ ] Clave API de OpenAI (o proveedor LLM alternativo)
- [ ] Cuenta de Google (para Google Custom Search API)
- [ ] Acceso a APIs de búsqueda (opcional: Bing, SerpAPI)
- [ ] Cuenta de email SMTP para alertas
- [ ] Slack/Teams webhook (opcional para notificaciones)

---

## Fase 1: Configuración del Entorno (Días 1-2)

### Paso 1.1: Clonar y Verificar AutoGPT

```bash
# Navegar al workspace
cd /workspace

# Verificar estructura de AutoGPT
ls -la autogpt_platform/
ls -la classic/

# Elegir versión (recomendado: Platform para MVP)
cd autogpt_platform
```

### Paso 1.2: Configurar AutoGPT Platform

```bash
# Copiar archivo de entorno
cp .env.example .env

# Editar configuración
nano .env
```

**Configuración mínima requerida en `.env`:**
```env
# LLM Configuration
LLM_PROVIDER=openai
OPENAI_API_KEY=sk-your-key-here
MODEL_NAME=gpt-4-turbo-preview

# Database
POSTGRES_USER=autogpt
POSTGRES_PASSWORD=secure_password
POSTGRES_DB=autogpt_platform

# Redis
REDIS_HOST=redis
REDIS_PORT=6379

# Application
APP_HOST=localhost
APP_PORT=8000
FRONTEND_PORT=3000
```

### Paso 1.3: Iniciar Servicios con Docker

```bash
# Construir e iniciar contenedores
docker-compose up -d --build

# Verificar estado de servicios
docker-compose ps

# Ver logs
docker-compose logs -f
```

**Servicios que deben estar activos:**
- ✅ backend (API server)
- ✅ frontend (UI)
- ✅ postgres (database)
- ✅ redis (cache)

### Paso 1.4: Verificar Instalación

```bash
# Acceder a interfaz web
# Abrir navegador: http://localhost:3000

# Verificar conectividad API
curl http://localhost:8000/api/health
```

---

## Fase 2: Configuración de Agentes (Días 3-5)

### Paso 2.1: Crear Agente RegulatoryScanner

**Opción A: Usando Interfaz Web**

1. Acceder a http://localhost:3000
2. Navegar a "Create New Agent"
3. Configurar parámetros:
   - **Name:** RegulatoryScanner
   - **Description:** Escaneo continuo de fuentes regulatorias
   - **Model:** gpt-4-turbo-preview
   - **Temperature:** 0.3 (para consistencia)

4. Configurar System Prompt (copiar desde `agents/regulatory_scanner.md`)

5. Añadir herramientas/bloques:
   - Web Search
   - RSS Feed Reader
   - Data Classifier
   - Report Writer

**Opción B: Usando API**

```python
import requests

# Crear agente vía API
response = requests.post(
    'http://localhost:8000/api/agents',
    json={
        'name': 'RegulatoryScanner',
        'description': 'Escaneo continuo de fuentes regulatorias',
        'model': 'gpt-4-turbo-preview',
        'system_prompt': open('agents/regulatory_scanner.md').read(),
        'tools': ['web_search', 'rss_reader', 'classifier']
    }
)
print(response.json())
```

### Paso 2.2: Configurar Fuentes de Datos

**Crear archivo de configuración:**
```yaml
# data/sources_config.yaml
sources:
  spain:
    - name: BOE
      url: https://www.boe.es/diario_boe/
      type: rss
      frequency: daily
      categories: ["economia", "trabajo", "justicia"]
    
    - name: CNMV
      url: https://www.cnmv.es/portal/consultas/noticias.aspx
      type: web_scrape
      frequency: daily
      
  europa:
    - name: EUR-Lex
      url: https://eur-lex.europa.eu/
      type: api
      frequency: weekly
      
    - name: ESMA
      url: https://www.esma.europa.eu/
      type: rss
      frequency: weekly
```

### Paso 2.3: Configurar Programación de Tareas

```python
# agents/scheduler_config.py
from datetime import time

SCHEDULE = {
    'RegulatoryScanner': {
        'daily_scan': {
            'time': '06:00',  # Ejecutar a las 6 AM
            'timezone': 'Europe/Madrid',
            'enabled': True
        },
        'weekly_report': {
            'day': 'monday',
            'time': '09:00',
            'timezone': 'Europe/Madrid',
            'enabled': True
        }
    }
}
```

---

## Fase 3: Desarrollo de Funcionalidades (Días 6-10)

### Paso 3.1: Implementar Búsqueda Web

**Configurar herramienta de búsqueda:**

```python
# tools/web_search_tool.py
from langchain.tools import Tool
from langchain_community.utilities import GoogleSearchAPIWrapper

search = GoogleSearchAPIWrapper(
    google_api_key="YOUR_API_KEY",
    google_cse_id="YOUR_CSE_ID"
)

web_search_tool = Tool(
    name="Web Search",
    func=search.run,
    description="Útil para buscar información actualizada sobre regulaciones y compliance"
)
```

### Paso 3.2: Implementar Lectura de RSS

```python
# tools/rss_reader_tool.py
import feedparser
from typing import List, Dict

def read_rss_feed(url: str, max_entries: int = 10) -> List[Dict]:
    """Lee entradas de un feed RSS"""
    feed = feedparser.parse(url)
    entries = []
    
    for entry in feed.entries[:max_entries]:
        entries.append({
            'title': entry.title,
            'link': entry.link,
            'published': entry.get('published', ''),
            'summary': entry.get('summary', '')
        })
    
    return entries

rss_tool = Tool(
    name="RSS Reader",
    func=lambda url: read_rss_feed(url),
    description="Lee feeds RSS de fuentes regulatorias"
)
```

### Paso 3.3: Implementar Clasificación

```python
# tools/classifier_tool.py
from enum import Enum

class ImpactLevel(Enum):
    CRITICAL = "Crítico"
    HIGH = "Alto"
    MEDIUM = "Medio"
    LOW = "Bajo"
    INFORMATIVE = "Informativo"

def classify_regulation(content: str) -> Dict:
    """Clasifica una regulación por impacto e industria"""
    # Implementar lógica de clasificación con LLM
    pass

classifier_tool = Tool(
    name="Regulation Classifier",
    func=classify_regulation,
    description="Clasifica regulaciones por impacto e industria"
)
```

### Paso 3.4: Generador de Informes

```python
# tools/report_generator.py
from jinja2 import Template
from datetime import datetime

def generate_weekly_report(findings: list) -> str:
    """Genera informe semanal en formato Markdown"""
    
    template_str = open('reports/template_informe_semanal.md').read()
    template = Template(template_str)
    
    report = template.render(
        period_start=findings[0]['date'],
        period_end=findings[-1]['date'],
        region="Europa Occidental",
        generated_date=datetime.now().strftime("%d/%m/%Y"),
        findings=findings
    )
    
    return report
```

---

## Fase 4: Integración y Pruebas (Días 11-14)

### Paso 4.1: Configurar Base de Datos

```sql
-- database/schema.sql
CREATE TABLE regulations (
    id SERIAL PRIMARY KEY,
    title VARCHAR(500) NOT NULL,
    source VARCHAR(200),
    publication_date DATE,
    effective_date DATE,
    industry_tags TEXT[],
    impact_level VARCHAR(20),
    summary TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_regulations_date ON regulations(publication_date);
CREATE INDEX idx_regulations_industry ON regulations USING GIN(industry_tags);
```

### Paso 4.2: Script de Prueba End-to-End

```python
# tests/test_mvp.py
import requests
import time

def test_full_workflow():
    """Prueba flujo completo del MVP"""
    
    # 1. Trigger escaneo manual
    response = requests.post(
        'http://localhost:8000/api/agents/RegulatoryScanner/scan',
        json={'scope': 'test'}
    )
    assert response.status_code == 200
    
    # 2. Esperar procesamiento
    time.sleep(30)
    
    # 3. Verificar hallazgos
    response = requests.get(
        'http://localhost:8000/api/findings?limit=10'
    )
    findings = response.json()
    assert len(findings) > 0
    
    # 4. Generar informe
    response = requests.post(
        'http://localhost:8000/api/reports/generate',
        json={'type': 'weekly'}
    )
    assert response.status_code == 200
    
    print("✅ Todas las pruebas pasaron")

if __name__ == '__main__':
    test_full_workflow()
```

### Paso 4.3: Configurar Alertas por Email

```python
# notifications/email_alerts.py
import smtplib
from email.mime.text import MIMEText
from email.mime.multipart import MIMEMultipart

def send_critical_alert(alert_data: dict):
    """Envía alerta crítica por email"""
    
    msg = MIMEMultipart()
    msg['From'] = 'alerts@compliance-research.com'
    msg['To'] = ', '.join(alert_data['recipients'])
    msg['Subject'] = f"🔴 ALERTA CRÍTICA: {alert_data['title']}"
    
    body = f"""
    <h2>Alerta Regulatoria Crítica</h2>
    <p><strong>Título:</strong> {alert_data['title']}</p>
    <p><strong>Fuente:</strong> {alert_data['source']}</p>
    <p><strong>Impacto:</strong> {alert_data['impact']}</p>
    <p><strong>Acción Requerida:</strong></p>
    <p>{alert_data['action_required']}</p>
    <p><a href="{alert_data['link']}">Ver detalles completos</a></p>
    """
    
    msg.attach(MIMEText(body, 'html'))
    
    server = smtplib.SMTP('smtp.gmail.com', 587)
    server.starttls()
    server.login('user@gmail.com', 'password')
    server.send_message(msg)
    server.quit()
```

---

## Fase 5: Despliegue y Monitoreo (Días 15-16)

### Paso 5.1: Preparar para Producción

```bash
# Actualizar configuración para producción
cp .env .env.production

# Configurar variables de producción
export APP_ENV=production
export LOG_LEVEL=INFO
export ENABLE_METRICS=true
```

### Paso 5.2: Configurar Monitoreo

```yaml
# monitoring/prometheus.yml
scrape_configs:
  - job_name: 'autogpt-backend'
    static_configs:
      - targets: ['backend:8000']
    
  - job_name: 'agent-metrics'
    static_configs:
      - targets: ['agents:9090']
```

### Paso 5.3: Dashboard de Métricas

**Métricas clave a monitorear:**
- Tiempo de respuesta de agentes
- Número de hallazgos por día
- Tasa de falsos positivos
- Uso de API (tokens/costo)
- Estado de fuentes de datos

---

## Checklist de Lanzamiento

### Técnico
- [ ] Todos los servicios Docker funcionando
- [ ] Agentes configurados y probados
- [ ] Fuentes de datos conectadas
- [ ] Base de datos inicializada
- [ ] Sistema de alertas configurado
- [ ] Backups automatizados
- [ ] Monitoreo activo

### Funcional
- [ ] Escaneo diario automático funcionando
- [ ] Informes semanales generándose
- [ ] Alertas críticas enviándose
- [ ] Dashboard accesible
- [ ] Datos históricos acumulándose

### Documentación
- [ ] README actualizado
- [ ] Manual de usuario creado
- [ ] Procedimientos de operación documentados
- [ ] Plan de contingencia definido

### Validación
- [ ] Pruebas end-to-end aprobadas
- [ ] Revisión de seguridad completada
- [ ] Feedback de usuarios piloto obtenido
- [ ] Métricas de éxito definidas

---

## Solución de Problemas Comunes

### Problema: Agentes no responden
```bash
# Verificar logs
docker-compose logs agent-service

# Reiniciar servicio
docker-compose restart agent-service

# Verificar conexión API
curl http://localhost:8000/api/health
```

### Problema: Fuentes de datos no actualizan
```bash
# Verificar conectividad
ping www.boe.es

# Probar RSS manualmente
python tools/test_rss.py

# Revisar logs de errores
tail -f logs/rss_reader.log
```

### Problema: Informes no se generan
```bash
# Verificar plantilla
ls -la reports/templates/

# Probar generación manual
python reports/generate_test.py

# Revisar permisos
chmod 755 reports/output/
```

---

## Recursos Adicionales

### Documentación Oficial
- [AutoGPT Platform Docs](https://docs.autogpt.io/)
- [LangChain Documentation](https://python.langchain.com/)
- [Docker Best Practices](https://docs.docker.com/develop/)

### Herramientas Recomendadas
- **Desarrollo:** VS Code + extensiones Python/Docker
- **Testing:** Postman para APIs, pytest para Python
- **Monitoreo:** Grafana + Prometheus
- **Logging:** ELK Stack o Loki

### Soporte
- GitHub Issues del proyecto
- Discord de AutoGPT
- Stack Overflow (tag: autogpt)

---

*Guía de Implementación v1.0 - MVP Compliance Research*  
*Última actualización: Enero 2024*
