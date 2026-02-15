# CustomJobs.qjs — Original (Downloads) vs Atual (4 - Patch)

Comparação trecho a trecho entre:
- **Original:** `C:\Users\willi\Downloads\Warp2025-main\Warp2025-main\Scripts\Patches\CustomJobs.qjs`
- **Atual:** `C:\ro\Projeto 4th\4 - Patch\Warp2025-main\Warp2025-main\Scripts\Patches\CustomJobs.qjs`

Objetivo: suportar cliente **ragexe 20250604** (Custom Jobs) sem crash. No original o patch falha ou o exe não abre nesse build.

---

## 1. Cabeçalho e variável global

| Item | Original | Atual |
|------|----------|--------|
| Comentário após copyright | Apenas o `\brief` do CustomJobs | Comentário "Adjusted for 20250604 client..." + nota sobre fallbacks |
| Variável global | Nenhuma | `var CJ_JobStrings20250604 = [ "NOVICE", ... ]` — lista de strings da tabela de jobs no exe 20250604 (FUN_00d56e50) |

---

## 2. Refs — descoberta das referências (seção 1.11 e entorno)

| Item | Original | Atual |
|------|----------|--------|
| refs[4] (Acolyte/JobName) | `refs[4] = Exe.FindHex(MOV([R32, 0x10], strAddr));` único offset `0x10`. Se `< 0` → throw "Acolyte reference missing". | Múltiplos offsets (`0x10..0x2C`) em loop; se todos falharem e `Exe.BuildDate >= 20250000` → fallback `Vir2Phy(0xd56eba, CODE)`. |
| Limite (CMP reg, imm) | `limits[idx]` fixo (0x6D93 / 0x524C etc). `limitAddr = Exe.FindLastHex(limits[idx].toHex(), ...)`. Se `< 0` → throw. | Para build ≥ 2025: `limitAlternates2025_0_3`, `limitAlternates2025_4`; se falhar → fallback `Vir2Phy(0xd56e70+2, CODE)`. |
| firstAddr / addrs (índice inicial) | Se `firstAddr < 0` ou `addrs.isEmpty()` → throw. | Se falhar e `Exe.BuildDate >= 20250000` → fallbacks (firstAddr e addrs). |

---

## 3. Limite máximo de jobs (EffectiveMaxJob)

| Item | Original | Atual |
|------|----------|--------|
| Uso do limite no loop | Usa só `MaxJob` nos `limits` (ex.: `[0xFA1 - reductor, MaxJob - reductor]`). | `ExeJobLimit = (Exe.BuildDate >= 20250000) ? 0x1109 : 0xFFFF`; `EffectiveMaxJob = Math.min(MaxJob, ExeJobLimit)`. Todos os usos de limite de tabela usam `EffectiveMaxJob`. |
| Motivo | — | No 20250604 o exe só considera até CMP ECX,0x1109 (4361); escrever além corrompe memória e o cliente trava. |

---

## 4. LUA.addLoaders

| Item | Original | Atual |
|------|----------|--------|
| Chamada | Sempre executa `LUA.addLoaders(...)` (JobInfo, NPCIdentity, fileHookAddr). | Envolvida em `if (Exe.BuildDate < 20250000) { LUA.addLoaders(...); }`. Para 20250604 **não** chama addLoaders. |
| Motivo | — | addLoaders altera o ponto de carregamento de NPCIdentity e pode usar endereço/fluxo incompatível no 20250604, causando crash. |

---

## 5. TaeKwon Girl (name-override — "Newer form")

| Item | Original | Atual |
|------|----------|--------|
| Busca da ref na pilha | `addr = Exe.FindHex(MOV([EBP, WCn], tgAddr), hookAddr, hookAddr + 0x90);` com `tgAddr` = "TaeKwon Girl". | Mesma ideia, mas `tgSearchRange = Exe.BuildDate >= 20250000 ? 0x150 : 0x90`; em 2025 pode usar `CJ_JobStrings20250604` para achar string TAEKWON. |
| Se não achar | `if (addr < 0) throw Error("Taekwon girl not referenced");` | `const hasTaeKwonRef = (addr >= 0);`; só dá throw se `!hasTaeKwonRef && Exe.BuildDate < 20250000`. Para 2025 não lança. |
| Bloco 7.7–7.19 (name-override) | Sempre executado. | Envolvido em `if (hasTaeKwonRef) { ... }`. No 20250604 (sem ref "TaeKwon Girl" na pilha) esse bloco inteiro não é aplicado. |

---

## 6. Object assignment (ecxAssign) — seção 7

| Item | Original | Atual |
|------|----------|--------|
| Range de busca | Fixo (ex. 0x30). | `objectAssignRange = Exe.BuildDate >= 20250000 ? 0x100 : 0x30`. |
| Se não achar | Provável throw. | Se `addr < 0 && Exe.BuildDate >= 20250000` → fallbacks (MOV ECX, EDI/ESI/EBX/EAX/EDX). |

---

## 7. Baby Jobs (Special Mod 2 — shrink)

| Item | Original | Atual |
|------|----------|--------|
| FindHexN (padrão Shrink/Tester) | Se não achar 2–3 matches → comportamento que leva a throw. | Se não achar e `Exe.BuildDate >= 20250000` → `shrinkAddrs = []` (pular Mod 2). |
| found.isEmpty() | `if (found.isEmpty()) throw Error("Shrinking address not found");` | `if (found.isEmpty() && Exe.BuildDate < 20250000) throw ...`. No 2025 não lança (quando Baby Jobs foi pulado, found fica vazio). |

---

## 8. Overwrite de strings / overwriteCandidates

| Item | Original | Atual |
|------|----------|--------|
| CustomJobs.overwrite | Existe: `Exe.FindText(oldStr)` e `Exe.SetText(addr, newStr + "\x00")`. Se não achar → throw. | Idem, mas o uso em 2025 pode depender de candidatos que existem no exe. |
| Final do script | Apenas `CustomJobs.overwrite` e `CustomJobs.generate`. | Além disso: `CustomJobs.JobStrings20250604 = CJ_JobStrings20250604` e `CustomJobs.overwriteCandidates = { ... }` — candidatos para overwrite no 20250604 (só nomes que existem no exe). |

---

## Resumo das mudanças no atual (4 - Patch)

1. **EffectiveMaxJob** — limita preenchimento da tabela ao que o exe 20250604 suporta (0x1109).
2. **Refs/limite** — múltiplos offsets e fallbacks (Vir2Phy) para refs e CMP de limite no 2025.
3. **LUA.addLoaders** — desligado para build ≥ 20250000 para evitar crash.
4. **TaeKwon Girl** — opcional no 2025; se não houver ref, não aplica name-override e não dá erro.
5. **Baby Jobs** — opcional no 2025; se padrão não for encontrado, shrinkAddrs = [] e found.isEmpty() não lança.
6. **Object assignment** — range maior e fallbacks para 2025.
7. **CJ_JobStrings20250604 e overwriteCandidates** — lista de strings do exe e candidatos para overwrite no 20250604.

---

## O que ainda não está resolvido (atualizado)

Com todas as alterações acima, o exe **com** Custom Jobs no cliente 20250604 **continua sem abrir**. Causa identificada: os **13 overwrites de string** (Professor→ReqPCPath, Acolyte→IsDwarf, etc.) eram a única alteração ainda aplicada quando FULL/5HOOKS/ADDLOADERS estão false; trocar essas strings no exe pode quebrar o cliente no 20250604.

**Ajuste feito:** foi adicionada a flag **`CJ_2025_APPLY_OVERWRITES`** (default **false**). Com ela em false, em build ≥ 20250000 os overwrites não são aplicados e o exe tende a abrir. Ver **EXE_NAO_ABRE_CUSTOM_JOBS_20250604.md** na raiz do Warp para passos de teste e resumo das flags.

---

## Onde estamos quebrando o .exe (análise do fluxo 20250604)

No build 20250604 **ainda são aplicadas** as seguintes escritas no exe:

| O que | Onde no script | Efeito |
|-------|----------------|--------|
| **13 overwrites de string** | `this.overwrite(...)` → `Exe.SetText(addr, newStr)` (linha ~1410) | Troca "Professor"→"ReqPCPath", "Acolyte"→"IsDwarf", etc. no .exe. Se o cliente usa essas strings noutro fluxo (validação, outro código), pode quebrar. |
| **5 hooks dos table loaders** | Seção 5, `Exe.SetHex(hookAddr, code)` (linha 544), no `forEach` dos 5 índices | **Principal suspeito.** Substitui o código original de preenchimento das tabelas (path, imf, pal, hand, job name) por código gerado que chama Lua (`LUA.createCaller` + `LUA.finalize`). Os `hookAddr` vêm dos fallbacks (ex.: Vir2Phy(0xd56eba)). Se o endereço estiver errado ou o código gerado for incompatível (convenção de chamada, stack, alinhamento), o exe trava ao executar esses pontos. |
| **1 hook GetHalter (Mount)** | Linha 1042, `Exe.SetHex(addr, ...)` | Substitui código por chamada Lua para halter/mount. |
| **1 hook IsDwarf (Tester)** | Linha 1126, `Exe.SetHex(testerAddr, ...)` | Substitui teste de job por chamada Lua. |

**Já desativados para 2025:** LUA.addLoaders, bloco name-override (TaeKwon Girl), Baby Jobs shrink (shrinkAddrs = [] → nenhum SetHex nos endereços de shrink).

### Conclusão: em qual ponto quebramos o .exe

O ponto mais provável de quebra são os **5 hooks da seção 5** (substituição do código de carregamento das tabelas por código que chama Lua). Motivos:

1. É a maior alteração: troca blocos inteiros de código original por código gerado.
2. Os endereços vêm de fallbacks (ex.: 0xd56eba) que podem não ser exatamente o início do bloco que o exe espera, ou o layout da função em 20250604 pode ser diferente (mais instruções, outro registro).
3. O código gerado (`LUA.finalize` / `LUA.createCaller`) foi pensado para builds antigos; no 20250604 o contexto (stack, registros, tamanho do bloco) pode ser outro.

Em segundo lugar: os **13 overwrites de string**. O exe pode referenciar "Professor", "Acolyte", etc. noutros sítios; ao trocar pelo nome da função Lua, outra parte do código pode falhar (comparação de strings, log, ou validação).

### Como isolar o problema (teste minimal)

Para confirmar se a quebra está nos 5 hooks:

- **Opção A:** Para `Exe.BuildDate >= 20250000`, não executar o `Exe.SetHex(hookAddr, code)` da seção 5 (linha 544) — ou seja, pular a substituição dos 5 table loaders, mantendo o resto (overwrites, GetHalter, IsDwarf). Se o exe **abrir**, a quebra está nos 5 hooks; aí pode-se tentar só ajustar o limite (EffectiveMaxJob) sem trocar o código, ou investigar `LUA.finalize`/endereços para 2025.
- **Opção B:** Para 2025, além disso, não chamar `this.overwrite(...)` (não aplicar os 13 SetText). Se o exe abrir só com B, a quebra pode estar nos overwrites ou na combinação overwrites + hooks.

---

## Flags granulares para 2025 (CustomJobs.qjs)

Foram adicionadas variáveis para testar em partes:

| Variável | Efeito |
|----------|--------|
| **CJ_2025_APPLY_FULL** | true = aplicar 5 hooks + addLoaders no 2025 (patch completo). No 20250604 costuma travar. |
| **CJ_2025_APPLY_5HOOKS** | true = aplicar **só** os 5 table loaders no 2025 (sem addLoaders). Permite testar se o crash é nos hooks. |
| **CJ_2025_APPLY_ADDLOADERS** | true = chamar addLoaders no 2025; só tem efeito se os 5 hooks forem aplicados (FULL ou 5HOOKS), pois o script precisa do `fileHookAddr` após o 5º hook. |
| **CJ_2025_APPLY_OVERWRITES** | true = aplicar os 13 overwrites de string no 2025. Default **false** para o exe abrir; use true só após confirmar que o exe abre com false. |

Ordem de teste sugerida: (1) Todas as flags em **false** (incluindo OVERWRITES) → gerar exe; deve **abrir**. (2) Se quiser testar overwrites: **CJ_2025_APPLY_OVERWRITES = true** e gerar de novo. (3) Depois **CJ_2025_APPLY_5HOOKS = true** para testar os table loaders. Ver **EXE_NAO_ABRE_CUSTOM_JOBS_20250604.md** na raiz do Warp.

Documento gerado para referência na continuação do troubleshooting.
