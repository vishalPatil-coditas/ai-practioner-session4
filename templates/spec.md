# Spec: <module slug>

- Module ID: MOD-<slug>
- Status: Draft | In review | Approved
- Covers: REQ-..., NFR-...

## 1. Summary
<One paragraph: what the module does.>

## 2. Public interface
For each endpoint, function, event or CLI command:

### <name>
- Type: HTTP | function | event | CLI | other
- Purpose:
- Inputs: <name, type, required, constraints>
- Outputs: <shape and success codes/values>
- Errors: <condition -> error/code>
- Preconditions / postconditions:
- Idempotency / side effects:
- Covers: REQ-...

## 3. Behaviour rules
Numbered, testable statements ("BR-1: When X, the module must Y").

## 4. Data contracts
<Schemas for inputs, outputs, persisted data, events. Mark required fields and validation.>

## 5. Dependencies
| Depends on | Interface used | Failure handling |
|-----------|----------------|------------------|

## 6. Non-functional targets
| NFR | Target for this module | How verified |
|-----|------------------------|--------------|

## 7. Configuration
| Name | Purpose | Default |
|------|---------|---------|

## 8. Out of scope

## 9. Open questions
