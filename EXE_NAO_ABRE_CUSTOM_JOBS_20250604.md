# Exe com Custom Jobs não abre (2025-06-04 / 20250604)

## Causa provável

No cliente **2025-06-04_Ragexe_1748494356** (build 20250604), com o patch **Enable Custom Jobs** ativo, o exe patcheado não abre.

Com as flags atuais (`CJ_2025_APPLY_FULL`, `CJ_2025_APPLY_5HOOKS`, `CJ_2025_APPLY_ADDLOADERS` todas **false**), o script **não** aplica:

- os 5 hooks dos table loaders (path, imf, pal, hand, job name);
- o hook GetHalter (mount);
- o hook IsDwarf (baby jobs);
- LUA.addLoaders.

Ou seja, a única alteração que ainda era feita no exe eram os **13 overwrites de string** (ex.: "Professor" → "ReqPCPath", "Acolyte" → "IsDwarf", etc.). Trocar essas strings no .exe pode quebrar o cliente se ele as usar em outro lugar (validação, comparação, log, etc.), fazendo o exe travar ao iniciar.

## Ajustes feitos no script

1. **Flag `CJ_2025_APPLY_OVERWRITES`** em `Scripts/Patches/CustomJobs.qjs`:
   - **`false`** (padrão): em builds ≥ 20250000 **não** são aplicados os 13 overwrites de string.
   - **`true`**: os overwrites são aplicados; use só depois de confirmar que o exe abre com `false`.

2. **Name-override (TaeKwon / seção 7):** o hook que substitui o código de name-override (SetHex na seção 7.19) agora **só é aplicado** quando `Exe.BuildDate < 20250000` ou quando `CJ_2025_APPLY_FULL` ou `CJ_2025_APPLY_5HOOKS` está ativo. Assim, em 2025 com todas as flags em false, o exe **não** é alterado nesse ponto (evita mais uma causa de “não abrir”).

Com os dois ajustes, o patch Custom Jobs no 20250604 com todas as flags em false não altera o exe (nem overwrites, nem 5 hooks, nem GetHalter/IsDwarf, nem name-override); o binário deve permanecer igual ao que seria sem o patch e o exe deve abrir.

3. **Saída antecipada (diagnóstico):** quando `Exe.BuildDate >= 20250000` e as quatro flags estão em **false**, o script agora faz **return true** logo no início, **sem executar nada** (nem busca de refs, nem CACHE, nem qualquer alteração). O patch “aplica” mas o exe fica **idêntico** ao original. Se **mesmo assim o exe não abrir**, o problema **não é** o Custom Jobs — é outro patch ou o exe base / clientinfo / data.

## Como testar

1. **Abrir o exe (teste mínimo)**  
   - Em `CustomJobs.qjs` deixe:
     - `CJ_2025_APPLY_OVERWRITES = false`
     - `CJ_2025_APPLY_FULL = false`
     - `CJ_2025_APPLY_5HOOKS = false`
     - `CJ_2025_APPLY_ADDLOADERS = false`
   - Gere o exe com o Warp (patch **Custom Jobs** marcado).
   - Rode o exe: **deve abrir** (Custom Jobs ainda não funcionam, pois nenhum hook foi aplicado).

   **Se ainda não abrir (com as flags em false e o early return ativo):** o Custom Jobs não está alterando nada no exe. Faça estes testes:
   - **A:** Gerar o exe **sem** o patch Custom Jobs (desmarque só Custom Jobs, deixe os outros). O exe gerado abre? Se **não** abrir, o problema é **outro patch** ou o exe base.
   - **B:** Gerar o exe **só com** Custom Jobs (desmarque todos os outros). Abre? Se abrir, há **conflito com algum outro patch** (ex.: TranslateClient, DataFolderFirst, etc.).
   - **C:** O **exe original** (2025-06-04_Ragexe_1748494356_clientinfo.xml.exe) **sem** passar pelo Warp — abre na pasta do cliente com clientinfo e data corretos? Se não abrir, o problema é o exe base ou o ambiente (DLL, clientinfo, data).

2. **Se quiser tentar Custom Jobs no 20250604**  
   - Com o exe abrindo no passo 1, altere **só** `CJ_2025_APPLY_OVERWRITES = true`.
   - Gere de novo e teste.
   - Se o exe **deixar de abrir**, a causa são os overwrites; aí seria preciso revisar quais strings o 20250604 usa e evitar trocar as que quebram o cliente (ou não aplicar overwrites no 2025 e depender só de hooks, quando estiverem estáveis).

3. **Hooks (Druid 4351, etc.)**  
   - Quando quiser testar os 5 table loaders + Lua, use `CJ_2025_APPLY_5HOOKS = true` (e depois, se desejado, `CJ_2025_APPLY_ADDLOADERS = true` ou `CJ_2025_APPLY_FULL = true`).
   - Se o exe voltar a não abrir, a quebra provavelmente está nos hooks (endereços ou código gerado para 20250604).

## Resumo das flags 2025 (CustomJobs.qjs)

| Flag | Efeito |
|------|--------|
| `CJ_2025_APPLY_OVERWRITES` | Aplicar os 13 overwrites de string no exe. **false** = exe tende a abrir. |
| `CJ_2025_APPLY_5HOOKS` | Aplicar os 5 table loaders (path, imf, pal, hand, job name) via Lua. |
| `CJ_2025_APPLY_ADDLOADERS` | Chamar LUA.addLoaders (requer 5 hooks). |
| `CJ_2025_APPLY_FULL` | Aplicar 5 hooks + addLoaders (patch completo). |

Ordem sugerida: primeiro garantir que o exe abre com tudo em **false** (incluindo OVERWRITES). Depois testar OVERWRITES = true; em seguida 5HOOKS; por último FULL ou ADDLOADERS.
