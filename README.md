# 💄 Florencia Makeup - Página Web

Página web profesional para servicios de maquillaje para eventos sociales, casamientos, novias y 15 años.

## 📋 Características

✨ **Página Principal Moderna**
- Hero section atractivo
- Presentación de servicios
- Galería de trabajos
- Sección de promociones vigentes

📱 **Sistema de Reservas**
- Formulario de reserva integrado
- Selección de fecha y hora
- Almacenamiento de reservas en localStorage
- Confirmación automática

💳 **Integración de Pagos** (Próximamente)
- Mercado Pago para seña de turno
- Confirmación automática de pagos

🛠️ **Panel Administrativo**
- Gestión completa de servicios
- Edición de precios y descripciones
- Gestión de promociones
- Visualización de reservas recibidas

📱 **Diseño Responsive**
- Optimizado para móvil y desktop
- Navegación hamburguesa en móviles
- Interfaz intuitiva y moderna

## 🚀 Cómo Usar

### Página Principal

1. Abre `index.html` en tu navegador
2. Navega por las secciones:
   - **Inicio**: Presentación
   - **Servicios**: Listado de servicios con precios
   - **Galería**: Trabajos realizados
   - **Promociones**: Ofertas vigentes
   - **Contacto**: Formulario de reserva

### Panel Administrativo

1. Abre `admin.html`
2. Accede a las tres secciones principales:

#### Servicios
- ➕ Agregar nuevos servicios
- ✏️ Editar servicios existentes
- 🗑️ Eliminar servicios
- Especificar: nombre, descripción, precio, duración, incluye

#### Promociones
- ➕ Crear nuevas promociones
- ✏️ Modificar promociones
- 🗑️ Eliminar promociones
- Incluye: código de descuento, validez, condiciones

#### Reservas
- 📋 Ver todas las reservas recibidas
- 📌 Información completa del cliente
- 📅 Detalles de fecha y hora

## 📁 Estructura de Archivos

```
florencia-makeup/
├── index.html                 # Página principal
├── admin.html                 # Panel administrativo
├── styles.css                 # Estilos de la página principal
├── admin-styles.css          # Estilos del panel admin
├── script.js                 # Lógica de la página principal
├── admin-script.js           # Lógica del panel admin
├── servicios.json            # Base de datos de servicios
├── promociones.json          # Base de datos de promociones
├── galeria.json              # Base de datos de galería
└── README.md                 # Este archivo
```

## 💾 Almacenamiento de Datos

Los datos se guardan en **localStorage** del navegador:
- **Servicios**: `localStorage.getItem('servicios')`
- **Promociones**: `localStorage.getItem('promociones')`
- **Reservas**: `localStorage.getItem('reservas')`

Esto permite mantener los cambios incluso después de cerrar el navegador.

## 🎨 Personalización

### Colores
Edita las variables en `styles.css` y `admin-styles.css`:

```css
:root {
    --primary: #d946a6;      /* Rosa principal */
    --secondary: #ec4899;    /* Rosa secundario */
    --dark: #1f2937;         /* Oscuro */
    --light: #f9fafb;        /* Claro */
}
```

### Información de Contacto
En `index.html`, actualiza:
```html
<p>📱 <strong>WhatsApp:</strong> <a href="https://wa.me/549xxxxxxxxx">+54 9 XXXX XXXX</a></p>
<p>📧 <strong>Email:</strong> florenciamakeup@gmail.com</p>
```

### Galería
Actualiza `galeria.json` con URLs de tus fotos:

```json
{
  "id": 1,
  "titulo": "Tu título",
  "imagen": "https://url-de-tu-foto.jpg",
  "categoria": "novia"
}
```

## 🌐 Despliegue

### Opción 1: Vercel (Recomendado)
1. Push a GitHub
2. Ve a [vercel.com](https://vercel.com)
3. Conecta tu repositorio
4. Deploy automático

### Opción 2: Netlify
1. Push a GitHub
2. Ve a [netlify.com](https://netlify.com)
3. Conecta tu repositorio
4. Deploy automático

### Opción 3: GitHub Pages
1. Ve a Settings de tu repo
2. GitHub Pages → Source: main
3. Tu sitio estará en `https://tu-usuario.github.io/florencia-makeup`

## 💳 Próxima Etapa: Integración Mercado Pago

Para agregar pagos con Mercado Pago:

1. Crear cuenta en [Mercado Pago Developers](https://developers.mercadopago.com)
2. Obtener credenciales de API
3. Crear endpoint backend para procesar pagos
4. Integrar formulario de pago en `index.html`

## 📞 Datos de Ejemplo

Para probar el formulario de reserva, puedes usar:
- **Nombre**: Tu nombre
- **Email**: tu-email@ejemplo.com
- **Teléfono**: +54 9 XXXX XXXX
- **Servicio**: Seleccionar de la lista
- **Fecha**: Cualquier fecha futura
- **Hora**: Entre 9:00 y 19:00

## 🔒 Seguridad

⚠️ **Importante**: Este es un frontend local. Para un negocio real, considera:
- Implementar backend con autenticación
- Usar base de datos real (Firebase, MongoDB, PostgreSQL)
- Agregar validación de email con verificación
- Implementar autenticación en panel admin
- Usar HTTPS para pagos

## 📝 Licencia

Uso libre para negocio personal de Florencia Makeup

---

## ¿Necesitas Help?

Si tienes dudas sobre cómo usar cualquier sección, revisa los archivos JSON para entender la estructura de datos.

**¡Éxito con tu negocio! ✨**
