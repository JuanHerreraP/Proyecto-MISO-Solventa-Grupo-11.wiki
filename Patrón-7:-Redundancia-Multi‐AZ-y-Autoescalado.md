### Problema

Solventa debe continuar operando cuando falla una instancia o una zona de disponibilidad. También debe aumentar su capacidad durante campañas masivas o eventos paramétricos.

### Solución

Los servicios se despliegan en ECS Fargate sobre varias zonas de disponibilidad.

El balanceador distribuye las solicitudes únicamente entre instancias saludables. ECS Auto Scaling crea o elimina réplicas según la carga.

Aurora PostgreSQL utiliza una réplica Multi-AZ para permitir la conmutación automática ante fallas.

### Aplicación en Solventa

- ECS Fargate ejecuta réplicas en al menos dos zonas.
- El ALB realiza verificaciones de salud.
- Las instancias dañadas dejan de recibir tráfico.
- El autoescalado responde a CPU, memoria, solicitudes o tamaño de las colas.
- PostgreSQL mantiene una réplica en otra zona.
- Los servicios permanecen sin estado para facilitar su reemplazo.

### Razonamiento

El patrón aprovecha servicios administrados de AWS y evita construir manualmente mecanismos de recuperación.

Permite mejorar disponibilidad y escalabilidad sin adoptar Kubernetes ni una infraestructura más compleja.