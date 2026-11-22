## Reglas del proyecto

Estas reglas son obligatorias para cualquier agente que trabaje en este repositorio.

### Gestor de paquetes: siempre Bun

- Usar **siempre [`bun`](https://bun.com)**. **Nunca `npm`** (ni `npx`, ni `yarn`, ni `pnpm`), ni siquiera para un comando puntual como consultar versiones (`bun info <paquete>`, `bun outdated`).
- Instalar dependencias: `bun add <paquete>` / `bun add -d <paquete>`.
- Ejecutar binarios: `bun astro ...` o `bunx <binario>` (en lugar de `npx`).
- El único lockfile es `bun.lock`. No crear ni commitear `package-lock.json`, `yarn.lock` ni `pnpm-lock.yaml`.
- Los scripts de instalación solo corren para los paquetes de `trustedDependencies` en `package.json` (`esbuild` y `sharp`). Si una dependencia nueva los necesita, agregarla con `bun pm trust <paquete>`.
- La versión de Bun está fijada en `packageManager` (`package.json`) y en `package-manager` del workflow de deploy: al actualizarla, cambiar las dos.

### Stack

- Astro (última versión estable) con TypeScript en modo `strict`.
- `bun run build` corre `astro check` antes de compilar: el build falla si hay errores de tipos.
- Mantener las dependencias al día (`bun outdated`) respetando los `peerDependencies`: por ejemplo, `@astrojs/check` todavía exige TypeScript `^5 || ^6`.

### Documentación actualizada: Context7

- Usar el servidor MCP de [Context7](https://context7.com/) para consultar la documentación vigente de Astro y de cualquier otra librería antes de escribir o cambiar código que dependa de su API, en lugar de depender de lo que el agente recuerda.
- Biblioteca de Astro: `/withastro/docs`. Si la versión indexada es anterior a la instalada, contrastar con https://docs.astro.build.

### Commits: Conventional Commits en español

- Formato: `tipo(ámbito): descripción` siguiendo [Conventional Commits](https://www.conventionalcommits.org/es/v1.0.0/).
- Tipos: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`.
- La descripción y el cuerpo van **en español**, en minúscula, en modo imperativo y sin punto final.
- Un commit por unidad lógica, en un orden en el que cada commit compile (`bun run build`).

### Publicación

- El sitio se publica en `https://bernard2806.is-a.dev` (dominio en `public/CNAME`) con el workflow `.github/workflows/deploy.yml`, en cada push a `main`.
- No borrar `public/CNAME`, `public/robots.txt` ni `public/.well-known/discord`.

## Development

```
bun run dev     # http://localhost:4321
bun run check   # chequeo de tipos
bun run build   # astro check + build en dist/
```
