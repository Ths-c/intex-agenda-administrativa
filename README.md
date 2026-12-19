# Intex Agenda Administrativa

Aplicacion web para la gestion de turnos y pacientes de una consultoria dental.
Incluye calendario mensual, agenda de reservas, datos de clientes e integracion con
Supabase.

## Funciones

- Calendario mensual y turnos disponibles.
- Alta, modificacion y cancelacion de reservas.
- ABM de clientes con historial de turnos.
- Buscador y filtros por cliente, fecha y estado.
- Dias bloqueados y horarios comerciales configurables.
- Integracion opcional con WhatsApp.

## Tecnologias

- React 19
- Vite 8
- React Router
- Supabase
- ESLint

## Requisitos

- Node.js 20 o superior.
- npm.
- Un proyecto de Supabase para persistir datos.

## Instalacion

```bash
cd Consultoria
npm install
cp .env.example .env
```

Completa las variables publicas de Supabase y los datos del negocio en `.env`.
No agregues claves privadas de Supabase ni credenciales de servicios al repositorio.

La clave anonima de Supabase esta pensada para uso del navegador, por lo que debe
protegerse mediante politicas RLS adecuadas. La aplicacion requiere revisar las
politicas de acceso antes de usar datos reales.

## Base de datos

En Supabase, ejecuta el contenido de:

```text
Consultoria/supabase/schema.sql
```

El script crea las tablas necesarias y las politicas actuales. Antes de publicar
datos reales, reemplaza las politicas internas que permiten acceso anonimo por
autenticacion y restricciones por rol.

## Desarrollo

Desde `Consultoria`:

```bash
npm run dev
```

Vite inicia el servidor de desarrollo y muestra la URL local en la terminal.

## Build y lint

```bash
npm run build
npm run lint
```

## Estructura

```text
Consultoria/
  public/             Recursos publicos
  src/
    components/       Componentes reutilizables
    lib/              Servicios y configuracion
    pages/            Paginas de la aplicacion
  supabase/
    schema.sql        Esquema y politicas de Supabase
```

## Datos sensibles

Los datos de clientes, DNI, obras sociales y notas clinicas deben permanecer
protegidos. No publiques clientes reales ni los incluidos como datos mock. Antes
de desplegar, verifica RLS, autenticacion, variables de entorno y el historial
git para asegurarte de que no contenga correo electronico, claves o datos personales.
