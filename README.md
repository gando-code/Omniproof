# Omniproof
Safe, Autonomous, Omnidisciplinary Formal Reasoning Beyond AxiomProver and Lean-auto

Below is a complete repo you can copy–paste into a new GitHub project.

***

## Repository tree

```text
omniproof/
  README.md
  LICENSE
  .gitignore
  lean/
    lakefile.lean
    omniproof.lean
    OmniProof/Core/Base.lean
    OmniProof/Hammer/Interface.lean
  services/
    orchestrator/
      pyproject.toml
      omniproof_orchestrator/__init__.py
      omniproof_orchestrator/main.py
  sandboxes/
    atp_runner/
      Cargo.toml
      src/main.rs
```

Create these files with the contents below, then:

```bash
cd omniproof
git init
git add .
git commit -m "Initial OmniProof scaffold"
git remote add origin git@github.com:YOUR_USER/omniproof.git
git push -u origin main
```

***

## `README.md`

```markdown
# OmniProof (scaffold)

OmniProof is a multi-language scaffold for a safe, omnidisciplinary, Lean‑centric automated reasoning system.  
This repo currently contains:

- A minimal Lean 4 core with a dummy `omni_auto` tactic.
- A stub "hammer" interface in Lean.
- A Python orchestrator service.
- A Rust sandbox for ATP runners.

> This is a **skeleton**, meant as a starting point for a full implementation.

## Structure

```text
lean/              Lean 4 code (tactics, hammer interface)
services/          Python services (orchestration, future ML)
sandboxes/         Rust sandboxes for external ATP processes
```

## Prerequisites

- Lean 4 and Lake installed: <https://lean-lang.org/install/>  
- Python 3.10+ with `pip`  
- Rust and Cargo: <https://www.rust-lang.org/tools/install>

---

## Lean 4: build and test

```bash
cd lean
lake build
```

If it succeeds, you have:

- `OmniProof.Core.trivialSearch`
- Tactic `by omni_auto` (currently only solves `True` goals).

Example Lean file:

```lean
import OmniProof.Core.Base

example : True := by
  omni_auto
```

---

## Python orchestrator

```bash
cd services/orchestrator
pip install -e .
uvicorn omniproof_orchestrator.main:app --reload
```

This exposes:

- `POST /prove` with JSON body `{ "code": "Lean code here" }`.

It assumes a Lean HTTP server exists at `http://lean-server:8000/api/check`.  
You can later wire this to Kimina / other Lean servers.

---

## Rust ATP sandbox

```bash
cd sandboxes/atp_runner
cargo build --release
```

Usage (stub):

```bash
echo "TPTP or SMT-LIB problem here" | ./target/release/atp_runner
```

At present it just prints `UNKNOWN`; you will replace this with real ATP integration.

---

## License

This project is licensed under the MIT License – see `LICENSE`.
```

***

## `.gitignore`

```gitignore
# General
.DS_Store
Thumbs.db

# Git
*.orig

# Python
__pycache__/
*.py[cod]
*.pyo
*.pyd
.env
.venv
venv/
.envrc
.mypy_cache/
.pytype/
.pytest_cache/
.coverage
htmlcov/

# Rust / Cargo
target/
Cargo.lock

# Lean / Lake
.lean_cache/
build/
lake-packages/

# VSCode / editors
.vscode/
.idea/
*.swp
*.swo
*.log

# OS / misc
*.tmp
*.bak
```

***

## `LICENSE` (MIT)

```text
MIT License

Copyright (c) 2026 OmniProof contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.
```

***

## `lean/lakefile.lean`

```lean
import Lake
open Lake DSL

package omniproof where
  -- configure package options here

@[default_target]
lean_lib OmniProof where
  -- add configuration options here
```

***

## `lean/omniproof.lean`

```lean
import OmniProof.Core.Base
import OmniProof.Hammer.Interface
```

***

## `lean/OmniProof/Core/Base.lean`

```lean
import Lean

namespace OmniProof.Core

open Lean Meta Elab Tactic

structure ProofStats where
  steps        : Nat
  timeMs       : Nat
  usedLemmas   : List Name
  deriving Repr

structure SearchConfig where
  maxDepth     : Nat := 64
  maxTimeMs    : Nat := 5_000
  enableHammer : Bool := true
  deriving Repr, Inhabited

structure SearchResult where
  success  : Bool
  proof?   : Option Expr
  stats    : ProofStats
  message  : String
  deriving Repr

abbrev SearchM := MetaM

def mkFailure (msg : String) : SearchResult :=
  { success := false
    proof?  := none
    stats   := { steps := 0, timeMs := 0, usedLemmas := [] }
    message := msg }

def trivialSearch (goal : MVarId) (_cfg : SearchConfig) : SearchM SearchResult := do
  let tgt ← goal.getType
  if tgt.isConstOf ``True then
    let prf : Expr := mkConst ``True.intro
    goal.assign prf
    pure
      { success := true
        proof?  := some prf
        stats   := { steps := 1, timeMs := 0, usedLemmas := [``True.intro] }
        message := "Solved by trivialSearch: True.intro" }
  else
    pure <| mkFailure s!"trivialSearch: unsupported goal {tgt}"

elab "omni_auto" : tactic => do
  let goals ← getGoals
  match goals with
  | [] => throwError "no goals"
  | g :: _ =>
    let cfg : SearchConfig := {}
    let res ← trivialSearch g cfg
    if res.success then
      setGoals (← getUnsolvedGoals)
    else
      throwError res.message

end OmniProof.Core
```

***

## `lean/OmniProof/Hammer/Interface.lean`

```lean
import Lean
import OmniProof.Core.Base

namespace OmniProof.Hammer

open Lean Meta OmniProof.Core

structure HammerBackend where
  name      : String
  timeoutMs : Nat
  deriving Repr

structure HammerConfig where
  backends : List HammerBackend
  deriving Repr

def defaultBackends : List HammerBackend :=
  [ { name := "eprover", timeoutMs := 2_000 }
  , { name := "z3",      timeoutMs := 1_000 } ]

def defaultConfig : HammerConfig :=
  { backends := defaultBackends }

structure HammerCall where
  goal      : Expr
  context   : List Expr
  backend   : HammerBackend
  deriving Repr

structure HammerReply where
  success   : Bool
  proofTerm : Option Expr
  rawProof  : Option String
  backend   : HammerBackend
  message   : String
  deriving Repr

def callBackendStub (hc : HammerCall) : MetaM HammerReply := do
  pure
    { success   := false
      proofTerm := none
      rawProof  := none
      backend   := hc.backend
      message   := s!"Backend {hc.backend.name} not implemented" }

def tryHammer (g : MVarId) (_cfg : SearchConfig) : MetaM SearchResult := do
  let tgt ← g.getType
  let ctx := (← getLCtx).getFVars.toList.map Expr.fvar
  let firstBackend :=
    defaultBackends.headD { name := "none", timeoutMs := 0 }
  let call : HammerCall :=
    { goal := tgt, context := ctx, backend := firstBackend }
  let reply ← callBackendStub call
  if reply.success then
    match reply.proofTerm with
    | some pr =>
      g.assign pr
      pure
        { success := true
          proof?  := some pr
          stats   := { steps := 1, timeMs := firstBackend.timeoutMs, usedLemmas := [] }
          message := s!"Solved by hammer backend {firstBackend.name}" }
    | none =>
      pure <| mkFailure "hammer: success=true but no proof term"
  else
    pure <| mkFailure reply.message

end OmniProof.Hammer
```

***

## `services/orchestrator/pyproject.toml`

```toml
[build-system]
requires = ["setuptools>=61", "wheel"]
build-backend = "setuptools.build_meta"

[project]
name = "omniproof-orchestrator"
version = "0.0.1"
description = "OmniProof orchestrator service"
requires-python = ">=3.10"
dependencies = [
  "fastapi>=0.115.0",
  "uvicorn[standard]>=0.30.0",
  "httpx>=0.27.0"
]

[project.optional-dependencies]
dev = ["pytest", "ruff"]
```

***

## `services/orchestrator/omniproof_orchestrator/__init__.py`

```python
__all__ = []
```

***

## `services/orchestrator/omniproof_orchestrator/main.py`

```python
from fastapi import FastAPI
from pydantic import BaseModel
import httpx

LEAN_SERVER_URL = "http://lean-server:8000/api/check"

app = FastAPI(title="OmniProof Orchestrator")

class ProveRequest(BaseModel):
  code: str

class ProveResponse(BaseModel):
  success: bool
  message: str
  lean_output: dict | None = None

@app.post("/prove", response_model=ProveResponse)
async def prove(req: ProveRequest) -> ProveResponse:
  async with httpx.AsyncClient(timeout=30.0) as client:
    r = await client.post(LEAN_SERVER_URL, json={"code": req.code})
  if r.status_code != 200:
    return ProveResponse(success=False, message=f"Lean server error {r.status_code}")
  data = r.json()
  return ProveResponse(success=True, message="Lean check ok", lean_output=data)
```

***

## `sandboxes/atp_runner/Cargo.toml`

```toml
[package]
name = "atp_runner"
version = "0.1.0"
edition = "2021"

[dependencies]
```

***

## `sandboxes/atp_runner/src/main.rs`

```rust
use std::io::{self, Read};
use std::time::Duration;

fn main() {
    let mut buf = String::new();
    io::stdin().read_to_string(&mut buf).unwrap();

    // TODO: integrate real ATP + resource limits.
    std::thread::sleep(Duration::from_millis(10));

    println!("UNKNOWN");
}
```

You can now create `omniproof/` locally, paste these files in place, and push to GitHub.

Sources
