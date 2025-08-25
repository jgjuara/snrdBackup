# SNDR Backup - Datos Originales

Este directorio contiene backups automáticos de todas las respuestas JSON recibidas de la API del SNDR Argentina.

## 🎯 Propósito

- **Preservar integridad**: Datos originales antes de transformación
- **Auditoría**: Trazabilidad completa de consultas realizadas
- **Recuperación**: Posibilidad de re-procesar datos históricos
- **Análisis**: Datos raw para investigación y debugging

## 📁 Estructura de Archivos

- `sndr_response_YYYYMMDD_HHMMSS_HASH.json`: Respuestas de la API con metadatos
- Cada archivo incluye información de la consulta y timestamp de backup

## 🔒 Sistema de Backup Automático

### Funcionamiento
1. **Consulta a API**: Cada búsqueda en el SNDR
2. **Backup automático**: JSON original guardado antes de transformación
3. **Commit automático**: Control de versiones con Git
4. **Push automático**: Sincronización con repositorio remoto

### Metadatos Incluidos
- Timestamp de la consulta
- Parámetros de búsqueda (query, filtros, límites)
- Hash de contenido para verificación
- Respuesta JSON completa de la API

## 🚀 Comandos de Gestión

```bash
# Ver estado de backups
python manage_backups.py status

# Limpiar archivos antiguos
python manage_backups.py cleanup --days 30

# Sincronizar con GitHub
python manage_backups.py sync
```

## 📊 Mantenimiento

- Los archivos se crean automáticamente con cada consulta a la API
- Commits automáticos con cada nuevo backup
- Push automático al repositorio remoto
- Limpieza opcional de archivos antiguos

## 🔗 Repositorio Remoto

- **URL**: https://github.com/jgjuara/snrdBackup
- **Propósito**: Backup en la nube de todos los datos originales
- **Sincronización**: Automática después de cada backup

---

*Generado automáticamente por SNDR Explorer*  
*Sistema de backup automático implementado para preservar integridad de datos*

