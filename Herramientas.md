**1. Lenguajes de Programación:**
- HTML5: Lenguaje de marcado estándar para estructurar el contenido web. Se usa para definir la base de todas las páginas del sitio: navegación, catálogo, fichas de producto y formularios. Aunque React genera el HTML automáticamente, el archivo de entrada index.html y la estructura semántica del proyecto siguen siendo HTML5.
- CSS3: Lenguaje de estilos para darle apariencia visual al sitio. Se usa para los estilos globales, animaciones personalizadas y la configuración base del diseño. La mayor parte del estilado se maneja con Tailwind CSS, pero CSS3 sigue siendo la base sobre la que todo funciona.
- TypeScript (sobre JavaScript ES6+): Es el lenguaje principal con el que se desarrolla toda la lógica del proyecto — componentes, llamadas a la API, carrito y PC Builder. Es JavaScript pero con tipado estático, lo que ayuda a evitar errores durante el desarrollo. Al compilarse, se convierte en JavaScript puro que el navegador puede ejecutar.

**2. Frameworks y Librerías:**
- React.js v18: Librería de JavaScript para construir interfaces de usuario. Se usa para desarrollar todos los componentes del sitio como las tarjetas de producto, el carrito, el PC Builder y el asistente IA. Cada parte del sitio se construye como un componente independiente y reutilizable.
- Vite v5: Herramienta de construcción para proyectos React. Se usa como entorno de desarrollo por su velocidad y su hot reload instantáneo, que permite ver los cambios en pantalla sin recargar el navegador manualmente.
- Tailwind CSS v3: Framework de CSS basado en clases de utilidad. Se usa para construir toda la interfaz visual de JRTech directamente desde el código, aplicando la paleta de colores, tipografías y el sistema de diseño definido para el proyecto.

**3. Plataforma y Backend:**
- Node.js + Express: Node.js permite ejecutar JavaScript del lado del servidor. Express se usa para crear la API REST que conecta el frontend con la base de datos y el asistente IA.
- PostgreSQL + Prisma ORM
PostgreSQL es la base de datos donde se almacenan los productos, usuarios, pedidos e inventario del sitio. Prisma se usa como ORM para manejar las consultas a la base de datos desde JavaScript sin necesidad de escribir SQL manualmente.
- Redis: Base de datos en memoria usada para cachear el catálogo de productos y las sesiones de usuario. Mejora la velocidad de carga del sitio evitando consultas innecesarias a PostgreSQL en cada petición.

**4. Contenedores e Infraestructura:**
- Docker: Se usa para empaquetar la aplicación y sus dependencias en contenedores. Docker Compose orquesta los cuatro servicios del proyecto: el frontend, el backend, la base de datos y Redis. 
- Vercel: Plataforma de hosting donde se despliega el frontend en producción.
- Railway: Plataforma de hosting donde se despliegan el backend, la base de datos PostgreSQL y Redis.

**5. Inteligencia artificial:**
Claude API — Anthropic: API del modelo de lenguaje Claude para potenciar el asistente de JRTech. Se usa para responder preguntas sobre productos, recomendar equipos según el presupuesto del cliente, verificar compatibilidad en el PC Builder y guiar al usuario en el proceso de importación.
OpenAI API — GPT-4o: API del modelo de lenguaje de OpenAI. Se usa como alternativa o complemento al asistente principal para tareas como generación de descripciones de productos, respuestas automatizadas y soporte al cliente. 
ClaudeIA: Herramienta de inteligencia artificial que sirve para potenciar el desarrollo así como para encontrar errores rápidamente. 
ChatGPT: Herramienta de inteligencia artificial que sirve para potenciar el desarrollo así como para encontrar errores rápidamente.

**6. CI/CD y control de versiones:**
- Git + Github:  Se usa para registrar el historial de cambios del código.
- GitHub Actions: Se usa para automatizar las pruebas y el despliegue del proyecto. Cada vez que se hace un push a la rama main, GitHub Actions ejecuta los tests, construye el proyecto y lo despliega automáticamente en Vercel y Railway. Es gratuito y está integrado directamente en GitHub.

**7. Herramientas de desarrollo:**
- Visual Studio Code: Editor de código gratuito usado para escribir, depurar y mantener el código del proyecto. 
- Postman: Se usa para probar y verificar los endpoints de la API REST antes de integrarlos al frontend. 
- Figma: Se usa para diseñar los wireframes y el sistema de diseño de JRTech antes de escribir código. 





