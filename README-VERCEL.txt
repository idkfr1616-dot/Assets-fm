# TOXIC ASSETS LIVE — Vercel version

## Deploy
1. Upload all files in this folder to the root of your GitHub repository (replace the old `assets_app.py` and `assets_index.html`).
2. In Vercel, keep **Application Preset: Other** only if it does not auto-detect; with `requirements.txt` containing Flask and root `app.py`, Vercel should detect Flask/Python.
3. Set the environment variables listed in `.env.example` in Vercel → Project → Settings → Environment Variables.
4. Redeploy after adding environment variables.

## Important security note
The credentials in the previously uploaded Python file were hardcoded and the repository was public. Rotate/revoke those credentials at their issuing service before using this deployment. Do not copy the old values into GitHub. Enter only newly rotated values in Vercel Environment Variables.

## Notes
- The browser UI is served from `/` and calls `/api/<region>`.
- `/api/all` returns all region results.
- Vercel functions are request-driven; this is not a permanently running server. The old background prefetch loop was removed.
- `/tmp` is used for temporary JWT cache; it may be cleared between function instances.
