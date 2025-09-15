A continuación, te proporciono un archivo README.md para tu proyecto de e-commerce con Next.js 15, Supabase y Coinbase Commerce. Este README describe el propósito del proyecto, los pasos para configurarlo, las dependencias, el flujo de pagos con criptomonedas y cómo manejar errores comunes como los que enfrentaste (por ejemplo, el error de products[0].price y el "Unexpected end of JSON input"). También incluye instrucciones para desarrolladores que quieran contribuir o ejecutar el proyecto.

E-Commerce con Pagos en Criptomonedas
Este es un proyecto de tienda en línea construido con Next.js 15, Supabase para la gestión de base de datos y autenticación, y Coinbase Commerce para procesar pagos en criptomonedas (BTC, ETH, USDC, etc.). Los usuarios pueden agregar productos al carrito, seleccionar una moneda preferida (USD o USDC), completar un formulario de checkout y pagar a través de un enlace de Coinbase Commerce. Los pagos se confirman mediante webhooks.
Características

Frontend: Interfaz de checkout con selector de moneda (USD/USDC), formulario de dirección y resumen del carrito.
Backend: API routes en Next.js para crear cargos (charges) en Coinbase Commerce, gestionar órdenes en Supabase y escuchar webhooks para confirmaciones de pago.
Base de datos: Supabase para autenticación de usuarios, productos, carrito y órdenes.
Pagos en cripto: Integración con Coinbase Commerce API REST (sin usar SDK deprecated).
Seguridad: Verificación de webhooks con firma HMAC y manejo de errores robusto.

Requisitos previos

Node.js: v18 o superior.
Cuenta en Supabase: Configura un proyecto con las tablas products, cart_items, orders, y order_items.
Cuenta en Coinbase Commerce: Obtén una API Key y Webhook Secret desde el dashboard.
Git: Para clonar el repositorio.

Instalación

Clona el repositorio:
bashgit clone <url-del-repositorio>
cd <nombre-del-proyecto>

Instala dependencias:
bashnpm install
Dependencias principales:

next: 15.5.3
@supabase/supabase-js: Para interactuar con Supabase.
sonner: Para notificaciones toast.
lucide-react: Para íconos.
Otros: react, react-dom, @radix-ui/react-* (para componentes UI).


Configura variables de entorno:
Crea un archivo .env.local en la raíz del proyecto con:
envNEXT_PUBLIC_SUPABASE_URL=https://tu-proyecto.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=tu-anon-key
COINBASE_COMMERCE_API_KEY=tu-api-key
COINBASE_WEBHOOK_SECRET=tu-webhook-secret

Configura Supabase:
Asegúrate de tener las siguientes tablas en tu proyecto Supabase:

products:
sqlcreate table products (
  id uuid primary key default uuid_generate_v4(),
  name text not null,
  price numeric not null,
  images text[] not null
);

cart_items:
sqlcreate table cart_items (
  id uuid primary key default uuid_generate_v4(),
  user_id uuid references auth.users(id),
  product_id uuid references products(id),
  quantity integer not null
);

orders:
sqlcreate table orders (
  id uuid primary key default uuid_generate_v4(),
  user_id uuid references auth.users(id),
  total numeric not null,
  status text not null,
  shipping_address jsonb not null,
  coinbase_charge_id text
);

order_items:
sqlcreate table order_items (
  id uuid primary key default uuid_generate_v4(),
  order_id uuid references orders(id),
  product_id uuid references products(id),
  quantity integer not null,
  price numeric not null
);


Habilita Row Level Security (RLS) según necesites y configura índices si es necesario.
Configura el webhook en Coinbase Commerce:

En el dashboard de Coinbase Commerce, crea un webhook apuntando a https://tu-dominio.com/api/webhook.
Usa el COINBASE_WEBHOOK_SECRET para verificar firmas.



Uso

Inicia el servidor de desarrollo:
bashnpm run dev
Abre http://localhost:3000 en tu navegador.
Flujo de pago:

Los usuarios inician sesión con Supabase Auth.
Agregan productos al carrito (almacenados en cart_items).
En /checkout, completan el formulario de dirección y seleccionan moneda (USD/USDC).
El endpoint /api/create-charge crea un cargo en Coinbase Commerce y devuelve un hosted_url.
El usuario es redirigido al hosted_url para pagar con cripto.
Cuando el pago se confirma, Coinbase envía un webhook a /api/webhook, actualizando la orden a status: 'paid' en Supabase.


Estructura de archivos relevantes:

app/api/create-charge/route.ts: Crea cargos dinámicos en Coinbase y órdenes en Supabase.
app/api/webhook/route.ts: Procesa webhooks de Coinbase para confirmar pagos.
app/checkout/page.tsx: Página de checkout con formulario y resumen del carrito.
stores/CartStore.ts: Zustand store para manejar el carrito en el frontend.
lib/supabase/server.ts: Wrapper para cliente Supabase en el servidor.



Manejo de errores comunes

"Unexpected end of JSON input" en /api/create-charge:

Causa: Error runtime no capturado en el servidor (ej: item.products[0].price undefined si el producto no existe).
Solución: Asegúrate de validar que cartItems contenga products[0] con price válido. Revisa el código en /api/create-charge.ts:
tsif (cartItems.some(item => !item.products || !item.products[0] || typeof item.products[0].price !== 'number')) {
  return NextResponse.json({ error: 'Ítems inválidos en carrito: datos de producto faltantes o corruptos' }, { status: 400 });
}

Debug: Agrega console.log(cartItems) después de la query y verifica en los logs del servidor.


"Property 'price' does not exist on type '{ name: any; price: any; images: any; }[]'":

Causa: Supabase devuelve products como array en joins nested.
Solución: Usa item.products[0].price. Para evitar errores TS, genera tipos con:
bashnpx supabase gen types typescript --local > types/supabase.ts
Luego, tipa cartItems como:
tstype CartItem = {
  product_id: string;
  quantity: number;
  products: Array<{ name: string; price: number; images: string[] }>;
};



"Invalid signature" en /api/webhook:

Causa: COINBASE_WEBHOOK_SECRET incorrecto o body mal parseado.
Solución: Verifica el secret en .env.local y usa req.text() para obtener el raw body.


Cargos no creados en Coinbase:

Causa: COINBASE_COMMERCE_API_KEY inválida o fetch fallido.
Solución: Confirma la API key en el dashboard y revisa logs del servidor para errores HTTP.



Webhook
El webhook en /api/webhook escucha eventos como charge:confirmed y actualiza el estado de la orden en Supabase. Configura el endpoint en Coinbase Commerce y prueba con el modo sandbox.
Notas adicionales

Duración del hosted_url: Los cargos expiran en ~1 hora si no se pagan.
Monedas soportadas: USD y USDC (1:1). Coinbase maneja conversiones a otras criptos (BTC, ETH, etc.).
Sandbox: Usa el modo de prueba de Coinbase Commerce para simular pagos sin dinero real.
OnchainKit: Opcionalmente, integra @coinbase/onchainkit para un botón de pago más interactivo en el frontend (requiere instalación adicional).

Contribuir

Crea un issue para reportar bugs o sugerir mejoras.
Forkea el repositorio, crea una rama (git checkout -b feature/nueva-funcion) y haz un PR.
Sigue las convenciones de código (ESLint, Prettier).

Licencia
MIT

Notas para ti

Este README asume que usas las tablas y el flujo descrito en nuestra conversación. Ajusta las secciones de esquema SQL si tus tablas difieren.
Si necesitas soporte para OnchainKit (botón de pago sin backend), puedo añadir un ejemplo en el README o en CheckoutPage.tsx.
Verifica que CartStore.ts esté correctamente tipado para evitar errores similares a price en el frontend (item.product.price).
Si ves más errores (ej: logs del servidor), pásamelos y ajustamos.
