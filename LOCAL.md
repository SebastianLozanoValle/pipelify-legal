# pipelify-legal: levantarlo en local

Son páginas estáticas: abre `index.html` en el navegador. **Al fusionar en `main`, GitHub Pages las publica.**

## Flujo de trabajo

1. `git switch dev && git pull`, haz el cambio, corre las pruebas y `git push origin dev`.
2. En GitHub → **Actions → CI** corren las pruebas. Si pasan, el resumen trae el enlace **Abrir el pull request de dev a main**.
3. El PR vuelve a correr las pruebas. El responsable del proyecto lo revisa y lo fusiona con **Create a merge commit** (con squash, `dev` y `main` se separan).
4. Al fusionar en `main`, **se publica solo en producción**.

**Nunca hagas push directo a `main`.** Tampoco subas `.env`, claves, copias de bases ni datos de personas.
