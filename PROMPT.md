# Copiá y pegá este mensaje en una sesión nueva de DeepSeek Harness, en el equipo destino

---

## Tarea

Dejá el perfil activo de DeepSeek Harness (DSH) de este equipo con el proveedor **`a1`** (etiqueta `a1_token`) apuntando a TokenRouter con **2 modelos gratuitos**, configurado como modelo por defecto. Al terminar, verificá que responde de verdad contra la API. Después, auditá el resto de proveedores y limpiá sólo lo que no exista.

Trabajá por pasos y mostrame cada resultado. No me pidas que te dicte valores: leé todo del sistema.

## Lo que tenés que saber antes de tocar nada

- El perfil activo está en `%USERPROFILE%\.dsh\profiles\<perfil>\` (`$env:DSH_PROFILE_DIR` lo indica). El archivo que se edita es **`cordis.patch.yml`**. `cordis.yml` no se toca: es `[]` por diseño.
- Las claves viven en `%USERPROFILE%\.dsh\.credentials.yaml`, bajo `refs:`. **Nunca reemplaces ese archivo completo**: también contiene los tokens de sesión de la cuenta DSH (`client-connection/...`, `deepseek-account-platform/...`). Sólo se agrega o corrige una línea.
- La identidad de un proveedor es su **clave interna** (`a1`), no el `displayName` (`a1_token` es una etiqueta libre). En los logs y en el selector aparece como `a1/<model-id>`.
- Nunca imprimas el valor de una clave. Como máximo mostrá un fingerprint (`sk-1…abcd`).
- Antes de escribir `cordis.patch.yml`, hacé una copia `cordis.patch.yml.bak-<epoch>`.

## Paso 0 — instalar la habilidad de auditoría

```powershell
git clone https://github.com/VictoriaCloud360/dsh-llm-provider-audit "$env:USERPROFILE\.dsh\skills\dsh-llm-provider-audit"
```

Si ya existe, actualizala:

```powershell
git -C "$env:USERPROFILE\.dsh\skills\dsh-llm-provider-audit" pull --ff-only
```

Cargá la habilidad `dsh-llm-provider-audit` y seguí sus reglas.

## Paso 1 — la credencial

El proveedor usa la variable `A1_API_KEY`. Comprobá si existe sin mostrar el valor:

```powershell
Select-String -Path "$env:USERPROFILE\.dsh\.credentials.yaml" -Pattern '^\s{2}A1_API_KEY:\s*\S+$' | ForEach-Object { "A1_API_KEY presente (línea $($_.LineNumber))" }
```

- **Si ya existe**, seguí al paso 2.
- **Si no existe**, pedime la clave y hacé que yo la cargue en **Ajustes → Credenciales**, o agregá una sola línea bajo `refs:` en `.credentials.yaml`, con 2 espacios de sangría:

```yaml
refs:
  A1_API_KEY: <la clave que te doy>
```

Nunca la escribas en un archivo del repositorio, ni en el chat, ni en un commit.

## Paso 2 — la configuración

### Caso A — el perfil ya tiene la entrada `- id: llm-pi-ai`

Agregá este bloque **dentro de `providers:`**, respetando la sangría exacta (6 espacios para la clave del proveedor, 8 para sus campos, 10 para `- id:`, 12 para `name:`):

```yaml
      a1:
        displayName: a1_token
        apiKeyEnv: A1_API_KEY
        api: openai-completions
        baseURL: https://api.tokenrouter.com/v1
        models:
          - id: deepseek/deepseek-v4.1-flash-1017-free
            name: deepseek/deepseek-v4.1-flash-1017-free
          - id: nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free
            name: nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free
```

Si ya existe una clave `a1:` bajo `providers:`, **reemplazá su contenido** por ese bloque; no agregues una segunda `a1:`.

### Caso B — el perfil no tiene `llm-pi-ai` todavía

Agregá la entrada completa al array de nivel superior del archivo:

```yaml
- id: llm-pi-ai
  name: "@deepseek-ai/dsh-llm-pi-ai"
  config:
    providers:
      a1:
        displayName: a1_token
        apiKeyEnv: A1_API_KEY
        api: openai-completions
        baseURL: https://api.tokenrouter.com/v1
        models:
          - id: deepseek/deepseek-v4.1-flash-1017-free
            name: deepseek/deepseek-v4.1-flash-1017-free
          - id: nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free
            name: nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free
```

### En los dos casos: modelo por defecto

La entrada `agent-default-model` tiene que quedar así (si no existe, agregala):

```yaml
- id: agent-default-model
  name: "@deepseek-ai/dsh-agent-default-model"
  config:
    provider: a1
    model: deepseek/deepseek-v4.1-flash-1017-free
```

Detalle que importa: `api` **tiene que ser `openai-completions`**. Si está en `openai-responses`, TODOS los modelos de ese proveedor van a fallar con `400 json_parse_error`, aunque la clave sea perfecta.

## Paso 3 — reiniciar

El patch layer se lee al arrancar. Cerrá y abrí DeepSeek Harness. Sin este paso no hay cambio visible.

## Paso 4 — verificar de verdad (no alcanza con que el archivo esté bien)

```powershell
node "$env:USERPROFILE\.dsh\skills\dsh-llm-provider-audit\scripts\audit.mjs" --json plan.json
```

Esperado para `a1`:

```
provider   listing   configured available chat   verdict
a1         200       2          2         200    OK
```

- `listing 401/403` → la clave no sirve para ese host o está restringida.
- `listing 402` → cuenta sin saldo (no aplica a estos dos modelos gratuitos, pero confirmalo con `chat`).
- `chat 404` → el model id no existe: revisá que copiaste el id completo, incluido `:free`.
- Cualquier cosa distinta de `OK` en `a1`: mostrame el `plan.json` y no borres nada.

## Paso 5 — limpiar el resto (sólo después de que `a1` esté `OK`)

Con el mismo script, mirá el resto de proveedores y aplicá:

```powershell
node "$env:USERPROFILE\.dsh\skills\dsh-llm-provider-audit\scripts\apply.mjs" --profile "$env:DSH_PROFILE_DIR" --plan plan.json
```

Reglas: los **model ids que la API no ofrece** se borran; los **proveedores rotos** (sin clave, 401, 402, 403, inalcanzables) me los preguntás antes; `429`/`503` no se tocan porque son cuota o saturación.

## Resultado esperado al final

| Proveedor | Modelos | Estado |
|---|---|---|
| `a1` (a1_token) | 2 gratuitos | `200` en listing y en chat, y es el modelo por defecto |
| resto | sólo lo que responda | sin ids inexistentes |

Contame al final, en 5 líneas: qué proveedores quedaron, cuántos modelos, qué borraste y qué me preguntaste.
