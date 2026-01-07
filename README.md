# 🛢️ SICOIL – Sistema de Control de Inventario y Operaciones de Lubricantes

**SICOIL** es un sistema **fullstack** diseñado para el control integral de inventario, ventas y operaciones comerciales en un negocio de lubricantes y aceites automotrices.

El proyecto está orientado a **escenarios reales**, priorizando trazabilidad, control de stock, claridad en la lógica de negocio y una arquitectura mantenible.

---

## 🧩 Funcionalidades principales

- Gestión de productos y categorías  
- Control de inventario por lotes  
- Registro de compras y ventas  
- Kardex de movimientos  
- Control de capital y movimientos financieros  
- Gestión de ventas de contado y crédito  
- Seguimiento de cartera  
- Alertas de stock bajo  
- Reportes operativos y financieros  
- Operaciones CRUD completas  

> SICOIL está enfocado en **consistencia de datos y control operativo**, no solo en registrar información.

---

## 🏗️ Arquitectura

El sistema sigue una arquitectura **fullstack desacoplada**:

- **Frontend:** Angular  
- **Backend:** Spring Boot (API REST)  
- **Base de datos:** MySQL  
- **Persistencia:** JPA / Hibernate  
- **Mapeo de datos:** MapStruct  
- **Seguridad:** Spring Security (base)  

La lógica de negocio se encuentra organizada por capas, permitiendo escalabilidad y fácil mantenimiento.

---

## 🔐 Seguridad y buenas prácticas

El proyecto aplica criterios adecuados para un repositorio público y entornos reales:

- Separación estricta frontend / backend  
- Arquitectura por capas (controller, service, repository)  
- Uso de DTOs para exposición de datos  
- Validaciones de negocio en la capa de servicio  
- Configuración externa mediante variables de entorno y perfiles  
- No se incluyen credenciales sensibles en el repositorio  
- Swagger y phpMyAdmin habilitados solo en desarrollo  

> El objetivo es demostrar **criterio técnico real y responsabilidad en el manejo de datos**.

---

## 📚 Documentación de la API

La API está documentada mediante **OpenAPI (Springdoc)**, facilitando la exploración de endpoints y modelos de datos.

- Especificación OpenAPI disponible en:  
  `GET /v3/api-docs`

> En producción, la documentación está deshabilitada por defecto.

---

## 🐳 Infraestructura y ejecución

SICOIL cuenta con soporte para **Docker y Docker Compose**, permitiendo levantar el entorno completo de forma sencilla.

### Servicios comunes

- MySQL  
- Backend Spring Boot  
- Frontend Angular  

Esto facilita pruebas, despliegue y portabilidad entre entornos.

---

## ⚙️ Ejecución del proyecto

### Requisitos

- Java 17  
- Maven  
- Node.js / Angular CLI  
- Docker (opcional, recomendado)  

### Variables de entorno

Se incluye un ejemplo en `.env.example`. Copia y ajusta:

```bash
cp .env.example .env
```

Perfiles de Spring Boot:

- `dev` (por defecto): Swagger habilitado, CSRF deshabilitado, logs SQL activos  
- `prod`: Swagger deshabilitado, CSRF habilitado, logs SQL desactivados  

### Docker Compose (recomendado)

```bash
docker compose up --build
```

Para habilitar phpMyAdmin:

```bash
COMPOSE_PROFILES=dev docker compose up --build
```

### Crear usuario inicial

No se incluyen usuarios con contraseña conocida. Crea uno vía API:

```bash
POST /api/usuarios
```

### Pasos generales

1. Clonar el repositorio  
2. Configurar variables de entorno  
3. Levantar la base de datos (local o Docker)  
4. Ejecutar el backend Spring Boot  
5. Ejecutar el frontend Angular  

El frontend consume la API REST expuesta por el backend.

---

## 🧪 Estado del proyecto

- ✔️ Sistema funcional en entorno real  
- ✔️ Arquitectura definida y estable  
- ✔️ Lógica de negocio consolidada  
- ✔️ Frontend y backend integrados  
- 🔄 En mejora y evolución continua  

Este proyecto representa un **sistema real de gestión**, no un ejemplo académico.

---

## 🎯 Objetivo del proyecto

SICOIL tiene como finalidad:

- Demostrar desarrollo **fullstack profesional**
- Implementar control de inventario con trazabilidad
- Manejar lógica financiera básica
- Aplicar arquitectura desacoplada y buenas prácticas
- Servir como base para sistemas comerciales reales

---

## 👨‍💻 Autor

**Cristian Flórez**  
Sitio web: https://crisflorezdev.vercel.app/

---

## 📄 Licencia

Este proyecto se distribuye bajo la **Licencia MIT**.  
Puede utilizarse como referencia, aprendizaje o base para otros desarrollos.
