# Documentación del Sistema de Cuotas de Usuario

## Descripción General
El sistema implementa un sistema de cuotas diarias configurable para controlar el consumo de recursos del usuario. Cada usuario tiene asignado un plan que determina su límite de uso diario.

## Configuración
### Ajustes Predeterminados
El sistema de cuotas se configura en `config.js`:
```javascript
defaultPlan = "Free"
planQuota = {
    "Free": 20,
    "Premium": 100
}
```

### Planes Disponibles
- **Plan Free**: 20 unidades por día
- **Plan Premium**: 100 unidades por día

## Detalles de Implementación
### Asignación de Usuario
- Los nuevos usuarios son asignados automáticamente al plan "Free" por defecto
- Los administradores pueden modificar los planes individuales a través de la aplicación de escritorio
- Los planes de usuario se almacenan en la base de datos con su perfil

### Gestión de Cuotas
- El uso se rastrea diariamente y se reinicia cada 24 horas
- Cuando se excede la cuota, las solicitudes son denegadas hasta el próximo reinicio

### Endpoints de API
- `POST /api/admin/usuarios/quota`: Actualiza la cuota del usuario (solo admin)
- `POST /api/admin/usuarios/pln`: Actualiza el plan del usuario (solo admin)

## Manejo de Errores
- Código de estado 402 (Payment required) cuando se excede la cuota