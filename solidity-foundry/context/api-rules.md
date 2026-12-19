# API Rules

Human-readable rules for designing an on-chain interface. The machine-readable surface
(registries of contracts, functions, events, errors, roles) lives in `context/api-context.md`
— this file says how to design it; `context/security-rules.md` says how to keep it safe.
Agents read all three before any contract work; the gates enforce them.

## The golden rules

1. **Validate at the boundary.** Every external function checks its inputs (zero address,
   zero amount, bounds, deadline) before any state change and reverts with a custom error
   that carries the offending values.
2. **One way to fail, one way to succeed.** Failure is a custom error; a state change emits an
   event. No revert strings, no silent no-ops, no `bool` return that callers may ignore.
3. **Access before logic.** The role check is the first thing a restricted function does —
   a modifier on the declaration, never an `if` halfway down.
4. **Small surface.** Every external function is a permanent commitment and an attack
   surface: add one only when the locked `## Contract` lists it.

## Naming

- Contracts `PascalCase`, one per file, file name = contract name; interfaces `I<Name>`.
- Functions `mixedCase` verbs (`deposit`, `withdraw`, `setFeeBps`); views are nouns or
  `is…` / `has…` / `get…` only where a bare noun is unclear.
- Events are past-tense (`Deposited`, `FeeUpdated`); errors are noun phrases or states
  (`InsufficientBalance`, `DeadlineExpired`, `ZeroAddress`).
- Units and decimals are in the name: `feeBps`, `rateWad`, `amount` (token smallest unit),
  `shares`, `cooldownSeconds`, `deadline` (unix timestamp). Never a bare `fee` or `rate`.
- Roles are `bytes32 public constant <NAME>_ROLE = keccak256("<NAME>_ROLE")`.

## NatSpec

- Every external and public function, event and custom error has NatSpec in the interface:
  `@notice` (what it does, in user terms), `@param` / `@return` with units, `@dev` for the
  rounding direction, the role required and the events emitted.
- The implementation uses `/// @inheritdoc I<Name>` instead of repeating it.
- A formula that rounds says which way and why: `@dev Rounds up — favours the protocol.`

## Events

- One event per state change, emitted in the same function, before any external call.
- Index what clients filter by (accounts, ids) — at most three indexed fields; amounts are
  not indexed.
- Admin changes emit old and new value (`FeeUpdated(uint256 oldFeeBps, uint256 newFeeBps)`).

## Errors

- Custom errors with arguments that explain the failure
  (`InsufficientBalance(uint256 requested, uint256 available)`).
- Declared in the interface that owns them; shared errors are reused, OpenZeppelin's errors
  are never redeclared (`api-context.md` → Shared errors).
- Tests match errors by selector and arguments (`vm.expectRevert(abi.encodeWithSelector(…))`),
  never by a bare `vm.expectRevert()`.

## ERC conformance

- A contract that claims a standard (ERC-20, ERC-721, ERC-1155, ERC-4626, ERC-2612, ERC-165)
  inherits OpenZeppelin's implementation and keeps the standard's signatures, events and
  return values exactly. Deviations are a developer decision recorded in the feature.
- `supportsInterface` is implemented wherever a standard requires it.
- Ordering-sensitive functions take `minAmountOut` / `maxAmountIn` and `deadline` parameters.

## State and parameters

- Configuration that can change has a setter with a role, bounds checked against constants,
  and an event. Configuration that must not change is `immutable` or `constant`.
- No function takes an address it then trusts blindly: token and callee addresses are
  immutables, allowlisted, or the caller's own risk stated in NatSpec.
- Arrays as parameters have a stated maximum length.

## Do not

- Add an external function, event, error or role without registering it in
  `context/api-context.md`.
- Return a success flag instead of reverting.
- Use revert strings, `require(cond, "text")` or bare `revert()`.
- Expose a setter without a role, bounds and an event.
- Put an address, a private key or an RPC URL in source — addresses come from constructor
  arguments, env or `deployments/<chain>.json`.
