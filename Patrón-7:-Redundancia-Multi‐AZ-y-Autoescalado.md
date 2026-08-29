### Problema

Solventa debe continuar operando cuando falla una instancia o una zona de disponibilidad. También debe aumentar su capacidad durante campañas masivas o eventos paramétricos.

### Solución

Los servicios se despliegan en ECS Fargate sobre varias zonas de disponibilidad.

El balanceador distribuye las solicitudes únicamente entre instancias saludables. ECS Auto Scaling crea o elimina réplicas según la carga.

Aurora PostgreSQL utiliza una réplica Multi-AZ para permitir la conmutación automática ante fallas.