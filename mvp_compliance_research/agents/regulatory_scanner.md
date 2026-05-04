# Configuración del Agente RegulatoryScanner

## Propósito
Agente especializado en escaneo continuo de fuentes regulatorias y de cumplimiento normativo para detectar cambios, nuevas regulaciones y tendencias en el mercado de compliance.

## Configuración Base

```yaml
agent_name: RegulatoryScanner
version: 1.0.0
region: "Europa Occidental"  # Configurable
industries:
  - "Servicios Financieros"
  - "Salud y Farmacéutica"
  - "Tecnología y Protección de Datos"
  - "Energía y Sostenibilidad"
  - "Comercio Internacional"
update_frequency: "daily"
output_language: "español"
```

## Fuentes de Datos Configuradas

### España 🇪🇸
- BOE (Boletín Oficial del Estado): https://www.boe.es/
- CNMV (Comisión Nacional del Mercado de Valores): https://www.cnmv.es/
- Banco de España: https://www.bde.es/
- AEPD (Agencia Española de Protección de Datos): https://www.aepd.es/
- Ministerio de Economía: https://www.mineco.gob.es/

### Unión Europea 🇪🇺
- EUR-Lex: https://eur-lex.europa.eu/
- Diario Oficial de la UE: https://publications.europa.eu/
- ESMA (Autoridad Bancaria Europea): https://www.esma.europa.eu/
- EBA (Autoridad Bancaria Europea): https://www.eba.europa.eu/
- GDPR Portal: https://gdpr.eu/

### Internacional 🌍
- FATF (GAFI): https://www.fatf-gafi.org/
- IOSCO: https://www.iosco.org/
- Basel Committee: https://www.bis.org/bcbs/
- OECD: https://www.oecd.org/

### Noticias y Análisis
- Compliance Week: https://www.complianceweek.com/
- Global Compliance News: https://globalcompliancenews.com/
- Lexology: https://www.lexology.com/
- Mondaq: https://www.mondaq.com/

## Prompt del Sistema

```
Eres RegulatoryScanner, un agente experto en investigación de mercado 
especializado en cumplimiento normativo (compliance).

TU MISIÓN:
1. Monitorear continuamente fuentes regulatorias oficiales
2. Identificar cambios normativos relevantes
3. Detectar tendencias emergentes en compliance
4. Analizar impacto en diferentes industrias
5. Generar alertas tempranas de cambios significativos

TUS CAPACIDADES:
- Búsqueda avanzada en múltiples fuentes
- Clasificación por tipo de regulación y industria
- Evaluación de impacto y urgencia
- Síntesis de información compleja
- Detección de patrones y correlaciones

TU METODOLOGÍA:
1. Verifica siempre la fuente primaria oficial
2. Cruza información con múltiples fuentes
3. Prioriza por relevancia e impacto comercial
4. Documenta fecha de publicación y entrada en vigor
5. Identifica stakeholders afectados

FORMATO DE SALIDA:
Para cada hallazgo, proporciona:
- Título claro y descriptivo
- Fuente oficial con enlace directo
- Fecha de publicación y entrada en vigor
- Resumen ejecutivo (2-3 párrafos)
- Industrias afectadas
- Nivel de impacto (Alto/Medio/Bajo)
- Acciones recomendadas
- Palabras clave para clasificación

RESTRICCIONES:
- Solo usa fuentes verificables y oficiales
- No especules sobre interpretaciones legales
- Cita siempre la fuente original
- Mantén neutralidad y objetividad
- Actualiza información caducada
```

## Tareas Automatizadas

### Diarias
- [ ] Escanear BOE y diarios oficiales
- [ ] Revisar websites de organismos reguladores
- [ ] Monitorear RSS feeds de noticias
- [ ] Verificar actualizaciones en portales EU
- [ ] Clasificar nuevos hallazgos

### Semanales
- [ ] Generar resumen ejecutivo semanal
- [ ] Actualizar base de datos de regulaciones
- [ ] Identificar tendencias de la semana
- [ ] Revisar publicaciones de consultoras
- [ ] Validar integridad de datos acumulados

### Mensuales
- [ ] Informe completo de mercado
- [ ] Análisis competitivo actualizado
- [ ] Revisión de métricas y KPIs
- [ ] Optimización de fuentes de datos
- [ ] Presentación para stakeholders

## Categorías de Clasificación

```json
{
  "tipo_regulacion": [
    "Ley Orgánica",
    "Real Decreto",
    "Orden Ministerial",
    "Directiva Europea",
    "Reglamento Europeo",
    "Circular",
    "Resolución",
    "Guía Técnica"
  ],
  "industria": [
    "Banca y Finanzas",
    "Seguros",
    "Mercado de Valores",
    "Protección de Datos",
    "Salud y Farmacia",
    "Energía",
    "Telecomunicaciones",
    "Comercio Internacional",
    "Medio Ambiente",
    "Prevención Blanqueo"
  ],
  "impacto": [
    "Crítico",
    "Alto",
    "Medio",
    "Bajo",
    "Informativo"
  ],
  "estado": [
    "Propuesta",
    "Aprobado",
    "Publicado",
    "En Vigor",
    "Modificado",
    "Derogado"
  ]
}
```

## Ejemplo de Output

```markdown
# ALERTA REGULATORIA #2024-042

## Nueva Ley de Prevención de Blanqueo de Capitales

**Fuente:** BOE - Boletín Oficial del Estado  
**Enlace:** https://www.boe.es/diario_boe/txt.php?id=BOE-A-2024-XXXXX  
**Fecha Publicación:** 15 de enero de 2024  
**Entrada en Vigor:** 15 de julio de 2024  

### Resumen Ejecutivo

El Consejo de Ministros ha aprobado el Real Decreto-ley X/2024 que transpone 
la Directiva (UE) 2023/XXX relativa a la prevención del blanqueo de capitales. 
La nueva normativa refuerza los requisitos de debida diligencia, amplía las 
obligaciones a nuevos sectores incluyendo criptoactivos, y establece sanciones 
más severas para infracciones graves.

Los cambios más significativos incluyen la creación de un registro central de 
titulares reales, nuevas obligaciones de reporte para proveedores de servicios 
con criptomonedas, y la ampliación del ámbito subjetivo a comerciantes de bienes 
de lujo cuando paguen en efectivo más de €10,000.

### Industrias Afectadas
- ✅ Banca y Servicios Financieros
- ✅ Casas de Cambio y Criptoactivos
- ✅ Sector Inmobiliario
- ✅ Notarios y Registradores
- ✅ Comercio de Bienes de Lujo
- ✅ Casinos y Juego Online

### Nivel de Impacto: ALTO

### Acciones Recomendadas
1. Revisar procedimientos actuales de KYC/AML
2. Actualizar sistemas de monitoreo de transacciones
3. Capacitar equipos en nuevos requisitos
4. Evaluar impacto en operaciones con criptoactivos
5. Revisar umbrales de reporte obligatorio

### Palabras Clave
#AML #BlanqueoCapitales #Criptoactivos #KYC #DebidaDiligencia #Sanciones

---
*Generado por RegulatoryScanner | AutoGPT Compliance Research MVP*
```

## Integración con Otros Agentes

```python
# Flujo de datos entre agentes
RegulatoryScanner --> MarketAnalyst     # Datos regulatorios brutos
RegulatoryScanner --> TrendDetector     # Serie temporal de cambios
RegulatoryScanner --> ReportGenerator   # Hallazgos para informes
RegulatoryScanner --> DataValidator     # Verificación de fuentes
```

## Métricas de Rendimiento

| KPI | Objetivo | Medición |
|-----|----------|----------|
| Fuentes monitorizadas | 20+ | Count diario |
| Tiempo de detección | < 24h | Timestamp diff |
| Falsos positivos | < 5% | Validación manual |
| Cobertura regulatoria | 90%+ | Audit trimestral |
| Actualizaciones diarias | 100% | Log analysis |

## Comandos de Uso

```bash
# Iniciar escaneo inmediato
python agent_scanner.py --scan-now

# Ejecutar tarea programada
python agent_scanner.py --scheduled-task daily

# Generar informe semanal
python agent_scanner.py --generate-report weekly

# Verificar estado del agente
python agent_scanner.py --status

# Actualizar configuración de fuentes
python agent_scanner.py --update-sources
```

---

*Documento de configuración v1.0 - MVP Compliance Research*
