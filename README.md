## README — Cypress QA Automation (Technology with Purpose by Santex) 🚀🛠️

Descripción 📚
- Repositorio para centralizar ejercicios, ejemplos y buenas prácticas de QA Automation usando Cypress.  
- Objetivo: aprender y practicar lo más relevante e importante de automatización de pruebas (end-to-end, integración, UI) siguiendo el enfoque **"Technology with Purpose"** de Santex. 💡

Contenido del repositorio 📁
- /cypress
  - /integration — pruebas E2E y casos de usuario ✅
  - /e2e — pruebas organizadas por flujos (estructura nueva de Cypress) 🔁
  - /fixtures — datos de prueba (JSON) 🧾
  - /support — comandos personalizados y configuraciones compartidas 🧩
  - /plugins — plugins y tareas de Node (si aplica) 🔌
- /reports — reportes generados (no comitear si contienen datos sensibles) 📊
- /videos — grabaciones de ejecuciones (gitignored) 🎥
- /screenshots — capturas de fallos (gitignored) 📸
- cypress.config.js / cypress.json — configuración de Cypress ⚙️
- package.json — scripts y dependencias 📦
- README.md — este archivo 📝

Requisitos ✅
- Node.js LTS (recomendado) 🔧
- npm o yarn 🧵
- Cypress (versión compatible definida en package.json) 🧪

Instalación rápida ⚡
1. Clonar el repositorio:
   git clone <repo-url> 🕸️  
2. Instalar dependencias:
   npm install  
   —o—  
   yarn install 📥

Scripts útiles (package.json) ▶️
- npm run cypress:open — abrir la UI de Cypress para desarrollo interactivo 🖥️
- npm run cypress:run — ejecutar todas las pruebas en modo headless ⚙️
- npm run lint — (opcional) ejecutar linters 🔍
- npm run test:ci — (opcional) ejecución optimizada para CI 🚦

Estructura y convenciones recomendadas 🧭
- Nombres de archivos: usa kebab-case o snake_case para claridad (ej.: login.spec.js) 🔤
- Organizar pruebas por feature/flujo (ej.: auth/, dashboard/, compras/) 🗂️
- Cada spec debe ser independiente y ejecutable en aislamiento 🧪
- Evitar dependencias entre tests; usar fixtures para datos 🔒
- Mantener selectores robustos: preferir attributes data-* (ej.: data-cy="btn-login") 🎯
- Extraer comandos repetidos a cypress/support/commands.js ♻️
- Centralizar configuración de timeouts y baseUrl en cypress.config.js ⏱️

Buenas prácticas de QA Automation ✅✨
- Redactar casos que cubran happy paths y flujos alternativos (errores, edge cases) 🛤️
- Usar fixtures para separar datos de pruebas del código de test 🧾
- Implementar retries y manejo de flaky tests con prudencia 🔁⚠️
- Añadir aserciones claras y específicas (no solo existence checks) ✔️
- Incluir pruebas que verifiquen accesibilidad básica cuando sea posible ♿
- Revisar y limpiar screenshots/videos automáticamente tras arreglar fallos 🧹
- Integrar ejecución en CI (GitHub Actions, GitLab CI, etc.) con reportes JUnit / HTML 🔄📣

Integración CI (ejemplo básico) 🔧
- Ejecutar npm ci && npm run cypress:run en un job 🏃‍♂️  
- Guardar artifacts: reports, screenshots, videos 📦  
- Reportes: generar JUnit/HTML para visualizar fallos en CI 🧾

Ejemplos útiles (pequeño snippet) 🧩
- Usar selector data-cy:
  cy.get('[data-cy=btn-login]').click(); 🎯
- Comando personalizado (cypress/support/commands.js):
  Cypress.Commands.add('login', (user) => {
    cy.request('POST', '/api/login', user).then((resp) => {
      window.localStorage.setItem('token', resp.body.token);
    });
  }); 🔐

Contribuir 🤝
- Abrir issues para bugs, ideas o ejercicios nuevos 🐛💡
- Crear PR describiendo la motivación y pruebas realizadas 📬
- Mantener código limpio y documentado 🧼

Licencia 📜
- Añade la licencia que prefieras (MIT, Apache-2.0, etc.) — coloca el archivo LICENSE en la raíz.

Contacto / Créditos 💬
- Proyecto formativo inspirado por "Technology with Purpose" — Santex 🌱

Notas finales 📝
- Mantén este repositorio como un laboratorio: documenta lo aprendido en cada ejercicio y versiona cambios en tests y configuraciones. 🔬🚀
