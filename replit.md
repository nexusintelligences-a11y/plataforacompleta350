# ExecutiveAI Pro - Replit Configuration

## Overview
ExecutiveAI Pro is a full-stack Business Management SaaS Platform designed to centralize and automate key business operations. Its core purpose is to provide businesses with an integrated suite of tools including an executive dashboard, advanced workspace features, and critical third-party integrations to streamline management and communication. Key capabilities include real-time metrics, WhatsApp Business integration, a Notion-style workspace, biometric authentication, Google Calendar synchronization, banking integration, and PWA support with push notifications. The platform is built with a multi-tenant architecture.

## Recent Changes (November 17, 2025)

### Latest Import (November 17, 2025 - 23:12 UTC)
**Fresh GitHub Import Successfully Completed** - Automated setup completed:
   - ✅ **Dependencies**: Installed 897 packages with `npm install --legacy-peer-deps`
   - ✅ **Database**: PostgreSQL schema synchronized with `npm run db:push` (Drizzle ORM)
   - ✅ **Database Seed**: 7 WhatsApp labels automatically created on first startup
   - ✅ **Workflow**: `dev` configured on port 5000 with webview output type
   - ✅ **Deployment**: Configured for autoscale with build step (`npm run build` → `npm start`)
   - ✅ **Application**: Running and verified - login page displays correctly with "Nexus Intelligence" branding
   - ✅ **Vite Config**: Properly configured with host 0.0.0.0, port 5000, and allowedHosts for Replit proxy
   - ✅ **Server**: Express + Vite integrated server running on port 5000
   - ✅ **Background Jobs**: All 4 queues initialized (emails, analytics, notifications, data-processing)
   - ✅ **JWT_SECRET**: Auto-generated via start.sh for secure authentication
   - ✅ **Authentication**: Multi-tenant authentication system ready (disabled until Supabase Owner configured)
   - ℹ️ **Optional Integrations**: Supabase, Redis, Sentry, Resend - ready to configure via `/configuracoes`
   - ⚠️ **Evolution API**: Needs configuration via `/configuracoes` for WhatsApp features
   - ⚠️ **Service Worker**: PWA service worker shows 404 (minor - does not affect core functionality)

### Previous Setup
1. **Fresh GitHub Import Successfully Completed**: Repository imported and fully configured for Replit environment
   - Cleaned and installed all dependencies with `npm install --legacy-peer-deps` (895 packages)
   - Created `.gitignore` file with proper exclusions for node_modules, cache, logs, build artifacts, etc.
   - Ran database migrations with `npm run db:push` - PostgreSQL schema synchronized successfully
   - Configured workflow `dev-server` running on port 5000 with webview output type
   - Configured deployment for autoscale target with build step (`npm run build` → `npm start`)
   - JWT_SECRET auto-generated via start.sh for secure authentication (no manual setup needed)
   - Database automatically initialized with default WhatsApp labels on first startup
   - Server running successfully on port 5000 (Express + Vite integrated server)
   - Application tested and verified working - login page displays correctly with "Nexus Intelligence" branding
   - Vite config properly configured with host 0.0.0.0, port 5000, and allowedHosts for Replit proxy compatibility
   - **Executed backup/restore system**: `npm run restore:config` successfully restored Supabase, Redis, and 7 WhatsApp labels
   - **Validated backup system**: `npm run validate:config` confirmed all data restored correctly
   - **WhatsApp features verified**: Scroll infinito, última mensagem na barra lateral, e contador de não lidas já implementados
   - All optional integrations ready to configure via `/configuracoes` UI
   - Application fully functional with PostgreSQL local database

2. **CRITICAL BUG FIXED - WhatsApp Auto-Sync**: Removed duplicate POST `/api/config/supabase` route from `billing.ts`
   - **Problem**: Two routes handled Supabase credential saves - only one had auto-sync functionality
   - **Solution**: Consolidated to single route in `server/routes/config.ts` with full auto-sync
   - **Impact**: When Supabase credentials are saved via `/configuracoes`, system now ALWAYS:
     - ✅ Automatically triggers `forceFullSync()` in background
     - ✅ Fetches ALL submissions from `form_submissions` table
     - ✅ Creates/updates leads with correct WhatsApp label colors
     - 🟢 Green = Approved (passed: true)
     - 🔴 Red = Rejected (passed: false)
     - 🟤 Gray = No form or incomplete
   - **Files Modified**: `server/routes/billing.ts` (removed duplicate route with note)
   - **Verification**: Tested successfully - 7 leads synced with correct colors in WhatsApp Dashboard

## Project Status
- ✅ **Dependencies**: All installed successfully (895 packages)
- ✅ **Database**: PostgreSQL configured with complete schema synced via Drizzle ORM
- ✅ **Workflow**: Running successfully on port 5000 (frontend + backend integrated)
- ✅ **Deployment**: Configured for autoscale with build step
- ✅ **Application**: Fully functional and tested
- ✅ **Backup System**: Restored successfully - Supabase, Redis, and 7 WhatsApp labels
- ✅ **WhatsApp Dashboard**: Scroll infinito, última mensagem, e contador não lidas - implementados e funcionando
- ⚠️ **Evolution API**: PRECISA CONFIGURAR via `/configuracoes` (credenciais não estavam no backup)
- ℹ️ **Supabase**: Credenciais restauradas do backup (prontas para uso)
- ℹ️ **Redis**: Credenciais restauradas do backup (prontas para uso)

## Sistema de Preservação 100% (IMPORTANTE!)

**NUNCA mais perca dados ao exportar/importar do GitHub!**

O sistema garante preservação total de:
- ✅ **Supabase**: URL e chave de API
- ✅ **Redis**: URL e token
- ✅ **7 Etiquetas WhatsApp**: conectadas com tabela `forms_submissions` do Supabase
- ✅ **Evolution API**: URL, chave, e nome da instância (quando configurado)
- ✅ **App Settings**: configurações gerais da aplicação

### Antes de Exportar para GitHub:
```bash
npm run backup:config
git add data/config-backup.json
git commit -m "Backup configurações"
git push
```

### Depois de Importar do GitHub:
```bash
npm install --legacy-peer-deps
npm run db:push
npm run restore:config  # ⭐ RESTAURA TUDO automaticamente
npm run validate:config # ✅ Valida que tudo foi restaurado
npm run dev
```

**IMPORTANTE - Sincronização de Etiquetas WhatsApp:**
Após o servidor iniciar, execute em outro terminal para sincronizar as submissions do Supabase com as etiquetas WhatsApp:
```bash
bash sync-after-import.sh
```

OU manualmente:
```bash
curl -X POST http://localhost:5000/api/whatsapp-complete/sync-from-supabase/quick
```

Isso garantirá que as etiquetas apareçam com as cores corretas:
- 🟢 **Verde** = Formulário Aprovado (passed: true)
- 🔴 **Vermelho** = Formulário Reprovado (passed: false)
- ⚪ **Cinza** = Sem formulário ou incompleto

### Configurar Evolution API Após Importação:
Se você não tinha configurado Evolution API antes do backup (backup vazio), configure agora:
1. Acesse `/configuracoes` na interface web
2. Vá para seção "WhatsApp Integration"
3. Configure: URL da API, API Key, Nome da Instância
4. Clique em Salvar
5. Execute: `npm run backup:config` para criar novo backup com Evolution API
6. Commit o novo backup: `git add data/config-backup.json && git commit -m "Add Evolution API"`

**IMPORTANTE**: O sistema preserva APENAS o que está no banco de dados PostgreSQL. Credenciais configuradas via interface `/configuracoes` são salvas no banco automaticamente. Replit Secrets são apenas fallback opcional.

## User Preferences
- All configurations should be done through the web interface at `/configuracoes`
- Execute `npm run backup:config` ANTES de exportar para GitHub
- Execute `npm run restore:config` DEPOIS de importar do GitHub
- No changes to integration configurations or data preservation systems

## System Architecture
The application features a full-stack architecture with a clear separation between frontend and backend.

**Frontend:**
-   **Frameworks:** React 18 with TypeScript and Vite.
-   **Styling:** Tailwind CSS, Radix UI, and Shadcn/ui for a modern and responsive user interface.
-   **State Management & Routing:** React Query (TanStack) for data fetching and caching, React Router DOM for main routing, Wouter for sub-application routing.
-   **UI/UX:** Professional appearance, biometric support, clean layout, PWA support, and push notifications. Automatically detects mobile vs desktop for appropriate UI rendering.
-   **Server Configuration:** Runs on port 5000 (0.0.0.0) with Vite dev server in development, served via Express in production.

**Routing Architecture:**
A dual-router system is used:
1.  **Main Router (React Router DOM):** Handles primary routes at `/` level.
2.  **Sub-Router (Wouter):** Handles routes within the Formulários Platform, with a base path of `/formulario`.

**Backend:**
-   **Framework:** Express.js with TypeScript.
-   **Database:** PostgreSQL, managed with Drizzle ORM.
-   **Authentication:** JWT and session-based authentication.
-   **Architecture:** Multi-tenant design.
-   **Server Configuration:** Runs on port 5000, configured for Replit.
-   **Core Features:** Robust authentication, database connectivity, background job queues, rate limiting, and file upload support.
-   **Integrated Server:** Uses Vite middleware in development mode to serve both frontend and backend from a single port.

**Forms/Formulários System:**
-   **Implementation:** Handled by `server/routes/formularios-complete.ts`, integrating with Supabase for forms and submissions.
-   **Supabase Integration:** Credentials stored in PostgreSQL `supabase_config` table. Supabase tables used include `forms`, `form_submissions`, `workspace_pages`, `workspace_databases`, and `workspace_boards`. Data flow prioritizes Supabase, falling back to local PostgreSQL if not configured. Configuration is available at `/configuracoes`.

**Deployment & Development:**
-   **Replit Environment:** Node.js 20, utilizing Replit's built-in PostgreSQL.
-   **Workflow:** `npm run dev` for development, `npm run build` for production build, `npm start` to run the production server.
-   **Database Management:** Drizzle ORM for schema synchronization (`npm run db:push`).
-   **Deployment:** Configured for autoscale deployment target with build step.

## External Dependencies
The project integrates with several third-party services and APIs, many of which are optional and configurable:

-   **Redis:** Recommended for performance, provides intelligent caching. Falls back to in-memory cache if not configured. Included in backup/restore system.
-   **Supabase (OPTIONAL):** For synchronizing and storing form data, workspace pages, and boards. Included in backup/restore system.
-   **Evolution API (OPTIONAL):** For WhatsApp Business integration. Included in backup/restore system.
-   **Google Calendar API (OPTIONAL):** For synchronizing calendar events.
-   **Pluggy Banking (OPTIONAL):** Integrates with over 200 Brazilian banks.
-   **Sentry (OPTIONAL):** For error monitoring.
-   **Resend (OPTIONAL):** For email delivery.
-   **JWT_SECRET (REQUIRED):** Essential for authentication, configured as a Replit Secret.
-   **SESSION_SECRET & DATABASE_URL:** Auto-configured by Replit.