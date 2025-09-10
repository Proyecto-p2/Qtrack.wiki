# Calidad de Software

## Estándares de nombramiento

- Funciones y valiares: **camelCase**
<pre>
const handleSubmit, setIsLoading, formData, showPassword
</pre>

- Componentes React: **PascalCase**
<pre>
RegisterPage, LoginPage, AppSidebar
</pre>

- Constantes: **Mayúsculas con guiones bajos**
<pre>
NEXTAUTH_SECRET, DB_HOST
</pre>

- Archivos y Carpetas: **kebab-case o descriptivos**
<pre>
/dashboard/users/page.tsx
/auth/login/page.tsx
</pre>

- Componentes: **kebab-case**
<pre>
app-sidebar.tsx, client-only.tsx
</pre>

- Base de Datos: 
1. Tablas **snake_case**
<pre>
usuarios, creado_en
</pre>

2. Campos **Consistencia en español**
<pre>
usuario, correo, contraseña, nombre
</pre>

## Análisis de estático de código

**Heramientas**

* ESLint - Análisis Estático Principal
* Prettier - Formateador de Código
* TypeScript Compiler - Verificación de Tipos

## Extras

**Branching del proyecto:** Trunk Based Development

Utilizamos por facilidad Trunk Based Development por facilidad de fusionar pequeños o frecuentes cambios a la rama main y cada cambio viene desde un feature