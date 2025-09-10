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

### Heramientas

* ESLint - Análisis Estático Principal
<pre>
module.exports = {
  root: true,
  env: {
    browser: true,
    es2022: true,
    node: true,
  },
  extends: [
    'eslint:recommended',
    '@typescript-eslint/recommended',
    '@typescript-eslint/recommended-requiring-type-checking',
    'next/core-web-vitals',
    'prettier'
  ],
  parser: '@typescript-eslint/parser',
  parserOptions: {
    ecmaVersion: 'latest',
    sourceType: 'module',
    project: './tsconfig.json',
    tsconfigRootDir: __dirname,
  },
  plugins: [
    '@typescript-eslint',
    'react',
    'react-hooks',
    'import'
  ],
  rules: {
    // Estándares de nomenclatura enforzados
    '@typescript-eslint/naming-convention': [
      'error',
      {
        selector: 'variable',
        format: ['camelCase', 'PascalCase', 'UPPER_CASE'],
        leadingUnderscore: 'allow',
      },
      {
        selector: 'function',
        format: ['camelCase', 'PascalCase'],
      },
      {
        selector: 'typeLike',
        format: ['PascalCase'],
      },
      {
        selector: 'interface',
        format: ['PascalCase'],
        prefix: ['I'],
      },
      {
        selector: 'enum',
        format: ['PascalCase'],
      },
    ],
    
    // Reglas de calidad de código
    '@typescript-eslint/no-unused-vars': ['error', { argsIgnorePattern: '^_' }],
    '@typescript-eslint/explicit-function-return-type': 'warn',
    '@typescript-eslint/no-explicit-any': 'error',
    '@typescript-eslint/prefer-const': 'error',
    '@typescript-eslint/no-var-requires': 'error',
    
    // Reglas de React
    'react/jsx-uses-react': 'error',
    'react/jsx-uses-vars': 'error',
    'react-hooks/rules-of-hooks': 'error',
    'react-hooks/exhaustive-deps': 'warn',
    
    // Reglas de importación
    'import/order': [
      'error',
      {
        groups: ['builtin', 'external', 'internal', 'parent', 'sibling', 'index'],
        'newlines-between': 'always',
        alphabetize: { order: 'asc', caseInsensitive: true },
      },
    ],
    
    // Reglas generales
    'no-console': ['warn', { allow: ['warn', 'error'] }],
    'prefer-const': 'error',
    'no-var': 'error',
    'eqeqeq': ['error', 'always'],
    'curly': ['error', 'all'],
  },
  settings: {
    react: {
      version: 'detect',
    },
  },
  ignorePatterns: [
    'node_modules/',
    '.next/',
    'out/',
    'public/',
    '*.config.js',
  ],
}
</pre>

* Prettier - Formateador de Código
<pre>
module.exports = {
  semi: false,
  singleQuote: true,
  tabWidth: 2,
  trailingComma: 'es5',
  printWidth: 100,
  bracketSpacing: true,
  arrowParens: 'avoid',
  endOfLine: 'lf',
  importOrder: [
    '^react',
    '^next',
    '^@/lib/(.*)$',
    '^@/components/(.*)$',
    '^@/(.*)$',
    '^[./]',
  ],
  importOrderSeparation: true,
  plugins: ['@trivago/prettier-plugin-sort-imports'],
}
</pre>

* TypeScript Compiler - Verificación de Tipos
<pre>
{
  "compilerOptions": {
    "target": "ES2022",
    "lib": ["dom", "dom.iterable", "es6"],
    "allowJs": true,
    "skipLibCheck": true,
    "strict": true,
    "noEmit": true,
    "esModuleInterop": true,
    "module": "esnext",
    "moduleResolution": "bundler",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "jsx": "preserve",
    "incremental": true,
    "plugins": [
      {
        "name": "next"
      }
    ],
    "baseUrl": ".",
    "paths": {
      "@/*": ["./*"]
    },
    // Reglas estrictas adicionales
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "exactOptionalPropertyTypes": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,
    "noUncheckedIndexedAccess": true
  },
  "include": [
    "next-env.d.ts",
    "**/*.ts",
    "**/*.tsx",
    ".next/types/**/*.ts"
  ],
  "exclude": ["node_modules"]
}
</pre>

## Extras

**Branching del proyecto:** Trunk Based Development

Utilizamos por facilidad Trunk Based Development por facilidad de fusionar pequeños o frecuentes cambios a la rama main y cada cambio viene desde un feature

**Herramientas de seguridad**
- **bcrypt**- Seguridad de Contraseñas
Implementación segura para hashing de contraseñas

- **Environment Variables Validation** - Protección de Configuración
Validación y protección de variables de entorno

- **Authentication/Authorization**
1. Verificación de sesión en middleware
2. Control de acceso basado en roles
3. Tokens JWT seguros
