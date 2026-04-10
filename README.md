# Nuxt + Vite Plus Startup Issue Reproduction

- Created the project with `vp create nuxt`.
- Chose pnpm ask the package manager.
- Running `vp dev` starts the server and exposes at http://localhost:5173/ but results in a HTTP 404 error.
  ![](./images/404-screenshot.png)
- Running `vp run dev` starts a working server at http://localhost:3000/ but I assume not taking advantage of Vite Plus dev server.
  - Output states: Nuxt 4.4.2 (with Nitro 2.13.3, Vite 7.3.2 and Vue 3.5.32). (I would guess it should use Vite 8)
